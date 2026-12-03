# Surfboard Personal Rules

面向 **Surfboard for Android** 的个人规则配置仓库。配置按 Surfboard Profile 语法组织，提供机场节点入口、自动测速策略、国内直连、常用国际服务代理和广告拦截。

> 当前仓库是公开模板。**不要把机场订阅 URL、节点凭据、UUID、密码或私钥提交到这里。**

## 文件结构

```text
Surfboard-Personal-Rules/
├── Surfboard.conf
├── README.md
├── .gitignore
└── rules/
    ├── ad-block.list
    ├── direct.list
    └── proxy.list
```

## 首次使用

1. 打开 `Surfboard.conf`，复制一份到自己的设备或私有配置存储位置。
2. 在副本中找到 `policy-path=`，将示例地址替换为你自己的订阅地址。
3. 保存后，在 Surfboard 中通过本地文件或私有 URL 导入副本。
4. 启动 VPN，在策略组中选择“自动选择”或“手动选择”。
5. 分别测试国内网站、国际网站和常用 App；如有误判，再调整规则。

### 重要：订阅格式

Surfboard 的 `policy-path` 需要能解析为 Surfboard/Surge `[Proxy]` 配置行的内容，或者完整的 Surfboard/Surge 配置文件（Surfboard 会从中读取 `[Proxy]` 部分）。

它**不保证**能直接读取 Clash YAML、Base64 订阅或原始 `ss://`、`vmess://` 分享链接。若机场提供多种订阅格式，请选择 Surfboard/Surge 格式；若没有，需要先用可信的订阅转换服务转换。不要把私密订阅交给不可信的在线转换站。

## 分流逻辑

规则按顺序匹配：

1. 广告与跟踪域名：`REJECT`
2. 明确的国内域名：`DIRECT`
3. 常见国际服务：`最终代理`
4. 中国大陆 IP：`DIRECT`
5. 其他流量：`最终代理`

规则集通过本仓库的 GitHub Raw 地址加载。规则列表采用 Surfboard `RULE-SET` 支持的省略策略字段格式。

## 安全与隐私

- 本仓库只保存通用规则和不含凭据的模板。
- 请勿提交真实机场订阅地址、二维码、配置导出文件或节点信息。
- 修改个人配置后不要将含有订阅地址的副本推送到公开仓库。
- 如果曾误提交订阅链接，请立即在机场后台重置/更新订阅链接；仅删除 GitHub 文件不足以清除 Git 历史。

## 兼容性说明

本项目以 Surfboard 官方配置语法为准，不承诺兼容 Surge、Clash 或其他客户端的全部扩展字段。更新 Surfboard 版本后，建议先在测试配置中验证 DNS、策略组和规则集加载情况。

## License

规则文本可按仓库许可证使用；第三方规则与数据仍遵循各自来源的许可和条款。
