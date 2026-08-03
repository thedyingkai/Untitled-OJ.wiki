# Orchestrator v1 签名候选与晋级政策

本文定义 `.github/workflows/release.yml` 的发布边界。它是可由静态测试核对的政策，
不是一次已经完成的发布记录。

## 当前状态

当前候选状态必须明确记录为：

```text
status: SECURITY_ACCEPTANCE_PENDING
published: false
```

这表示候选功能、容量或签名门禁即使全部通过，也没有授权对外发布。当前不得创建
GitHub Release，也不得把候选 manifest 的 `published` 改成 `true`。安全验收完成前，
文档、版本号、tag 和 Actions artifact 都不能被表述为 GA 发布。

## 唯一工作流与两种显式模式

`release.yml` 只接受手工 `workflow_dispatch`，不得监听 tag push。创建 `v1.0.0` tag
本身不会构建、签名或发布任何内容。

候选构建模式使用 `publish=false`。它运行功能、升级、容量证据、Windows/Linux 构建、
签名和候选组装，最后只上传 `orchestrator-v1-signed-candidate` Actions artifact；不得调用
`gh release create`。

晋级模式必须显式使用 `publish=true` 并提供唯一的 `candidate_run_id`。晋级 job
`promote-existing-candidate` 只能下载该 run 已经产生的候选、复验信任并发布，不得执行
Cargo/npm/Tauri build，不得重新打包、签名、生成 SBOM 或 attestation。发布内容因此与被验收
候选保持字节级一致。

## 候选文件集合

`candidate/payload/` 必须恰好包含 11 个主制品及其 11 个 Sigstore bundle，共 22 个文件。

Windows x64 的 5 个主制品是 MSI、portable ZIP、SPDX SBOM、provenance 和
`SHA256SUMS`；Linux x86_64 的 6 个主制品是 DEB、AppImage、portable tar.gz、SPDX SBOM、
provenance 和 `SHA256SUMS`。不允许缺项，也不允许把日志、manifest 或其他附件混入 payload。

每个主制品都必须同时具备：

- 对应的 `<name>.sigstore.json` Cosign bundle；
- 绑定候选 commit 与 `release.yml` 身份的 GitHub build provenance attestation；
- 平台 checksum 覆盖；
- Windows 可执行文件、MSI 及 portable/MSI 内副本还必须通过 Authenticode 验证。

Windows 签名使用 GitHub OIDC 登录 Azure，再调用 Azure Artifact Signing。顺序固定为：先以
`--no-bundle` 构建四个 EXE，OIDC 登录后签署四个 EXE，再从已签名 Desktop 生成 MSI、签署
MSI，最后从已签名文件打包 portable ZIP 并运行 Authenticode 复验。不得使用长期 Azure
client secret，也不得把未签名二进制放入 MSI 或 portable 包。

## 生产容量候选镜像

`.github/workflows/orchestrator-candidate-images.yml` 只允许从 `main` 创建与当前 commit
绑定的生产容量镜像。提交信息精确为 `feat(orchestrator): freeze v1 release candidate` 时自动
触发；手工入口仅用于对同一 `main` commit 进行受控重跑。它必须构建并推送恰好三个 Linux
x64 镜像：control-plane、Agent 和 capacity fixture。三者都注入同一
`GITHUB_SHA`/`OJOS_BUILD_COMMIT`，并写入
`org.opencontainers.image.revision`；拉回镜像后必须核对该 label 与 commit 完全一致。

Capacity fixture 的基础镜像输入必须是小写 `name@sha256:<64 hex>` RepoDigest，禁止 tag。
每个候选镜像同时启用 BuildKit `provenance: mode=max`、SBOM 和独立的
`actions/attest-build-provenance`，最终 evidence 记录 component、image、digest、完整 digest
reference、commit SHA 与 workflow run ID。容量报告中的 `source_commit`、`oci_revision`、
`provenance_commit` 和实际 server build 必须全部等于桌面/服务候选 SHA；仅 tag 相同不构成
同候选证据。

## Manifest 和证据边界

`candidate/candidate-manifest.json` 只是一份候选证据索引。它记录候选 SHA、候选/容量 run、
11/11/22 基数、每个 payload 文件的 digest/大小以及证据摘要，并固定保存
`SECURITY_ACCEPTANCE_PENDING` 与 `published=false`。

`candidate/evidence/` 保存容量和 Authenticode 等复核材料。Manifest 与 evidence 可以包含在
Actions 候选 artifact 中供验收，但二者都不得传给 `gh release create`。晋级时只允许上传已经
复验的 `candidate/payload/` 22 个文件；manifest 不能被当成签名制品，也不能作为发布状态真值。

## 晋级时的复验

晋级 job 至少必须完成以下检查：

1. 使用 `candidate_run_id` 下载名称精确匹配的候选 artifact，并拒绝其他 run 或缺失文件；
2. 校验 manifest 的候选 SHA、workflow run ID、`published=false` 和 11/11/22 基数；
3. 对 11 个主制品逐一校验 digest、Cosign bundle 与 GitHub attestation；
4. 校验两个平台的 `SHA256SUMS`；
5. 要求既有不可变 tag 指向 manifest 中的候选 SHA，并使用 `--verify-tag`；
6. `gh release create` 的资产列表只能来自 `candidate/payload/`。

任一步失败都必须停止晋级，不能退回“重新构建一次”、跳过签名或手工拼接 Release 资产。
