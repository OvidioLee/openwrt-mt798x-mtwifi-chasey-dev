# MT798x ImmortalWrt 25.12 Cloud Build (`chasey-dev` / `mt_wifi` + HNAT + Aether + Argon)

基于 [chasey-dev/immortalwrt-mt798x-rebase](https://github.com/chasey-dev/immortalwrt-mt798x-rebase)（`25.12` 分支，**ImmortalWrt 25.12 + Linux 6.12 + MTK 闭源 `mt_wifi 7.6.7.3` + `mtwifi-cfg-ucode` + MTK HNAT/WARP**）的 GitHub Actions 自动云编译仓库，适用于 **CMCC RAX3000M** 与 **Nokia EA0326GMP**。

- **现代底座 + 闭源驱动兼得**：Linux 6.12 内核、`fw4` (`nftables`)、`apk` 包管理、已合入 `uhttpd 2026-11-05~93b05e0b`（修复 GHSA-788h-w5m4-j5xv 未授权 Root RCE）、`mt_wifi` SAEnguine/SAE/OWE/PMF 安全补丁集（`042`–`064`）与 Wi-Fi 7 5GHz Supported Channels IE 修复（`040`），同时保留 MTK 闭源 `mt_wifi`（`mt7981-fw-20260601`）+ 硬件 HNAT/WARP 加速。
- **双主题 + 15 国语言**：默认主题 **[luci-theme-aether](https://github.com/mindwolf80/luci-theme-aether)**（源码编译 + 内置签名 apk feed），同时内置 **luci-theme-argon**（25.12 feed 已集成 `argon-config`），语言默认 `auto`（英语 + 15 国语言包）。
- **全功能预装、默认关闭**：常用扩展插件全部预装，首次开机仅运行核心服务，避免内存占用与 HNAT/防火墙冲突，需要时在后台一键启用。
- **幂等升级与出厂还原**：通过 `/lib/upgrade/keep.d/custom-defaults`（保护 `/etc/adguardhome.yaml`）及 UCI 版本哨兵 `system.custom_defaults.version`，确保保留配置 `sysupgrade` 绝不覆盖用户修改，同时 `firstboot` 恢复出厂可 100% 还原默认配置。
- **CI 双门禁审计**：Gate A 自动执行 CRLF 检查、`sh -n`、`shellcheck`、GitHub Release API SHA256 校验及 `qemu-aarch64` 实跑冒烟；Gate B 使用 `dumpimage` + `unsquashfs` 审计 FIT/SquashFS 体积上限、关键文件权限、主题与驱动存在性，并剔除 `emmc-*` 与重复文件防误刷。

---

## CMCC RAX3000M（512MB RAM / 114MB UBI）默认配置

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.7.1`（用户名 `root`，默认无密码，支持 HTTPS） |
| **主机名 / 主题 / 语言** | `RAX3000M` / 默认 `Aether`（内置 `Argon`）/ `auto`（15 国语言包） |
| **系统时区 / 国家码** | `Europe/Berlin`（德国 NTP）/ Wi-Fi 国家码 **`DE`**（支持欧洲 5G DFS 信道） |
| **2.4G / 5G Wi-Fi** | `rax3000m_2.4GHz`（`HE20`）/ `rax3000m_5GHz`（`HE160`），`sae-mixed` |
| **Wi-Fi 默认密码** | `rax3000M-R`（可通过 GitHub Secret `WIFI_PASSWORD_RAX3000M` 覆盖） |
| **硬件加速** | 默认开启 MediaTek HNAT + WARP（`turboacc.config.fastpath=mediatek_hnat`）+ `zram-swap`；关闭 `fw4` flow offloading 防 PPE 冲突 |
| **AdGuardHome 后台** | `http://192.168.7.1:3000`（默认启用，仅绑 LAN 口，DNS 仅绑 `127.0.0.1:5353`，`dnsmasq` `cachesize=0`；`GOMEMLIMIT=128MiB` + `procd respawn`；欧洲 DoH/DoT + NTP 冷启动逃生通道；默认开 `AdGuard DNS` + `HaGeZi Normal`，附带默认关闭的 `CHN: AdRules` 开关） |
| **AdGuardHome 账号 / 密码** | `adguard` / `adguard.AA1`（可通过 GitHub Secret `ADGUARD_PASSWORD` 覆盖） |
| **预装但默认关闭（按需一键启用）** | `sing-box`（最新稳定 `musl` 静态版）+ `kmod-tun`、原生 `WireGuard`、`Tailscale`（`luci-app-tailscale-community`）、`ksmbd`（内核态 SMB3 + USB）、`UPnP`、`MWAN3`、`Travelmate`、`Wi-Fi Schedule`、`Watchcat`（已清理默认 8.8.8.8 重启规则）、`nlbwmon`、`WoL`、`ttyd`、`SQM`、`DDNS`（+Cloudflare）、`banIP`、`irqbalance`、`eqos-mtk`、`autoreboot` |

---

## Nokia EA0326GMP（256MB RAM / 118.5MB UBI，无 USB）默认配置

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.8.1`（用户名 `root`，默认无密码，支持 HTTPS） |
| **主机名 / 主题 / 语言** | `EA0326GMP` / 默认 `Aether`（内置 `Argon`）/ `auto`（15 国语言包） |
| **系统时区 / 国家码** | `Europe/Berlin`（德国 NTP）/ Wi-Fi 国家码 **`DE`** |
| **2.4G / 5G Wi-Fi** | `ea0326gmp_2.4GHz`（`HE20`）/ `ea0326gmp_5GHz`（`HE160`），`sae-mixed` |
| **Wi-Fi 默认密码** | `EA0326GMP-R`（可通过 GitHub Secret `WIFI_PASSWORD_EA0326GMP` 覆盖） |
| **中继稳定性优化** | 默认关闭 MediaTek HNAT（`turboacc.config.fastpath=disabled`）与 `fw4` flow offloading 避免 `relayd` 无线中继断流；默认开启 `zram-swap` 保护 256MB 内存 |
| **预装但默认关闭（开机零额外内存占用）** | `relayd` + `luci-proto-relay`、`Travelmate`、原生 `WireGuard`、`AdGuardHome`（预设 `192.168.8.1:3000` + `HaGeZi Light` + `GOMEMLIMIT=48MiB` + 可选中文规则开关）、`sing-box-tiny`、`ZeroTier`（`luci-app-zerotier`）、`UPnP`、`MWAN3`、`Wi-Fi Schedule`、`Watchcat`、`nlbwmon`、`WoL`、`ttyd`、`SQM`、`DDNS`（+Cloudflare）、`banIP`、`irqbalance`、`autoreboot` |

---

## ⚠️ 引导与刷机说明（`.itb` / `ubootmod` 体系）
- `chasey-dev` 25.12 使用与官方 OpenWrt 25.12 相同的标准 **`mediatek/filogic` FIT（`sysupgrade.itb`，非 NMBM）** 分区布局。
- **如果您已经刷入了官方 OpenWrt 25.12 或 Yuzhii `ubootmod`（FIT）U-Boot**：可以直接上传 `*-chasey-dev-*-squashfs-sysupgrade.itb`（跨驱动从 `mt76` 切到 `mt_wifi` 时**不要保留旧配置**）。
- **如果您还在旧版 `hanwckf 21.02`（`.bin` / NMBM）**：请先按 `openwrt-mt798x-mt76` 仓库说明切换一次 `preloader.bin`（去 NMBM，RAX3000M 请注意匹配 DDR3/DDR4 颗粒）+ `ubootmod` FIP，再刷入 `.itb` 固件。

## 自动定时与可选 Secrets
- **每周一自动检测**：检测 `chasey-dev/immortalwrt-mt798x-rebase`（`25.12`）、`Aether`、`AdGuardHome`（最新 `v1.x` 稳定版）或 `sing-box`（最新稳定版）任一有更新即自动编译发布，无更新自动跳过。
- **可选 GitHub Secrets**（不配置则自动使用上表默认密码）：`WIFI_PASSWORD_RAX3000M`、`WIFI_PASSWORD_EA0326GMP`、`ADGUARD_PASSWORD`。
