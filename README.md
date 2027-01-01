# PT1570-R10-4GE OpenWrt (lyq1996) + honk/doona ImageBuilder 打包

lt8864 账号版。源码 `lyq1996/rtl9617c-openwrt@refactor` 钉
`99de2a911de8a2417b97f0501c3443642df45862`（2027-01-01 核查，target
taurus/generic，kernel 6.18，profile youhua_pt1570_r10_4ge，
DEVICE_PACKAGES 含 omcproxy/rtl9617c-pon-control/rtl9617c-pe-offload +
WiFi 包）；daeuniverse 包定义钉 dc67143，honk v0.1.0-beta.8（doona
内嵌，无独立包）。PON LuCI 来自 crysister/rtl9617c-packages feed
（luci-app-rtl9617c-pon 子模块，feeds.conf.default 已内置，追 main）。

原版 OpenWrt 与 ImmortalWrt 版差异：无 configs/ 基线、官方 feeds 钉
提交、luci 主题用 bootstrap（官方 feed 无 argon/filebrowser，已剔除）、
dnsmasq 普通版、NET_SCH_INGRESS 上游 =y 由 prepare 强制 =m、BTF fragment。

用法：先跑 build-imagebuilder 全编产 IB 并发 release，再跑
package-image 组装（artifact pt1570-r10-4ge-pon-honk-imagebuilder）。
刷 sysupgrade.itb；honk 默认禁用，LuCI 服务→Honk 启用；doona 不暴露
WAN；flow offload 首启默认关、保持关。
