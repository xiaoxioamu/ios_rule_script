# AppleIntelligence

## 前言

本项目的AppleIntelligence规则由《规则生成器》自动整合与去重。

分流规则是互联网公共服务的域名和IP地址汇总，所有数据均收集自开源项目，仅为解决引用过多外部资源引起的规则重复问题，不代表我们支持或使用这些服务。

请通过我国(中华人民共和国)合法的互联网出入口信道访问规则中的地址，并确保在使用过程中符合相关法律法规。

## 规则统计

总计规则：14 条。

各类型规则统计：

| 类型 | 数量(条) |
| ---- | ---- |
| DOMAIN | 5 |
| DOMAIN-SUFFIX | 5 |
| DOMAIN-KEYWORD | 2 |
| USER-AGENT | 2 |

## 规则说明

AppleIntelligence 规则集包含了 Apple Intelligence 和 Private Cloud Compute 相关的域名和服务端点，包括：

- **Siri 智能助手服务**：guzzoni.apple.com, smoot.apple.com
- **iCloud Private Relay**：apple-relay.* (用于 Apple Intelligence 的隐私保护通信)
- **App Attest API**：register.appattest.apple.com (用于应用完整性验证)
- **其他 Apple Intelligence 相关域名**

## 配置说明

实时版：程序定时更新，更新频率高，能尽快同步数据源变化，适合希望尝鲜的人。

稳定版：不定时手动更新，更新频率低，适合不希望规则频繁变化的人。

### Shadowrocket
实时版：

https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/rule/Shadowrocket/AppleIntelligence/AppleIntelligence.list

稳定版：

https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/release/rule/Shadowrocket/AppleIntelligence/AppleIntelligence.list



如果稳定版无法访问 ，可能是尚未从实时版的分支合并，建议您先使用实时版，或等待下次稳定版分支合并。

## 子规则/排除规则


当前分流规则，未包含其他子规则。

## 数据来源

本项目的AppleIntelligence规则的数据来自以下链接和研究资料：

- Apple 官方企业网络文档 (support.apple.com/en-us/101555)
- Apple Security Research - Private Cloud Compute (security.apple.com/blog/private-cloud-compute/)
- GitHub Issue: hagezi/dns-blocklists#5737
- 网络流量分析研究

感谢开源社区的贡献和研究者的努力。

## 最后

### 使用建议

- Apple Intelligence 需要 iOS 18.1+、iPadOS 18.1+ 或 macOS Sequoia 15.1+ 系统
- 部分功能依赖 iCloud Private Relay，建议不要阻止相关域名
- 如使用 DNS 过滤规则，需要将 apple-relay.* 域名加入白名单

### 其他

请不要对外宣传本项目。
