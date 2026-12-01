# 京东云雅典娜 AX6600 定制固件工程

基于 **ones20250 PLUS**（`ones20250/immortalwrt_ipq` `owrt` 分支 + `ones20250/Openwrt-AX6600` 配置），为家庭主路由定制的固件工程。目标：Argon 深色界面 + 完整代理能力 + AdGuard Home + 远程访问 + 保留 PPE 硬件卸载，稳定、可恢复、可维护、无硬编码敏感信息。

## 交付物索引

| 交付项 | 文件 |
|---|---|
| 1. 固件架构说明 | `docs/01-固件架构说明.md` |
| 2. 源码/分支/profile | `docs/01-固件架构说明.md` 第 1 节 |
| 3. 完整软件包清单 | `docs/08-完整软件包清单.md` + `config/manifest-baseline.txt`（516 包基线） |
| 4. 完整编译配置 | `config/99-custom-argon-net.txt`（增量）+ workflow 合并逻辑 |
| 5. Argon 主题配置 | `files/etc/uci-defaults/20-argon-theme` |
| 6. OpenClash/PassWall2 互斥 | `files/usr/bin/proxy-switch` + `files/etc/uci-defaults/30-proxy-mutex` |
| 7. AdGuard Home 5553 | `files/usr/bin/agh-setup-5553` + `files/etc/uci-defaults/40-adguard-port` |
| 8. Tailscale 方案 | `files/usr/bin/tailscale-setup` |
| 9. Cloudflare Tunnel 方案 | `files/usr/bin/cloudflared-setup` |
| 10. WireGuard 方案 | `docs/03-首次启动配置指南.md` 第 8 节 |
| 11. 家长管理/应用过滤 | `docs/06-家长管理与应用过滤.md` |
| 12. 插件兼容性报告 | `docs/02-插件兼容性报告.md` |
| 13. GitHub Actions workflow | `.github/workflows/build-ax6600.yml` |
| 14. 首次启动配置指南 | `docs/03-首次启动配置指南.md` |
| 15. 备份恢复指南 | `docs/04-刷机前备份与恢复指南.md` |
| 16. 验收清单 | `docs/05-验收清单.md` |
| 资源评估 | `docs/07-资源评估.md` |

## 目录结构

```
AX6600-Custom/
├── .github/workflows/build-ax6600.yml     # WRT-TEST / QCA-ALL 构建矩阵
├── config/
│   ├── 99-custom-argon-net.txt            # 编译配置增量
│   └── manifest-baseline.txt              # 516 包基线清单
├── files/                                 # 覆盖层（首次启动脚本与工具）
│   ├── etc/uci-defaults/                  # 网络/主题/互斥/DNS/收尾
│   ├── usr/bin/                           # 互斥/DNS/VPN/Tunnel 向导
│   └── routelinkd/                        # RouteLink 固化包
└── docs/                                  # 01-08 文档
```

## 使用步骤（v380cd 仓库）

1. 把本目录内容放到你的 GitHub 仓库（例如 `v380cd/Openwrt-AX6600-Custom`）根目录。
2. 在 Actions 里先跑 **WRT-TEST**：仅合并配置 + defconfig + 依赖校验 + 敏感信息扫描，不编译。
3. WRT-TEST 全绿后，跑 **QCA-ALL**：完整编译，产物自动上传到 Artifacts（`ax6600-firmware-QCA-ALL`）。
4. 下载 sysupgrade/factory 镜像，按 `docs/04` 备份后，按 `docs/03` 首次启动配置。

## 关键设计

- **不硬编码敏感信息**：PPPoE/root/Wi-Fi/Tailscale/Cloudflare/WireGuard 全部由用户首次启动本地配置；workflow 有敏感扫描。
- **性能优先**：保留 PPE + nftables offload + Fullcone NAT；排除 Chromium/PHP/Rust 重型方案。
- **冲突规避**：代理互斥、DNS 5553 分层、VPN 默认不自启。
- **可恢复**：提供分区备份/TTL/9008 完整恢复路径。

## 测试构建状态（已完成）

- **WRT-TEST 等价校验通过**：`make defconfig` 无错误，14 个关键包全部选中，敏感信息扫描通过。
- **本地 QCA-ALL 增量编译成功**（BUILD_OK）：Argon 主题、深色默认、首次启动脚本、工具脚本、routelinkd 均已验证进入镜像。
- 测试版固件已放在 `firmware-AX6600-argon-*-26.12.02.bin`（sysupgrade + factory，166MB），SHA256 见 `firmware-sha256.txt`。

## 重要提醒

- 本工程**不修改 GPT / Bootloader / 分区表**。刷机前必须按 `docs/04` 实测分区（原厂 rootfs 仅 60MB，装不下 166MB 镜像；若未扩容需另行确认）。
- 本地测试版固件可用于先行验证；正式发布建议在 GitHub Actions 跑完整 QCA-ALL（干净环境全量编译）后取 Artifacts。
