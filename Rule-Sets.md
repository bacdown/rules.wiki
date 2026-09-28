# 规则集

## sing-box WeChat 规则

仓库提供：

- [`WeChat.json`](https://github.com/bacdown/rules/blob/main/sing-box/rule/WeChat.json)：JSON 规则源文件。
- [`WeChat.srs`](https://github.com/bacdown/rules/blob/main/sing-box/rule/WeChat.srs)：sing-box 使用的二进制规则集文件。

sing-box 模板通过远程规则集引用 `WeChat.srs`：

```text
https://raw.githubusercontent.com/bacdown/rules/main/sing-box/rule/WeChat.srs
```

相关模板目前将 `geosite-wechat` 规则路由到 `直连`。若变更规则文件路径，必须同步更新模板的 remote rule-set URL；路径应保持稳定，以免已发布配置下载失败。

## Mihomo 与 Shadowrocket 远程规则

Mihomo 配置引用远程 GeoSite/GeoIP 等规则集；Shadowrocket 配置引用远程服务规则，并使用仓库内的 `Shadowrocket/ChinaMax_Domain.list`。外部仓库可能更新文件、格式或 URL，规则下载失败时请检查客户端日志与上游地址。

规则集只是匹配数据，不代表流量路径或 DNS 一定符合预期。请检查各客户端配置中规则的顺序、目标策略组及更新状态。
