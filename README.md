# MT798x ImmortalWrt 25.12 Cloud Build (`chasey-dev` / `mt_wifi` + HNAT + Aether + Argon)

基于 [chasey-dev/immortalwrt-mt798x-rebase](https://github.com/chasey-dev/immortalwrt-mt798x-rebase)（`25.12` 分支，**ImmortalWrt 25.12 + Linux 6.12 + MTK 闭源 `mt_wifi 7.6.7.3` + `mtwifi-cfg-ucode` + MTK HNAT/WARP**）的 GitHub Actions 自动云编译仓库，适用于 **CMCC RAX3000M** 与 **Nokia EA0326GMP**。

- **现代底座 + 闭源驱动 + 4-Agent 深度加固**：
  - Linux 6.12 内核、纯净 `fw4` (`nftables`，零 `iptables-nft` / `ipset` 兼容层残留)、`apk` 包管理（已移除 `default-settings-chn` 避免中国镜像劫持）。
  - 已含 `uhttpd 2026-11-05~93b05e0b`（修复 GHSA-788h-w5m4-j5xv 未授权 Root RCE，默认开启 `luci-ssl-openssl` 443 HTTPS）、`mt_wifi` SAEnguine/SAE/OWE/PMF 补丁集（`042`–`064`）与 Wi-Fi 7 5GHz IE 修复（`040`）。
  - 编译期已修补 `iwinfo_mtk.c`（补全 `.survey` stub 防 `Aether` 触发 `rpcd` 段错误）及 `Aether rt.js`（跳过阻塞 `rpcd` 5 秒的定时 `SiteSurvey` 扫描）。
  - 预置 `/etc/config/wireless`（`0600`）彻底消灭 `10-mtwifi-detect` 首次开机竞态；5GHz 默认 `DE` + `HE160` 信道 `36`，并在 `mt7981.dbdc.b1.dat` 开启合规 ETSI DFS（`DfsEnable=1`、`RDRegion=CE`、跳过 `120;124;128` 气象雷达信道，开机约 60 秒 CAC 即出 5G）。
- **构建期静态禁用可选服务 + 双门禁审计**：通过 `prepare_rootfs` 原生 `DISABLED_SERVICES` 在根文件系统阶段直接移除全部可选服务的 `/etc/rc.d/S*` 软链（含 `wsdd2`、`mtkhqos_util` 已彻底剔除），Gate B 强制断言无越权自启、无 `iptables-nft`/`ipset`、权限与体积全部达标。
- **双主题 + 15 国语言**：默认主题 **[luci-theme-aether](https://github.com/mindwolf80/luci-theme-aether)**（源码编译 + tag 固定签名公钥），内置 **luci-theme-argon**（集成 `argon-config`），语言默认 `auto`（英语 + 15 国语言包）。
- **独立哨兵幂等升级**：采用独立哨兵 `system.chasey_defaults` 与 `/lib/upgrade/keep.d/custom-defaults`（保护 `/etc/adguardhome.yaml`），保留配置 `sysupgrade` 绝不覆盖用户修改，误从 `mt76`/`hanwckf` 保留配置迁移时也能自动修复无线与 HNAT 冲突，`firstboot` 可 100% 还原出厂态。

---

## CMCC RAX3000M（512MB RAM / 114MB UBI）默认配置

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.7.1` / `https://192.168.7.1`（用户名 `root`，首次登录请立即设置密码） |
| **主机名 / 主题 / 语言** | `RAX3000M` / 默认 `Aether`（内置 `Argon`）/ `auto`（15 国语言包） |
| **系统时区 / 国家码** | `Europe/Berlin`（德国 NTP）/ Wi-Fi 国家码 **`DE`** |
| **2.4G / 5G Wi-Fi** | `rax3000m_2.4GHz`（`HE20` / `auto`）/ `rax3000m_5GHz`（`HE160` / 信道 `36` + ETSI DFS ~60s CAC），`sae-mixed` |
| **Wi-Fi 默认密码** | `rax3000M-R`（可通过 GitHub Secret `WIFI_PASSWORD_RAX3000M` 覆盖） |
| **硬件加速** | 默认开启 MediaTek HNAT + WARP（`turboacc.config.fastpath=mediatek_hnat`）+ `mtk-smp` + `zram-swap`；关闭 `fw4` flow offloading 防 PPE 冲突 |
| **AdGuardHome 后台** | `http://192.168.7.1:3000`（默认启用，绑定 `0.0.0.0:3000` 且公网被 `fw4` 拦截、改 LAN IP 不断 DNS；DNS 仅绑 `127.0.0.1:5353`、`ratelimit: 0` 防高并发回环丢包、`dnsmasq` `cachesize=0`；`GOMEMLIMIT=128MiB` + `procd respawn`；欧洲 DoH/DoT + NTP 冷启动逃生；默认开 `AdGuard DNS` + `HaGeZi Normal`，附带可选 `CHN: AdRules` 开关） |
| **AdGuardHome 账号 / 密码** | `adguard` / `adguard.AA1`（可通过 GitHub Secret `ADGUARD_PASSWORD` 覆盖） |
| **构建期静态禁用（按需一键启用）** | `sing-box-tiny`、原生 `WireGuard`、`Tailscale`（`luci-app-tailscale-community`）、`ksmbd`（内核态 SMB3 + USB）、`UPnP`、`Watchcat`（已清默认 8.8.8.8 重启规则）、`nlbwmon`（搭配 HNAT 需在 TurboACC 开 `update_nfct`）、`WoL`、`ttyd`（预设 `check_origin=1`）、`DDNS`（+Cloudflare）、`banIP`、`Wi-Fi Schedule`（勿勾选 `unload_modules`）、`eqos-mtk`、`autoreboot` |

---

## Nokia EA0326GMP（256MB RAM / 118.5MB UBI，无 USB）默认配置

| 项目 | 默认值 |
| --- | --- |
| **管理地址** | `http://192.168.8.1` / `https://192.168.8.1`（用户名 `root`，首次登录请立即设置密码） |
| **主机名 / 主题 / 语言** | `EA0326GMP` / 默认 `Aether`（内置 `Argon`）/ `auto`（15 国语言包） |
| **系统时区 / 国家码** | `Europe/Berlin`（德国 NTP）/ Wi-Fi 国家码 **`DE`** |
| **2.4G / 5G Wi-Fi** | `ea0326gmp_2.4GHz`（`HE20` / `auto`）/ `ea0326gmp_5GHz`（`HE160` / 信道 `36` + ETSI DFS ~60s CAC），`sae-mixed` |
| **Wi-Fi 默认密码** | `EA0326GMP-R`（可通过 GitHub Secret `WIFI_PASSWORD_EA0326GMP` 覆盖） |
| **中继稳定性优化** | 默认关闭 MediaTek HNAT（`turboacc.config.fastpath=disabled`，且彻底移除 `mtkhqos_util`）与 `fw4` flow offloading，避免 `relayd` 无线中继断流；默认开启 `mtk-smp` + `zram-swap` 保护 256MB 内存 |
| **构建期静态禁用（开机零额外内存占用）** | `relayd` + `luci-proto-relay`、原生 `WireGuard`、`AdGuardHome`（预设 `HaGeZi Light` + `GOMEMLIMIT=48MiB` + 可选中文规则开关）、`sing-box-tiny`、`ZeroTier`（`luci-app-zerotier`）、`UPnP`、`Watchcat`、`nlbwmon`、`WoL`、`ttyd`（`check_origin=1`）、`DDNS`（+Cloudflare）、`banIP`、`Wi-Fi Schedule`、`autoreboot` |

---

## ⚠️ 引导与刷机注意事项（必读）
1. **CMCC RAX3000M DDR3 / DDR4 区分（防变砖）**：
   - `*-squashfs-sysupgrade.itb` 和 `*-initramfs-recovery.itb` 对 **DDR3 和 DDR4 通用**。
   - 但 `chasey-dev` 生成的引导文件已显式重命名为 `*-nand-ddr4-ONLY-preloader.bin` / `*-nand-ddr4-ONLY-bl31-uboot.fip`（**仅限 DDR4**）。**DDR3 版 RAX3000M 严禁刷入**，请使用官方 OpenWrt 25.12 的 `nand-ddr3-preloader.bin` + `nand-ddr3-bl31-uboot.fip`（或配合 Yuzhii `ubootmod` FIT U-Boot）。
2. **Nokia EA0326GMP 分区布局**：
   - 要求标准 **118.5 MiB 非 NMBM FIT 布局**（`ubi @ 0x980000, size 0x7680000`，与官方 OpenWrt 25.12 及本 Release 附带的 `preloader.bin` + `bl31-uboot.fip` 一致），**不兼容旧版 110 MiB / NMBM 布局 U-Boot**。
3. **跨驱动切换**：从 `mt76` 25.12 切到本固件可直接上传 `*-squashfs-sysupgrade.itb`，建议**取消勾选“保留配置”**。

## 自动定时与可选 Secrets
- **每周一自动检测**：检测 `chasey-dev/immortalwrt-mt798x-rebase`（`25.12`）、`Aether` 或 `AdGuardHome`（最新 `v1.x` 稳定版）任一有更新即自动编译发布，无更新自动跳过。
- **可选 GitHub Secrets**（不配置则自动使用上表默认密码）：`WIFI_PASSWORD_RAX3000M`、`WIFI_PASSWORD_EA0326GMP`、`ADGUARD_PASSWORD`。
