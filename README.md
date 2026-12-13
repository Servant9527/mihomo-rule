# mihomo-rule

mihomo（Clash.Meta）内核专用规则集，与 Surge-rule 同源转换，内容一致、格式不同。
路由器 OpenClash 与 F50 均为 mihomo 内核，共用这一套。

## 文件

| 文件 | behavior | 条数 | 来源 |
|---|---|---:|---|
| china-domain.txt | domain | 106028 | ChinaMax_Domain.list，`.x` 转 `+.x`（本身+子域名） |
| global-domain.txt | domain | 31848 | Global_Domain.list，同上 |
| china-classical.txt | classical | 74 | China.list（DOMAIN-SUFFIX / DOMAIN-KEYWORD） |
| global-classical.txt | classical | 50 | Global.list（DOMAIN-KEYWORD） |
| china-ip.txt | classical | 12557 | China-IP.list，去掉行尾 no-resolve（改在 RULE-SET 行加） |
| global-ip.txt | classical | 119 | Global-IP.list，同上 |

## 路由器引用写法（rule-providers）

免流 WAN 直连拉不到 raw.githubusercontent.com，每个 provider 必须带
`proxy: 国外免流`，让规则集下载也走节点。分支名以仓库实际默认分支为准。

```yaml
rule-providers:
  china-domain:
    type: http
    behavior: domain
    format: text
    url: "https://raw.githubusercontent.com/Servant9527/mihomo-rule/main/china-domain.txt"
    path: ./ruleset/china-domain.txt
    interval: 86400
    proxy: 国外免流
  global-domain:
    type: http
    behavior: domain
    format: text
    url: "https://raw.githubusercontent.com/Servant9527/mihomo-rule/main/global-domain.txt"
    path: ./ruleset/global-domain.txt
    interval: 86400
    proxy: 国外免流
  china-classical:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/Servant9527/mihomo-rule/main/china-classical.txt"
    path: ./ruleset/china-classical.txt
    interval: 86400
    proxy: 国外免流
  global-classical:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/Servant9527/mihomo-rule/main/global-classical.txt"
    path: ./ruleset/global-classical.txt
    interval: 86400
    proxy: 国外免流
  china-ip:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/Servant9527/mihomo-rule/main/china-ip.txt"
    path: ./ruleset/china-ip.txt
    interval: 86400
    proxy: 国外免流
  global-ip:
    type: http
    behavior: classical
    format: text
    url: "https://raw.githubusercontent.com/Servant9527/mihomo-rule/main/global-ip.txt"
    path: ./ruleset/global-ip.txt
    interval: 86400
    proxy: 国外免流

rules:
  - RULE-SET,china-domain,国内免流
  - RULE-SET,china-classical,国内免流
  - RULE-SET,global-domain,国外免流
  - RULE-SET,global-classical,国外免流
  - RULE-SET,global-ip,国外免流,no-resolve
  - RULE-SET,china-ip,国内免流,no-resolve
  - GEOIP,CN,国内免流
  - MATCH,国外免流
```

顺序与 Surge 分开版一致：域名集在前、IP 集在后，global-ip 排 china-ip
前面（19 对重叠段走国外），GEOIP,CN 与 MATCH 兜底都保留。
