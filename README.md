<a name="flclash-tutorial"></a>

# FlClash 使用教程：客户端下载、订阅导入与系统代理设置

[查看 Eoht 原文](https://eoht.net/serve/antiwall/flclash)

**FlClash** 是一款基于 Clash 核心的多功能图形用户界面 (GUI) 工具，专为那些需要简单、直观地管理网络代理的用户设计。它通过丰富的功能和友好的界面，简化了代理配置和管理过程，为用户提供了一个高效且稳定的解决方案。

<a name="flclash-get-subscription-url"></a>

## 获取订阅地址

登录机场用户中心，复制 **Clash/Mihomo 格式的订阅地址**，在 FlClash 中[从 URL 导入](#flclash-manual-subscription-import)。如果服务商提供[一键导入](#flclash-one-click-import)，安装客户端后也可直接使用。

复制地址前可关闭浏览器自动翻译，避免链接被改写。

✈️ **VPN机场套餐与价格比较** · [比较机场套餐](https://eoht.net/serve/airport/summary#vpn-airport-plan-comparison)

按价格、流量和套餐类型初筛，再进入详情核对线路、解锁与优惠。

<a name="flclash-download"></a>

## FlClash 客户端下载

<img src="https://i.eoht.net/logo/flclash.webp" alt="" width="28"> [**FlClash**](https://github.com/concord-net/FlClash/releases)

基于 ClashMeta(Mihomo) 核心的网络代理工具，它的界面基于 Material You 设计，简单易用，开源且无广告。

| 核对项 | 说明 |
| --- | --- |
| 平台 | Windows、macOS、Linux、Android |
| 版本范围 | 截图为既有界面示例；本次未逐版本安装实测，菜单以当前发行版为准 |
| 导入格式 | Clash/Mihomo YAML 配置或对应订阅链接 |
| 权限 | 桌面 TUN 按提示授予服务/管理员权限；Android 允许 VPN 连接 |

先导入并启用配置、选择节点，再开启所需接管方式。平台与功能依据 [FlClash 官方说明](https://github.com/concord-net/FlClash/blob/main/README_zh_CN.md)。

<a name="flclash-subscription-setup"></a>

## FlClash 添加订阅教程

<a name="flclash-one-click-import"></a>

### 一键导入

若机场面板提供 Clash/Mihomo 一键导入，可在已安装 FlClash 且系统协议关联正确时使用。若打开了其他客户端或没有反应，改用下方 URL 导入。

<img alt="FlClash 一键导入订阅" src="https://i.eoht.net/docs/20260103093955573.webp" width="700">

<a name="flclash-manual-subscription-import"></a>

### 手动复制订阅导入

选择【配置】页面–点击加号–选择 第三个URL–粘贴复制的订阅进去–提交

<img alt="FlClash 手动导入订阅" src="https://i.eoht.net/docs/20260103094004644.webp" width="700">

<img alt="FlClash 手动导入订阅2" src="assets/import-subscription.webp" width="300">

<a name="flclash-start-proxy"></a>

## 打开开关，开始使用

选中刚导入的配置后，在仪表盘启动核心。桌面端还需确认“系统代理”或“TUN”的实际开关状态；Android 则需允许系统 VPN 请求。启动按钮并不等同于所有平台都已启用系统代理，更不代表接管了设备的全部请求。

<img alt="FlClash 打开开关" src="https://i.eoht.net/docs/20260103094103306.webp" width="700">

<a name="flclash-select-node"></a>

## 选择节点

在代理页展开配置中的策略组，选择可用节点或自动测试组；默认行为由订阅配置决定。延迟测试通过后，还应打开目标网站并检查连接记录。

<img alt="FlClash 选择节点" src="https://i.eoht.net/docs/20260103094110984.webp" width="700">

<a name="flclash-settings"></a>

## 其他设置

<a name="flclash-launch-at-startup"></a>

### 开机自启–工具–应用程序

<img alt="FlClash 开机自启" src="https://i.eoht.net/docs/20260103094119421.webp" width="700">

<img alt="FlClash 开机自启2" src="https://i.eoht.net/docs/20260103094129150.webp" width="300">

<a name="flclash-traffic-capture"></a>

## 系统代理、TUN 与 Android VPN

| 方式 | 使用步骤与边界 |
| --- | --- |
| 桌面系统代理 | 在仪表盘/网络相关设置中启用系统代理；主要供遵循系统代理的应用使用，不能保证游戏、终端或 UDP 流量进入核心 |
| 桌面 TUN | 找到 TUN 开关，按当前平台提示完成权限或服务安装，再启用；它通过虚拟网卡和路由接管流量，仍受排除路由、DNS 与规则配置限制 |
| Android | 启动时允许 VPN 连接；检查分应用代理名单，排除的应用不会进入代理；与其他使用 VPN 接口的应用切换时先停止另一方 |

TUN 的路由与 DNS 参数含义见 [Mihomo 官方 TUN 文档](https://wiki.metacubex.one/config/inbound/tun/)。找不到同名开关时先核对当前平台是否支持、客户端版本及设置入口，不要套用桌面截图到手机。

开启后访问一个目标网站，在连接页确认该域名进入核心、命中预期规则和节点。需要停用时先关闭 TUN/系统代理，再停止核心；退出后核对系统代理已恢复，普通网络仍可用。

<a name="flclash-troubleshooting"></a>

## 按症状排查

- **订阅导入失败**：核对链接是否返回 Clash/Mihomo 配置；返回登录网页、过期提示或其他客户端格式都不能直接使用。查看下载状态码和解析日志，分享日志前遮去订阅令牌。
- **浏览器可用，其他应用不可用**：先看该应用是否出现在连接页；没有记录时检查接管方式、应用自带代理和分应用排除，再考虑 TUN。
- **开 TUN 后全部断网**：先关闭 TUN 恢复网络，再查权限、虚拟网卡、DNS 与其他 VPN 的冲突；一次只改一项。
- **Android 锁屏后断开**：检查系统电池限制与后台权限；钥匙图标存在仍需通过请求日志判断是否真的有流量通过。
