# ModelPop AI (ModelPopAI) — Unified Multimodal AI API Gateway

[![ModelPop AI - One API for Seedance 2.6 4K, Kling 4.5 & 50+ AI models | Product Hunt](https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1369332&theme=light)](https://www.producthunt.com/products/modelpop-ai?embed=true&utm_source=badge-featured&utm_medium=badge&utm_campaign=badge-modelpop-ai)

> **One API key · Pay-as-you-go USD (`$5` min) · `$0/mo` subscription · `0%` top-up fee · Native `Idempotency-Key` (24h `$0` retry replay) · Automatic `$0` refunds on failed media tasks.**  
> **Official Website:** [ModelPop AI](https://modelpop.dev/) · **Web AI Studio (Live Browser Generator):** [modelpop.dev/studio](https://modelpop.dev/studio) · **Live Pricing JSON (58 Models · 12 Providers):** [`/api/pricing`](https://modelpop.dev/api/pricing) · **Cost Calculator:** [`/calculator`](https://modelpop.dev/calculator) · **30-Day Delivery & `$0` Refund Proof:** [`/api/public/reliability`](https://modelpop.dev/api/public/reliability) · **90-Day Independent Status:** [modelpop-ai.github.io/status](https://modelpop-ai.github.io/status/) · **Daily Benchmarks:** [modelpop-ai.github.io/benchmarks](https://modelpop-ai.github.io/benchmarks/) · **Hugging Face Collection:** [huggingface.co/collections/modelpop-ai](https://huggingface.co/collections/modelpop-ai/modelpop-ai-multimodal-ai-api-pricing-and-benchmarks) · **Product Hunt:** [producthunt.com/products/modelpop-ai](https://www.producthunt.com/products/modelpop-ai) · **llms.txt:** [`/llms.txt`](https://modelpop.dev/llms.txt)

---

## Flagship APIs Behind One Key (`https://modelpop.dev/v1`)

| Modality | Flagship Models | Verified ModelPop USD Pricing | Highlights & Scope |
| :--- | :--- | :--- | :--- |
| **Video (2-Tier Breakout)** | **Meta Muse Video 2.0 (`muse-video-2`)** | Flat native 720P **`$0.032/s`** (`$0.16/5s` · `~62` clips/`$10`) | **60% below Meta official (`$0.08/s`) · 20% below fal.ai (`$0.04/s`)**, **2-tier cross-site redundancy**, `4–30s` integer, toggleable native audio (`generate_audio`), up to **20 imgs / 5 videos / 5 audios at `$0` extra surcharge** · [Meta Provider Hub](https://modelpop.dev/providers/meta) |
| **Video (4K & Omni-Ref)** | **ByteDance Seedance 2.6 (`seedance-2.6` / `seedance-2.6-flash`)** | `2.6`: 720p **`$0.189/s`** · 1080p **`$0.429/s`** · Native 4K **`$0.719/s`** *(w/ ref video flat `$0.319/$0.699/$1.29/s`)* · `Flash`: `$0.119/$0.269/s` | **25%–33% below BytePlus official**, **3-tier cross-site redundancy** (`~2.5–3 min` pure T2V lane; `~5–15 min` 4K/Omni-Ref), `4–30s` integer, native stereo audio, up to 30 imgs / 10 videos / 10 audios (`$0` audio fee) · [Pricing Audit](https://modelpop.dev/blog/seedance-2-6-vs-kling-4-5-api-pricing-guide-2026) |
| **Video (45s 1080P)** | **Kling 4.5 Preview (`kling-4.5-preview`)** | Flat native 1080P **`$0.149/s`** (`$0.745/5s` · `$6.705/45s`) | **24% off official/fal promo (`$0.197/s`) · 39% off list (`$0.246/s`)**, **2-tier cross-site redundancy**, `4–45s` continuous shots, native stereo audio, start/end frames |
| **Video (Fast Multi-Tier)** | **Sand AI Magi-2 · Alibaba HappyWan (Wan 4) · MiniMax H3 · Seedance 2.5 · Grok 1.5** | `magi-2`: **`$0.072/s`** (1080P stereo) · `happywan`: **`$0.028/$0.056/$0.112/s`** (`4–45s`, up to 50 ref imgs / 70 total assets) · `MiniMax-H3`: **`$0.037/$0.049/$0.061/s`** (`4–15s`, 9 free ref imgs; `4K` & ref video via `H3-Max`) · `seedance-2.5-cn` native 4K `~$0.622/s` · `grok-imagine-video-1.5`: `$0.029/$0.049/s` | Unified `POST /v1/videos` + native endpoints, multi-tier redundancy, 100% true native resolution (zero upscaling), automatic `$0` failure refunds |
| **Image (Native 4K)** | **Google Nano Banana 3 (`nano-banana-3`) · GPT Image 2.6 (`flare`/`sunburst`) · Seedream 5.5** | `nano-banana-3`: 1K/2K **`$0.019`** · Native 4K **`$0.024`** (14 ref edits) · `gpt-image-2.6-flare`: **`$0.011`** (1K/2K) / **`$0.015`** (4K) · `Seedream5.5`: `$0.017/$0.029` (1K–2K) | **43%–90% below official list rates**, `/v1/images/generations` & `/v1/images/edits`, automatic `$0` failure refunds |
| **Image (No Discord · NEW V9)** | **Midjourney V9 (`midjourney-imagine-v9`) · V8.2 / V7 / Async Grid** | **V9 Sync (4 pre-split PNGs/call)**: **`$0.049/img × 4 = $0.196/call`** 1K (`--thinking` & `--q 2` `$0` extra) · **`$0.075/img × 4 = $0.300/call`** native 2K `--hd` · Async grid **`$0.045/grid`** (`47%` below `$0.085` proxies) · Sync V8.2 `$0.18/$0.224` | Standard REST API (`POST /v1/images/generations`), up to 4 ref images supported on V9/V8.2, zero Discord account or monthly seat fees · [Midjourney Hub](https://modelpop.dev/providers/midjourney) |
| **Text & Coding Agents** | **Claude Fable 5.2 · Claude Opus 5.6 & Sonnet 5.6 · GPT-6.3 Astra · Claude 5.5 · Gemini 4 · DeepSeek V4 · Grok 4.7** | `claude-fable-5-2`: **`$2.48 / $12.40`** (`$0.062` cache — **-69%**) · `claude-opus-5-6`: **`$1.25 / $6.25`** (`$0.0625` cache — **-69%**) · `claude-sonnet-5-6`: **`$0.62 / $3.10`** (`$0.031` cache — **-69%**, zero-400 `between_tools` migration) · `gpt-6.3-astra`: **`$1.80 / $9.00`** (`$0.09` cache, flat 1.05M — **-77.5%**) | Drop-in OpenAI `/v1/chat/completions` & `/v1/responses`, native Anthropic `/v1/messages` (1M ctx / 128K out / adaptive thinking for Claude Code / Cursor / Cline), Gemini `/v1beta` |

---

## 1-Command Developer Integrations

```bash
# 1. Hosted Zero-Install Remote Streamable HTTP MCP (mcptry 100/100, #1 Design & Creative)
claude mcp add --transport http modelpop https://modelpop.dev/mcp \
  --header "Authorization: Bearer $MODELPOP_API_KEY"

# 2. Local Stdio MCP Server (v1.1.14 · Claude Code, Cursor, Windsurf, Cline, Claude Desktop)
npx -y modelpop-mcp-server

# 3. Official Agent Skills (v1.2.3 · skills-hub.ai Security Grade A 100/100)
npx skills add modelpop-ai/skills
npx @skills-hub-ai/cli install modelpop-api
```

- **ComfyUI Manager (Official 1-Click Install):** Search **`ModelPop AI Multimodal API Nodes`** (`comfyui-modelpop`, `v1.0.4`) directly inside ComfyUI Manager — includes full `muse-video-2` + drag-and-drop JSON workflows for Seedance 2.6 4K, Kling 4.5 45s, Magi-2 & HappyWan.
- **n8n Community Node (`v1.0.9` on npm):** Install `n8n-nodes-modelpop` in n8n Settings → Community Nodes (supports Meta Muse Video 2.0, Seedance 2.6, Kling 4.5, Magi-2, HappyWan 4–45s, multipart `/v1/images/edits`, Midjourney V9 4-PNG, 21-min async polling & `Idempotency-Key`).
- **Dify Marketplace Plugin (`v0.1.2` LIVE on [Dify Marketplace](https://marketplace.dify.ai/plugin/modelpop/modelpop_media) · `v0.1.4` PR [#4658](https://github.com/langgenius/dify-plugins/pull/4658)):** Open-source MIT Dify tool plugin ([`dify-plugin-modelpop`](https://github.com/modelpop-ai/dify-plugin-modelpop), PRs [#4588](https://github.com/langgenius/dify-plugins/pull/4588), [#4607](https://github.com/langgenius/dify-plugins/pull/4607) & [#4635](https://github.com/langgenius/dify-plugins/pull/4635) merged) for live USD catalog discovery, image generation/editing (with native Dify file uploads), and async video generation + polling.

---

## Official Open-Source Repositories

### Core Integrations, Benchmarks & Monitoring
- **[modelpop-mcp-server](https://github.com/modelpop-ai/modelpop-mcp-server)** (`v1.1.14` on [npm](https://www.npmjs.com/package/modelpop-mcp-server) · Official MCP Registry · [Glama Verified](https://glama.ai/mcp/servers/modelpop-ai/modelpop-mcp-server) · [**mcptry `100/100`, `#1` in Design & Creative**](https://mcptry.com/servers/io.github.modelpop-ai/modelpop-mcp-server)) — Remote HTTP & Stdio MCP server with live catalog discovery and Meta Muse Video 2.0 / video / image / Midjourney tools.
- **[comfyui-modelpop](https://github.com/modelpop-ai/comfyui-modelpop)** (`v1.0.4` · **Officially Registered in ComfyUI Manager**) — Custom ComfyUI nodes & drag-and-drop JSON workflows for Meta Muse Video 2.0, Seedance 2.6, Kling 4.5, Magi-2, MiniMax H3, HappyWan, Nano Banana 3 & Midjourney.
- **[n8n-nodes-modelpop](https://github.com/modelpop-ai/n8n-nodes-modelpop)** (`v1.0.9` on [npm](https://www.npmjs.com/package/n8n-nodes-modelpop)) — Official n8n community node & workflow templates for automated AI video, image, and LLM pipelines.
- **[dify-plugin-modelpop](https://github.com/modelpop-ai/dify-plugin-modelpop)** (`v0.1.4` · **LIVE on [Dify Marketplace](https://marketplace.dify.ai/plugin/modelpop/modelpop_media)**) — Official Dify tool plugin for live `/api/pricing` discovery, multi-model image generation/editing, and async video generation with `Idempotency-Key`.
- **[skills](https://github.com/modelpop-ai/skills)** (`v1.2.3` · `npx skills add modelpop-ai/skills` · [**skills-hub.ai Security Grade A `100/100`**](https://skills-hub.ai/skills/modelpop-api)) — Official Agent Skills for Claude Code, Cursor, Codex, OpenClaw & Antigravity.
- **[benchmarks](https://github.com/modelpop-ai/benchmarks)** ([GitHub Pages](https://modelpop-ai.github.io/benchmarks/) · [Hugging Face Collection](https://huggingface.co/collections/modelpop-ai/modelpop-ai-multimodal-ai-api-pricing-and-benchmarks) · [HF Space](https://huggingface.co/spaces/modelpop-ai/multimodal-ai-api-pricing-2026) · [HF Dataset](https://huggingface.co/datasets/modelpop-ai/multimodal-ai-api-pricing-2026)) — Daily GitHub-Actions-synced live pricing tracker comparing ModelPop AI vs OpenRouter & official vendor rates.
- **[modelpop-examples](https://github.com/modelpop-ai/modelpop-examples)** — Python, Node.js, cURL quickstarts & 1-line `fal.subscribe()` / `replicate.run()` drop-in adapters (incl. Meta Muse Video 2.0).
- **[status](https://github.com/modelpop-ai/status)** ([90-Day Dashboard](https://modelpop-ai.github.io/status/)) — Independent 15-minute GitHub Actions US-runner uptime & `/api/public/reliability` archival ledger.

### Standalone Zero-Dependency MIT SDKs (9 Python + Node.js CLIs)
- **[claude-opus-5-6-api](https://github.com/modelpop-ai/claude-opus-5-6-api)** — Anthropic Claude Opus 5.6 (`$1.25/$6.25` per 1M, `$0.0625` cache, `-69%`, 1M ctx, 128K out, adaptive thinking & automatic `claude-opus-5-5` fallback).
- **[gpt-6-3-astra-api](https://github.com/modelpop-ai/gpt-6-3-astra-api)** — OpenAI GPT-6.3 Astra (`$1.80/$9.00` per 1M, `$0.09` cache, `-77.5%`, flat across 1.05M context, `/v1/chat/completions` & `/v1/responses`).
- **[seedance-2-6-api](https://github.com/modelpop-ai/seedance-2-6-api)** — ByteDance Seedance 2.6 & 2.6-Flash (Native 4K + full Omni-Reference `video_urls`/`audio_urls`, 3-tier redundancy).
- **[kling-4-5-api](https://github.com/modelpop-ai/kling-4-5-api)** — Kling 4.5 Preview (`1080P`, 4–45s continuous shots + stereo audio, 2-tier redundancy).
- **[magi-2-api](https://github.com/modelpop-ai/magi-2-api)** — Sand AI Magi-2 (`1080P` native audio-video, up to 10 images / 5 videos / 5 audios).
- **[happywan-api](https://github.com/modelpop-ai/happywan-api)** — Alibaba HappyWan / Wan 4 (`4–45s`, `$0.028–$0.112/s`, native audio included).
- **[minimax-h3-api](https://github.com/modelpop-ai/minimax-h3-api)** — MiniMax-H3 (`$0.037–$0.061/s`, **9 free reference images**, `4–15s`) & H3-Max (`4K $0.144/s`, `4–30s`, ref video per input second).
- **[midjourney-rest-api](https://github.com/modelpop-ai/midjourney-rest-api)** — Midjourney **V9 (`$0.049/img × 4 = $0.196/call` 1K incl. `--thinking` · `$0.075/img × 4 = $0.300/call` 2K `--hd`)**, V8.2, V7 & Async Grid over standard REST (no Discord).
- **[nano-banana-3-api](https://github.com/modelpop-ai/nano-banana-3-api)** — Google Nano Banana 3 (`$0.019` 1K/2K · `$0.024` 4K + 14-reference image editing).

---

## Prompt Hubs, Privacy & Honest Boundaries
- **110 Copy-Ready Multimodal Prompts & 13 Production API Spec Hubs** (Markdown-ready via `Accept: text/markdown`, incl. [`seedance-2.6`](https://modelpop.dev/prompts/model/seedance-2.6) & [`kling-4.5`](https://modelpop.dev/prompts/model/kling-4.5)): [modelpop.dev/prompts](https://modelpop.dev/prompts)
- **Billing & Refund Policy:** Prepaid USD packs (`$5 / $20 / $50 / $100`, Visa/Mastercard/AMEX/JCB/Apple Pay/Google Pay/Alipay/WeChat Pay + global & local wallets via Waffo Pancake MoR). Failed media tasks auto-refund to `$0`; consumed API credits are strictly non-refundable, while remaining unused prepaid balance is refundable within 14 calendar days ([Refund Policy](https://modelpop.dev/refund-policy)). No gateway media archiving or model training; optional Enterprise ZDR routing & formal DPA (`hi@modelpop.dev`).
- **Disambiguation:** [modelpop.dev](https://modelpop.dev/) (ModelPop AI) is an independent unified AI API gateway and is not affiliated with Makvona ModelPop (paint markers), ModeLoop, ModelPort, or ModelAPI.
