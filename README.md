<div align="center">

# 🤖 Loon AI Rules

**全 AI 厂商代理规则 · 有模型的 + 分发的，一份搞定**

同公司不同品牌分开列 · 国际版走代理 · 国内版直连

**Balanced 修正版**：只保留核心 AI / API / 编程 / 生成端点，普通 SaaS 整站已删除，未验证域名 PENDING 停用，详见 [AUDIT_REPORT.md](AUDIT_REPORT.md) / [PENDING.md](PENDING.md) / [CHANGELOG.md](CHANGELOG.md)

![Loon](https://img.shields.io/badge/Loon-Rule_Set-000000?style=flat-square&logo=apple&logoColor=white)
![AI](https://img.shields.io/badge/AI.lsr-450_rules-7C3AED?style=flat-square)
![AI_CN](https://img.shields.io/badge/AI__CN.lsr-78_rules-DC2626?style=flat-square)
![Updated](https://img.shields.io/badge/Updated-2026--12--15-059669?style=flat-square)

</div>

---

## 📥 快速导入

在 Loon 里添加为**远程规则**，策略按下面选：

| 规则集 | 策略 | 条数 | Raw 链接 |
| :--- | :---: | :---: | :--- |
| 🌍 **AI**（海外 / 国际版） | 你的 AI 策略组 | 450 | [AI.lsr](https://raw.githubusercontent.com/dsvab/loon-ai-rules/main/AI.lsr) |
| 🇨🇳 **AI_CN**（国内版） | `DIRECT` | 78 | [AI_CN.lsr](https://raw.githubusercontent.com/dsvab/loon-ai-rules/main/AI_CN.lsr) |

或者直接把这两行加进 Loon 配置的 `[Remote Rule]` 段（把 `AI` 换成你自己的策略组名）：

```ini
[Remote Rule]
https://raw.githubusercontent.com/dsvab/loon-ai-rules/main/AI.lsr, policy=AI, tag=AI, enabled=true
https://raw.githubusercontent.com/dsvab/loon-ai-rules/main/AI_CN.lsr, policy=DIRECT, tag=AI_CN, enabled=true
```

> 国内版走代理会变慢，还可能被识别为海外 IP，所以 AI_CN 固定 `DIRECT`。

---

## 🗂️ 覆盖范围

### 🌍 AI.lsr — 走代理

| 类别 | 覆盖 |
| :--- | :--- |
| **模型大厂** | OpenAI / ChatGPT / Sora / Codex · Anthropic / Claude · Google Gemini / AI Studio / NotebookLM / Vertex · Microsoft / GitHub Copilot / Azure AI · xAI / Grok · Meta AI / Llama · Mistral · Perplexity · Cohere · AI21 |
| **其他模型厂商** | Sakana · Reka · Liquid · Arcee · Nous · Reflection · Inception · Thinking Machines · Poolside · Aleph Alpha · SambaNova · NVIDIA Build |
| **分发 / 推理平台** | OpenRouter · Together · Fireworks · Groq · Cerebras · DeepInfra · Hyperbolic · Replicate · Baseten · Modal · RunPod · fal · Featherless · Anyscale · Lambda · Nebius · Hugging Face · Vercel AI Gateway · Cloudflare AI Gateway · AWS Bedrock · watsonx · Databricks |
| **编程工具** | Kiro · Cursor · Devin / Windsurf · Kilo Code · Cline · Roo Code · Augment · Amp · Factory · Warp · Aider · Trae · Qoder · CodeBuddy · WorkBuddy · Antigravity · Amazon Q · Supermaven · Greptile · Qodo |
| **生成类** | Midjourney · Runway · Luma · Pika · Suno · ElevenLabs · Ideogram · Leonardo · Krea · Deepgram · Cartesia |
| **中国厂商国际版** | Z.ai（智谱）· Qwen / Qwen Cloud / Wan · Kimi 国际版 · MiniMax / Hailuo / Talkie · Kling · PixVerse · Vidu · Skywork · BytePlus / Dreamina / Cici / Coze · StepFun 国际版 · SiliconFlow 国际版 · Manus · Genspark · Fellou · Flowith · Monica · Sider · Felo |
| **系统级** | Apple Intelligence |

### 🇨🇳 AI_CN.lsr — 直连

| 类别 | 覆盖 |
| :--- | :--- |
| **模型厂商** | DeepSeek · 千问 / 通义 · Kimi 国内版 · 豆包 / 即梦 · 智谱 GLM · 文心一言 / ERNIE · MiniMax / 星野 · 阶跃星辰 · 混元 / 元宝 · MiMo · LongCat · 日日新 · 面壁 MiniCPM · 百川 · Yi · 天工 · 星火 |
| **国内分发平台** | 魔搭 ModelScope · 硅基流动 · 阿里百炼 / DashScope · 火山方舟 · 百度千帆 · AI Studio |
| **国内编程工具** | Trae 国内版 · Qoder 国内版 · CodeBuddy 国内版 · WorkBuddy 国内版 · 通义灵码 · 文心快码 Comate · Dumate · 美团猫爪 CatPaw · 京东 JoyCode · 蚂蚁 CodeFuse · 智谱 CodeGeeX · 百度秒哒 |

---

## 🔀 同公司 · 不同品牌 · 分开走

这是这份规则和普通 AI 规则最大的区别：**同一个公司的不同品牌、国内版和国际版，分别进不同的规则集。**

| 公司 | 🌍 国际版 → AI.lsr（代理） | 🇨🇳 国内版 → AI_CN.lsr（直连） |
| :--- | :--- | :--- |
| 月之暗面 | Kimi 国际版 `kimi.ai` | Kimi 国内版 `kimi.com` |
| MiniMax | MiniMax / Hailuo / Talkie | MiniMax 国内 / 星野 |
| 阿里 | Qwen / Qwen Cloud / Wan | 千问 / 通义 / 百炼 / 灵码 |
| 智谱 | Z.ai | ChatGLM / BigModel |
| 字节 | BytePlus / Dreamina / Cici | 豆包 / 即梦 / 火山方舟 |
| 昆仑万维 | Skywork | 天工 |
| 腾讯 | CodeBuddy / WorkBuddy 国际版 | 混元 / 元宝 / 国内版 |
| 硅基流动 | SiliconFlow 国际版 | 硅基流动国内版 |

---

## ⚠️ 注意事项

- **Apple Intelligence** 里有 `gateway.icloud.com`、`apps.mzstatic.com` 这类和 iCloud / App Store 共用的域名。如果代理后 iCloud 或 App Store 出问题，把 Apple 那一段单独拆出来关掉。
- **可选依赖**（登录、支付、遥测等共享域名）在 `AI.lsr` 末尾，默认注释掉。某个 AI 服务登录不上时，再按需取消注释。
- `ai.com`、`chat.com`、`hf.co` 这类短域名后缀覆盖面比较大，可能会顺带命中同域名下的其他服务，介意的话可以手动删掉。
- 规则只负责**分流**，不保证某个服务在你节点所在地区可用。

---

## 🔄 更新

规则集会随新厂商、新品牌出现持续补充。Loon 里把远程规则的更新间隔设为每天一次即可自动跟上。

<div align="center">

**Made for Loon · Updated 2026-12-15**

</div>
