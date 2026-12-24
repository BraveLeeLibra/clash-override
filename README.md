# clash-override

个人用的 Clash Party / mihomo 覆写配置，基于 [qichiyuhub/rule](https://github.com/qichiyuhub/rule) 的 `config/mihomo/config/overwrite.yaml` 修改。

## 相对原版的改动

1. **新增台湾分组**（样式与香港/美国分组一致）：
   - `🇹🇼 台湾节点`（select）
   - `🔯 台湾故转`（fallback，interval 300）
   - `♻️ 台湾自动`（url-test，tolerance 20，interval 300）
   - 筛选正则：`(?=.*(台湾|台|TW|(?i)Taiwan))^((?!(港|日|韩|新|深|美)).)*$`
2. **所有 select 分组的候选列表**里，紧跟美国条目后加入了台湾的三个分组（`🚀 默认代理`、`🐟 漏网之鱼` 等 14 个分组）。
   - `🌐 全部节点` 分组在 proxy-groups 中的位置被移到最顶部（`🚀 默认代理` 之前），界面上排第一。
3. **rules 最顶部**新增 NameSilo 分流（2026-12-24）：
   - `DOMAIN-SUFFIX,namesilo.com,🚀 默认代理`（覆盖 www.namesilo.com 及所有子域）
4. **rules 顶部**新增看球站点分流（JRS / JRKAN 直播，域名会轮换，用关键字匹配）：
   - `DOMAIN-KEYWORD,jrs,🇹🇼 台湾节点`
   - `DOMAIN-KEYWORD,jrkan,🇹🇼 台湾节点`
   - `DOMAIN-KEYWORD,swjrzx,🇹🇼 台湾节点`
   - `DOMAIN-KEYWORD,jumpzz,🇹🇼 台湾节点`
   - `DOMAIN-KEYWORD,jgdhds,🇹🇼 台湾节点`（播放器页 play.jgdhds.com）
   - `DOMAIN-KEYWORD,sportsteam,🇹🇼 台湾节点`（播放器页 play.sportsteam368.com）
   - `DOMAIN-SUFFIX,bhswh.com,🇹🇼 台湾节点`（入口 m3u8：hdl3.bhswh.com）
   - `DOMAIN-SUFFIX,zrcpv.com,🇹🇼 台湾节点`（分片 m3u8/ts：hdl3.zrcpv.com）
   - `DOMAIN-SUFFIX,hwshb.com,🇹🇼 台湾节点`（页面里出现的反转混淆名）
   - `DOMAIN-SUFFIX,songzenet.com,🇹🇼 台湾节点`（播放器皮肤 demo.songzenet.com）

## 实测记录（2026-12-23）

访问链路：`www.jrs04.com` → 加载 `gn{月日}.jumpzz.asia` 的脚本 → 跳到 `3.swjrzx.com`（字节海外 CDN）→ 页面再加载 `im-imgs-bucket.oss-accelerate.aliyuncs.com/mm.js` 做域名轮换（jrs01/03/10/15/21/23/33/39/52、jrkan77/365/2022/2023、jrsbxj、m.jrs33 等）。

- 美国节点（含当前默认的 Los Angeles）访问 `3.swjrzx.com`、`www.jrs39.com`、`m.jrs33.com` 均返回 **403**
- 台湾节点 20 个里 18 个返回 **200**（`台湾D6`、`台湾三期1移动优化` 超时）
- 香港节点大部分 200，少数 403；日本节点多为超时

### 播放链路（第二轮实测）

`play.jgdhds.com` / `play.sportsteam368.com` → `/play/355.html` → `demo.songzenet.com/msss.html` → `hdl3.bhswh.com`（入口 m3u8）→ `hdl3.zrcpv.com`（子列表 + ts 分片）

- 页面里的 `hdl3.hwshb.com` 是**假的**：`msss.html` 的 `restoreStreamUrl()` 会把主域名的第二个 label 反转（`hwshb` → `bhswh`），真实域名是 `hdl3.bhswh.com`，直接解析 `hwshb.com` 是 NXDOMAIN
- 播放页 `play.sportsteam368.com`：台湾/香港/日本节点 200，**新加坡/美国节点 403**
- 流媒体 `hdl3.bhswh.com`、`hdl3.zrcpv.com`、`demo.songzenet.com`：测试过的节点（台/港/新/美/日）都 200，不挑节点

## 订阅地址

```
https://gh-proxy.com/https://raw.githubusercontent.com/BraveLeeLibra/clash-override/main/overwrite.yaml
```

在 Clash Party → Sub-Store → 覆写 → 文件编辑 → 远程链接 里替换成上面这个地址即可。

## 注意

- 台湾分组依赖节点名里带「台湾 / 台 / TW / Taiwan」；换机场后如果节点命名不同，改 `filter` 关键字即可。
- `DOMAIN-KEYWORD,jrs` 匹配范围较宽（任何含 jrs 的域名都会走台湾），如果发现误伤可以改成更精确的 `DOMAIN-SUFFIX` 列表。
