# Mihomo 配置

仓库提供两种 Mihomo 配置：

| 文件 | 适用场景 |
| --- | --- |
| [`mihomo/config.yaml`](https://github.com/bacdown/rules/blob/main/mihomo/config.yaml) | 单订阅 |
| [`mihomo/mihomo2URL.yaml`](https://github.com/bacdown/rules/blob/main/mihomo/mihomo2URL.yaml) | 双订阅，可分别组织两个订阅的节点和策略组 |

## 导入前

至少将订阅提供者中的占位 URL 替换为自己的订阅链接：

```yaml
proxy-providers:
  name:
    url: "订阅URL"
```

双订阅版本还需检查 `SUB1`、`SUB2` 等订阅名称锚点，并同步修改与订阅名称关联的策略组显示名。

## 配置功能

配置预设地区自动选择、故障转移和手动选择策略，并提供常用服务分流。覆盖 AI、Meta、YouTube、Google、GitHub、Telegram、Netflix、Microsoft、Apple、Steam 等服务（具体组以所选配置文件为准）。

文件中还配置了 TUN、Fake-IP、DoH、域名嗅探及远程规则集。`mihomo/mihomo2URL.yaml` 侧重两个订阅源的分组管理，`mihomo/config.yaml` 适合简单的单订阅场景。

## 使用与排查

1. 使用支持 Mihomo 内核的客户端导入配置。
2. 检查订阅 URL、外部控制器、监听端口、TUN 和 DNS 设置。
3. 启动后查看客户端日志及规则命中情况。
4. 若某些节点未进入地区组，检查节点名称与配置中的地区筛选表达式是否匹配。
5. 如 Google Play、国内服务或局域网访问异常，检查 Fake-IP 过滤、DNS 和对应规则。

DNS/TUN 行为依赖客户端、操作系统和网络环境。配置文件中的注释包含注意事项；不要将示例占位 URL 或认证字段直接当作自己的订阅凭据。
