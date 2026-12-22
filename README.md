# 🚀 Mihomo 极简精裁版内核自动构建工作流

![Target](https://img.shields.io/badge/Target-OpenWrt%20%2F%20Embedded%20Routers-00A8E8)
![Version](https://img.shields.io/badge/Mihomo-v1.19.34-blue)
![Go](https://img.shields.io/badge/Go-1.22%20(GOTOOLCHAIN%3Dlocal)-00ADD8)
![UPX](https://img.shields.io/badge/UPX-5.3.1-orange)
![Arch](https://img.shields.io/badge/Arch-amd64%20%7C%20arm64%20%7C%20armv7%20%7C%20mipsle-brightgreen)

本项目提供基于 GitHub Actions（`.github/workflows/build-meta.yml`）的 Mihomo 精简内核自动化构建流水线：按**指定 Release Tag** 拉取 `MetaCubeX/mihomo` 官方源码，依次执行 **Go AST 源码级协议裁剪**、**`no_easytier` 标签瘦身**、**四架构静态交叉编译**、**UPX 5.3.1 分级压缩**与确定性打包，通过多重防误伤及完整性校验后自动推送至仓库 `mihomo/` 目录。

该方案面向 **Flash 闪存紧张、内存有限（含无 Swap）的 OpenWrt / 嵌入式硬路由**设计。在不关闭 Go 默认函数内联（保障千兆转发吞吐）、不削弱主流代理协议能力的前提下，将 `v1.19.34`（`linux/arm64`）最终安装包压至 **`6.81 MiB`（`7,142,611` B）**，并在实机上实现约 **`46.5 MiB`** 的稳态物理内存占用（`VmRSS`），可直接对接 **ShellCrash、OpenClash** 等面板更新内核。

---

## 💡 与官方全量版的核心差异

随着 Mihomo 集成越来越多的组网、虚拟化与隧道组件（如 EasyTier 内嵌的 `wazero` WASM 引擎、WireGuard/ZeroTier/OpenVPN、Hysteria v1 带入的 `gopacket` 抓包解析库、gVisor 用户态协议栈等），全量内核在硬路由上的闪存与静态元数据开销持续增大。本版本面向家庭/局域网代理网关场景做了定向瘦身：

| 对比维度 | 官方全量 / 常规构建 | 本项目精裁版（`v1.19.34` · `linux/arm64`） |
| :--- | :--- | :--- |
| **适用定位** | 全平台通用，覆盖桌面端、VPN 组网与冷门隧道 | 专注嵌入式路由器网关：低 Flash 占用、低内存开销、长期稳态运行 |
| **重型冷门组件** | 包含 WireGuard、ZeroTier、OpenVPN、EasyTier（WASM）、Hysteria v1（`gopacket`）等 | **剥离 8 项 AST 裁剪协议 + `-tags no_easytier` + 省略 `with_gvisor` / `with_tailscale`** |
| **主流代理协议** | 全支持 | **完整保留**：VLESS（REALITY / Vision / XHTTP）、VMess、Hysteria 2（含端口跳跃）、Trojan、SS / SS-2022、TUIC、Snell 等 |
| **转发性能策略** | 默认函数内联 | **保留 Go 默认函数内联**（未启用 `-gcflags="all=-l"`），避免为了抠体积而抬高路由器 CPU 负载 |
| **订阅容错设计** | 原生解析 | **订阅防崩盘**：8 项 AST 裁剪出站自动降级为保留原名的原生 `Reject`，混入冷门节点的订阅仍可正常启动 |
| **安装包体积（`arm64`）** | 仅裁第一梯队 7 项仍达 `9.29 MiB`（未裁剪版本更大） | **`6.81 MiB`（`7,142,611` B，UPX 压缩比 `23.44%`）** |
| **硬路由实测内存（`VmRSS`）** | 含大量未使用协议与静态查找表 | 约 **`46.5 MiB`（`47,644 kB`）**；裁剪 `gopacket` 后符号统计总量减少 `6.72 MiB` |
| **发布质量门禁** | 常规编译发布 | **AST 安全防护 + `Hysteria 2` 强断言 + 11 项禁用依赖硬阻断 + 暂存区 `gzip -t`/`tar -tzf` 校验** |

---

## 🎯 手动指定与升级 Mihomo 版本（核心配置）

> **版本策略：** 本工作流**不会**自动追踪上游浮动分支（如 `Meta`），而是严格按 `.github/workflows/build-meta.yml` 中 `env.MIHOMO_VERSION` 指定的 **Release Tag** 拉取源码并写入内核版本号。日后升级或回退版本按以下 3 步操作：

### 1. 修改工作流顶部的版本号

编辑 `.github/workflows/build-meta.yml`，修改 `env.MIHOMO_VERSION`（需与 [MetaCubeX/mihomo Releases](https://github.com/MetaCubeX/mihomo/releases) 中的完整 Tag 一致，保留 `v` 前缀）：

```yaml
env:
  MIHOMO_VERSION: v1.19.34   # 👈 修改此处即可升级或切换版本（例如 v1.19.35）
  UPX_VERSION: 5.3.1         # 如升级 UPX，须同步更新 Install UPX 中的 UPX_SHA256
  GOTOOLCHAIN: local         # 严格锁定 Go 1.22，防止上游 go.mod 触发静默升级导致体积反弹
```

### 2. 提交更改到目标分支

将修改提交并推送至你的工作分支（例如 `main`）。

### 3. 手动触发构建并核查日志

1. 打开仓库顶部 **Actions** 页面；
2. 选择左侧工作流 **Compile, Compress and Push Meta Core**；
3. 点击右侧 **Run workflow**，确认 **Use workflow from** 选择的是**分支**（非 Tag）后运行；
4. 构建结束后，建议快速检查日志中的 3 处关键输出：
   * **`Prune Tier-1 & Hysteria v1 Protocols (Go AST)`**：确认 8 项协议均已重定向，且未出现意外的未命中 `WARN`（若出现说明上游可能更名或移除了对应分支）；
   * **`Build, UPX and Package`**：确认通过 `Hysteria 2` 断言、`依赖核验通过`、实际命中的 UPX 压缩模式及精确字节统计；
   * **`Verify, Replace, Commit and Push`**：查看 4 个 `.tar.gz` 的文件大小与 `sha256sum` 校验值。

> **跨版本升级说明：**
> * 若未来更高版本的 `go.mod` 要求 `Go 1.23+`，`GOTOOLCHAIN: local` 会主动中止构建并报错，避免静默切换工具链；届时按需调高 `Setup Go` 中的 `go-version`（或改为 `go-version-file: 'go.mod'`）即可。
> * 若上游重构导致禁用重型依赖回流或裁剪失败，工作流会在打包前直接 `exit 1` 中止，不会覆盖 `mihomo/` 目录中原有的稳定产物。

---

## ✂️ 三层精准瘦身架构

本项目不采用易碎的 `sed` / `awk` 正则替换，而是通过**语法树裁剪 + 官方构建标签 + 克制的依赖边界**实现低风险瘦身：

### 第一层：Go AST 源码级协议裁剪（8 项）

工作流内嵌约 420 行纯 Go 编写的 `prune.go`（直接调用标准库 `go/parser`、`go/ast`、`go/format`），在编译前精准改写 `adapter/parser.go` 与 `listener/` 下的 `switch` 分支，并删除 `adapter/outbound/`、`listener/inbound/` 中对应的实现文件（严格匹配 `<协议>.go` 与 `<协议>_*.go`，排除 `_test.go`）：

| 裁剪分组 | 被移除协议 | 随之剥离的核心重型依赖 | 裁剪理由 |
| :--- | :--- | :--- | :--- |
| **第一梯队（7 项）** | `wireguard` | `wireguard-go`、`amneziawg-go`、`sing-wireguard` | 路由器通常使用内核态 WireGuard 模块，内嵌用户态栈冗余且庞大 |
| | `zerotier` | `zerotier-go` | 独立虚拟局域网组网协议栈，代理转发极少依赖 |
| | `openvpn` | 对应出站/入站实现 | 传统 VPN 协议，OpenWrt 原生客户端已可独立承载 |
| | `shadowquic` | `jls-quic-go` | 携带独立分叉的 QUIC 协议栈，与主流 `quic-go` 重复占位 |
| | `masque` | `connect-ip-go` | HTTP/3 IP 隧道（如 WARP）专属栈，非通用刚需 |
| | `mieru` | `github.com/enfein/mieru` | 独立加密传输框架，依赖体量较大 |
| | `ssh` | `github.com/metacubex/ssh` | 整套 SSH 协议实现，代理转发场景使用率极低 |
| **旧代清理（1 项）** | **`hysteria`（仅 v1）** | **`metacubex/gopacket`**、`go-iptables` | Hysteria v1 已被 Hysteria 2 取代；其 `faketcp` 是唯一拉入 `gopacket` 的源头 |

**订阅防崩盘机制（出站优雅降级）：**
`prune.go` 不会粗暴删除 `adapter/parser.go` 中的上述 8 个出站 `case` 分支，而是将其重写为**保留原节点名称的原生 `Reject` 实例**（节点名为空时兜底命名为 `"PRUNED"`）：

```go
rejectOption := &outbound.RejectOption{BasicOption: basicOption}
if name, _ := mapping["name"].(string); name != "" {
    _ = decoder.Decode(map[string]any{"name": name}, rejectOption)
} else {
    _ = decoder.Decode(map[string]any{"name": "PRUNED"}, rejectOption)
}
proxy = outbound.NewRejectWithOption(*rejectOption)
```

这样即便外部机场订阅中混入了 `wireguard`、`mieru` 或旧版 `hysteria` 节点，配置文件仍可正常解析启动，策略组引用该节点名不会报错（测速或自动选择时仅表现为不可用并跳过）。

### 第二层：官方标签与可选协议栈精简

* **启用 `-tags no_easytier`**：移除 `EasyTier` 组网模块及其依赖的 **`github.com/metacubex/wazero`（WASM 运行时）**。仅此一项在 `v1.19.34` 上即可削减 **`9.62 MiB`** 原始体积（压缩后 **`-2.18 MiB`**）。
* **省略重型可选标签**：不开启 `with_gvisor`（去除 gVisor 用户态协议栈）与 `with_tailscale`（去除 Tailscale 出站）。
* **主动保留核心底层依赖**：保留 `sing-tun` 所依赖的 `mipstack` 与传输层使用的 `jls-tls`，**不做高风险的包级桩化（stubbing）**，避免后续小版本升级时引发隐蔽崩溃或编译断裂。

### 第三层：工具链锁定与极限确定性打包

* **编译优化与性能平衡**：锁定 `Go 1.22`（`GOTOOLCHAIN=local`）控制二进制基础体积；开启 `CGO_ENABLED=0`、`-trimpath`、`-ldflags="-s -w -buildid="` 剥离符号表与调试信息；**保留 Go 默认函数内联**，不以牺牲转发性能和升高 CPU 占用换取边际体积。
* **UPX 5.3.1 三级超时压缩**：通过官方 SHA-256 校验安装 UPX 5.3.1，对全部 4 种架构执行三级回退并记录命中策略：
  1. `upx --best --lzma --all-filters`（`480s` 超时）
  2. 回退 `upx --best --lzma`（`300s` 超时）
  3. 兜底 `upx --best`（`180s` 超时）
* **路由器友好与确定性归档**：使用 `tar --format=ustar --owner=0 --group=0 --numeric-owner --mode='0755' --mtime='@0'` + `gzip -9n` 打包，兼容精简版 BusyBox `tar`，且相同构建输入输出字节一致，避免无实质变更时产生冗余 Git 提交。

---

## 🛡️ 协议与功能支持矩阵

| 类别 | 具体支持 / 移除范围 | 行为说明 |
| :--- | :--- | :--- |
| **完整保留 · 主力协议** | **`VLESS`**（REALITY / Vision / XHTTP / gRPC / WS / H2 / HTTPUpgrade）、**`VMess`**、**`Hysteria 2`**（含 `ports` / `hop-interval` 端口跳跃、`salamander` 混淆及流控窗口） | 全特性保留，且 `Hysteria 2` 具备编译期强断言保护 |
| **完整保留 · 兼容与内置** | `Trojan`、`Shadowsocks`（含 `SS-2022`）、`ShadowsocksR`、`TUIC`（v4 / v5）、`Snell`（含 v6）、`AnyTLS`、`Sudoku`、`TrustTunnel`、`HTTP`、`SOCKS5`；内置策略 `DIRECT`、`REJECT`、`DNS`、`COMPATIBLE`、`PASS` | 与官方版一致 |
| **完整保留 · 路由核心** | `Redirect`、`TProxy`、`TUN`（**仅 `stack: system`**）、`Mixed / HTTP / SOCKS` 入站；规则引擎（`.mrs` / GeoIP / GeoSite / Providers）、策略组、Fake-IP / Redir-Host / DoH / DoT / DoQ、域名嗅探、NTP、RESTful API | 完整兼容 ShellCrash、OpenClash、Zashboard、MetaCubeXD 及定时测速/清理脚本 |
| **AST 裁剪移除（8 项）** | `wireguard`、`zerotier`、`openvpn`、`shadowquic`、`masque`、`mieru`、`ssh`、`hysteria`（仅 v1，含 `faketcp`/`wechat-video`） | 出站自动降级为原名 `Reject`（**不阻断启动**）；对应入站监听分支已移除 |
| **标签剔除（1 项）** | `easytier`（`-tags no_easytier`） | 走上游原生 stub，配置显式写入 `type: easytier` 时通常提示不支持 |
| **未启用可选栈（2 项）** | `gVisor`（未带 `with_gvisor`）、`Tailscale`（未带 `with_tailscale`） | 不支持 `tun.stack: gvisor` / `mixed` 与 `type: tailscale` |

---

## 📊 实测体积与硬路由真机数据

### 1. `v1.19.34`（`linux/arm64`）三阶段构建对比

测试环境：`Go 1.22.12`、`CGO_ENABLED=0`、`-trimpath -ldflags="-s -w -buildid="`、`UPX 5.3.1`（命中 `lzma+all-filters`）：

| 构建阶段 | 原始二进制 (`clash.raw`) | `nm` 非 BSS 符号总量 | UPX 加壳后 (`clash`) | 最终归档 (`.tar.gz`) | 相对阶段一累计变化 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| ① 仅裁第一梯队（7 项） | `42,008,711` B（`40.06 MiB`） | `29.02 MiB` | `9,736,992` B（`9.29 MiB`） | `9,738,346` B（`9.29 MiB`） | 基线 |
| ② `+ -tags no_easytier` | `31,916,167` B（`30.44 MiB`） | `21.47 MiB` | `7,448,164` B（`7.10 MiB`） | `7,449,016` B（`7.10 MiB`） | 原始 `-9.62 MiB` / 包 `-2.18 MiB`（`-23.51%`） |
| **③ `+ Hysteria v1`（本版定稿）** | **`30,474,375` B（`29.06 MiB`）** | **`14.75 MiB`** | **`7,141,708` B（`6.81 MiB`）** | **`7,142,611` B（`6.81 MiB`）** | **原始 `-11.00 MiB`（`-27.46%`） / 包 `-2.48 MiB`（`-26.65%`）** |

> **技术注记：为何裁剪 `Hysteria v1` 让 `nm` 符号总量骤减 `6.72 MiB`，而原始文件仅减少 `1.38 MiB`？**
> `Hysteria v1` 是唯一引入 `github.com/metacubex/gopacket` 的协议。`gopacket/layers` 内含多张超长静态元数据查找表（如长达 `65,536` 项的协议枚举数组），其中大量零值/稀疏结构在 ELF 磁盘文件与 UPX 压缩后占比不高，但在 `go tool nm` 符号统计中体量巨大且运行时会占据虚拟地址空间（一旦初始化访问还会消耗物理内存）。剥离 `gopacket` 在带来 `299.2 KiB` 压缩包瘦身的同时，也清除了这部分冗余静态结构。

### 2. ARM64 硬路由真机稳态实测

测试平台：OpenWrt（Linux `5.4.150`、`aarch64`）、物理内存 `491,500 kB`（约 `480.0 MiB`，**无 Swap**）、`/data` UBIFS 闪存 `40.4 MB`、ShellCrash 托管运行 `v1.19.34` 本版内核：

| 监控指标 | 实测数值 | 换算 / 占比 | 说明 |
| :--- | :--- | :--- | :--- |
| 内核实占物理内存（`VmRSS`） | **`47,644 kB`** | **约 `46.5 MiB`（占总内存 `9.7%`）** | 已包含 UPX 解压后常驻内存的程序镜像 |
| 整机实际可用内存（`-/+ buffers/cache`） | **`272,264 kB`** | **约 `265.9 MiB`（剩余 `55.4%`）** | 内存余量宽裕，常规使用无需强设 `GOMEMLIMIT` |
| `/data` 持久闪存占用（`ubi1_0`） | `13.2M / 40.4M` | 已用 `34%`（剩余 `25.2M`） | 极度适合 32–64 MB 小闪存硬路由 |
| `/tmp` 临时内存盘占用（`tmpfs`） | `12.8M / 240.0M` | 已用 `5%`（剩余 `227.2M`） | 临时文件占用轻 |

---

## 🔒 CI/CD 流水线与工程质量门禁

```text
手动触发 (Branch Only · 同分支 Concurrency 串行保护)
   │
   ▼
[1] Checkout Mihomo Tag (persist-credentials: false) + Setup Go 1.22 (GOTOOLCHAIN=local)
   │
   ▼
[2] Go AST 裁剪 (prune.go)
    ├── 保留文件头 //go:build 与 // +build · 遇 //go:embed 熔断 · 防 fallthrough 静默穿透
    ├── 精确路径边界过滤导入 · 输出未命中目标 WARN
    └── 重定向 8 项出站至 Reject · 清理入站分支 · 移除实现文件
   │
   ▼
[3] 安装 UPX 5.3.1 (curl 超时与重试保护 + 官方 SHA-256 强制校验)
   │
   ▼
[4] 防误伤断言 & 禁用依赖硬门禁
    ├── 断言 adapter/outbound/hysteria2.go 与 case ... "hysteria2" 分支存在
    └── 独立执行 go list -deps -tags no_easytier .，命中 11 项禁用依赖任一即 exit 1 阻断
   │
   ▼
[5] 独立隔离目录编译、UPX 分级压缩与确定性打包 (4 架构并发 · 30m 超时)
    ├── mktemp -d 隔离输出 · numfmt 输出精确体积 · upx -t 校验 + amd64 ./clash -v 实测
    └── tar --format=ustar (mtime=@0, mode=0755) | gzip -9n
   │
   ▼
[6] 暂存区完整性验证 & 最小权限推送 (push_to_repo)
    ├── 拉取至 .artifact_staging/ → 逐项验证 test -s / gzip -t / tar -tzf = clash
    └── 全部通过后覆写 mihomo/ → 打印 sha256sum → 仅暂存 4 个预期文件 → 推送 refs/heads/<branch>
```

**关键安全与可靠性设计：**
* **防误伤导入边界**：`isBannedImport` 按完整路径分隔符边界匹配（不会将 `/listener/ssh` 误判到 `ssh_tunnel`，也不会将 `hysteria` 误伤到 `hysteria2`），且编译前显式校验 `Hysteria 2` 源文件与 `case` 分支。
* **Fail-Fast 依赖门禁**：`go list -deps` 与 `grep` 拆分执行，避免 `|| true` 掩盖工具链报错；一旦 `jls-quic-go`、`zerotier-go`、`wireguard-go`、`amneziawg-go`、`sing-wireguard`、`connect-ip-go`、`enfein/mieru`、`metacubex/ssh`、`easytier/easytier`、`metacubex/wazero`、`metacubex/gopacket` 任一出现在依赖图中，立即报错中止并打印引入链。
* **最小权限与原子化校验**：顶层默认 `contents: read`，仅 `push_to_repo` 申请 `contents: write`；压缩包全部在 `.artifact_staging/` 通过 `gzip -t` 与 `tar -tzf` 校验后才覆盖 `mihomo/`，并使用显式文件列表 `git add --` 与完整分支引用推送（无 `--force` 强推）。

---

## ⚡ 支持架构、上线验证与使用边界

### 1. 支持架构与产物列表

基于 `ubuntu-26.04` 四路并发构建，压缩包内唯一可执行文件固定命名为 `clash`（权限 `0755`）：

| 目标架构 | 常见适用设备 | 仓库产物路径 |
| :--- | :--- | :--- |
| `linux/amd64` | x86_64 软路由 / 虚拟机 / NAS | `mihomo/clash-linux-amd64.tar.gz` |
| `linux/arm64` | ARMv8 硬路由（小米 AX/BE 系列、红米、R2S/R4S、树莓派等） | `mihomo/clash-linux-arm64.tar.gz` |
| `linux/armv7` | 常见 32 位 ARM 硬路由 | `mihomo/clash-linux-armv7.tar.gz` |
| `linux/mipsle-softfloat` | 常见 MIPS 架构老款硬路由（如 MTK MT7621 平台） | `mihomo/clash-linux-mipsle-softfloat.tar.gz` |

### 2. 路由器上线前验证建议

因 CI 仅能在构建机上运行 `linux/amd64` 的 `./clash -v`，将非 `amd64` 产物写入持久闪存（如 `/data`）前，建议先在内存盘 `/tmp` 做快速试跑：

```sh
# 1. 解压至 /tmp 并使用现有配置做语法与节点解析检查（不覆盖正式内核）
mkdir -p /tmp/mihomo-test
tar -xzf clash-linux-arm64.tar.gz -C /tmp/mihomo-test
/tmp/mihomo-test/clash -v
/tmp/mihomo-test/clash -t -f <你的配置文件路径>

# 2. 正式上线后，检查内存余量、闪存占用与内核进程 VmRSS
free
df -h /data /tmp
for n in CrashCore clash; do
  for p in $(pidof "$n" 2>/dev/null); do
    echo "PID $p ($n):"
    grep -E 'VmRSS|VmSize|Threads' "/proc/$p/status"
  done
done

# 3. 连续运行 1–3 天后，核查内核是否发生过 OOM 或异常崩溃
dmesg | grep -iE 'oom|out of memory|killed process|segfault|crashcore' | tail -n 20
```

### 3. 设计取舍与注意事项

* **关于 `Go 1.22` 锁定的安全/体积权衡**：`Go 1.22` 已于 2025 年 2 月结束官方安全维护（末版 `1.22.12`），不再接收标准库安全补丁。本版本为追求更小的原始二进制体积而主动锁定 `1.22`，**仅建议部署在家庭局域网 / 运营商 NAT 内网环境中，切勿将代理入站端口或外部控制 API 端口暴露到公网**。若对标准库安全更新更敏感，可将 `Setup Go` 调整为当前受支持的 Go 版本（如 `1.26`）。
* **TUN 模式堆栈限制**：因未开启 `with_gvisor`，本内核适用于 **Redirect / TProxy** 以及 **TUN（`stack: system`）**；切勿在配置中启用 `gVisor` 或 `Mixed` 堆栈，否则会因缺少 gVisor 支持而启动失败。
* **Hysteria v1 与 Hysteria 2 不互通**：本版仅移除老旧的 `Hysteria v1`（`type: hysteria`），完整保留 `Hysteria 2`（`type: hysteria2`）。如需连接 v1 或其他已裁剪协议，请从工作流的 `targets` 中移除对应项后重编。
* **性能预期说明**：裁剪未用协议**不会直接提升网速或降低延迟**，但保留 Go 默认函数内联也不会导致性能下降。精简的核心收益在于节省闪存空间、减少无用静态符号占用并提升无 Swap 路由器的内存安全余量；实际吞吐与延迟仍主要取决于线路质量、回程路由、转发模式及路由器 CPU 性能。
* **UPX 与低内存老设备提示**：UPX 可显著压低 Flash 占用，但启动时需多耗约 1–2 秒将程序解压至匿名内存运行。`256 MiB` 以上内存的 `arm64`/`amd64` 设备可直接放心使用；用于 `64–128 MiB` 内存的 `mipsle`/`armv7` 旧设备时，建议实机观察 `VmRSS`（必要时可配合 `GOMEMLIMIT` 限制 Go 堆上限）。
* **二次修改同步点**：更新 `UPX_VERSION` 时必须同步更新 `UPX_SHA256`；若精简构建矩阵架构，须同步修改 `push_to_repo` 中 `FILES` 数组的必检文件名列表。
