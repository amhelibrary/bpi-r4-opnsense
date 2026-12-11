# BPI-R4 OPNsense arm64 实验镜像

BPI-R4（MediaTek MT7988A）FreeBSD 15.2 + OPNsense 26.7 aarch64 的实验性镜像发布仓。

> **experimental**：非官方 OPNsense 镜像；unsigned；无官方 base/kernel/`opnsense-update` 链。
> 最终路线 B（完整 OPNsense arm64 镜像）仍在开发中。

## 下载

在 [Releases](https://github.com/amhelibrary/bpi-r4-opnsense/releases) 下载：

- `bpi-r4-opnsense-s9c-8G-serial-experimental-v10.img.gz`（约 911 MiB）
- `.sha256` 校验文件

原始 8 GiB `.img` 不上传（GitHub Release 单文件限制）；用 gzip 流式解压即可。

## 当前版本 v10（v9 归档保留）

- 8 GiB 镜像，串口 console `comconsole` 115200 8N1
- 默认网络：**LAN = gsw0p0（192.168.1.1/24，DHCP）**，**WAN = gsw0p1**
- 包含：primaryconsole=serial、OpenSSL/pyOpenSSL、SD-01、SD-02、SWD-02/03/04、DSA/1G/10G 驱动
- OPNsense core 新包 + `opnsense-lang 26.7.11`
- root 口令：`opnsense`
- PPPoE：`netgraph`/`ng_pppoe`/`ng_ppp`/`ng_ether`/`ng_socket` 模块可动态加载，`mpd5` 已安装

## 刷写

先备份目标卡前 8 MiB（p3 factory/MAC，若适用），然后：

```sh
sha256sum bpi-r4-opnsense-s9c-8G-serial-experimental-v10.img.gz
gzip -t bpi-r4-opnsense-s9c-8G-serial-experimental-v10.img.gz
gzip -dc bpi-r4-opnsense-s9c-8G-serial-experimental-v10.img.gz | \
  sudo dd of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

串口 115200 8N1；首次启动到 OPNsense 登录/菜单。

## 已知限制

- **SD 卡**：部分旧卡写超时会导致 UFS panic；推荐 64GB/新卡。SD-02 只对间歇超时做重试。
- 仅串口 console 优先；HDMI/VT 未启用。
- 10G SFP 需模块/接线；默认 WAN/LAN 为 RJ45。
- 不包含官方 OPNsense 安装器/签名更新链；不适合生产。
- 镜像内 root 默认口令 `opnsense`，首次登录后请修改。

## 校验（v10）

```
8ce3c16888399e69308b066b83c74db00f8ce2fa57cd0fb2bf925e778c136650  .img
2e6d71fd551a7c7077d16fbe50455adc0d0bf9848a4f0b1b2f0bf05751d09970  .img.gz
```

## 许可/来源

镜像包含 FreeBSD 与 OPNsense 组件，遵循其各自许可证；本项目只做 BPI-R4 板级适配与实验性打包，不提供任何担保。
