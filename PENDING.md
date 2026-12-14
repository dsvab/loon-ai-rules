# PENDING 待核验清单

以下规则已在 .lsr 中以 `# PENDING:` 注释停用，**不会被 Loon 启用**。验证通过前不得取消注释。

| 原规则 | 文件 | 证据缺口 | 验证方法 |
| :--- | :--- | :--- | :--- |
| `DOMAIN-SUFFIX,host.livekit.cloud` | AI.lsr | LiveKit 共享 RTC 基础设施，非 ChatGPT 专用 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,turn.livekit.cloud` | AI.lsr | LiveKit 共享 TURN 基础设施，非 ChatGPT 专用 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,thetera.app` | AI.lsr | 缺少官方域名清单/实际请求日志证明其 AI 服务端点范围 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,terax.app` | AI.lsr | 缺少官方域名清单/实际请求日志；本地 ADE 可能只走用户自备 Key | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,tera-ai.com` | AI.lsr | 厂商身份与 AI 服务端点未逐项验证 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,apple-relay.akamaized.net` | AI.lsr | Apple Private Relay / CDN 共享基础设施，无 Apple Intelligence 专用证据 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,apple-relay.apple.com` | AI.lsr | Apple Private Relay 共享基础设施 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,apple-relay.cloudflare.com` | AI.lsr | Cloudflare 共享基础设施 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,apple-relay.fastly-edge.com` | AI.lsr | Fastly CDN 共享基础设施 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,apple-relay.mask.apple-dns.net` | AI.lsr | Apple Private Relay DNS 共享基础设施 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,apps.mzstatic.com` | AI.lsr | App Store 共享静态资源域名 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,cp4.cloudflare.com` | AI.lsr | Cloudflare 共享基础设施 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,gateway.icloud.com` | AI.lsr | iCloud 共享网关 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,gspe1-ssl.ls.apple.com` | AI.lsr | Apple 共享服务，未验证为 Apple Intelligence 专用 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,guzzoni.apple.com` | AI.lsr | Siri/Apple 共享服务，未逐项验证 Apple Intelligence 依赖 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,smoot.apple.com` | AI.lsr | Apple 共享服务，未验证为 Apple Intelligence 专用 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |
| `DOMAIN-SUFFIX,n.cn` | AI_CN.lsr | 360 纳米 AI 与其他 n.cn 服务边界未验证，整站后缀过宽 | 官方文档/域名清单，或真实 AI 请求日志确认该域名为 AI 专用端点且不误伤共享服务 |

## 启用标准

1. 官方文档、官方域名清单或厂商 API 文档明确列出该域名；或
2. 真实请求日志证明该域名只承载对应 AI 服务，且不承载 iCloud、App Store、CDN、RTC 等共享流量；
3. 优先收窄为 `DOMAIN` 精确匹配或 AI 专用子域名，再启用。
