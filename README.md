# XG-040G-MF UBI 定制构建（Edge / Full）

适用于 fork 自 `zanbzx/Actions-Airoha` 的仓库。基线为 `pbs05/ponwrt` 的 `snapshot-20261116`（commit 前缀 `f6977f2`），保留 zanbzx 的 PON 驱动和 ONU 用户态 feeds。未进行完整固件编译或实机验证。

## 安装文件

将本包中的 `.github/workflows/Build.yml`、`feeds.conf.default` 覆盖到 fork 仓库的对应位置，两个 `xg-040g-mf-ubi-*.config` 新建在仓库根目录。旧配置、三个 DIY 脚本和 `pon.patch` 可保留。旧补丁不会自动应用。README-EDGE.md 可选。保留原仓库 LICENSE 和作者归属。

## 首次运行

1. GitHub Actions 中启用 fork 的工作流，确认仓库允许创建 Release。
2. 打开 Airoha Build and Release，点击 Run workflow。
3. Config 选 `xg-040g-mf-ubi-edge.config`，AllKmods=false，BuildTools=false，Publish=true（不需要 Release 就选 false）。默认不缓存工具链，以排除旧缓存问题。GitHub Actions 的资源/时限仍可能不足；若失败先查看失败步骤日志及 diagnostics artifact。
4. 首次运行会读取 feeds.conf.default，查询每个 Git 仓库当前 HEAD，并在拉取前锁定 SHA；拉取后再次验证。首次构建不代表这些 HEAD 已经实测兼容。
5. 构建成功后先验证固件，再把附件 `feeds.lock` 原样复制到仓库根目录。以后该文件优先于 `feeds.conf.default`，避免 feeds 自动更新。如果要更新 feeds，修改或删除 `feeds.lock` 后重新构建测试。主源码的 tag 和 commit 前缀也需一起更新。

## 两种配置

- Edge：Tailscale、frpc、sockd、虚拟网卡模块 dummy/veth/macvlan/ipvlan/tun、WireGuard、完整 ONU、NPU 管理、客户端统计、LuCI、网络诊断。SQM/SmartDNS/部分硬件加密以 `m` 请求编译成可选 APK。
- Full：Edge 基础上，将上述可选项改为 `y`，实际集成情况以 defconfig 和 manifest 为准。ONU 已有 IPTV/语音配置页面，不另装旧 luci-app-iptv。没有额外加入 UPnP、KMS、集客 AC 或自动重启。
- `kmod-vrf=m` 且启用 L3 master；`=m` 可能因为依赖被提升为 `=y`。未通过依赖解析的非关键可选项仍可能消失，请看 build.config。
- NPU LuCI 的 Makefile 声明 DEVMEM 依赖，因此保留内核 `/dev/mem` 与 BusyBox devmem；仅允许可信管理员访问。
- AllKmods=true 尝试编译更多目标平台支持的 kmod，不意味着所有模块都能成功编译，也不意味着它们都进入固件。BuildTools=true 额外生成 SDK 和 ImageBuilder，可能明显增加存储、时间和上传开销。

## 产物与 APK 仓库

每次成功构建生成独立的预发行版（可关闭），不自动清理旧 Release。Actions artifacts 保留 30 天，需自行下载长期保存。

- `*nokia_xg-040g-mf-ubi*squashfs-sysupgrade.itb`：正常刷机镜像。
- `*nokia_xg-040g-mf-ubi*recovery.itb`：RAM 救援系统，不用于正常 sysupgrade。
- `*.manifest`、`build.config`、`profile.config`、`feeds.lock`、`source-versions.txt`：版本和实际安装包记录。
- `apk-repository.tar.zst`：本次实际编译的 APK、packages.adb 索引、index.json 等及 APK 公钥；不是所有上游软件包的镜像。
- `public-key.pem`：本次构建的 APK 公钥。每次构建会产生自己的签名密钥；不上传私钥，不保证不同构建的签名或 ABI 相同。
- `SHA256SUMS`：校验附件。超大的 tar 归档会分割为 `.part-000`、`.part-001` 等，请按序合并后解压。

Linux 示例（先下载所有附件到同一目录）：

```sh
sha256sum -c SHA256SUMS
# 仅当归档被拆分时执行：
cat apk-repository.tar.zst.part-* > apk-repository.tar.zst
# 解压并查看索引：
mkdir -p repo
tar --zstd -xf apk-repository.tar.zst -C repo
find repo/bin -name packages.adb
```

如需安装未预装的包，将 `repo` 目录放在可信内网 HTTP 服务器上。不要直接混用 ImmortalWrt/OpenWrt Snapshot 的 kmod，也不要直接执行全局 `apk upgrade`。先比较固件中的 `/etc/apk/keys/public-key.pem` 与对应 Release 公钥、`apk info -v kernel` 与同一构建的 manifest。创建临时仓库列表，其中每一行是实际存在的 `packages.adb` HTTP URL，例如（服务器地址、目录和 feed 名以解压结果为准）：

```text
http://192.168.1.254:8000/bin/targets/airoha/an7583/packages/packages.adb
http://192.168.1.254:8000/bin/packages/aarch64_cortex-a53/base/packages.adb
http://192.168.1.254:8000/bin/packages/aarch64_cortex-a53/packages/packages.adb
```

保存到设备的 `/tmp/mf-repositories`，按需添加其他已存在的索引（LuCI、PON 等），使用 `apk --repositories-file /tmp/mf-repositories --no-cache add <package>`。如果签名验证失败，不要用 `--allow-untrusted` 绕过；先确认是同一次构建。当前工作流不会自动部署 HTTP 软件源，也不会修改固件默认软件源 URL。

## 首次升级和验收

已有 pbs05 Web U-Boot，无需重写 BL2/FIP、重建 UBI 或重写 ri/bosa。先保存当前 PonWrt 可用镜像及配置备份，校验新固件 SHA256，确认设备是 MF UBI。优先在当前系统运行 `sysupgrade -T <镜像>` 检查，若因签名或格式不匹配而失败，停止并查看原因；不要强制刷写。可使用已验证的 pbs05 Web U-Boot 系统刷写入口。首次跨定制系统建议干净安装，不保留原配置。先断开 WAN/光纤测试；设置管理密码，检查防火墙及 tailscale/frpc/sockd 默认配置，明确授权后才开放服务，不把 SOCKS5 裸露在公网。PON 的 BWmap 兼容参数默认保持驱动行为，不自动启用。

```sh
uname -r
apk info -v kernel
apk info | grep -E '^(kmod-(dummy|veth|macvlan|ipvlan|tun)|tailscale|frpc|sockd)$'
ip link add edge-test-dummy type dummy
ip link del edge-test-dummy
ip link add edge-test-v0 type veth peer name edge-test-v1
ip link del edge-test-v0
ls -l /dev/net/tun
free -m
df -h
ubinfo -a
logread | grep -iE 'ecc|ubi|nand|thermal'
```

测试 PON、WAN、IPv6 PD、Web Recovery、断网恢复和实际代理吞吐后，再将此固件用于长期无人值守节点。

## 来源

- https://github.com/zanbzx/Actions-Airoha
- https://github.com/pbs05/ponwrt/tree/snapshot-20261116
- https://github.com/zanbzx/openwrt-pon-drivers
- https://github.com/zanbzx/OpenWrt_ONU_CONFIG
- https://github.com/naoki66/luci-app-airoha
- https://github.com/pbs05/openwrt-pon-drivers/issues/13
