# Loon 自定义规则与插件

个人维护的 Loon 分流规则集（`.lsr`）与功能插件（`.lpx`）。

> [!CAUTION]
> 请勿将包含机场订阅链接与 MitM 证书私钥的主配置文件（`.lcf` / `.conf`）提交到本公开仓库。

## 目录结构

```text
loon/
├── rules/                      # 纯分流规则集（.lsr），按目标策略拆分
│   ├── my_reject.lsr           # 个人拒绝规则（建议置于 Remote Rule 最顶部）
│   ├── my_direct.lsr           # 个人直连规则（内网 / 银行金融 / 个人服务）
│   └── my_fallback.lsr         # 个人兜底代理规则
└── plugins/                    # 功能插件（.lpx），含 Rule / Rewrite / MitM
    └── loon-adblock-custom.lpx # 自定义去广告（百度地图 / 小红书 / 美团 / 京东）
```

## Loon 订阅链接

### `[Remote Rule]` 远程规则集

```ini
# 建议将拒绝规则放在最前，优先于直连与代理规则
https://raw.githubusercontent.com/huangshuai-ustc/loon/main/rules/my_reject.lsr, policy=REJECT, tag=自定义拒绝规则, enabled=true
https://raw.githubusercontent.com/huangshuai-ustc/loon/main/rules/my_fallback.lsr, policy=兜底后备策略, tag=自定义兜底策略, enabled=true
https://raw.githubusercontent.com/huangshuai-ustc/loon/main/rules/my_direct.lsr, policy=DIRECT, tag=自定义直连规则, enabled=true
```

### `[Plugin]` 插件

```ini
https://raw.githubusercontent.com/huangshuai-ustc/loon/main/plugins/loon-adblock-custom.lpx, pin=true, enabled=true
```
