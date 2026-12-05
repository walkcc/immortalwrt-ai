# packaging

这个目录是「上游 ImmortalWrt + 我们自己的定制层」的入口。CI 只读这里，不改上游源码。

| 文件 | 作用 |
| --- | --- |
| `packages.list` | ImageBuilder 的包清单，一行一个；`-` 前缀表示从默认包剔除 |
| `../files/` | 直接注入固件根文件系统的文件（`FILES=` 参数） |
| `../.github/workflows/build.yml` | 每周构建、注入 mihomo、发布 Release |

## 代理方案

不再使用 OpenClash（决策见 memory 仓库 `network/net-012-mihomo-openclash.md`）：

- 二进制和 geodata 由 CI 放到 `/opt/mihomo/`（`mihomo`、`GeoIP.dat`、`GeoSite.dat`、`Country.mmdb`）；
- 固件自带 `/etc/init.d/mihomo`、`/etc/mihomo/mihomo.nft` 和一份**直连兜底**配置；
- **服务默认不启用**（构建时传 `DISABLED_SERVICES=mihomo`；ImageBuilder 默认会把
  所有 init 脚本 enable），dnsmasq 也不指向 mihomo。真正的配置由 memory 仓库
  `network/router/scripts/deploy.sh` 渲染、推送并启用，避免镜像里带订阅密钥。

## 构建产物

`ROOTFS_PARTSIZE=2048`，目标 x86/64，**只构建一种镜像**：`*-ext4-combined.img.gz`。

CI 在构建前把 ImageBuilder 的 `.config` 裁剪成：ext4 + GRUB + gzip，关掉

- squashfs、rootfs.tar.gz
- EFI 镜像、ISO
- qcow2 / vdi / vmdk / vhdx

原因：其余类型每个都是 GB 级，纯浪费 runner 时间；ext4 根可写，导入 10G 盘后
`fdisk` + `resize2fs` 即可扩容（squashfs 版只读根 + overlay，磁盘没空闲时会退回
tmpfs，重启丢配置，见 memory 仓库 `network/net-013-tmpfs.md`）。

## 首次启动

`files/etc/uci-defaults/99-default-script` 只在 overlay 为空时执行一次：

- LAN `10.0.0.3/24`，网关和 DNS 指向 `10.0.0.1`；
- 关闭本机的 DHCP / RA / DHCPv6，避免和主路由抢地址池；
- 时区 `Asia/Shanghai`；
- root 密码来自仓库 Secret `ROOT_PASSWORD`（未配置时不写密码，构建标记为 prerelease）。
