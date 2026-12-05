# Actions-ImmortalWrt-X86

用 GitHub Actions 编译 **ImmortalWrt x86/64** 固件。仓库结构沿用 [ywgf88/Actions-OpenWrt-X86](https://github.com/ywgf88/Actions-OpenWrt-X86)（P3TERX/Actions-OpenWrt 模板思路），源码改成 ImmortalWrt 官方的 `openwrt-25.12` 分支。

## 编译产物

| 项目 | 值 |
|---|---|
| 源码 | `https://github.com/immortalwrt/immortalwrt` |
| 分支 | `openwrt-25.12` |
| 版本标识 | **25.12.2**（改写 `include/version.mk`，文件名里也是 25.12.2） |
| 目标 | x86/64 Generic（ext4 + squashfs，GRUB BIOS + GRUB EFI） |
| rootfs 分区 | **1024 MiB（1G）**，Kernel 分区 64 MiB |
| 默认网络 | **IPv4**：不生成 wan6 / ip6assign / IPv6 DNS，运行时全局 `disable_ipv6=1` |
| 默认 LAN | `192.168.100.1` |
| 内核 BTF | **已开启** `CONFIG_KERNEL_DEBUG_INFO_BTF=y`（Honk 的 CO-RE eBPF 硬性要求） |
| 流量接管 | **Honk（eBPF）为唯一代理**；PassWall2 / Clashoo 已于 2026-12-05 移出 |

## 插件清单

| 插件 | 来源 |
|---|---|
| luci-app-run | [wukongdaily/luci-app-run](https://github.com/wukongdaily/luci-app-run) |
| luci-theme-aurora | [eamonxg/luci-theme-aurora](https://github.com/eamonxg/luci-theme-aurora) |
| luci-app-partexp | [sirpdboy/luci-app-partexp](https://github.com/sirpdboy/luci-app-partexp) |
| **Honk（eBPF 透明代理核心 + LuCI + Doona）** | [kenzok8/openwrt-honk](https://github.com/kenzok8/openwrt-honk) |
| **Tower（订阅 / 规则配置工作台 + LuCI）** | [kenzok8/openwrt-tower](https://github.com/kenzok8/openwrt-tower) |
| Docker + luci-app-dockerman | ImmortalWrt 官方 feeds（`utils/docker`） |
| luci-app-diskman | ImmortalWrt 官方 feeds |
| luci-theme-argon（默认主题） | ImmortalWrt 官方 feeds（`themes/luci-theme-argon`） |
| luci-theme-vantage | [anothaDev/luci-theme-vantage](https://github.com/anothaDev/luci-theme-vantage) |

> 已移除：`luci-app-quickfile`、`luci-app-ssr-plus`、`shadowsocks-rust`（均会触发 `rust/host` 编译，上游 ci-llvm 下载链接已 404）；**PassWall2 / Clashoo**（2026-12-05 移出：与 Honk 的 eBPF 接管争抢 nftables 规则、9090 端口重叠，本固件以 Honk 为唯一代理）。
>
> 连带移出当时仅为二者服务的 `yq` / `unzip` / `coreutils-nohup` / `coreutils-timeout` / `kmod-nft-socket` / `kmod-nft-tproxy` / `kmod-inet-diag` / `kmod-dummy`；**`ip-full` 保留**，因为 `honk/Makefile` 的 `DEPENDS` 明确含 `+ip-full`，属 Honk 的硬依赖而非 Clashoo 专属。

## 目录结构

```
.github/workflows/openwrt-builder.yml   # 编译流程
.config                                 # 编译配置（目标/分区/插件/主题/内核 BTF）
feeds.conf.default                      # ImmortalWrt 官方 feeds
diy-part1.sh                            # feeds update 前：拉第三方插件源码到 package/
diy-part2.sh                            # 加载 .config 后：版本号、IPv4 单栈、主题、LAN 地址
files/etc/uci-defaults/99-immortalwrt-x86-defaults   # 首次启动默认主题/语言
```

## 怎么用

1. 仓库 **Settings → Actions → General → Workflow permissions** 选 **Read and write permissions** 并保存。
   不设的话编译能过，但最后上传 Release 会 403（`Resource not accessible by integration`），固件只能在 run 页的 Artifacts 里下载。
2. **Actions → ImmortalWrt Builder X86 → Run workflow**，分支选默认分支即可。
3. 编译耗时实测 **2 小时 52 分**（4 线程 runner，含 Docker/Go 包；其中 `Compile the firmware` 占 2h41m）。加入 Honk / Tower 并开启内核 BTF 后会小幅增加（`select DWARVES` 引入 host pahole 编译、Tower 增加 Go 模块下载）；移除 PassWall2 / Clashoo 后镜像体积与编译量相应减少，以实际 run 为准。结束后：
   - 固件在 **Releases** 里（`*.img.gz`、`*rootfs.tar.gz`、`*sysupgrade*`）
   - 中间产物在本次 run 的 **Artifacts** 里
4. 刷机：x86 软路由用 `*-combined-efi.img.gz`（UEFI 启动）或 `*-combined.img.gz`（BIOS 启动）。

## 关键定制说明

**版本号 25.12.2**：ImmortalWrt 把版本配置从 Kconfig 移到了 `include/version.mk`，所以不用 `CONFIG_VERSION_NUMBER`，而是 `diy-part2.sh` 里把 `25.12-SNAPSHOT` 全量替换成 `25.12.2`（版本号与 apk/opkg 源地址一起生效，指向 `downloads.immortalwrt.org/releases/25.12.2`）。

**默认 IPv4**：内核 `CONFIG_IPV6` 保持开启（ImmortalWrt 里是 `def_bool y` 强制符号，且 nftables 的 kmod 打包引用了 `net/ipv6/netfilter/*.ko`，关掉会编译失败）。"默认 IPv4"落在运行时：
- `config_generate` 里所有 `[ -e /proc/sys/net/ipv6 ]` 判断改成 `[ -e /proc/sys/net/ipv6-disabled ]`，首次启动不会生成 wan6 / ip6assign / IPv6 DNS；
- `/etc/sysctl.d/99-ipv4-only.conf` 与 `/etc/sysctl.conf` 都写入 `disable_ipv6=1`（`/etc/init.d/sysctl` 会先读 sysctl.d 再读 sysctl.conf，两处都写才不会被覆盖）。

**第三方插件不走 feed**：第三方插件源里有大量包与 ImmortalWrt 官方 feeds 重名（xray-core、v2ray-core、shadowsocks-rust、chinadns-ng…），以 `src-git` 引入会在 metadata 扫描阶段出现 duplicate package name。所以 `diy-part1.sh` 逐个 clone、只拷贝需要的包。

**Honk 的 Geo 数据不需要额外 feed**：Honk 官方文档建议追加 `src-git small`，但 ImmortalWrt 25.12 的 `net/v2ray-geodata/Makefile` 实际生成 `v2ray-geoip` / `v2ray-geosite` / `v2ray-geosite-ir` 三个实体包，安装到 `/usr/share/v2ray/{geoip,geosite}.dat`，与 Honk 的符号链接完全对应。追加 small feed 反而会造成同名包冲突。`.config` 里显式选中这两个包，确保首次启动就有 Geo 数据。

**内核 BTF 必须显式开启**：`config/Config-kernel.in` 里 `KERNEL_DEBUG_INFO_BTF` 的默认条件是 `default y if (... TARGET_x86_64) && BUILDBOT`，且依赖 `!KERNEL_DEBUG_INFO_REDUCED`（非 BUILDBOT 时默认 y）。GitHub Actions 自编译不是 BUILDBOT，两处默认值叠加会让 BTF 关闭；Honk 的 CO-RE eBPF 缺 BTF 会直接拒绝启动（`kernel_requirements_unmet`）。`.config` 里必须同时写 `CONFIG_KERNEL_DEBUG_INFO_BTF=y` 与 `# CONFIG_KERNEL_DEBUG_INFO_REDUCED is not set`，`Verify configuration` 会做硬校验。

**编译前先校验，不白等两小时**：`Verify configuration` 步骤在 `make defconfig` 后会做五件事——把 defconfig 里 `which does not exist` 的依赖缺失告警打成 `::error::`；逐个检查 **15 个必需包**（含 `honk` / `luci-app-honk` / `tower` / `luci-app-tower` / `v2ray-geoip` / `v2ray-geosite`）是否真的被选中；检查 `luci-app-passwall2` / `clashoo` / `luci-app-clashoo` 没有被 defconfig 选回；检查内核 BTF 是否开启；检查版本号、rootfs 分区、IPv4 配置文件是否到位。任何一项不通过就直接失败，不会编出一个少插件或起不来的固件。

## Honk / Tower 集成说明（2026-12-05）

| 项 | Honk | Tower |
|---|---|---|
| 构建方式 | 下载预编译核心归档，`Build/Compile` 为空 | 从 Go 源码编译（`golang/host`） |
| 是否触发 `rust/host` | 否 | 否（25.12 默认 Go 1.26 ≥ go.mod 的 1.24） |
| 默认监听 | `127.0.0.1:9527`（Doona）；Clash API `9090`（默认关闭） | `127.0.0.1:7443` |
| 内核要求 | Linux 6.12+ 且必须有 BTF | 无 |

**Tower 与现有插件是协同关系**：Tower 负责整理订阅与节点、选择分流规则，并导出配置给 Honk，还提供本机订阅 `http://127.0.0.1:7443/daesub/v1/<tag>`（仅监听 127.0.0.1）。它不接管流量、不占用代理端口，无服务冲突。

**刷机后首次启用 Honk 的自检**：
```sh
uname -r                                        # 需 6.12+
ls -l /sys/kernel/btf/vmlinux                   # 有，说明 DEBUG_INFO_BTF 生效
lsmod | grep -E "sch_ingress|cls_bpf|veth|nft_queue"
grep " /sys/fs/bpf " /proc/mounts               # 有，说明 bpffs 已挂
```
四条都对，再到 LuCI「服务 → Honk → 维护 → 系统检查」过一遍。

## 注意

- **Honk 是唯一流量接管**：PassWall2（nftables TPROXY）与 Clashoo（mihomo）已于 2026-12-05 移出，故不再存在三套代理争抢 nftables 规则 / 端口的问题。Honk 的 `config.dae` 仍内置 `pname(... mihomo, sing-box, clash, xray, v2ray) -> direct(must)` 防环规则，对将来手动安装的其他代理核心同样有效。
- **端口 9090**：Honk 的 `clash_api_port` 默认 `9090`、`clash_api_enabled '0'`（默认关闭）。Clashoo 移出后该端口无其他占用者，需要时可直接开启，无需再改到 `9091`。
- **IPv4 单栈下 Honk 的 IPv6 能力待验证**：本固件运行时全局 `disable_ipv6=1`，而 Honk 默认配置含 IPv6 路由规则且 `auto_config_kernel_parameter: true` 可能改写 sysctl，与 `99-ipv4-only.conf` 相互覆盖。IPv4 数据面可用，IPv6 相关能力需真机确认。
- **Geo 数据更新**：`/usr/share/v2ray/{geoip,geosite}.dat` 现在只有 Honk 一处会更新；核心内置定时已关闭（`assets.geodata.auto_update: false`），按需在 LuCI「服务 → Honk → 维护」启用一处定时即可。
- **历史项**：SSR Plus 曾因「Shadowsocks-libev」拆体包在 25.12 feeds 中被移出而产生无害的 `which does not exist` 告警；该插件现已整体移除，相关说明仅作留档。
- 首次进后台：默认主题 Argon（Vantage / Aurora 可在「系统 → 语言和界面」里切换），语言中文，LAN `192.168.100.1`，默认账号 root。
- rootfs 已放大到 1G，装 Docker 镜像够用；真不够再用 `luci-app-partexp` 或 DiskMan 扩分区。

## 首次编译验证（2026-11-09）

| 项目 | 结果 |
|---|---|
| Actions run | [#1](https://github.com/ywgf88/Actions-ImmortalWrt-X86/actions/runs/42571491204)，`succeeded in 2h 52m 5s` |
| 关键步骤 | Init 2m37s → Clone 27s → feeds 52s+30s → Verify 33s → Download 4m11s → **Compile 2h41m50s** → Upload/Release 42s+17s |
| Release | 标签 `2026.11.09-1702`，17 个 asset |
| 主力固件 | `immortalwrt-x86-64-generic-squashfs-combined-efi.img.gz`（146 MB）、`immortalwrt-x86-64-generic-ext4-combined-efi.img.gz`（184 MB），另有 `-combined`（BIOS 引导）、`-rootfs.img.gz`、`kernel.bin`、`rootfs.tar.gz` |
| 配置核对 | Release 内 `config.buildinfo`：`CONFIG_TARGET_ROOTFS_PARTSIZE=1024`、`CONFIG_TARGET_KERNEL_PARTSIZE=64`、`CONFIG_TARGET_x86_64_DEVICE_generic=y`，必需包全部 `=y` |
| 版本号核对 | `Load custom configuration` 日志：`VERSION_NUMBER ... 25.12.2`、`VERSION_REPO ... releases/25.12.2`、`config_generate 已屏蔽的 IPv6 判断数：4`、`默认 LAN 地址：192.168.100.1` |
| 注解 | 5 条 `WARNING` annotation，全部是 ssr-plus 对 shadowsocks-libev 拆体包的可选依赖缺失，属已知无害项 |

体验提示：`Upload firmware to release` 依赖 **Settings → Actions → General → Workflow permissions = Read and write**；这一项没设时编译能全绿、Release 却会 403，固件只剩 Artifacts。
