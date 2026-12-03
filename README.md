# Surfboard Personal Rules

面向 **Surfboard for Android** 的个人规则配置仓库。按 Surfboard Profile 语法组织，包含机场节点入口、自动测速、国内直连、常用国际服务代理和广告拦截。

> 本仓库是公开模板。**不要把机场订阅 URL、节点凭据、UUID、密码或私钥提交到这里。**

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

## 机场订阅接入

你的机场同时提供 Surfboard/Surge、Clash/Mihomo YAML、Base64 三种格式。推荐优先使用 **Surfboard/Surge 订阅**：

- Surfboard/Surge：可作为本配置的首选节点来源，填入 `Surfboard.conf` 的 `policy-path=`。
- Clash/Mihomo YAML：不是 Surfboard `policy-path` 可直接保证解析的格式；不要直接粘贴进去。需要先转换成 Surfboard/Surge 可解析的配置。
- Base64：通常是节点分享 URI 的编码文本，也不能直接作为 `policy-path` 使用；需要解码并转换为 Surfboard/Surge 配置。

同一家机场的三种链接是同一份节点服务的不同输出格式，不需要同时导入三遍。主配置先使用 Surfboard/Surge 链接；若该链接不可用，再在**本地私有副本**中换成机场提供的其他可转换格式。

## 自动更新

主配置的机场节点组设置了：

```ini
update-interval=86400
```

即远程代理列表按 24 小时更新间隔刷新。自动测速组的 `interval=600` 是每 10 分钟进行节点延迟测试，**不是订阅更新周期**。

规则集通过 GitHub Raw 地址加载。规则文件更新后，客户端按其规则集更新机制获取新内容。具体刷新时机以当前 Surfboard 版本的实现为准。

## 首次使用

1. 下载 `Surfboard.conf`，复制一份到手机本地。
2. 只在本地副本中，将 `policy-path=` 后面的示例 URL 替换为机场的 Surfboard/Surge 订阅 URL。
3. 将本地副本导入 Surfboard。
4. 启动 VPN，在策略组中选择“自动选择”或“机场节点”。
5. 测试国内网站、国际网站和常用 App；发现误判时再调整规则。

**不要把替换了真实订阅 URL 的配置上传回这个公开仓库。** 如果你希望跨设备同步含订阅地址的配置，应使用私有仓库或私有配置托管，不要使用公开 Raw 链接。

## 分流逻辑

规则按顺序匹配：

1. 广告与跟踪域名：`REJECT`
2. 明确的国内域名：`DIRECT`
3. 常见国际服务：`最终代理`
4. 中国大陆 IP：`DIRECT`
5. 其他流量：`最终代理`

规则集采用 Surfboard `RULE-SET` 支持的省略策略字段格式。

## 安全与隐私

- 本仓库只保存通用规则和不含凭据的模板。
- 请勿提交真实机场订阅地址、二维码、配置导出文件或节点信息。
- 修改个人配置后不要将含有订阅地址的副本推送到公开仓库。
- 如果曾误提交订阅链接，请立即在机场后台重置/更新订阅链接；仅删除 GitHub 文件不足以清除 Git 历史。

## 兼容性说明

本项目以 Surfboard 官方配置语法为准，不承诺兼容 Surge、Clash 或其他客户端的全部扩展字段。更新 Surfboard 版本后，建议先在测试配置中验证 DNS、策略组和规则集加载情况。

## License

规则文本可按仓库许可证使用；第三方规则与数据仍遵循各自来源的许可和条款。
