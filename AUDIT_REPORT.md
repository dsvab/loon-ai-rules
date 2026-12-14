# Audit Report — Loon AI Rules Pro Balanced

日期：2026-12-15
原仓库：https://github.com/dsvab/loon-ai-rules
策略：Balanced（平衡精准）

## 规则统计

| 文件 | 修改前 | 修改后 | 变化 |
| :--- | ---: | ---: | ---: |
| AI.lsr | 494 | 450 | -44 |
| AI_CN.lsr | 83 | 78 | -5 |

变化构成：删除普通 SaaS/共享基础设施整站 22 条；PENDING 注释停用 17 条；删除父子域名冗余 10 条；新增启用 0 条；跨文件移动 0 条。

## 自动检查结果

- Loon 语法检查：通过（规则类型仅 DOMAIN / DOMAIN-SUFFIX / DOMAIN-KEYWORD / IP-CIDR / IP-CIDR6 / AND）
- 重复规则：0
- 父子域名冗余（修改后）：0
- 跨文件域名冲突：0
- PENDING 规则被意外启用：0
- 普通 SaaS 整站（notion / grammarly / deepl / framer / writer / terabox / teradata 等）：已移除
- REJECT / 拦截规则：无。本规则集只做代理分流，策略由 Loon 中为规则集选择的策略组决定。

## 风险说明

- `DOMAIN-SUFFIX` 匹配主域名及全部子域名。对共享平台已优先删除整站或 PENDING 停用，但保留的厂商主域名（如模型厂商官网域名）仍会覆盖其子域名，这是 Balanced 策略下为保证登录/API 可用所作的取舍。
- Apple Intelligence 相关共享端点（iCloud 网关、App Store 静态资源、Private Relay、CDN）已全部 PENDING 停用，避免误伤 iCloud / App Store。代价：Apple Intelligence 的部分请求可能不走 AI 策略组，需真实请求日志验证后再逐项启用。
- LiveKit 共享 RTC 域名（host/turn）已 PENDING 停用；`chatgpt.livekit.cloud` 为 ChatGPT 专用子域名，保留。
- 本次审计基于域名归属、产品定位与共享基础设施判断，未做逐域名真实流量抓包；无法验证者已标记 PENDING，未伪造测试结果。

## 文件

- `AI.lsr` — 国际 AI 规则（Balanced）
- `AI_CN.lsr` — 国内 AI 规则（DIRECT）
- `PENDING.md` — 待核验清单
- `CHANGELOG.md` — 变更记录
- `AUDIT_REPORT.md` — 本报告
