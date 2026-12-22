# 🚀 Mihomo 内核自动编译、深度裁剪与极限压缩工作流

本项目提供基于 GitHub Actions 的自动化构建工作流（`.github/workflows/build-meta.yml`），用于按**指定 Release Tag** 拉取 `MetaCubeX/mihomo` 源码，执行 **Go AST 协议裁剪**、**`no_easytier` 编译标签瘦身**、**四架构交叉编译**、**UPX 5.3.1 分级极限压缩**与确定性打包，校验完整性后自动推送至仓库的 `mihomo/` 目录。

本版本专为 **Flash 闪存紧张、内存有限（含无 Swap）的 OpenWrt / 嵌入式硬路由**设计：在不关闭 Go 默认函数内联（保障转发吞吐性能）的前提下，通过三层精准瘦身大幅压低落盘体积与静态符号占用，生成的标准 `.tar.gz` 压缩包可直接用于 ShellCrash、OpenClash 等面板更新内核。

---

## 🎯 手动指定 Mihomo 版本（核心配置）

> **重要说明：** 本工作流**不会**自动跟踪上游浮动分支（如 `Meta`），而是严格按照 `.github/workflows/build-meta.yml` 中 `env.MIHOMO_VERSION` 指定的 **Release Tag** 拉取源码并注入内核版本号。后续需要升级或切换版本时，按以下 3 步操作即可：

### 1. 修改工作流中的目标版本号

打开 `.github/workflows/build-meta.yml`，修改文件顶部的 `MIHOMO_VERSION` 字段（必须与 [MetaCubeX/mihomo Releases](https://github.com/MetaCubeX/mihomo/releases) 中的完整 Tag 一致，保留 `v` 前缀）：

```yaml
env:
  MIHOMO_VERSION: v1.19.34   # 👈 手动修改此处即可升级/切换版本（例如改为 v1.19.35）
  UPX_VERSION: 5.3.1         # 如更新 UPX 版本，须同步修改 Install UPX 步骤中的 UPX_SHA256
  GOTOOLCHAIN: local         # 锁死本地 Go 1.22，防止自动下载新版 Go 导致体积反弹
```

### 2. 提交修改到目标分支

将修改后的工作流文件提交并推送到你的分支（例如 `main`）。

### 3. 手动触发构建并核对日志

1. 进入仓库顶部的 **Actions** 页面；
2. 在左侧选择 **Compile, Compress and Push Meta Core**；
3. 点击右侧 **Run workflow**，确认 **Use workflow from** 选择的是**分支**（非 Tag），点击运行即可；
4. 构建完成后，可在日志中顺手确认三处输出：
   * `Prune Tier-1 & Hysteria v1 Protocols (Go AST)`：确认目标协议均已重定向，且未出现意外的 `WARN`（若提示某协议未匹配，说明上游可能已更名或移除）；
   * `Build, UPX and Package`：确认通过 `Hysteria2` 保留断言及 `依赖核验通过`；
   * `Verify, Replace, Commit and Push`：查看输出的 `ls -lh` 体积与 `sha256sum` 校验值。

> **跨版本升级提示：**
> * **Go 工具链报错时：** 当前工作流为压低体积锁定了 `go-version: '1.22'` 且开启了 `GOTOOLCHAIN: local`。如果未来升级到更高版本 Mihomo 时上游 `go.mod` 要求 `Go 1.23+`，编译会主动中止并提示版本不满足；届时只需把 `Setup Go` 中的 `go-version` 调高至上游要求的最低版本（或改为 `go-version-file: 'go.mod'`）即可。
> * **依赖或裁剪阻断时：** 如果上游某版本把禁用依赖重新拉回依赖图，或改写了协议分支结构，工作流会在推送前直接 `exit 1` 失败中止，不会覆盖 `mihomo/` 目录中正在服役的旧版压缩包。

---

## 📊 实测瘦身效果（`v1.19.34` · `linux/arm64`）

基于 `Go 1.22.12` + `UPX 5.3.1`（`lzma+all-filters`）在 `linux/arm64` 架构下的实测数据：

| 构建阶段 | 原始二进制 (`clash.raw`) | UPX 加壳后 (`clash`) | 最终归档 (`.tar.gz`) | 累计压缩包变化 |
| :--- | :--- | :--- | :--- | :--- |
| `v1.19.34`（仅裁剪第一梯队 7 项） | `42,008,711` B（~40.1 MiB） | `9,736,992` B | `9,738,346` B（~9.29 MiB） | 基线 |
| `+ -tags no_easytier`（移除 EasyTier / wazero） | `31,916,167` B（~30.4 MiB） | `7,448,164` B | `7,449,016` B（~7.10 MiB） | `-2.18 MiB`（`-23.5%`） |
| **本版最终形态（`+ Hysteria v1` 裁剪，剥离 `gopacket`）** | **`30,474,375` B（~29.1 MiB）** | **`7,141,708` B** | **`7,142,611` B（~6.81 MiB）** | **`-2.48 MiB`（`-26.7%`）** |

> **路由器实机参考：** 在约 `480 MiB` 物理内存、无 Swap 的 ARM64 OpenWrt 硬路由上运行本版 `v1.19.34`（`linux/arm64`），稳态常驻物理内存（`VmRSS`）约 **`46.5 MiB`**（`47,644 kB`）。裁剪 `Hysteria v1` 后，`nm` 符号统计总量额外减少约 `6.72 MiB`（主要来自 `gopacket/layers` 中的大型静态查找表），更有利于控制低内存设备的运行开销。

---

## ✨ 本版本核心特点

### 1. 三层精准瘦身：兼顾极限小体积与主流协议完整性

#### ① Go AST 源码级裁剪（8 项冷门/重型协议）
编译前自动运行内嵌的 `prune.go`（基于 Go 官方 `go/parser` + `go/ast`），从源码层面摘除以下 **8 项**路由器极少使用的协议及对应入站/出站实现文件：

* **第一梯队（7 项）：** `shadowquic`、`zerotier`、`wireguard`、`masque`、`mieru`、`ssh`、`openvpn`
* **旧代协议（1 项）：** **`hysteria`（仅 Hysteria v1）** —— 顺带将仅由其 `faketcp` 模式引入的 `github.com/metacubex/gopacket` 与 `go-iptables` 彻底移出依赖图。

#### ② 官方编译标签瘦身（`-tags no_easytier`）
编译阶段启用 `-tags no_easytier`，移除 `EasyTier` 及其内嵌的 `wazero` WASM 引擎，单此一项即可削减约 `2.18 MiB` 的压缩后体积。

#### ③ 精简可选协议栈
默认**不开启** `with_gvisor` 与 `with_tailscale` 编译标签，省去 gVisor 用户态协议栈和 Tailscale 出站开销；同时按稳妥策略**主动保留** `sing-tun` 依赖的 `mipstack` 与 `jls-tls`，避免破坏核心模块依赖关系。

---

### 2. 协议支持清单与“订阅防崩盘”机制

* **完整保留的主力与主流协议：**
  * **主力协议：** `VLESS`（含 `REALITY`、`Vision`、`XHTTP`、`gRPC`、`WS`、`H2`、`HTTPUpgrade`）、`VMess`、**`Hysteria 2`**（完整保留 `ports` / `hop-interval` 端口跳跃、`salamander` 混淆及流控窗口配置）。
  * **其他保留协议：** `Trojan`、`Shadowsocks`（含 SS-2022）、`ShadowsocksR`、`TUIC`（v4/v5）、`Snell`（含 v6）、`AnyTLS`、`Sudoku`、`TrustTunnel`、`HTTP`、`SOCKS5`，以及 `DIRECT`、`REJECT`、`DNS`、`COMPATIBLE`、`PASS` 等内置策略。
  * **路由器核心能力：** `Redirect`、`TProxy`、`TUN`（`stack: system`）、完整规则引擎（`.mrs` / GeoIP / GeoSite / 规则集 / 代理集合）、Fake-IP / Redir-Host / DoH / DoT / DoQ、域名嗅探、NTP 与 RESTful API 控制面。
* **订阅防崩盘（优雅降级）：**
  * 上述 **8 项 AST 裁剪协议**在 `adapter/parser.go` 中不会被粗暴删掉，而是重定向为**保留原节点名称的原生 `Reject` 代理**。即使第三方订阅中混入了 `wireguard`、`mieru` 或旧版 `hysteria` 节点，内核依然正常启动、不会触发配置解析失败（仅该节点不可用/测速超时）。
  * `type: easytier` 走上游 `-tags no_easytier` 的原生 stub（若配置中出现该类型通常会提示不支持）。

---

### 3. 工程级防误伤与硬门槛校验

本版本在 AST 改写、依赖检查和产物打包环节均设置了严格防线：

* **精确边界匹配与 `Hysteria 2` 强断言：** `prune.go` 仅精确匹配 `"hysteria"` 分支及 `hysteria.go` / `hysteria_*.go`，`isBannedImport` 按完整路径边界判定（避免 `/listener/ssh` 误伤类似 `ssh_tunnel` 或 `hysteria` 误伤 `hysteria2`）；编译前还会强制断言 `adapter/outbound/hysteria2.go` 与 `adapter/parser.go` 中的 `case ... "hysteria2"` 分支完整存在。
* **AST 改写安全防护：**
  * 写回前自动提取并保留原文件顶部的 `//go:build` 与 `// +build` 条件编译指令；
  * 遇到包含 `//go:embed` 的文件直接拒绝无注释重写；
  * 清理 `listener/` 入站分支时检测上一分支是否含 `fallthrough`，防止删分支后静默穿透；
  * 对未在 `adapter/parser.go` 中命中的目标输出 `WARN` 提示，便于升级小版本时察觉上游更名。
* **禁用依赖硬阻断（Fail-Fast）：** 单独执行 `go list -deps -tags no_easytier .`（避免管道吞错），一旦发现 `jls-quic-go`、`zerotier-go`、`wireguard-go`、`amneziawg-go`、`sing-wireguard`、`connect-ip-go`、`enfein/mieru`、`metacubex/ssh`、`easytier/easytier`、`metacubex/wazero`、`metacubex/gopacket` 任一残留，直接 `exit 1` 中止构建并打印引入链，绝不把“虚胖”产物推入仓库。

---

### 4. 锁死工具链 + UPX 5.3.1 分级压缩 + 确定性打包

* **严格锁死 `Go 1.22`：** 通过 `go-version: '1.22'` 搭配 `GOTOOLCHAIN: local` 锁定工具链；启用 `CGO_ENABLED=0`、`-trimpath`、`-ldflags="-s -w -buildid="` 并保留 Go 默认函数内联性能。
* **独立输出目录隔离：** 编译与加壳全流程在 `mktemp -d` 创建的隔离目录中完成，避免与源码根目录可能出现的同名目录冲突；日志使用 `numfmt --to=iec-i` 输出精确字节与体积变化。
* **UPX 5.3.1 安全下载与分级超时回退：**
  * 下载阶段配备 `--connect-timeout 15 --max-time 120 --retry 3 --retry-connrefused` 并强制校验官方 Release 包的 **SHA-256**；
  * 全架构采用三级带超时压缩策略，并记录实际命中的策略：
    1. `upx --best --lzma --all-filters`（`480s` 超时）
    2. 回退 `upx --best --lzma`（`300s` 超时）
    3. 兜底 `upx --best`（`180s` 超时）
  * 加壳后全部执行 `upx -t` 完整性检验，`linux/amd64` 额外执行 `./clash -v` 验证可执行性。
* **路由器友好与确定性打包：** 采用 `tar --format=ustar --owner=0 --group=0 --numeric-owner --mode='0755' --mtime='@0'` + `gzip -9n`，兼容精简版 BusyBox `tar`，且相同源码在相同环境下可复现完全一致的 `.tar.gz`，无实质变更时不产生冗余提交。

---

### 5. 全自动四架构编译与暂存区安全回推

基于 `ubuntu-26.04` 并发构建（单任务超时 `30` 分钟），覆盖常见软路由与硬路由架构：

| 目标架构 | 适用设备 | 产物文件名 |
| :--- | :--- | :--- |
| `linux/amd64` | x86_64 软路由 / 虚拟机 | `clash-linux-amd64.tar.gz` |
| `linux/arm64` | ARMv8 硬路由 / 树莓派 / R2S / R4S | `clash-linux-arm64.tar.gz` |
| `linux/armv7` | 常见 32 位 ARM 硬路由 | `clash-linux-armv7.tar.gz` |
| `linux/mipsle-softfloat` | 常见 MIPS 架构老款硬路由（如 MTK 平台） | `clash-linux-mipsle-softfloat.tar.gz` |

**安全回推机制（`push_to_repo`）：**
* **最小权限与防并发冲突：** 顶层默认 `contents: read`，源码拉取禁用凭据持久化（`persist-credentials: false`），仅推送 Job 申请 `contents: write`；同分支 `concurrency`（`cancel-in-progress: false`）防止并发写冲突，并禁止在非分支引用上构建与推送。
* **先验后换、精准暂存：** Artifact 先拉取到临时暂存目录 `.artifact_staging/`，对全部 4 个压缩包依次执行非空检查（`test -s`）、`gzip -t` 完整性校验和 `tar -tzf` 条目核验（确认包内唯一文件名为 `clash`）；全部通过后再覆盖 `mihomo/`，打印 `ls -lh` 与 `sha256sum`，仅暂存这 4 个预期文件并以完整引用 `HEAD:refs/heads/${GITHUB_REF_NAME}` 常规推送。

---

## ⚙️ 工作流程总览

1. **手动触发：** 在指定分支上通过 `workflow_dispatch` 启动工作流。
2. **检出与环境准备：** 拉取 `MetaCubeX/mihomo` 指定 Tag，配置锁定版 `Go 1.22`（`GOTOOLCHAIN=local`）。
3. **AST 协议裁剪：** 运行 `prune.go` 重定向 8 项出站协议为 `Reject`、清理对应入站分支并删除实现文件。
4. **安装校验版 UPX：** 带超时下载 `UPX 5.3.1` 并通过 SHA-256 校验。
5. **断言、编译与压缩：** 校验 `Hysteria 2` 完整 → `go list` 硬核验禁用依赖已脱钩 → 带 `-tags no_easytier` 静态编译 → 分级超时 UPX 极限压缩与 `upx -t` 自检 → 确定性打包为 `clash-linux-*.tar.gz`。
6. **暂存校验与回推：** 汇总 4 个架构产物至暂存区，完成 `gzip -t` 与 `tar -tzf` 校验、打印 `sha256sum` 后覆写 `mihomo/` 并自动提交推送。

---

## ⚠️ 使用前提、取舍与注意事项

* **关于 `Go 1.22` 锁定的体积/安全取舍：** `Go 1.22` 已停止官方安全维护，本版本为换取更小的原始二进制体积而主动锁定 `1.22`（并设置 `GOTOOLCHAIN: local`）。建议仅在家庭内网 / 运营商 NAT 环境下作为局域网网关使用，**切勿将代理入站端口或外部控制 API 端口暴露到公网**。
* **TUN 模式请使用 `stack: system`：** 因未编译 `with_gvisor`，本内核适用于 **Redirect / TProxy** 以及 **TUN（`stack: system`）**；请勿将 TUN 堆栈设为 `gVisor` 或 `Mixed`，否则启动会报缺少 gVisor 支持。
* **Hysteria v1 与 Hysteria 2 区别：** 本版已裁掉旧版 **Hysteria v1**（`type: hysteria`，含 `faketcp`/`wechat-video`），但完整保留了 **Hysteria 2**（`type: hysteria2`，含端口跳跃）。二者协议不互通，如需连接老版 Hysteria v1 或其他已裁剪协议，请从工作流的 `targets` 中移除对应项后重新编译。
* **低内存老设备与部署建议：** UPX 加壳大幅节省闪存，但运行时仍需将程序完整解压到 RAM。建议正式覆盖路由器闪存（如 `/data`）前，先解压至内存盘 `/tmp` 执行 `./clash -t -f <配置文件>` 校验配置并实测主力节点；若部署在 `64–128 MB` 内存的 `mipsle`/`armv7` 旧设备上，请实测确认无 OOM 风险。
* **维护同步提示：** 若调整 `UPX_VERSION`，必须同步更新工作流中的 `UPX_SHA256`；若精简编译矩阵架构，需同步调整 `push_to_repo` 中 `FILES` 数组的必检文件名列表。
* **面板结构兼容：** 压缩包内唯一可执行文件固定命名为 `clash`（权限 `0755`），可直接从 `mihomo/clash-linux-*.tar.gz` 下载并导入 ShellCrash、OpenClash 等面板。
