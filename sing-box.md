# sing-box 配置与订阅转换

`sing-box/` 包含手机、OpenWrt 和 Momo 模板，以及将 Clash YAML/代理订阅转换成 sing-box JSON 的脚本。

## 环境要求

- Python 3.8+
- PyYAML
- 与模板配置兼容的 sing-box 客户端/核心版本

安装依赖：

```sh
python3 -m pip install PyYAML
```

## 选择模板

| 文件 | 用途 |
| --- | --- |
| [`config_phone.json`](https://github.com/bacdown/rules/blob/main/sing-box/config_phone.json) | 手机端 |
| [`config_openwrt.json`](https://github.com/bacdown/rules/blob/main/sing-box/config_openwrt.json) | OpenWrt |
| [`momo.json`](https://github.com/bacdown/rules/blob/main/sing-box/momo.json) | Momo |

手机模板的 Mixed 代理入口只监听 `127.0.0.1:7890`。OpenWrt 模板为 Linux TUN 配置路由能力，并在 `0.0.0.0:7890` 提供 Mixed 入口；若允许局域网访问，应在防火墙限制来源，不要暴露到 WAN。各模板的 DNS、入站和规则配置有所区别，请按目标平台选择。

## 转换订阅

非交互模式需通过 `-c` 指定 JSON 模板：

```sh
python3 sing-box/sub2singbox.py ./mihomo.yaml \
  -c sing-box/config_phone.json \
  -o ./sing-box-phone.json
```

也可以转换远程订阅：

```sh
python3 sing-box/sub2singbox.py \
  'https://example.com/subscription' \
  -c sing-box/config_phone.json
```

一次可提供多个 URL 或本地文件；转换器合并解析出的节点，再写入模板：

```sh
python3 sing-box/sub2singbox.py japan.yaml singapore.yaml \
  -c sing-box/config_openwrt.json \
  -o sing-box-openwrt.json
```

输入可使用 Clash YAML、本地 URI 文本或服务端返回的明文/Base64 订阅。支持解析 VMess、VLESS、Trojan、Shadowsocks、Hysteria2 和部分 TUIC URI。未知或不完整节点会跳过；若没有任何可用节点，转换会失败。

省略 `-o` 时，输出写入第一个本地输入文件的目录；如果全部输入为远程 URL，则写入当前工作目录。`config_phone.json` 和 `config_openwrt.json` 分别生成 `sing-box-phone.json` 和 `sing-box-openwrt.json`。其他模板（包括 `momo.json`）默认使用 `sing-box.json`。

## 转换边界

脚本只读取 Clash YAML 的 `proxies` 节点，不会把 Clash 的 `proxy-groups`、`rules`、`rule-providers` 或 `proxy-providers` 自动转换为 sing-box 对应配置。模板中的 DNS、路由、入站和规则集会保留；新节点会按已有策略组 tag 接入相应组。

自定义模板可使用 `-c` 指定，但应先确保 JSON 有效且包含适用的 `outbounds`。转换成功不等同于 sing-box schema 验证通过；导入前请使用目标版本校验配置。

## 常见问题

- **没有节点**：检查 YAML 根级 `proxies`、协议支持情况和必需字段。
- **部分节点跳过**：检查终端的 `[跳过]` 诊断信息、字段拼写和节点协议。
- **节点未进入地区组**：地区归类由节点名称推断，必要时调整命名或模板策略组。
- **订阅下载不识别**：确认链接返回订阅内容而不是 HTML 登录页面。
- **配置不能启动**：检查目标 sing-box 版本的 schema、端口冲突以及模板内 tag 引用。
