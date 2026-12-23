# clash-override

个人用的 Clash Party / mihomo 覆写配置，基于 [qichiyuhub/rule](https://github.com/qichiyuhub/rule) 的 `config/mihomo/config/overwrite.yaml` 修改。

## 相对原版的改动

1. **新增台湾分组**（样式与香港/美国分组一致）：
   - `🇹🇼 台湾节点`（select）
   - `🔯 台湾故转`（fallback，interval 300）
   - `♻️ 台湾自动`（url-test，tolerance 20，interval 300）
   - 筛选正则：`(?=.*(台湾|台|TW|(?i)Taiwan))^((?!(港|日|韩|新|深|美)).)*$`
2. **所有 select 分组的候选列表**里，紧跟美国条目后加入了台湾的三个分组（`🚀 默认代理`、`🐟 漏网之鱼` 等 14 个分组）。
3. **rules 顶部**新增看球站点分流（可自行增删）：
   - `DOMAIN-SUFFIX,jrs04.com,🇹🇼 台湾节点`
   - `DOMAIN-SUFFIX,swjrzx.com,🇹🇼 台湾节点`

## 订阅地址

```
https://gh-proxy.com/https://raw.githubusercontent.com/BraveLeeLibra/clash-override/main/overwrite.yaml
```

在 Clash Party → Sub-Store → 覆写 → 文件编辑 → 远程链接 里替换成上面这个地址即可。

## 注意

- 台湾分组依赖节点名里带「台湾 / 台 / TW / Taiwan」；换机场后如果节点命名不同，改 `filter` 关键字即可。
- 规则里的域名基于 2026-12-23 实测：`www.jrs04.com` 会加载 `gn{月日}.jumpzz.asia` 的脚本，再跳转到 `3.swjrzx.com`；后者是字节海外 CDN，对部分机房 IP 返回 403。
