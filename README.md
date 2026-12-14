# AI Ruleset — 市面上主流 AI 服务域名规则集

覆盖 OpenAI/ChatGPT、Claude、Gemini、Grok、Copilot、Perplexity、DeepSeek、通义、Kimi、豆包、Midjourney、Cursor 等主流 AI 服务的域名，一份规则集搞定 AI 分流与 DNS 转发。

- 域名总数：**448**
- 手动分类服务数：**138**
- 更新日期：2026-12-15

## 文件一览

| 文件 | 用途 |
|---|---|
| `domains.txt` | 纯域名列表，一行一个 |
| `clash/ai.yaml` | Mihomo/Clash rule-provider（domain behavior） |
| `clash/ai-classical.yaml` | Mihomo/Clash rule-provider（classical） |
| `sing-box/ai.json` | sing-box rule-set source |
| `surge/ai.list` | Surge RULE-SET |
| `quantumultx/ai.list` | Quantumult X |
| `shadowrocket/ai.list` | Shadowrocket |
| `dns/dnsmasq.conf` | dnsmasq DNS 转发 |
| `dns/smartdns.conf` | smartdns DNS 分流 |
| `dns/mosdns.yaml` | mosdns 域名集 + 转发示例 |
| `dns/adguard.txt` | AdGuard Home 上游转发 |
| `src/services.json` | 按服务分类的源数据 |
| `build.py` | 重新抓取上游并生成全部格式 |

## 用法示例

### Mihomo / Clash

```yaml
rule-providers:
  ai:
    type: http
    behavior: domain
    format: yaml
    url: https://raw.githubusercontent.com/<你的用户名>/ai-ruleset/main/clash/ai.yaml
    path: ./ruleset/ai.yaml
    interval: 86400
rules:
  - RULE-SET,ai,AI   # AI 为你的代理组名
```

### sing-box

```json
{
  "route": {
    "rule_set": [
      {
        "type": "remote",
        "tag": "ai",
        "format": "source",
        "url": "https://raw.githubusercontent.com/<你的用户名>/ai-ruleset/main/sing-box/ai.json"
      }
    ],
    "rules": [{ "rule_set": "ai", "outbound": "proxy" }]
  }
}
```

### Surge

```ini
[Rule]
RULE-SET,https://raw.githubusercontent.com/<你的用户名>/ai-ruleset/main/surge/ai.list,AI
```

### DNS 转发

- **dnsmasq**：把 `dns/dnsmasq.conf` 放进配置目录，`1.1.1.1` 改成你的上游 DNS。
- **smartdns**：先定义名为 `ai` 的 server 组，再 include `dns/smartdns.conf`。
- **mosdns**：参考 `dns/mosdns.yaml`，域名集直接引用 `domains.txt`。
- **AdGuard Home**：把 `dns/adguard.txt` 内容粘到「上游 DNS 服务器」，`1.1.1.1` 改成你的上游。

## 覆盖服务清单（手动分类部分）

- 01.AI / 零一万物：01.ai, lingyiwanwu.com
- AI21 Labs：ai21.com
- Adobe Firefly：firefly.adobe.com, adobe.com
- Aider：aider.chat
- Amazon Bedrock / Nova：bedrock.amazonaws.com, nova.amazon.com
- Anthropic / Claude：anthropic.com, claude.ai, claude.com, claudeusercontent.com, claude.site, clau.de
- Anyscale / Ray：anyscale.com
- Apple Intelligence：gspe1-ssl.ls.apple.com
- Arc / Dia (The Browser Company)：arc.net, diabrowser.com
- AssemblyAI：assemblyai.com
- Augment Code：augmentcode.com
- Baseten：baseten.co
- Black Forest Labs：bfl.ai, blackforestlabs.ai
- Blackbox AI：blackbox.ai
- Bolt / StackBlitz：bolt.new, stackblitz.com
- Canva AI：canva.com, canva.cn
- Cartesia：cartesia.ai
- Cerebras：cerebras.ai, cerebras.net
- Character.AI：character.ai
- ChatGPT 其他域名：openaiapi-site.azureedge.net
- Claude 其他域名：bridge.claudeusercontent.com
- Cloudflare AI Gateway：gateway.ai.cloudflare.com
- CodeBuddy / 腾讯云：codebuddy.cn
- Cohere：cohere.com, cohere.ai
- ComfyUI / Comfy Cloud：comfy.org, comfyui.com, comfy.icu
- Continue：continue.dev
- Cursor：cursor.com, cursor.sh
- D-ID：d-id.com
- DeepL：deepl.com
- DeepSeek：deepseek.com, deepseek.ai
- Deepgram：deepgram.com
- Descript：descript.com
- Devin / Cognition：devin.ai, cognition.ai
- Dify：dify.ai
- ElevenLabs：elevenlabs.io
- Exa：exa.ai
- Factory AI：factory.ai
- Fal.ai：fal.ai, fal.media
- Firecrawl：firecrawl.dev
- Fireflies.ai：fireflies.ai
- Fireworks AI：fireworks.ai
- Flowith：flowith.io
- Freepik AI：freepik.com
- Genspark：genspark.ai
- GitHub Copilot：githubcopilot.com, copilot.github.com
- Google AI 其他 API：aisandbox-pa.googleapis.com, robinfrontend-pa.googleapis.com, geller-pa.googleapis.com, proactivebackend-pa.googleapis.com, cloudcode-pa.googleapis.com, alkalicore-pa.clients6.google.com, aida.googleapis.com, daily-cloudcode-pa.googleapis.com, aicode.googleapis.com, antigravity-unleash.goog
- Google Gemini / AI Studio / DeepMind / NotebookLM：gemini.google.com, gemini.google, bard.google.com, ai.google.dev, aistudio.google.com, makersuite.google.com, generativelanguage.googleapis.com, deepmind.com, deepmind.google, notebooklm.google, notebooklm.google.com, generativeai.google, g.ai, jules.google.com, antigravity.google, labs.google, flow.google, veo.google
- Grammarly：grammarly.com
- Groq：groq.com
- HeyGen：heygen.com
- Higgsfield：higgsfield.ai
- Hugging Face：huggingface.co, hf.co, hf.space
- Hunyuan3D / 混元3D：3d.hunyuan.tencent.com
- Ideogram：ideogram.ai
- Jasper / Clipdrop：jasper.ai, clipdrop.co
- JetBrains AI：jetbrains.ai
- Kimi / Moonshot：kimi.com, kimi.ai, moonshot.cn, moonshot.ai
- Kiro (AWS)：kiro.dev
- Kling / 可灵：klingai.com, kling.kuaishou.com
- Krea AI：krea.ai
- LangChain / LangSmith：langchain.com, smith.langchain.com
- Leonardo AI：leonardo.ai
- LiblibAI：liblib.art, liblibai.com
- Lovable：lovable.dev, lovable.app
- Luma AI：lumalabs.ai, luma.ai
- Magnific AI：magnific.ai
- Manus：manus.im, manus.ai
- MarsCode / 豆包 MarsCode：marscode.com
- Meshy：meshy.ai
- Meta AI：meta.ai
- Microsoft Copilot / Azure AI：copilot.microsoft.com, copilot.com, bing.com, edgeservices.bing.com, sydney.bing.com, azure.com, openai.azure.com, cognitiveservices.azure.com
- Midjourney：midjourney.com
- MiniMax / Hailuo 海螺：minimaxi.com, minimax.io, hailuoai.com, hailuoai.video, minimax.chat
- Mistral AI：mistral.ai, mistral.com
- Modal：modal.com
- NVIDIA NIM / Build：build.nvidia.com, integrate.api.nvidia.com
- Notion AI：notion.so, notion.com
- OpenAI / ChatGPT / Sora：openai.com, chatgpt.com, oaistatic.com, oaiusercontent.com, sora.com, chatgpt.site, chat.com, ai.com
- OpenArt：openart.ai
- OpenCode：opencode.ai
- OpenRouter：openrouter.ai
- Otter.ai：otter.ai
- Perplexity：perplexity.ai, perplexity.com
- Phind：phind.com
- Pika：pika.art
- Pinecone：pinecone.io
- PixVerse：pixverse.ai
- PlayHT：play.ht, playai.com
- Poe：poe.com
- Qodo：qodo.ai
- Qwen / 通义千问 / 通义万相：qwen.ai, qwenlm.ai, tongyi.aliyun.com, dashscope.aliyuncs.com, wanxiang.aliyun.com, bailian.aliyun.com
- Recraft：recraft.ai
- Reflection AI：reflection.ai
- Replicate：replicate.com, replicate.delivery
- Replit AI：replit.com, replit.dev
- Runway：runwayml.com, runway.com
- Safe Superintelligence (SSI)：ssi.inc
- Sakana AI：sakana.ai
- SambaNova：sambanova.ai
- SenseNova / 商汤日日新：sensenova.cn, sensetime.com
- Skywork / 天工：tiangong.cn, skywork.ai
- Sourcegraph Cody：sourcegraph.com
- Stability AI / Stable Diffusion：stability.ai, dreamstudio.ai, stableaudio.com
- Suno：suno.com, suno.ai
- Synthesia：synthesia.io
- Tabnine：tabnine.com
- Tavily：tavily.com
- Thinking Machines Lab：thinkingmachines.ai
- Together AI：together.ai, together.xyz
- Topaz Labs：topazlabs.com
- Trae：trae.ai, trae.com.cn
- Tripo AI：tripo3d.ai
- Udio：udio.com
- Vidu：vidu.com, vidu.studio
- Wan / 万相国际版：wan.video
- Weaviate：weaviate.io
- Weights & Biases：wandb.ai
- Windsurf / Codeium：windsurf.com, codeium.com
- Windsurf 其他 / Exafunction：exafunction.com
- World Labs：worldlabs.ai
- You.com：you.com
- Zed AI：zed.dev
- Zencoder：zencoder.ai
- v0 / Vercel AI：v0.dev, v0.app, vercel.ai, ai-sdk.dev
- v0 其他 / AI Gateway Vercel：ai-gateway.vercel.sh
- xAI / Grok：x.ai, grok.com
- xAI 其他 / GroqCloud：console.groq.com
- 夸克 AI：quark.cn
- 文心一言 / 百度 AI：yiyan.baidu.com, wenxin.baidu.com, qianfan.baidubce.com, aistudio.baidu.com
- 智谱 / GLM / ChatGLM：zhipuai.cn, bigmodel.cn, chatglm.cn, z.ai
- 百川智能 Baichuan：baichuan-ai.com
- 秘塔 AI 搜索：metaso.cn
- 纳米 AI / 360：n.cn
- 腾讯混元 / 元宝：hunyuan.tencent.com, yuanbao.tencent.com
- 讯飞星火：xinghuo.xfyun.cn, xfyun.cn
- 豆包 / 字节跳动 / 即梦 / Coze：doubao.com, volcengine.com, jimeng.jianying.com, coze.com, coze.cn, cici.com
- 通义灵码：lingma.aliyun.com
- 阶跃星辰 StepFun：stepfun.com, stepfun.ai

另合并上游列表补充的域名见 `domains.txt`。

## 数据来源与致谢

- [SukkaW/Surge](https://github.com/SukkaW/Surge) `Source/non_ip/ai.conf`
- [MetaCubeX/meta-rules-dat](https://github.com/MetaCubeX/meta-rules-dat) geosite category-ai-!cn / openai / anthropic / google-gemini 等
- [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script) OpenAI / Claude / Gemini / Copilot 等 list
- 手动补全主流 AI 服务官方域名

重新生成：`python3 build.py`
