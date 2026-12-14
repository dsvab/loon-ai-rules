# Changelog

## Balanced 修正版（2026-12-15）

策略：Balanced（平衡精准）。AI Coding 与 Apple Intelligence 保留在主文件 `AI.lsr`，不拆分；国内服务保留 `AI_CN.lsr`；普通 AI SaaS 整站规则删除；未验证域名 PENDING 注释停用。

规则数量：AI.lsr 494 → 450；AI_CN.lsr 83 → 78。

### 删除（普通 SaaS / 共享基础设施整站）

| 规则 | 文件 | 原因 |
| :--- | :--- | :--- |
| `DOMAIN-SUFFIX,atmeta.com` | AI.lsr | Meta 共享基础设施域名 |
| `DOMAIN-SUFFIX,databricks.com` | AI.lsr | 数据云平台整站，共享基础设施 |
| `DOMAIN-SUFFIX,n8n.io` | AI.lsr | 通用自动化 SaaS 整站 |
| `DOMAIN-SUFFIX,make.com` | AI.lsr | 通用自动化 SaaS 整站 |
| `DOMAIN-SUFFIX,apify.com` | AI.lsr | 通用抓取/自动化平台整站 |
| `DOMAIN-SUFFIX,vast.ai` | AI.lsr | GPU 市场整站 |
| `DOMAIN-SUFFIX,io.net` | AI.lsr | 去中心化云基础设施整站 |
| `DOMAIN-SUFFIX,akash.network` | AI.lsr | 去中心化云基础设施整站 |
| `DOMAIN-SUFFIX,coreweave.com` | AI.lsr | GPU 云基础设施整站 |
| `DOMAIN-SUFFIX,crusoe.ai` | AI.lsr | 云基础设施整站 |
| `DOMAIN-SUFFIX,fluidstack.io` | AI.lsr | GPU 云基础设施整站 |
| `DOMAIN-SUFFIX,shadeform.ai` | AI.lsr | GPU 云市场整站 |
| `DOMAIN-SUFFIX,writer.com` | AI.lsr | 企业 SaaS 整站，无已验证 AI 专用子域名 |
| `DOMAIN-SUFFIX,mintlify.com` | AI.lsr | 文档 SaaS 整站 |
| `DOMAIN-SUFFIX,framer.com` | AI.lsr | 建站 SaaS 整站 |
| `DOMAIN-SUFFIX,notion.com` | AI.lsr | 普通 SaaS 整站，AI 只是其中功能 |
| `DOMAIN-SUFFIX,notion.so` | AI.lsr | 普通 SaaS 整站 |
| `DOMAIN-SUFFIX,grammarly.com` | AI.lsr | 普通写作 SaaS 整站 |
| `DOMAIN-SUFFIX,deepl.com` | AI.lsr | 翻译 SaaS 整站，非模型服务专用端点 |
| `DOMAIN-SUFFIX,spline.design` | AI.lsr | 3D 设计 SaaS 整站 |
| `DOMAIN-SUFFIX,terabox.com` | AI.lsr | 云存储 SaaS 整站，Tera AI 只是其中功能 |
| `DOMAIN-SUFFIX,teradata.com` | AI.lsr | 企业数据平台整站 |

### 停用为 PENDING（保留审计记录，注释停用）

- `DOMAIN-SUFFIX,host.livekit.cloud`（AI.lsr）
- `DOMAIN-SUFFIX,turn.livekit.cloud`（AI.lsr）
- `DOMAIN-SUFFIX,thetera.app`（AI.lsr）
- `DOMAIN-SUFFIX,terax.app`（AI.lsr）
- `DOMAIN-SUFFIX,tera-ai.com`（AI.lsr）
- `DOMAIN-SUFFIX,apple-relay.akamaized.net`（AI.lsr）
- `DOMAIN-SUFFIX,apple-relay.apple.com`（AI.lsr）
- `DOMAIN-SUFFIX,apple-relay.cloudflare.com`（AI.lsr）
- `DOMAIN-SUFFIX,apple-relay.fastly-edge.com`（AI.lsr）
- `DOMAIN-SUFFIX,apple-relay.mask.apple-dns.net`（AI.lsr）
- `DOMAIN-SUFFIX,apps.mzstatic.com`（AI.lsr）
- `DOMAIN-SUFFIX,cp4.cloudflare.com`（AI.lsr）
- `DOMAIN-SUFFIX,gateway.icloud.com`（AI.lsr）
- `DOMAIN-SUFFIX,gspe1-ssl.ls.apple.com`（AI.lsr）
- `DOMAIN-SUFFIX,guzzoni.apple.com`（AI.lsr）
- `DOMAIN-SUFFIX,smoot.apple.com`（AI.lsr）
- `DOMAIN-SUFFIX,n.cn`（AI_CN.lsr）

详见 [PENDING.md](PENDING.md)。

### 删除父子域名冗余

| 规则 | 文件 | 原因 |
| :--- | :--- | :--- |
| `DOMAIN,api.githubcopilot.com` | AI.lsr | 已被父级 `DOMAIN-SUFFIX,githubcopilot.com` 覆盖 |
| `DOMAIN,api.x.ai` | AI.lsr | 已被父级 `DOMAIN-SUFFIX,x.ai` 覆盖 |
| `DOMAIN,chat.mistral.ai` | AI.lsr | 已被父级 `DOMAIN-SUFFIX,mistral.ai` 覆盖 |
| `DOMAIN,console.mistral.ai` | AI.lsr | 已被父级 `DOMAIN-SUFFIX,mistral.ai` 覆盖 |
| `DOMAIN,api.together.xyz` | AI.lsr | 已被父级 `DOMAIN-SUFFIX,together.xyz` 覆盖 |
| `DOMAIN-SUFFIX,hermes-agent.nousresearch.com` | AI.lsr | 已被父级 `DOMAIN-SUFFIX,nousresearch.com` 覆盖 |
| `DOMAIN,xinghuo.xfyun.cn` | AI_CN.lsr | 已被父级 `DOMAIN-SUFFIX,xfyun.cn` 覆盖 |
| `DOMAIN,autoglm.zhipuai.cn` | AI_CN.lsr | 已被父级 `DOMAIN-SUFFIX,zhipuai.cn` 覆盖 |
| `DOMAIN,agent.xfyun.cn` | AI_CN.lsr | 已被父级 `DOMAIN-SUFFIX,xfyun.cn` 覆盖 |
| `DOMAIN,ying.baichuan-ai.com` | AI_CN.lsr | 已被父级 `DOMAIN-SUFFIX,baichuan-ai.com` 覆盖 |

注：`autoglm.zhipuai.cn`、`agent.xfyun.cn`、`ying.baichuan-ai.com` 等仍被父级后缀覆盖，匹配结果不变。

### 新增

- 无新增启用域名。本版只做删除、停用与去冗余，不猜测新域名。

### 移动

- 无跨文件移动。国内版仍在 AI_CN.lsr，国际版仍在 AI.lsr。

## 移除 Apple 规则（2026-12-15）

按维护者要求，Apple Intelligence 整段（含 11 条 PENDING 共享端点）从 AI.lsr 与 PENDING.md 中彻底删除，不再保留审计注释。AI.lsr 启用规则仍为 450 条，PENDING 剩 6 条。
