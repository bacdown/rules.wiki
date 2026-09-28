# rules Wiki

Mihomo、Shadowrocket 和 sing-box 的配置、订阅转换脚本及规则集说明。

## 页面导航

- [[Mihomo|Mihomo]]：单订阅/双订阅配置、订阅地址和 DNS 设置。
- [[Shadowrocket|Shadowrocket]]：节点、策略组、分流和 DNS 说明。
- [[sing-box|sing-box]]：配置模板选择和 Clash/URI 订阅转换。
- [[规则集|Rule-Sets]]：仓库自带规则集文件及其引用位置。

## 仓库结构

```text
.
├── mihomo/        # Mihomo 单订阅和双订阅配置
├── Shadowrocket/  # Shadowrocket 配置及域名规则
└── sing-box/      # sing-box 模板、转换脚本和规则集
    └── rule/
```

客户端配置分目录存放。仓库内的配置会通过固定的 raw GitHub 地址互相引用；使用时请保留原有文件路径。

## 安全与兼容性

配置包含示例订阅、策略组及 DNS 设置，需按个人网络和客户端版本修改。启用前先检查配置注释，使用客户端自带验证功能，并确认端口、DNS 和路由设置符合预期。规则集远程地址或上游格式变化可能导致更新失败。
