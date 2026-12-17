# 规则仓库（rules-repo）

分流规则集仓库，按客户端与类别分类存放。公开仓库（Loon / Clash 远程拉取需公开，私有仓库 raw 地址不登录返回 404）。

## 目录

| 目录 | 说明 | 状态 |
| --- | --- | --- |
| `rules/rex/` | rex 规则（Loon 版）：Rex App 相关站点，Pornhub / Beeg / PimpBunny / YesPorn / 4KPorno 等 | `rex.list`（21 条） |
| `rules/clash/` | clash 规则（Clash / Mihomo classical 版，与 rex 规则同内容、去策略字段） | `rex.txt`（21 条） |
| `rules/streaming/` | 流媒体类 | 待补充 |
| `rules/apple/` | Apple 相关，如 APNs 推送 | 待补充 |
| `rules/direct/` | 直连类 | 待补充 |
| `rules/reject/` | 广告 / 拦截类 | 待补充 |

Emby 规则为私人服务器清单，不放在本公开仓库，走私人规则服务（密钥访问）。

## 脚本

| 目录 | 说明 | 状态 |
| --- | --- | --- |
| `scripts/115-checkin/` | 115 网盘每日签到（Loon 定时脚本 + Cookie 自动捕获 + 一键导入插件） | 待实测验证 |

## Loon 里怎么用

每个 `.list` 都是远程规则集（不带策略组）：

1. Loon → 配置 → 规则 → 添加远程规则
2. URL 填对应文件的地址，rex：
   - 国内推荐（jsDelivr，raw.githubusercontent.com 在国内经常拉不到）：
     `https://cdn.jsdelivr.net/gh/jyfsmile/rules-repo@main/rules/rex/rex.list`
   - 原始地址：
     `https://raw.githubusercontent.com/jyfsmile/rules-repo/main/rules/rex/rex.list`
3. 策略选你的代理策略组（如节点选择），保存即可

## Clash 里怎么用

`rules/clash/rex.txt` 为 Mihomo classical 规则集，用 rule-provider 订阅：

```yaml
rule-providers:
  rex:
    type: http
    behavior: classical
    format: text
    url: "https://cdn.jsdelivr.net/gh/jyfsmile/rules-repo@main/rules/clash/rex.txt"
    path: ./ruleset/rex.txt
    interval: 86400
```

规则里加 `RULE-SET,rex,<策略组>` 即可。
