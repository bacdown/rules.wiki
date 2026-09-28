# Shadowrocket 配置

配置文件：[`Shadowrocket/config.ini`](https://github.com/bacdown/rules/blob/main/Shadowrocket/config.ini)。

## 导入与节点配置

导入后，在 `[Proxy]` 中填写或替换自己的节点，并根据节点实际命名检查 `[Proxy Group]` 的筛选规则。预设自动测速组依靠地区关键字匹配节点名称；如果订阅的命名习惯不同，需要调整筛选表达式。

配置按服务和地区提供策略，涵盖 AI、YouTube、Netflix、Telegram、PayPal、X、Meta、GitHub、Google、Apple 等，并包含中国大陆域名/IP 直连规则。

仓库中的 [`ChinaMax_Domain.list`](https://github.com/bacdown/rules/blob/main/Shadowrocket/ChinaMax_Domain.list) 是中国大陆域名规则文件，`config.ini` 使用其 Raw GitHub 地址。

## DNS

代理 DNS 示例：

```ini
dns-server = https://dns.google/dns-query#proxy
```

`#proxy` 表示使用当前代理选择；也可按 Shadowrocket 支持的语法改为具体策略组或节点。直连 DNS 示例：

```ini
direct-dns-server = https://doh.pub/dns-query,https://dns.alidns.com/dns-query,system
```

`system` 会使用系统 DNS；如要避免回退至系统 DNS，可根据自身网络需求移除。DNS 配置是否生效取决于 Shadowrocket 版本和网络环境。

## 调整与验证

- 可在应用中检查规则命中记录，确认域名和 IP 命中预期策略。
- AI、广告及隐私规则中有可选的注释配置，可按需启用。
- AUTO 地区筛选依赖节点名称；不匹配时请更新正则或节点组。
- `FINAL` 默认回落至 AUTO；节点可用性和测速周期应按实际线路调整。

DNS、规则命中或自动回退并不构成绝对的防泄漏保证。更改前备份原配置，并在当前客户端版本中验证。
