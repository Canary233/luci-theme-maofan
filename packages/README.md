# maofan（MaoFan 主题 + 仪表盘）内置包

来源：https://github.com/huladabang/luci-theme-maofan
版本：1.3.0（上游 commit `89b5af1`），4 个包原样取用 `packages/` 目录。

```
package/maofan/
├── maofan-data/         /usr/share/maofan/*.uc、rpcd 后端、maofan-collector 服务
├── maofan-stun/         RFC 5780 NAT 探测（C，/usr/libexec/maofan-stun）
├── luci-app-maofan/     仪表盘前端（admin/dashboard）
└── luci-theme-maofan/   主题（ucode 模板 + 静态资源）
```

## 相对上游的本地改动

1. `maofan-data/Makefile`：`DEPENDS` 增加 `+maofan-stun`。
   上游把 NAT 探测工具当可选组件，靠 `install.sh` 单独下载；内置固件里直接带上，
   否则仪表盘的 NAT 卡片只会显示“缺少 maofan-stun 工具”。
2. `maofan-data/root/etc/uci-defaults/99-maofan-loose-install-cleanup`：
   清理早前用 `install.sh` 散文件安装留下的 `/etc/sysupgrade.conf` 条目。
   这些条目会让 sysupgrade 用旧的散文件覆盖固件里更新的同名包文件。
3. `luci-theme-maofan/root/etc/uci-defaults/31-luci-theme-maofan-activate`：
   首次启动时若用户还没选过主题（仍是 bootstrap/argon 默认值）则切到 maofan；
   上游的 `30-luci-theme-maofan` 只注册主题不激活。

## 说明

- `maofan-collector` 的 `enable` 由 `default_postinst` 在出镜像时完成，
  `/etc/rc.d/S95maofan-collector` 随镜像下发，不再依赖 `install.sh` 手工 enable。
- 仪表盘的每设备速率来自 `maofan-collector`（`/tmp/maofan-history.json`，3s 采样），
  collector 不跑时 `accounting.rates` 为 null，页面就不显示速率。
