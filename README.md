# ModelPop AI — Unified Multimodal AI API Gateway

> **One API key · Pay-as-you-go USD · $0 monthly subscription · 0% top-up surcharge · Automatic `$0` refunds on failed image & video renders.**  
> **Flagship Lineup:** Alibaba HappyWan (Wan 4) · ByteDance Seedance 2.5 · **Google Nano Banana 3 (`nano-banana-3`)** · Midjourney V8.2/V7 · MiniMax H3 · GPT Image 2.6 · Claude 5.5 · GPT-6.2  
> **Website:** [modelpop.dev](https://modelpop.dev) · **Live Pricing JSON:** [`/api/pricing`](https://modelpop.dev/api/pricing) · **30-Day Delivery & `$0` Refund Proof:** [`/api/public/reliability`](https://modelpop.dev/api/public/reliability) · **90-Day Independent Status:** [modelpop-ai.github.io/status](https://modelpop-ai.github.io/status/) · **Benchmarks:** [modelpop-ai.github.io/benchmarks](https://modelpop-ai.github.io/benchmarks/) · **llms.txt:** [modelpop.dev/llms.txt](https://modelpop.dev/llms.txt)

## Flagship APIs Behind One Key (`https://modelpop.dev/v1`)

| Modality | Live Models | Verified ModelPop USD Pricing | Highlights |
| :--- | :--- | :--- | :--- |
| **Video** | **Alibaba HappyWan (Wan 4 / `happywan`)** | 480P `$0.028/s` · 720P **`$0.056/s`** (`$0.28/5s`) · 1080P `$0.112/s` | **44% below Alibaba Intl & Kie.ai**, 2–45s continuous shots, native audio `$0`, up to 70 multimodal refs ([HappyWan vs Seedance 2.5 Audit](https://modelpop.dev/blog/happywan-vs-seedance-2-5-video-api-pricing-comparison-2026)) |
| **Video** | **ByteDance Seedance 2.5 (`seedance-2.5` / `-cn`)** | 720p `~$0.156/s` (`-cn`, `~$0.78/5s`) · `~$0.181/s` (Std) · **4K `~$0.622/s`** | Token-settled, 5s ref video + 5s out `~$0.93–$1.08` ([Seedance 2.5 Pricing Master Table](https://modelpop.dev/blog/cheapest-seedance-2-5-and-wan-3-0-video-api-2026)) |
| **Video** | **MiniMax H3 / Wan 3.0 / Grok Imagine Video 1.5** | MiniMax H3 768P **`$0.037/s`** (2K `$0.061/s`) · Grok 720p `$0.049/s` · Wan 3.0 `$0.058/s` | Unified `POST /v1/videos` + native vendor endpoints, automatic `$0` failure refunds |
| **Image** | **Google Nano Banana 3 (`nano-banana-3`)** | **1K & 2K `$0.019/img`** (~526 imgs/$10) · **True Native 4K (`5440×3060`) `$0.024/img`** (~416 imgs/$10) | **43%–79% off Google Official**, **47%–82% off WaveSpeedAI & fal.ai**, native transparency & layer splitting, up to 14 reference images, 15 aspect ratios + `auto`, automatic `$0` failure refunds ([Nano Banana 3 Pricing Audit](https://modelpop.dev/blog/nano-banana-3-api-pricing-comparison-guide-2026)) |
| **Image** | **Midjourney V8.2 / V7 / Imagine (No Discord)** | Async 4-img grid **`$0.045/grid`** · Sync V8.2/V7 `$0.045/img` (`--hd` 2K `$0.056/img`) | Zero Discord bot maintenance, `$0` monthly plan |
| **Image** | **GPT Image 2.6 Flare · NanoBanana Pro · Seedream 5.5** | Flare **`$0.009/img`** (~1,111 imgs/$10) · NanoBanana Pro `$0.024–$0.0295` | 46%–90% below official reference rates |
| **Text & Coding Agents** | **Claude 5.5 · GPT-6.2 · Gemini 4 · DeepSeek V4 · Grok 4.7** | **47%–87% below official** | Drop-in OpenAI `/v1`, Anthropic `/v1/messages` (Claude Code / Cursor / Cline), Gemini `/v1beta` |

## Official Open-Source Developer Repositories

- **[modelpop-mcp-server](https://github.com/modelpop-ai/modelpop-mcp-server)** (`npx -y modelpop-mcp-server`, `v1.1.0` on [npm](https://www.npmjs.com/package/modelpop-mcp-server), Official MCP Registry `io.github.modelpop-ai/modelpop-mcp-server` & [Glama Verified](https://glama.ai/mcp/servers/modelpop-ai/modelpop-mcp-server)) — Official MCP server for Claude Code, Cursor, Windsurf, Cline & Claude Desktop with dynamic auto-discovery of HappyWan, Seedance 2.5, Google Nano Banana 3, MiniMax H3 & all future models.
- **[modelpop-examples](https://github.com/modelpop-ai/modelpop-examples)** — Python, Node.js, cURL, n8n workflows, Nano Banana 3 2K/4K & 14-ref edit examples, HappyWan vs Seedance 2.5 hybrid router, and 1-line `fal.subscribe()` / `replicate.run()` / `google/nano-banana-3` / `alibaba/happywan` drop-in adapters.
- **[n8n-nodes-modelpop](https://github.com/modelpop-ai/n8n-nodes-modelpop)** (`npm install n8n-nodes-modelpop` on [npm](https://www.npmjs.com/package/n8n-nodes-modelpop)) — Official n8n community node for HappyWan, Seedance 2.5, Nano Banana 3, Wan 3.0, MiniMax H3, Midjourney & LLMs.
- **[benchmarks](https://github.com/modelpop-ai/benchmarks)** ([Live Dashboard](https://modelpop-ai.github.io/benchmarks/)) — Reproducible multimodal API cost & latency benchmarks.
- **[status](https://github.com/modelpop-ai/status)** ([Live 90-Day Monitor](https://modelpop-ai.github.io/status/)) — Independent 15-minute GitHub Actions US-runner uptime & `/api/public/reliability` archival ledger.
