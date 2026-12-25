# Best Free LLM APIs - awesome-free-llm-apis 🧠

> A curated list of 56 permanently free LLM APIs - with rate limits, OpenAI SDK compatibility, available SDKs, speed tiers, and free model lists. No trial credits. No time-limited promos. No credit card required. Built for developers building AI apps on a free tier, with entries verified against official provider documentation.

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
![Updated](https://img.shields.io/badge/updated-December%202026-brightgreen)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-blue)
![License: CC0](https://img.shields.io/badge/license-CC0-lightgrey)
![Providers](https://img.shields.io/badge/providers-56-orange)

**Keywords:** `free LLM API` · `free AI API` · `OpenAI compatible API` · `free GPT API` · `free Llama API` · `free inference API` · `LLM API key` · `no credit card AI API` · `free tier AI` · `open source LLM hosting`

---

## Why This List - The Most Detailed Free LLM API Directory

Most "free LLM API" lists give you a name and a link. This one gives you everything you need to decide *before* you sign up — so you're not hunting across dozens of different docs pages to compare rate limits, SDK support, and OpenAI compatibility:

| Column | What it means |
|---|---|
| **Free Models** | Models available on the permanent free tier |
| **Rate Limits** | RPM (requests/min) and RPD (requests/day) |
| **OpenAI Compat** | Can you use the OpenAI Python/JS SDK by just swapping `base_url`? |
| **SDKs** | Official client libraries available |
| **Speed Tier** | 🟢 Fast / 🟡 Medium / 🔴 Slow (see legend below) |

---

## Contents

- [Provider APIs](#provider-apis) — companies that train or fine-tune their own models
  - includes Google Gemini, Mistral AI, Cohere, Zhipu AI, Merkium, Inola, OpenTyphoon
- [Inference Providers](#inference-providers) — third-party platforms hosting open-weight models
  - includes Groq, AnyAPI, Cerebras, OpenRouter, GitHub Models, NVIDIA NIM, Hugging Face, Cloudflare, CLōD, Kluster AI, LLM7.io, OpenClaw AI, Pollinations AI, CrowLLM, UnoRouter, Api.Airforce, Requesty, Runcrate, NovAI, cheapllm.shop, Synap, Munito AI, Kado, Kilo AI Gateway, Plugsky, BlockRun, OVHcloud AI Endpoints, AI Horde, aichat.fyi, FreeInference, Mixlayer, Token Harbor, Vaaya, GrexLabs, Malibu, LLMTR, OriginCoder, SambaNova Cloud, Kitani, BazaarLink, OrcaRouter, Zro, KiosAPI, Routeway, Inpherio, Gonka Broker, dl.new, AetherComputee, MegaNova AI, FLOPMesh
  - [Speed Tier Legend](#speed-tier-legend)
  - [Quick Comparison Table](#quick-comparison-table)
  - [Code Snippets](#code-snippets)
  - [Contributing](#contributing)

  ---

  ## Provider APIs — First-Party Free LLM APIs

  APIs run by the companies that train or fine-tune the models themselves. These are **official free AI APIs** directly from the model creators.

  ---

  ### [Google Gemini](https://aistudio.google.com/app/apikey) 🇺🇸

  > Google's flagship model family. The free tier via AI Studio is among the most generous of any first-party provider.

  | Detail | Info |
  |---|---|
  | **Free Models** | Gemini 2.5 Pro, Gemini 2.0 Flash, Gemini 1.5 Flash, Gemini 1.5 Flash-8B, Gemini 1.0 Pro |
  | **Rate Limits** | 15 RPM / 1,500 RPD (Flash) · 2 RPM / 50 RPD (2.5 Pro) |
  | **OpenAI Compat** | ✅ Yes — `https://generativelanguage.googleapis.com/v1beta/openai/` |
  | **SDKs** | Python (`google-generativeai`), JS/TS, REST, Go, Swift, Dart |
  | **Speed Tier** | 🟢 Fast (Flash) · 🟡 Medium (Pro) |

  > ⚠️ Free tier not available in the EU, UK, or Switzerland. [Check available regions →](https://ai.google.dev/gemini-api/docs/available-regions)

  ---

  ### [Mistral AI](https://console.mistral.ai/api-keys) 🇪🇺

  > European flagship. Apache 2.0 licensed models — free to use and self-host. One of the best free tiers for token volume.

  | Detail | Info |
  |---|---|
  | **Free Models** | Mistral Small 3.1, Mistral Large 3, Ministral 8B, Codestral Mamba, Mistral Embed |
  | **Rate Limits** | 1 req/sec · 1B tokens/month |
  | **OpenAI Compat** | ✅ Yes — `https://api.mistral.ai/v1` |
  | **SDKs** | Python (`mistralai`), JS/TS (`@mistralai/mistralai`), REST |
  | **Speed Tier** | 🟡 Medium |

  ---

  ### [Cohere](https://dashboard.cohere.com/api-keys) 🇺🇸

  > Specializes in enterprise NLP. Strong free tier for RAG and embedding use cases.

  | Detail | Info |
  |---|---|
  | **Free Models** | Command A, Command R+, Command R, Aya Expanse 32B, Aya Expanse 8B + 5 more |
  | **Rate Limits** | 20 RPM · 1,000 req/month |
  | **OpenAI Compat** | ⚠️ Partial — native SDK preferred (`cohere-python`) |
  | **SDKs** | Python (`cohere`), JS/TS (`cohere-ai`), Go, Java, REST |
  | **Speed Tier** | 🟡 Medium |

  ---

  ### [Zhipu AI](https://open.bigmodel.cn/usercenter/apikeys) 🇨🇳

  > Chinese AI lab. Flash models are genuinely free with no published cap — good for experimentation.

  | Detail | Info |
  |---|---|
  | **Free Models** | GLM-4.7-Flash, GLM-4.5-Flash, GLM-4.6V-Flash (vision) |
  | **Rate Limits** | Undocumented |
  | **OpenAI Compat** | ✅ Yes — `https://open.bigmodel.cn/api/paas/v4/` |
  | **SDKs** | Python (`zhipuai`), REST |
  | **Speed Tier** | 🟡 Medium |

  ---

### [Merkium](https://www.merkium.nl) 🇳🇱

> Independent AI lab in the Netherlands running its own models, with a free OpenAI-compatible API and no credit card required.

| Detail | Info |
|---|---|
| **Free Models** | ganymede-1.1, pluto-1.2-flash, pluto-1.2-pro, ceres-1.0 + more |
| **Rate Limits** | 30 RPM per key · daily quota Undocumented ([pricing](https://www.merkium.nl/pricing)) |
| **OpenAI Compat** | ✅ Yes - `https://chat.merkium.nl/api/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

---

### [Inola](https://console.inola.ai/api-keys) 🇱🇺

> Specialized AI models through one API, each trained for a task and returning structured outputs (answer probabilities) instead of free text; free plan without a card.

| Detail | Info |
|---|---|
| **Free Models** | decider-mini (decision model) |
| **Rate Limits** | RPM Undocumented · about 25,000 documents/month across all models, assuming 1,000-token documents; actual capacity depends on the model ([pricing](https://inola.ai/#pricing)) |
| **OpenAI Compat** | ❌ No - own REST API at `https://api.inola.ai/v1` |
| **SDKs** | REST |
| **Speed Tier** | 🟡 Medium (default, not measured; no generated tokens, one forward pass per answer) |

---
  
### [OpenTyphoon](https://opentyphoon.ai) 🇹🇭

> Thai-first models from SCB 10X, free to use as a research showcase with a generous rate limit and no credit card, and usage data is collected to improve the models. Verified 12 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | typhoon-v2.5-30b-a3b-instruct (128K), typhoon-v2.1-12b-instruct (56K), plus Typhoon OCR and ASR |
| **Rate Limits** | 5 req/sec, 200 RPM per text model, no daily cap published ([docs](https://docs.opentyphoon.ai/)) |
| **OpenAI Compat** | ✅ Yes - `https://api.opentyphoon.ai/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

---
## Inference Providers — Free Third-Party LLM Hosting

  Third-party platforms hosting open-weight models from various sources (Meta, Mistral, DeepSeek, etc.). These are **free AI inference APIs** — no need to self-host.

  ---

  ### [Groq](https://console.groq.com/keys) 🇺🇸

  > Runs on custom LPUs (Language Processing Units). The [OpenAI-compatible endpoint](https://console.groq.com/docs/openai) supports the Python and JavaScript clients.

  | Detail | Info |
  |---|---|
  | **Free Models** | GPT-OSS 120B, GPT-OSS 20B, Qwen3.8 27B |
  | **Rate Limits** | GPT-OSS 120B: 10 RPM · 100 RPD · 8,000 TPM · 200,000 tokens/day ([free plan limits by model](https://console.groq.com/docs/rate-limits)) |
  | **OpenAI Compat** | ✅ Yes — `https://api.groq.com/openai/v1` |
  | **SDKs** | Python (`groq`), JS/TS (`groq`), REST |
  | **Speed Tier** | 🟢 Fast — [Groq lists 500 tokens/sec for GPT-OSS 120B](https://console.groq.com/docs/models) |

  ---

  ### [AnyAPI](https://anyapi.ai) 🇺🇸

  > Free LLM API gateway with access to curated open-source models via a single API key. No credit card required.

  | Detail | Info |
  |---|---|
  | **Free Models** | Llama 3.3 70B, Qwen3 Coder, QwQ 32B, Gemma 4, Nemotron-3 Super, Mistral Small 3.1, DeepSeek Chat, GPT-OSS-120B + many more |
  | **Rate Limits** | 20 RPM · 200 RPD |
  | **OpenAI Compat** | ✅ Yes — `https://api.anyapi.ai/v1` |
  | **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium |

  ---

  ### [Cerebras](https://cloud.cerebras.ai/) 🇺🇸

  > Wafer-scale chip inference. Competing with Groq on raw speed, strong free tier.

  | Detail | Info |
  |---|---|
  | **Free Models** | Llama 3.3 70B, Qwen3 235B, Llama 4 Scout, GPT-OSS-120B + 3 more |
  | **Rate Limits** | 30 RPM · 60,000 TPM · 14,400 RPD |
  | **OpenAI Compat** | ✅ Yes — `https://api.cerebras.ai/v1` |
  | **SDKs** | Python (`cerebras-cloud-sdk`), REST |
  | **Speed Tier** | 🟢 Fast — wafer-scale chip, comparable to Groq |

  ---

  ### [OpenRouter](https://openrouter.ai/keys) 🇺🇸

  > One API key for 30+ free models across multiple providers. Great as a fallback layer or for model switching.

  | Detail | Info |
  |---|---|
  | **Free Models** | DeepSeek R1, Llama 3.3 70B, GPT-OSS-120B, Qwen3 Coder 480B + 27 more (models ending in `:free`) |
  | **Rate Limits** | 20 RPM · 200 RPD |
  | **OpenAI Compat** | ✅ Yes — `https://openrouter.ai/api/v1` |
  | **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium — routes to various backends, latency varies |

  ---

  ### [Api.Airforce](https://api.airforce) 🌐

  > Unified OpenAI- and Anthropic-compatible gateway to 100+ models through one endpoint and one key. Permanent free tier, no credit card — pay-as-you-go from $0 for everything else.

  | Detail | Info |
  |---|---|
  | **Free Models** | GPT-OSS-120B, GPT-OSS-20B, GLM-4.7-flash, Gemma 3, GPT-4o-mini — 13 free models total (+ free image & audio/music) |
  | **Rate Limits** | Free tier rate-limited for light use · pay-as-you-go from $0 lifts limits |
  | **OpenAI Compat** | ✅ Yes — `https://api.airforce/v1` |
  | **SDKs** | Python, JS/TS, Go, Java, C#, Rust, Dart, PHP |
  | **Speed Tier** | 🟢 Fast |

  ---

  ### [GitHub Models](https://github.com/marketplace/models) 🇺🇸

  > Free inference via GitHub account. Good access to frontier models like GPT-4o alongside open-weight models.

  | Detail | Info |
  |---|---|
  | **Free Models** | GPT-4o, Llama 3.3 70B, DeepSeek-R1, Phi-4, Mistral Large + more |
  | **Rate Limits** | 10–15 RPM · 50–150 RPD (varies by model tier) |
  | **OpenAI Compat** | ✅ Yes — `https://models.inference.ai.azure.com` |
  | **SDKs** | Python (`azure-ai-inference` or `openai`), JS/TS, REST |
  | **Speed Tier** | 🟡 Medium |

  ---

  ### [NVIDIA NIM](https://build.nvidia.com/explore/discover) 🇺🇸

  > NVIDIA's hosted inference. Access to large parameter models including Qwen3 235B on GPU clusters.

  | Detail | Info |
  |---|---|
  | **Free Models** | Llama 3.3 70B, Mistral Large, Qwen3 235B, DeepSeek-R1 + more |
  | **Rate Limits** | 40 RPM (credit-based, replenishes) |
  | **OpenAI Compat** | ✅ Yes — `https://integrate.api.nvidia.com/v1` |
  | **SDKs** | Python (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium |

  ---

  ### [Hugging Face Serverless](https://huggingface.co/settings/tokens) 🇺🇸

  > $0.10/month in free credits, auto-replenished. Access to thousands of community and flagship models. Limited to models under 10GB unless featured.

  | Detail | Info |
  |---|---|
  | **Free Models** | Llama 3.3 70B, Qwen2.5 72B, Mistral 7B, Zephyr, Phi + many more |
  | **Rate Limits** | $0.10 free credits/month (auto-refresh) |
  | **OpenAI Compat** | ✅ Yes — `https://api-inference.huggingface.co/v1` |
  | **SDKs** | Python (`huggingface_hub`, `openai`), JS/TS, REST |
  | **Speed Tier** | 🔴 Slow — shared queues, cold starts common |

  ---

  ### [CLōD](https://clod.io) 🇨🇦

  > Unified OpenAI-compatible API and remote MCP server for text LLMs, image generation and video generation on one key. Permanent free tier with no credit card required; pay-as-you-go top-ups from $5 with no subscription.

  | Detail | Info |
  |---|---|
  | **Free Models** | Gemma 4 31B IT, Qwen 3.5 9B, Trinity Mini (text) · plus 5 free images/day and 3 free videos/day |
  | **Rate Limits** | Free text models: 50 requests · 200K tokens/day ([free tier details](https://clod.io/free-cheap-ai)) |
  | **OpenAI Compat** | ✅ Yes — `https://api.clod.io/v1` |
  | **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST, remote MCP (`https://api.clod.io/mcp`) |
  | **Speed Tier** | 🟡 Medium (default, not measured) |

  ---

  ### [Cloudflare Workers AI](https://dash.cloudflare.com/profile/api-tokens) 🇺🇸

  > Edge inference baked into Cloudflare Workers. Globally low-latency via the Cloudflare network. 10K "neurons"/day free.

  | Detail | Info |
  |---|---|
  | **Free Models** | Llama 3.3 70B, Qwen QwQ 32B, Phi-2, Gemma 7B + 47 more |
  | **Rate Limits** | 10,000 neurons/day (1 neuron ≈ 1 output token) |
  | **OpenAI Compat** | ⚠️ Partial — own REST API format, not drop-in |
  | **SDKs** | JS/TS (Workers SDK), Python (via REST), REST |
  | **Speed Tier** | 🟡 Medium — edge inference, latency varies by region |

  ---

  ### [Kluster AI](https://platform.kluster.ai/apikeys) 🇺🇸

  > Newer inference provider with access to flagship open-weight models. Rate limits not publicly documented.

  | Detail | Info |
  |---|---|
  | **Free Models** | DeepSeek-R1, Llama 4 Maverick, Qwen3-235B + 2 more |
  | **Rate Limits** | Undocumented |
  | **OpenAI Compat** | ✅ Yes |
  | **SDKs** | Python (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium |

  ---

  ### [LLM7.io](https://token.llm7.io) 🇬🇧

  > UK-based inference provider. Token-based rate limiting — free token increases RPM from 15 to 30.

  | Detail | Info |
  |---|---|
  | **Free Models** | DeepSeek R1, Gemini Flash-Lite, Qwen2.5 Coder + 27 more |
  | **Rate Limits** | 15 RPM (30 RPM with free token) |
  | **OpenAI Compat** | ✅ Yes |
  | **SDKs** | Python (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium |

  ---

  ### [OpenClaw AI](https://ai.trxenergy.vip) 🌐

  > Fully self-hosted OpenAI-compatible inference gateway. No account, no API key, no credit card — every IP gets 50,000 sats of free credits per day, then pay-per-token over Lightning (L402). Last verified: Aug 2026.

  | Detail | Info |
  |---|---|
  | **Free Models** | deepseek-r1, qwen3.6-27b, codellama-13b, llama3, llama2, openchat-7b, qwen2.5-1.5b |
  | **Rate Limits** | 50,000 sats free/day/IP (L402 free tier; ~50M tokens at 1 sat/1k) — [documented in llms.txt](https://ai.trxenergy.vip/llms.txt) |
  | **OpenAI Compat** | ✅ Yes — `https://ai.trxenergy.vip/v1` |
  | **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium |

  ---

  ### [Pollinations AI](https://enter.pollinations.ai) 🇩🇪

  > Berlin-based open-source platform. Unique in covering **text, image, video, and audio** generation all under one free API. No sign-up required for basic use — just hit the endpoint. API key unlocks higher limits and model access.

  | Detail | Info |
  |---|---|
  | **Free Models** | openai, openai-large, openai-reasoning, gemini, gemini-large, mistral, llama (text) · flux, gpt-image, seedream, kontext (image) · wan-fast (video) · tts-1, 30+ ElevenLabs voices (audio) |
  | **Rate Limits** | Per-IP, resets hourly. Undocumented exact cap — authenticated requests get priority limits |
  | **OpenAI Compat** | ✅ Yes — `https://gen.pollinations.ai/v1` (text & audio endpoints) |
  | **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST, MCP server |
  | **Speed Tier** | 🟡 Medium |

  > 💡 **Standout feature:** The only free API on this list with image, video, and audio generation alongside text — all from one key. Also has an [MCP server](https://github.com/pollinations/pollinations) for use directly inside Claude and other AI assistants.

  ---

  ### [UnoRouter](https://unorouter.com/token) 🇩🇪

  > Open source gateway: one API key for 200+ models, 190+ of them with a permanent free tier (`:free` suffix). No credit card, Discord or GitHub sign-in.

  | Detail | Info |
  |---|---|
  | **Free Models** | DeepSeek V4 Flash/Pro, GLM 5.2, Qwen3.5 397B, Nemotron 3 Ultra, Kimi, Mistral + 180 more (models ending in `:free`) |
  | **Rate Limits** | ~1 RPM per model per user · 429 + Retry-After on the cap · rotate models for throughput |
  | **OpenAI Compat** | ✅ Yes — `https://api.unorouter.com/v1` (plus Anthropic `/v1/messages` and Gemini `/v1beta` native) |
  | **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium — shared free pools, drained models recover automatically |

  ---

  ### [Requesty](https://app.requesty.ai/api-keys) 🇬🇧

  > LLM gateway with a permanent free plan: one key for the free models in the catalog, 200 requests per day, no credit card and no trial expiry. This entry was live tested in September 2026.

  | Detail | Info |
  |---|---|
  | **Free Models** | Nemotron 3 Ultra 550B, Nemotron 3 Super 120B, Gemma 4 31B, Leanstral 1.5, Nemotron 3.5 Lightning + 7 more (12 chat models priced at 0 in the [model list](https://www.requesty.ai/free-models)) |
  | **Rate Limits** | 200 RPD shared across free models ([source](https://www.requesty.ai/free-models)) |
  | **OpenAI Compat** | ✅ Yes, `https://router.requesty.ai/v1` |
  | **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium |

  > ⚠️ Requesty's model list marks the free NVIDIA and Poolside hosted models (Nemotron, Muse Glimmer, Laguna) as retaining inputs for 30 days and using them for training, under the NVIDIA API Trial and Poolside terms. Gemma 4 31B and Leanstral 1.5 are not used for training. Avoid sending personal or confidential prompts to the flagged models. [Check each model's data terms →](https://www.requesty.ai/free-models)

  ---

  ### [NovAI](https://aiapi-pro.com/free) 🇭🇰

  > OpenAI-compatible gateway for Chinese frontier models (DeepSeek, Qwen, GLM, Kimi, MiniMax, Doubao, Hunyuan). A permanent free tier covers five small models; no credit card and no Chinese phone number required.

  | Detail | Info |
  |---|---|
  | **Free Models** | GLM-4.7-Flash, GLM-4.6V-Flash, GLM-4.1V-Thinking-Flash, CogView3-Flash (image), CogVideoX-Flash (video) |
  | **Rate Limits** | 5 RPM · 10 RPD shared across the five free models · max 5 video generations/day ([documented limits](https://aiapi-pro.com/free)) |
  | **OpenAI Compat** | ✅ Yes — `https://aiapi-pro.com/v1` |
  | **SDKs** | Any OpenAI-compatible SDK (Python, JS/TS, Go); no vendor-specific SDK |
  | **Speed Tier** | 🟡 Medium — gateway to upstream providers; per-model p50/p90 [measured here](https://aiapi-pro.com/blog/model-latency-measured-2026) |

  > The five free models are permanent, not a trial. A separate $2 signup credit applies to paid models only.
  ### [cheapllm.shop](https://cheapllm.shop/signup) 🇫🇷

  > Small inference service for one model, DeepSeek V4.1 Flash 1017. Currently in beta: free with no rate limit while the beta runs. After the beta every account keeps a permanent free tier (email sign-up, no credit card). Disclosure: added by the operator.

  | Detail | Info |
  |---|---|
  | **Free Models** | DeepSeek V4.1 Flash 1017 (`deepseek-v4.1-flash-1017`, text + image input, reasoning) |
  | **Rate Limits** | None during the beta · afterwards at least 5,000 input + 1,000 output tokens per hour per account ([source](https://cheapllm.shop/docs#free-tier)) |
  | **OpenAI Compat** | ✅ Yes, `https://cheapllm.shop/v1` (plus Anthropic `/v1/messages` and `/v1/responses`) |
  | **SDKs** | Python (via `openai` or `anthropic`), JS/TS (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium, requests queue instead of returning 429 when busy |
  ### [Runcrate](https://www.runcrate.ai/inference/free) 🇺🇸

  > Free DeepSeek V4.1 Flash and four more open models for coding agents, with a GitHub sign-in and no credit card. Free usage is limited and resets every Monday. Verified 13 November 2026.

  | Detail | Info |
  |---|---|
  | **Free Models** | DeepSeek V4.1 Flash, GLM 5.3 Flash, GLM 5.3, gpt-oss 120B, Qwen3.8 Flash |
  | **Rate Limits** | Undocumented as a number: free usage is counted per workspace by the week and resets every Monday; the amount left is shown in the dashboard ([source](https://www.runcrate.ai/inference/free)) |
  | **OpenAI Compat** | ✅ Yes, `https://api.runcrate.ai/v1` |
  | **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
  | **Speed Tier** | 🟡 Medium (default, not measured) |

  > One free allowance per GitHub account that is at least 30 days old. Past the free usage, a workspace with credit pays half the list price on shared capacity.
  ### [CrowLLM](https://crowllm.com/sign-up) 🇹🇷

  > OpenAI-compatible gateway with a permanent zero shelf: one key reaches the whole hosted catalogue, and a rotating set of ids ending in `:free` sits on the free-account shelf — 31 of them priced at zero on 2026-11-23. No card, no countdown; the catalogue and every price are readable without a key, so the current free set can be re-checked instead of trusted.

  | Detail | Info |
  |---|---|
  | **Free Models** | Grok 4.7, Gemma 4 31B, GLM-5.3 Flash Thinking, Nemotron 3.5 Super VL 120B, LongCat 2.5 + 26 more `:free` ids (31 of 39 priced at 0 in the [public feed](https://crowllm.com/api/pricing)) |
  | **Rate Limits** | Undocumented — no published RPM/RPD; limits are enforced per account group and the 429 message names the bound |
  | **OpenAI Compat** | ✅ Yes — `https://crowllm.com/v1` (plus Anthropic `/v1/messages` on the bare origin and Gemini `/v1beta` native) |
  | **SDKs** | Python (via `openai`), JS/TS (via `openai` and `crowllm-ai-sdk`), REST, MCP server (`crowllm-mcp`) |
  | **Speed Tier** | 🟡 Medium |

  > 💡 **Standout feature:** `GET /v1/models` and `GET /api/pricing` answer anonymously, so a script can diff the free shelf and its per-token rates before signing up. Eight of the 39 `:free` ids bill a small per-token rate; the other 31 are zero.

---

### [Synap](https://synap402.com/login) 🇺🇸

> Self-hosted OpenAI-compatible gateway. Free tier runs on Linkrra-operated GPUs, not a resold third-party backend - no card required. Google or email sign-in, no card. Capped per account and per network address, whichever is reached first ([live terms](https://synap402.com/api/account/free-tier)).

| Detail | Info |
|--------|------|
| **Free Models** | qwen3-coder-30b (one free model; paid BYOK/credits unlock the rest of the catalog) |
| **Rate Limits** | 50,000 tokens/day and 10 requests/day permanently. 10 RPM per key. Also capped network-wide at 300,000 tokens/day and 150 requests/day across all accounts - [live terms](https://synap402.com/api/account/free-tier) |
| **OpenAI Compat** | ✅ Yes - `https://synap402.com/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium - standard cloud GPUs |

---

### [Munito AI](https://docs.munito.ai/pricing) 🇪🇺

> EU-focused inference API for open models, OpenAI and Anthropic compatible. Permanent free tier with daily token caps, resetting at 00:00 UTC. Verified 29 November 2026.

| Detail | Info |
|---|---|
| **Free Models** | DeepSeek-V4-Flash (1M context), DeepSeek-V4.1-Flash-1017 (1M), DeepSeek-V4.1-Flash-1017 Abliterated (1M), Gemma 4 12B (32K), GLM-5.3-Flash (1M), Inkling 2 Mini (1M), Kolibri 1 (1M), Qwen3.8-27B (256K) |
| **Rate Limits** | Permanent free tier - 2,000,000 tokens/day each for `deepseek-ai/deepseek-v4.1-flash-1017`, `munito/deepseek-v4.1-flash-1017-abliterated`, `zai-org/glm-5.3-flash` and `deepseek-ai/deepseek-v4-flash`; 4,000,000 tokens/day for each other chat model; resets 00:00 UTC; free requests capped at 256,000 tokens context ([pricing](https://docs.munito.ai/pricing)) |
| **OpenAI Compat** | ✅ Yes - `https://api.munito.ai/inference/v1` (EU `https://api.eu.munito.ai/inference/v1`, US `https://api.us.munito.ai/inference/v1`; also Anthropic compatible) |
| **SDKs** | Python (via `openai` or `anthropic`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🔴 Slow - free tier runs on spare capacity at lower priority and can return 503 when no free capacity | 

> Signup needs a verified phone number. No credit card is required - a card is only for optional automatic top-up, and a zero balance continues on the free tier.

---

### [Kado](https://kado.so) 🇺🇸

> OpenAI-compatible ad-supported LLM gateway built for apps with real users. Permanent $0 free tier with per-user scaling limits (pass `safety_identifier`) and optional revenue share. No credit card required, commercial use allowed, no training on conversations, user data is never sold ([privacy policy](https://kado.so/legal/privacy)).

| Detail | Info |
|---|---|
| **Free Models** | `kado` (primary managed router), `kado-overflow` (overflow managed router) |
| **Rate Limits** | 60 RPM burst, 1,000 RPD hard limit per user (safety_identifier); soft limit 200 requests or 400k tokens per UTC day, then routed to kado-overflow; 5 concurrent ([docs](https://kado.so/docs/products/llm)) |
| **OpenAI Compat** | ✅ Yes - `https://api.kado.so/v1` (Chat Completions, Responses API, streaming, tool calling) |
| **SDKs** | Python (`openai`), JS/TS (`openai`), REST |
| **Speed Tier** | 🟡 Medium |

> Funded by contextual deals/perks injected only on commercial comparison queries. No banners or popups.

  ---

  
### [Kilo AI Gateway](https://kilo.ai/gateway) 🌐

> Gateway with a permanent $0 free tier: models tagged `:free` and the `kilo-auto/free` router cost nothing, work anonymously, and need no credit card. Verified 12 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | Nemotron 3 Ultra 550B (`:free`), Nemotron 3.5 Super VL (`:free`), Ernie 5.5 Flash Preview (`:free`), Beam Free, Nemotron 3.5 Lightning (`:free`) + more rotating `:free` ids in the [live catalog](https://kilo.ai/docs/gateway/models-and-providers) |
| **Rate Limits** | 200 requests/hour per IP on free models, anonymous or authenticated ([source](https://kilo.ai/docs/gateway/usage-and-billing)) |
| **OpenAI Compat** | ✅ Yes - `https://ai-gateway.kilo.ai/api/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai` or Vercel AI SDK), REST |
| **Speed Tier** | 🟡 Medium - routes to various upstream providers, latency varies |

> Some free models require data collection to be allowed, and `kilo-auto/free` may route to providers that log prompts and use them for improvement, including NVIDIA free endpoints under the NVIDIA API Trial Terms. Avoid sending personal or confidential prompts to free routes.

---

### [Plugsky](https://plugsky.com/pricing) 🌐

> Flat-rate OpenAI-compatible API with a permanent $0 tier - explicitly not a trial - on two Nemotron-based models, no credit card required. Verified 12 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | plugsky-micro (Nemotron 3.5 Lightning 30B), plugsky-lite (vision) |
| **Rate Limits** | 30 RPM, about 100 RPD / 50K tokens/day for new accounts, 1 concurrent, 32K input / 2K output ([pricing](https://plugsky.com/pricing)) |
| **OpenAI Compat** | ✅ Yes - `https://api.plugsky.com/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

---

### [BlockRun](https://blockrun.ai) 🌐

> Pay-per-call gateway with a free tier of 9 open-weight models that need no account, no wallet, no API key and no credit card. Verified 13 December 2026.

| Detail | Info |
| --- | --- |
| **Free Models** | Nemotron 3 Ultra 550B, Nemotron 3.5 Lightning, Nemotron 3.5 Bolt, Nemotron 3.5 Super 120B, Nemotron 3 Nano Omni, StepFun Step 5 Preview, Inkling 2 Small, MiniMax M3.1 Flash, Poolside Laguna XS 2.1 (9 free models, lineup rotates, check `GET /v1/models` for `billing_mode: free`) |
| **Rate Limits** | 10 RPM and 100 requests/hour per IP on free models ([source](https://blockrun.ai/docs/api-reference/rate-limits)) |
| **OpenAI Compat** | ✅ Yes - `https://blockrun.ai/api/v1` with no key for free models, or `https://api.blockrun.ai/v1` with an API key |
| **SDKs** | Python (`blockrun-llm`, or via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Free models are served on upstream free tiers whose terms may let the host use prompts to improve its service. Avoid sending personal or confidential prompts to free models.

---

### [OVHcloud AI Endpoints](https://docs.ovhcloud.com/en/guides/public-cloud/ai-machine-learning/ai-endpoints-getting-started) 🇫🇷

> Open-weight models hosted in the EU by OVHcloud, callable anonymously with no account and no credit card at 2 requests per minute per IP per model. Verified 13 December 2026.

| Detail | Info |
| --- | --- |
| **Free Models** | gpt-oss-120b, Qwen3.5-397B-A17B, Qwen3.8-27B, Mistral Small 3.2 24B, DeepSeek V4.1 Flash + more open-weight models in the catalog, via anonymous access |
| **Rate Limits** | 2 RPM per IP per model anonymous ([source](https://docs.ovhcloud.com/en/guides/public-cloud/ai-machine-learning/ai-endpoints-troubleshooting)) |
| **OpenAI Compat** | ✅ Yes - `https://oai.endpoints.kepler.ai.cloud.ovh.net/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> The 400 RPM authenticated limit is not free: an API key needs a Public Cloud project with a payment method, and catalog models are then billed per token. The no-card route is the anonymous 2 RPM limit. OVHcloud says it does not store user data.

---

### [AI Horde](https://aihorde.net/) 🌐

> Community volunteer GPU network for free text and image generation, with an OpenAI-compatible front and an anonymous key, no account and no credit card. Verified 13 December 2026.

| Detail | Info |
| --- | --- |
| **Free Models** | Rotating open models served by online workers, for example Meta Llama 3.1 8B Instruct; check `GET /v1/models` for models with workers online |
| **Rate Limits** | Undocumented - queue based, priority by kudos, anonymous key `0000000000` gets lowest priority, free token allowances apply ([source](https://haidra-org.github.io/AI-Horde/tutorial/first_chat_completion/)) |
| **OpenAI Compat** | ✅ Yes - `https://oai.aihorde.net/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🔴 Slow - volunteer queues, waits vary and requests can expire |

> Prompts are processed on volunteer machines, and worker operators can potentially access the prompts sent to their workers. Do not send personal or confidential prompts.

---

### [aichat.fyi](https://aichat.fyi) 🇺🇸

> Permanent free open-weight LLM API and universal localhost proxy (`proxy.mjs`) requiring no signup, no credit card, and no API key via lightweight SHA-256 proof-of-work.

| Detail | Info |
|---|---|
| **Free Models** | `staccs/Qwen3.5-9B-Ablit-Qwencoin-GGUF` (live open-weight worker, plus alias routing for OpenAI/Anthropic/OpenRouter clients) |
| **Rate Limits** | Lightweight per-request SHA-256 micro-PoW (no daily credit expiry, no signup, no card) |
| **OpenAI Compat** | ⚠️ Partial - free requests need the proof-of-work header via `proxy.mjs`, so not `base_url` alone (`https://aichat.fyi/v1`, plus Anthropic `/v1/messages` and OpenRouter `/openrouter/v1`) |
| **SDKs** | Python (via `openai` or `anthropic`), JS/TS (via `openai`, `anthropic`, or `proxy.mjs`), REST, MCP (`https://aichat.fyi/mcp`) |
| **Speed Tier** | 🟡 Medium (GPU-hosted open-weight streaming SSE) |
---
### [FreeInference](https://freeinference.org) 🇺🇸
> Free OpenAI-compatible API from Harvard SEAS MadSys Lab, built for the research community. Email sign-up, no credit card, and a daily quota that renews at 00:00 UTC. Verified 14 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | glm-5.3-flash (1M context, text + image), deepseek-v4-flash (1M), qwen3.6-35b (262K, text + image + video), bge-m3 (embeddings) |
| **Rate Limits** | Daily quota, amount Undocumented; renews 00:00 UTC and auto-adjusts with usage and system load ([source](https://doc.freeinference.org/_sources/models.md.txt)) |
| **OpenAI Compat** | ✅ Yes - `https://freeinference.org/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Experimental research service for research and prototyping; quotas and model access can change with capacity. Models marked Free work for every account; Pro models need a Pro account.
---
### [Mixlayer](https://www.mixlayer.com/inference/serverless) 🌐
> Serverless inference for open models with one free, rate-limited Qwen model that needs no prepaid credit and no credit card. Verified 14 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | qwen/qwen3.5-4b-free (Qwen 3.5 4B, vision-capable) |
| **Rate Limits** | Undocumented - per-organization, per-model RPM/TPM, values not published ([source](https://docs.mixlayer.com/credits-and-limits)) |
| **OpenAI Compat** | ✅ Yes - `https://mixlayer.ai/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Paid models are pay-as-you-go from a prepaid or post-paid balance; free models do not require prepaid credit.

---

### [Token Harbor](https://tokenharbor.ai/models?category=free) 🌐

> Gateway with permanent free routes marked by explicit :free model IDs, separate from its limited-time campaigns. No credit card required and free routes never charge your balance. Verified 15 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | DeepSeek V4.1 Flash (`deepseek-v4.1-flash:free`, 1.05M context), MiMo V2.6 Flash (`mimo-v2.6-flash:free`, 1.05M context) - rotating permanent free routes, check the Free list on the Models page |
| **Rate Limits** | 60 RPM and 1,800 requests/hour per free account, plus a value-based free allowance on a rolling 7-day period, amount Undocumented ([source](https://tokenharbor.ai/faq)) |
| **OpenAI Compat** | ✅ Yes - `https://tokenharbor.ai/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Free routes are opt-in and off by default. After opt-in, Token Harbor may retain free-route prompts and responses for staff and third-party analysis, and serving providers may use them under their own terms, including training. Avoid sending personal or confidential prompts to free routes. Limited-time free campaigns on the Models page are separate from the permanent free routes.

---

### [Vaaya](https://vaaya.ai/free-llm-api) 🇮🇳

> Four open models free up to 200,000 tokens a day through one OpenAI-compatible key, with no credit card. One free key per GitHub account at least 90 days old. Verified 15 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | GPT-OSS 120B (`openai/gpt-oss-120b:free`, 131K), DeepSeek V4 Flash (`deepseek/deepseek-v4-flash:free`, 1M), Gemma 4 26B (`google/gemma-4-26b-a4b-it:free`, 262K), GPT-OSS 20B (`openai/gpt-oss-20b:free`, 131K), or `vaaya/free` for the GPT-OSS 120B default |
| **Rate Limits** | 30 RPM and 200,000 tokens/day per account, resets at midnight IST ([source](https://vaaya.ai/free-llm-api)) |
| **OpenAI Compat** | ✅ Yes - `https://vaaya.ai/api/llm/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Vaaya says the free allowance runs while it can afford it; its terms allow changing the models or limits or ending the allowance, with email notice first, and there is no uptime promise on free models. Free models are not available in mainland China. Prompts are never used to train models.

---

### [GrexLabs](https://www.grexlabs.in/docs) 🇮🇳
> Keyless free tier with 21 open-weight models marked :free, no sign-up and no credit card, stated as free forever with unlimited requests. Verified 16 December 2026.
| Detail | Info |
|---|---|
| **Free Models** | `auto:free` (auto router), DeepSeek V4 (`deepseek/deepseek-v4:free`), Nemotron 3 Ultra 550B (`nvidia/nemotron-3-ultra-550b-a55b:free`), Gemma 4 31B (`google/gemma-4-31b-it:free`), Gemma 4 26B (`google/gemma-4-26b-a4b-it:free`), Kimi K4 (`moonshotai/kimi-k4:free`), Nemotron 3.5 Super VL (`nvidia/nemotron-3.5-super-vl:free`, vision), plus 14 more :free models |
| **Rate Limits** | Unlimited requests per official docs, no numeric RPM or RPD published; platform anti-abuse protections apply and capacity is shared ([source](https://www.grexlabs.in/unlimited-free-api)) |
| **OpenAI Compat** | ✅ Yes - `https://www.grexlabs.in/api/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |
> Free tier covers :free open-weight models only. Flagship closed models (GPT, Claude, Gemini, Grok) need a key and a paid balance; new accounts get $5 credit for those. Free requests may be queued or shed under abuse. Prompts are processed transiently and never stored as content.

---

### [Malibu](https://malibu.tech/docs/getting-started/api-key) 🌐
> Decentralized router with 1,000,000 free tokens a day on eligible accounts, no credit card, through an OpenAI-compatible endpoint. GitHub sign-in, instant email key, active wallet, or a $1+ deposit qualifies. Verified 16 December 2026.
| Detail | Info |
|---|---|
| **Free Models** | GLM 5.3 Flash Uncensored (`Solstice-AI/GLM-5.3-Flash-UNCENSORED-mlx-oQ4e-DFlash2`), Qwen3 8B 4-bit (`mlx-community/Qwen3-8B-4bit`) - Apple Silicon pool models |
| **Rate Limits** | 1,000,000 tokens/day on eligible accounts, resets 00:00 UTC; RPM Undocumented ([source](https://malibu.tech/docs/getting-started/api-key)) |
| **OpenAI Compat** | ✅ Yes - `https://api.malibu.tech/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |
> Free tier runs on community Apple Silicon nodes whose operators can see prompts in memory, so avoid sending personal or confidential prompts. Brand-new empty wallets and keyless prepaid keys start with 0 free tokens until funded. Frontier closed models are paid only. Malibu does not state the word permanent for the daily quota; it is a standing daily allowance with no expiry date published.


### [LLMTR](https://llmtr.com) 🇹🇷
> Turkish OpenAI-compatible gateway with standing free models on a zero balance - no top-up and no credit card needed. Verified 17 December 2026.
| Detail | Info |
|---|---|
| **Free Models** | Nemotron 3 Ultra 550B (`nvidia/nemotron-3-ultra-550b-a55b`, 1M context), Nemotron 3.5 Super VL (`nvidia/nemotron-3.5-super-vl-free`), Qwen3.8 27B (`qwen/qwen3.8-27b-free`), Inkling 2 Mini (`thinkingmachines/inkling-2-mini-free`) |
| **Rate Limits** | Daily usage allowance per free model, amount unpublished; lower allowance in an account's first 24 hours ([source](https://llmtr.com/en/blog/k2-horizon-deepseek-v4-pro-glm-5-3-nemotron-3-ultra)) |
| **OpenAI Compat** | ✅ Yes - `https://llmtr.com/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |
> Dated free previews (for example LFM3 free until 30 December 2026) are separate from the standing free models above and are not listed. Free-route prompts may be retained by the serving provider and used to improve the model, so avoid sending personal or confidential prompts.

---

### [OriginCoder](https://origincoder.com/guides/deepseek-api-gateway) 🌐

> OpenAI-compatible API gateway with a permanent $0/$0 free route for `deepseek-v4.1-flash` under its Developer & Startup Free Plan — no credit card and no prepayment required. Verified 18 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | DeepSeek V4.1 Flash (`deepseek-v4.1-flash`) — $0/$0 input and output on the free channel |
| **Rate Limits** | Undocumented (shared capacity; concurrent request limits apply to enterprise traffic — [guide](https://origincoder.com/guides/deepseek-api-gateway), [announcement](https://github.com/origincoder-org/.github/issues/1)) |
| **OpenAI Compat** | ✅ Yes — `https://origincoder.com/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Only the `deepseek-v4.1-flash` free channel is free; other models in the catalog are pay-as-you-go. Capacity is shared, so avoid high-frequency automated traffic.

---

### [Kitani](https://www.kitani.ai/) 🇺🇸

> Free uncensored Qwen inference on Bittensor Subnet 132, with an official free tier of 200 requests a day and no credit card. Verified 18 December 2026.

| Detail | Info |
| --- | --- |
| **Free Models** | `qwen/qwen4-35b-a3b`, `qwen/qwen4-35b-a3b-uncensored`, `qwen/qwen4-35b-a3b-abliterated`, `qwen/qwen3.8-27b-uncensored` |
| **Rate Limits** | 200 requests/day per account, 20 RPM, 32,768 input tokens and up to 4,096 output tokens per request ([free tier docs](https://www.kitani.ai/docs/free-tier)) |
| **OpenAI Compat** | ✅ Yes - `https://api.kitani.ai/v1` |
| **SDKs** | Python (via openai), JS/TS (via openai), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Free traffic uses available capacity after paid traffic, and a live shared daily cap applies on top of the per-account limits. The vendor does not use the word permanent, but no expiry is published for the free tier.

---

### [BazaarLink](https://bazaarlink.ai/free) 🇹🇼

> Taiwan gateway with 6 enabled free models on a daily-resetting shared allowance, no credit card. Verified 18 December 2026.

| Detail | Info |
| --- | --- |
| **Free Models** | `deepseek/deepseek-flash-free`, `qwen/qwen3.7-flash`, `reflection/beam-contributor`, `stealth/glyph-cluster`, `nvidia/nemotron-3.5-lightning-free`, `deepseek/deepseek-v4-flash-0731free` |
| **Rate Limits** | 10 RPM and 60 weighted units/day with no credit, shared across free models, resets 00:00 UTC ([free models page](https://bazaarlink.ai/free)) |
| **OpenAI Compat** | ✅ Yes - `https://api.bazaarlink.ai/v1` |
| **SDKs** | Python (via openai), JS/TS (via openai), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> The vendor's own llms.txt mentions trial credits on signup for paid models; the free-model allowance itself is a daily-resetting tier with no expiry published. Free models are open-weight only; the 220+ model catalog's closed models are paid.

---

### [OrcaRouter](https://www.orcarouter.ai/offers) 🌐

> Gateway with free models at $0 per token and no trial clock, for workspaces with a linked established GitHub account. Verified 18 December 2026.

| Detail | Info |
| --- | --- |
| **Free Models** | `deepseek/deepseek-v4.1-flash-1214-free`, `z-ai/glm-5.3-flash-free` (live free list from the public endpoint) |
| **Rate Limits** | 10 RPM and 50 RPD per workspace at $0 lifetime spend ([free-package endpoint](https://api.orcarouter.ai/api/free-package/public)) |
| **OpenAI Compat** | ✅ Yes - `https://api.orcarouter.ai/v1` |
| **SDKs** | Python (via openai), JS/TS (via openai), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Free models need a workspace whose owner linked an established GitHub account (or $20 lifetime spend). The free lineup rotates. The orcarouter/free router page currently shows no models in its pool, but the public free-package endpoint lists the two -free aliases above as live.

---

### [SambaNova Cloud](https://cloud.sambanova.ai) 🇺🇸
> Enterprise LPU inference platform whose official rate-limit docs list a standing Free Tier (no payment method linked) on two open-weight models, OpenAI-compatible. Verified 17 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | `gpt-oss-120b` (OpenAI), `gemma-4-31B-it` (Google) - the only two models in the official Free Tier table ([source](https://docs.sambanova.ai/docs/en/models/rate-limits)); the public `GET /v1/models` also lists GLM-5.3 and MiniMax-M3.1-Flash with per-token pay-as-you-go pricing (not free-tier) |
| **Rate Limits** | 20 RPM, 20 RPD, 200,000 tokens/day per free model; Free Tier applies when no payment method is linked ([source](https://docs.sambanova.ai/docs/en/models/rate-limits)) |
| **OpenAI Compat** | ✅ Yes - `https://api.sambanova.ai/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |
> All SambaCloud models are Preview models: intended for evaluation and developer experimentation only, not production, and may be removed at short notice. Note a discrepancy: the account console's plans page shows the Free plan as "Add a payment method and purchase credits to run your first requests", while the public rate-limit docs describe a no-card Free Tier - verify with a fresh account before relying on the no-card route.
---

### [Zro](https://zro.moonmath.ai/) 🌐
> Private inference platform from MoonMath with a free daily allowance on DeepSeek V4.1 Flash, no credit card. Verified 19 December 2026.
| Detail | Info |
|---|---|
| **Free Models** | `deepseek-v4.1-flash` |
| **Rate Limits** | Daily usage allowance, amount Undocumented; resets every day ([pricing](https://zro.moonmath.ai/pricing)) |
| **OpenAI Compat** | ✅ Yes - `https://zro.moonmath.ai/v1` |
| **SDKs** | Python (via openai), JS/TS (via openai), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |
> Free requests may have content and logs retained. Only one free model; paid usage packs start at $5 with no subscription.
---
### [KiosAPI](https://kiosdev.com/pricing/) 🇮🇩
> Indonesian gateway with a $0 Free model group, no deposit and no credit card, after email and one-time Telegram verification. Verified 19 December 2026.
| Detail | Info |
|---|---|
| **Free Models** | `gemma-4-26b-a4b`, `glm-4.7-flash`, `sea-lion-27b` (per live tracker; vendor docs list Agnes, Atria, GLM flash-free, gpt-oss-20b) |
| **Rate Limits** | 50 requests/day per account, 5 RPM, resets 07:00 WIB (per third-party check 3 Dec 2026; vendor docs publish no numeric limits) |
| **OpenAI Compat** | ✅ Yes - `https://api.kiosapi.id/v1` |
| **SDKs** | Python (via openai), JS/TS (via openai), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |
> Free access needs a KiosAPI account, email verification and one-time Telegram verification with @kiosapi_verif_bot; you must stay in the Telegram chat or free access stops. The model list varies between sources.
---

### [Routeway](https://routeway.ai/dashboard) 🌐

> OpenAI-compatible gateway with 190+ models; model IDs ending in `:free` cost $0 with 20 requests/minute and 200 requests/day, and the free tier needs no credit card. Verified 21 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | `gemma-4-26b-a4b-it-chimerax:free`, `gemma-4-26b-a4b-it-darksoul:free`, `gemma-4-26b-a4b-it-luminous:free`, `gemma-4-26b-a4b-it-moonlight:free`, `gemma-4-26b-a4b-it-musica:free`, `gemma-4-26b-a4b-it-meromero:free` (6 free models from the public `https://api.routeway.ai/v1/models`, 62K context each) |
| **Rate Limits** | 20 RPM and 200 RPD on `:free` models; the daily cap resets at 00:00 UTC ([tiers](https://docs.routeway.ai/getting-started/models), [FAQ](https://docs.routeway.ai/getting-started/faq)) |
| **OpenAI Compat** | ✅ Yes - `https://api.routeway.ai/v1` (Chat Completions, Responses API, Anthropic Messages; official OpenAI Python and Node SDKs work by changing `base_url`) |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Free models are for development, testing and low-volume prototyping only: they can be removed at any time, have no SLA, and sit in a lower-priority queue than paid models. Any model ID without the `:free` suffix is pay-per-token and needs a positive balance.

### [Inpherio](https://www.inpherio.co.uk/free-models) 🇬🇧

> UK marketplace where independent hosts serve open models on their own GPUs. Models badged Free* are free within limits with a verified email and two-factor sign-in, no card, no credit, no trial clock. Verified 22 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | `gemma4:e4b` (131K), `qwen3.5:2b` (262K), `qwen3.5:0.8b` (262K), `granite3.3:2b` (131K), plus embedding models `qwen3-embedding:0.6b` and `embeddinggemma-2:270m` |
| **Rate Limits** | Per-model hourly limit (up to 20 calls/hour); 25 free calls and 20,000 tokens/day across all free models, one free request at a time ([free models](https://www.inpherio.co.uk/free-models)) |
| **OpenAI Compat** | ✅ Yes - `https://inpherio.co.uk/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Free use needs a verified email and two-factor sign-in (2FA), one account per person and device, and accounts created from a VPN or hosting network get no free models. Free requests have no SLA and give way to paid traffic.

### [Gonka Broker](https://gonkabroker.com/free-llm-api/) 🌐

> Broker for the Gonka decentralised GPU network, selling open-weight models through one OpenAI-compatible key. Every account gets a monthly free tier of at least 1M tokens, renewed on the 1st of each month, no credit card and no expiring trial credit. Verified 22 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | `deepseek-ai/DeepSeek-V4-Flash-0731` (400K), `zai-org/GLM-5.3-Flash` (400K), `MiniMaxAI/MiniMax-M2.7` (200K), `BAAI/bge-m3` (embeddings) |
| **Rate Limits** | At least 1M tokens/month shared across models (about 1.2M for DeepSeek V4 Flash and GLM-5.3-Flash, 1M for MiniMax M2), resets on the 1st of each month; free-tier RPM capped for fair use, number unpublished ([free tier](https://gonkabroker.com/free-llm-api/)) |
| **OpenAI Compat** | ✅ Yes - `https://proxy.gonkabroker.com/v1` (also Anthropic-compatible at `https://proxy.gonkabroker.com`) |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Third-party tests report the free tier only activates after SMS phone verification, one free tier per number; the vendor page does not state this. Free tokens are spent before any paid balance.

---

### [dl.new](https://dl.new/free) 🇺🇸

> Flat-rate router for coding agents with a permanent free plan: 10M DeepSeek V4.1 Flash tokens a week (95.5% caching applied) on one key that works in Claude Code, Codex, OpenCode, Cline and any OpenAI or Anthropic SDK. No credit card, GitHub sign-in. Verified 23 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | DeepSeek V4.1 Flash (`deepseek/deepseek-v4.1-flash-1214`, 1M context) |
| **Rate Limits** | 10M tokens/week (95.5% caching applied: cached input counts 2%, fresh input and output in full), resets Monday 00:00 UTC; RPM Undocumented ([free plan](https://dl.new/free), [limits](https://dl.new/docs/limits)) |
| **OpenAI Compat** | ✅ Yes - `https://api.dl.new/v1` (also Anthropic-compatible at `https://api.dl.new/anthropic`) |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> One Free account per person; GitHub account age is checked at sign-in. When the week is spent, requests pause until the reset, no overage charges. Paid plans (from $3/month) add Kimi K3.1, Hy4 Flash and GLM 5.3 Flash.

---

### [AetherComputee](https://www.aethercomputee.com/) 🇮🇳

> OpenAI-compatible gateway with a recurring free token pool: 50M tokens a month, claimed as 5M a day in the console, no credit card required. Verified 23 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | `glm-5.3-flash` (200K), `deepseek-v4.1-flash` (200K), `mimo-2.6-flash` (200K), all with 128K max output; `glm-5.4` and `claude-fable-5.2` share a separate free pool of 1M tokens/day and 1,000 requests/day |
| **Rate Limits** | 50M tokens/month, claimed as 5M/day in the console after midnight IST; 5 RPM, 5 concurrent requests ([free plan](https://www.aethercomputee.com/), [terms](https://www.aethercomputee.com/terms)) |
| **OpenAI Compat** | ✅ Yes - `https://api.aethercomputee.com/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> The daily 5M tokens must be claimed manually in the console; unclaimed days do not roll over. The vendor Terms and FAQ elsewhere quote 30 RPM and 20-30 concurrent requests, conflicting with the 5 RPM / 5 concurrent on the pricing card - the lower figure is used here. Prompts and completions are kept in a private console log for 30 days. The gateway also lists models under names that match no public Anthropic or OpenAI release (Claude Fable 5.2, GPT-6.3 Astra), so only the open-weight models above are listed here.
### [MegaNova AI](https://meganova.ai) 🌐

> OpenAI-compatible gateway with a renewing daily free quota on its own Manta models, Mistral Small 3.2 and community fine-tunes. No credit card, free registration. Verified 24 December 2026.

| Detail | Info |
|---|---|
| **Free Models** | `meganova-ai/manta-mini-1.0`, `meganova-ai/manta-flash-1.0`, `mistralai/Mistral-Small-3.2-24B-Instruct-2506`, plus community fine-tunes (L3.3-MS-Nevoria-70B, L3-70B-Euryale-v2.1, Sapphira-L3.3-70B) |
| **Rate Limits** | 60 RPM · 50 RPD per free-quota model, 550/day total, reset 00:00 UTC ([free quota](https://docs.meganova.ai/free-model-quota.md)) |
| **OpenAI Compat** | ✅ Yes - `https://api.meganova.ai/v1` |
| **SDKs** | Python (via `openai`), JS/TS (via `openai`), REST |
| **Speed Tier** | 🟡 Medium (default, not measured) |

> Roleplay-oriented platform; the free quota is for onboarding, testing and lightweight production use per the vendor docs. Manta Pro and GLM-4.7-Flash need Tier 2 ($1 deposit). Paid usage after the free quota only starts if the charge switch is turned on.

---

### [FLOPMesh](https://flopmesh.com/broker) 🌐

> Sponsored gateway for the FLOP decentralized GPU network serving open-weight models through one OpenAI- and Anthropic-compatible API key — zero signup, no credit card, no phone number, and no email (`POST https://api.flopmesh.com/v1/free/keys`).

| Detail | Info |
|---|---|
| **Free Models** | Open-weight Qwen3 / Qwen2.5 lineup — live catalog at `GET https://api.flopmesh.com/v1/models` (currently `qwen/qwen3-14b` 40K, `qwen/qwen3-32b-fp8` 16K, `qwen/qwen2.5-14b-instruct` 32K, `qwen/qwen3-4b` 40K) |
| **Rate Limits** | 30 RPM · 4 concurrent active chats per key; up to 3 free keys/24h per IP ([broker docs](https://flopmesh.com/broker), [integrations](https://flopmesh.com/flop-openrouter-litellm-broker-guide)) |
| **OpenAI Compat** | ✅ Yes - `https://api.flopmesh.com/v1` (`/v1/chat/completions`, `/v1/responses`, and Anthropic-compatible `/v1/messages`) |
| **SDKs** | Python (via `openai` / `anthropic`), JS/TS (via `openai` / `@anthropic-ai/sdk`), REST |
| **Speed Tier** | 🟡 Medium (calibrated H100/A100 network GPUs; cold channel open can add ~10-20s on first turn) |

> Model lineup follows live network GPU capacity and reports `"pricing": {"prompt": "0", "completion": "0"}` at `/v1/models`.

---
## Speed Tier Legend

  | Tier | Typical Output Speed | Hardware |
  |---|---|---|
  | 🟢 **Fast** | 300–600 tok/sec | Custom silicon (LPU/Wafer-scale) |
  | 🟡 **Medium** | 50–150 tok/sec | Standard cloud GPUs (A100/H100) |
  | 🔴 **Slow** | < 50 tok/sec or variable | Shared queues, CPU offload, cold starts |

  > Speed tiers are approximate. Real-world performance varies based on model size, prompt length, and time of day.

  ---

  ## Quick Comparison — Free LLM APIs at a Glance

  All 56 **free LLM API providers** side by side. Sorted by category (provider-first, then inference). Use this to pick the right free AI API for your use case before diving into the full entry above.

  | Provider | Best Free Model | RPM | RPD | OpenAI Compat | Speed |
  |---|---|---|---|---|---|
  | Google Gemini | Gemini 2.5 Pro | 2–15 | 50–1,500 | ✅ | 🟢🟡 |
  | Mistral AI | Mistral Large 3 | 60 | Unlimited* | ✅ | 🟡 |
  | Cohere | Command A | 20 | ~33/day | ⚠️ | 🟡 |
  | Zhipu AI | GLM-4.7-Flash | — | — | ✅ | 🟡 |
  | Merkium | ganymede-1.1 | 30 | Undocumented | ✅ | 🟡 |
  | Inola | decider-mini | Undocumented | ~25,000 docs/month (1K-token docs) | ❌ | 🟡 |
  | OpenTyphoon | Typhoon 2.5 30B A3B | 200 | - | ✅ | 🟡 |
| Groq | GPT-OSS 120B | 10 | 100 | ✅ | 🟢 |
  | AnyAPI | Llama 3.3 70B | 20 | 200 | ✅ | 🟡 |
  | Cerebras | Qwen3 235B | 30 | 14,400 | ✅ | 🟢 |
  | OpenRouter | Qwen3 Coder 480B | 20 | 200 | ✅ | 🟡 |
  | Api.Airforce | GPT-OSS-120B | — | — | ✅ | 🟢 |
  | GitHub Models | GPT-4o | 10–15 | 50–150 | ✅ | 🟡 |
  | NVIDIA NIM | Qwen3 235B | 40 | — | ✅ | 🟡 |
  | Hugging Face | Llama 3.3 70B | — | credit-based | ✅ | 🔴 |
  | CLōD | Gemma 4 31B IT + image/video | — | 50 (+200K tokens/day) | ✅ | 🟡 |
  | Cloudflare Workers AI | Llama 3.3 70B | — | 10K neurons | ⚠️ | 🟡 |
  | Kluster AI | DeepSeek-R1 | Undocumented | Undocumented | ✅ | 🟡 |
  | LLM7.io | DeepSeek R1 | 15-30 | Undocumented | ✅ | 🟡 |
  | OpenClaw AI | deepseek-r1 | Undocumented | 50,000 sats/day | ✅ | 🟡 |
  | Pollinations AI | openai-large + image/video/audio | — | hourly reset | ✅ | 🟡 |
  | UnoRouter | DeepSeek V4 Pro (free) | 1/model | — | ✅ | 🟡 |
  | Requesty | Nemotron 3 Ultra 550B | Undocumented | 200 | ✅ | 🟡 |
  | NovAI | GLM-4.7-Flash | 5 RPM | 10 RPD | ✅ | 🟡 |
| cheapllm.shop | DeepSeek V4.1 Flash 1017 | None (beta) | None (beta) | ✅ | 🟡 |
  | Runcrate | DeepSeek V4.1 Flash | Undocumented | weekly, dashboard only | ✅ | 🟡 |
  | CrowLLM | Grok 4.7 (free) | Undocumented | Undocumented | ✅ Yes — `https://crowllm.com/v1` | 🟡 |
  | Synap | qwen3-coder-30b | 10 | 10 | ✅ | 🟡 |
  | Munito AI | DeepSeek-V4-Flash | - | 2M-4M tokens/day | ✅ | 🔴 |
  | Kado | kado, kado-overflow | 60 | 1,000 | ✅ | 🟡 |
| Kilo AI Gateway | Nemotron 3 Ultra 550B (free) | ~3.3 (200/hour) | 200/hour per IP | ✅ | 🟡 |
| Plugsky | plugsky-micro | 30 | 100 | ✅ | 🟡 |
| BlockRun | Nemotron 3 Ultra 550B (free) | 10 | 100/hour per IP | ✅ | 🟡 |
| OVHcloud AI Endpoints | gpt-oss-120b (anonymous) | 2/model | Undocumented | ✅ | 🟡 |
| AI Horde | Llama 3.1 8B (rotating) | Undocumented | Undocumented | ✅ | 🔴 |
|aichat.fyi | staccs/Qwen3.5-9B-Ablit-Qwencoin-GGUF | Undocumented | Undocumented | ⚠️ | 🟡 |
| FreeInference | GLM-5.3 Flash | Undocumented | daily quota, amount Undocumented | ✅ | 🟡 |
| Mixlayer | Qwen 3.5 4B (free) | Undocumented | Undocumented | ✅ | 🟡 |
| Token Harbor | DeepSeek V4.1 Flash (free) | 60 | rolling 7-day allowance, amount Undocumented | ✅ | 🟡 |
| Vaaya | GPT-OSS 120B (free) | 30 | 200,000 tokens/day | ✅ | 🟡 |
|GrexLabs | DeepSeek V4 (free) | - | Unlimited* | ✅ | 🟡 |
| Malibu | GLM 5.3 Flash Uncensored | Undocumented | 1,000,000 tokens/day | ✅ | 🟡 |
| LLMTR | Nemotron 3 Ultra 550B (free) | Undocumented | daily allowance, amount unpublished | ✅ | 🟡 |
| SambaNova Cloud | gpt-oss-120b / gemma-4-31B-it (free) | 20 | 20 (+200K tokens/day) | ✅ | 🟡 |
| OriginCoder | deepseek-v4.1-flash | Undocumented | Undocumented | ✅ | 🟡 |
| Kitani | Qwen4 35B Uncensored | 20 | 200 | Yes | Medium |
| BazaarLink | DeepSeek V4.1 Flash 0731 (free) | 10 | 60 weighted units/day | Yes | Medium |
| OrcaRouter | DeepSeek V4.1 Flash 1214 (free) | 10 | 50 | Yes | Medium |
| Zro | DeepSeek V4.1 Flash (free) | Undocumented | daily allowance, amount Undocumented | ✅ | 🟡 |
| KiosAPI | GLM-4.7 Flash (free) | 5 | 50 | ✅ | 🟡 |
| Routeway | Gemma 4 26B A4B IT (free) | 20 | 200 | ✅ | 🟡 |
| Inpherio | Gemma 4 E4B (free) | Undocumented | 25 | ✅ | 🟡 | 
| Gonka Broker | DeepSeek V4 Flash (free) | Undocumented | monthly grant (~1M tok) | ✅ | 🟡 |
| dl.new | DeepSeek V4.1 Flash | Undocumented | weekly grant (10M tok) | ✅ | 🟡 |
| AetherComputee | DeepSeek V4.1 Flash | 5 | monthly grant (50M tok) | ✅ | 🟡 |
| MegaNova AI | Manta Flash 1.0 | 60 | 50/model (550 total) | ✅ | 🟡 |
| FLOPMesh | Qwen3 family (live at `/v1/models`) | 30 | 4 concurrent (rate-limited) | ✅ | 🟡 |

  > \* Mistral free tier is token-volume capped (1B tokens/month), not RPD capped.
> \* GrexLabs free tier is stated as unlimited with platform anti-abuse protections; capacity is shared and requests may be queued or shed.

  ---

  ## Code Snippets — How to Use Free LLM APIs with the OpenAI SDK

   All **OpenAI-compatible free LLM APIs** work with the same pattern. Just swap `base_url` and `api_key` — no new SDK to learn:

```python
from openai import OpenAI

# Swap these two lines to switch provider
BASE_URL = "https://api.groq.com/openai/v1"   # Groq
API_KEY  = "your-groq-key"

client = OpenAI(api_key=API_KEY, base_url=BASE_URL)

response = client.chat.completions.create(
    model="openai/gpt-oss-120b",              # change model per provider
    messages=[{"role": "user", "content": "Hello!"}],
)

print(response.choices[0].message.content)
```

**Provider base URLs:**

```python
PROVIDERS = {
    "groq":        ("https://api.groq.com/openai/v1",                     "openai/gpt-oss-120b"),
    "anyapi":      ("https://api.anyapi.ai/v1",                           "meta-llama/llama-3.3-70b-instruct"),
    "cerebras":    ("https://api.cerebras.ai/v1",                         "llama-3.3-70b"),
    "openrouter":  ("https://openrouter.ai/api/v1",                       "meta-llama/llama-3.3-70b-instruct:free"),
    "mistral":     ("https://api.mistral.ai/v1",                          "mistral-small-latest"),
    "gemini":      ("https://generativelanguage.googleapis.com/v1beta/openai/", "gemini-2.0-flash"),
    "github":      ("https://models.inference.ai.azure.com",              "gpt-4o"),
    "nvidia":      ("https://integrate.api.nvidia.com/v1",                "meta/llama-3.3-70b-instruct"),
    "huggingface": ("https://api-inference.huggingface.co/v1",            "meta-llama/Llama-3.3-70B-Instruct"),
    "zhipu":       ("https://open.bigmodel.cn/api/paas/v4/",              "glm-4-flash"),
    "pollinations": ("https://gen.pollinations.ai/v1",                    "openai-large"),  # no key needed for basic use
    "requesty":    ("https://router.requesty.ai/v1",                      "nvidia/nemotron-3-super-120b-a12b"),
    "synap": ("https://synap402.com/v1", "qwen3-coder-30b"),
    "runcrate":    ("https://api.runcrate.ai/v1",                         "deepseek-ai/DeepSeek-V4.1-Flash"),
    "merkium": ("https://chat.merkium.nl/api/v1", "ganymede-1.1"),
    "crowllm":     ("https://crowllm.com/v1",                             "grok-4.7:free"),
    "cheapllm":    ("https://cheapllm.shop/v1",                           "deepseek-v4.1-flash-1017"),
    "novai":       ("https://aiapi-pro.com/v1",                           "glm-4.7-flash"),
"munito": ("https://api.munito.ai/inference/v1", "deepseek-ai/deepseek-v4-flash"),
"kado": ("https://api.kado.so/v1", "kado"),
    "opentyphoon": ("https://api.opentyphoon.ai/v1", "typhoon-v2.5-30b-a3b-instruct"),
    "kilo": ("https://ai-gateway.kilo.ai/api/v1", "kilo-auto/free"),
    "plugsky": ("https://api.plugsky.com/v1", "plugsky-micro"),
    "blockrun": ("https://blockrun.ai/api/v1", "nvidia/nemotron-3.5-bolt"),
    "ovhcloud": ("https://oai.endpoints.kepler.ai.cloud.ovh.net/v1", "gpt-oss-120b"),
    "ai-horde": ("https://oai.aihorde.net/v1", "koboldcpp/Meta-Llama-3.1-8B-Instruct"),
    "freeinference": ("https://freeinference.org/v1", "glm-5.3-flash"),
    "mixlayer": ("https://mixlayer.ai/v1", "qwen/qwen3.5-4b-free"),
    "token-harbor": ("https://tokenharbor.ai/v1", "deepseek-v4.1-flash:free"),
    "vaaya": ("https://vaaya.ai/api/llm/v1", "vaaya/free"),
    "grexlabs": ("https://www.grexlabs.in/api/v1", "auto:free"),
    "malibu": ("https://api.malibu.tech/v1", "Solstice-AI/GLM-5.3-Flash-UNCENSORED-mlx-oQ4e-DFlash2"),
"llmtr": ("https://llmtr.com/v1", "nvidia/nemotron-3-ultra-550b-a55b"),
    "sambanova":  ("https://api.sambanova.ai/v1", "gpt-oss-120b"),
    "origincoder": ("https://origincoder.com/v1", "deepseek-v4.1-flash"),
    "kitani": ("https://api.kitani.ai/v1", "qwen/qwen4-35b-a3b"),
    "bazaarlink": ("https://api.bazaarlink.ai/v1", "deepseek/deepseek-flash-free"),
    "orcarouter": ("https://api.orcarouter.ai/v1", "deepseek/deepseek-v4.1-flash-1214-free"),
        "zro": ("https://zro.moonmath.ai/v1", "deepseek-v4.1-flash"),
            "kiosapi": ("https://api.kiosapi.id/v1", "glm-4.7-flash"),
    "clod": ("https://api.clod.io/v1", "clod/gemma-4-31b-it"),
    "routeway": ("https://api.routeway.ai/v1", "gemma-4-26b-a4b-it-chimerax:free"),
    "inpherio":    ("https://inpherio.co.uk/v1",                    "gemma4:e4b"),
    "gonka":      ("https://proxy.gonkabroker.com/v1",              "deepseek-ai/DeepSeek-V4-Flash-0731"),
    "dl.new":     ("https://api.dl.new/v1",                         "deepseek/deepseek-v4.1-flash-1214"),
    "aethercomputee": ("https://api.aethercomputee.com/v1",               "deepseek-v4.1-flash"),
    "meganova": ("https://api.meganova.ai/v1",                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             "meganova-ai/manta-flash-1.0"),
}
```

---

## Notes & Definitions

- **RPM** = requests per minute · **RPD** = requests per day · **TPM** = tokens per minute
- "Limits undocumented" means the provider does not publicly publish rate limits — expect throttling.
- All providers marked ✅ OpenAI Compat work with the `openai` Python/JS SDK by changing `base_url`.
- Providers marked ⚠️ Partial have their own SDK or require minor request format changes.
- **Trial credits and time-limited promos are excluded** — only permanent free tiers are listed.
- Entries verified as of **March 2026**. Rate limits change frequently — always check provider docs.

---

## Related Resources

Looking for something specific? These searches might help:

- **Free OpenAI-compatible APIs** → filter the table above by ✅ OpenAI Compat
- **Fastest free LLM API** → see [Groq](#groq) and [Cerebras](#cerebras)
- **Free API with no sign-up** → see [Pollinations AI](#pollinations-ai)
- **Free LLM API for images** → see [Pollinations AI](#pollinations-ai)
- **Free LLM API for Europe** → see [Mistral AI](#mistral-ai) (EU-based, no region block)
- **Free Llama API** → Cerebras, OpenRouter, GitHub Models all offer free Llama 3.3 70B
- **Free DeepSeek API** → OpenRouter, Kluster AI, LLM7.io, GitHub Models
- **Which keyless endpoints are answering right now** → [stillworks](https://stillworks.supercapybara.com) — Directories list. We check. Endpoints probed on a schedule with a real chat completion, failures published next to the successes
- **How to tell if a cheap reseller is actually serving the model you asked for** → [free-ai-api-list](https://github.com/robertclaw496-alt/free-ai-api-list#%D0%BA%D0%B0%D0%BA-%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%B8%D1%82%D1%8C-%D1%87%D1%82%D0%BE-%D0%BF%D1%80%D0%BE%D0%B2%D0%B0%D0%B9%D0%B4%D0%B5%D1%80-%D0%BE%D1%82%D0%B4%D0%B0%D1%91%D1%82-%D0%B7%D0%B0%D1%8F%D0%B2%D0%BB%D0%B5%D0%BD%D0%BD%D1%83%D1%8E-%D0%BC%D0%BE%D0%B4%D0%B5%D0%BB%D1%8C) — two heuristics you can run yourself with curl and jq: ask for a hard token cap (check `completion_tokens`, not `finish_reason`) and compare replies across model names at temperature 0. Neither is proof on its own; the section explains what corroborates a suspicion
- **Weekday-updated tracker of free LLM API tokens** → [Free LLM API Tokens](https://freellmapi.link) — weekday-updated tracker of 100+ free/free-tier LLM APIs with OpenAI compatibility, tokens/day and rate limits
- **Compare free LLM APIs across 70+ providers** → [freellm.site](https://www.freellm.site) — Open-source (MIT) directory of free LLM API tiers with rate limits, context windows and credit-card requirements; data published as JSON
- **Which free tiers cover your own usage, and what it costs after** → [Free AI API calculator](https://startupperks.co/tools/free-ai-api-calculator) - enter requests a day and tokens; shows the limit each free tier hits first, how long each free credit lasts and the monthly price on 16 models
- **Free LLM APIs, each entry dated and sourced** → [freellmapihub.com](https://freellmapihub.com) — Open-source (MIT) dataset of 62 free LLM and AI-model APIs, each with its last-verified date and a link to the provider's own docs; ongoing free tiers listed apart from trial credits, with no-card, no-phone and commercial-use flags; JSON API and CSV
  - **Free LLM API tiers compared across 209 providers** → [FreeLLM Guide](https://freellm-guide.sweetai.work) — quotas, rate limits, card requirements and commercial-use terms checked against official provider pages, with a quota calculator and providers.json/CSV downloads
- **Startup credits and free tiers for indie developers, including AI model APIs** → [IndiePerks](https://indieperks.dev) - Open-source directory of 74 startup credits, long-term free tiers and SaaS deals; each entry notes self-apply eligibility, card requirements and overage behavior, with the date it was last checked, re-checked daily; data published as JSON
- **Which free Groq limit runs out first?** → [MeetNewAI’s worked example](https://meetnewai.com/free-tokens#credit-sample) — at 2,500 counted tokens per call, GPT-OSS 120B reaches its 200,000-token daily limit after 80 calls, before the 100-request cap.
- **190 free AI services beyond LLMs — image, voice, video, GPU, deployment** → [Free AI Quotas](https://freeai.yandongli.eu.org/) — Weekly-verified catalog of 190 free/trial AI services with signup method, card requirement, exact quota numbers, China accessibility and last-verified dates; open dataset (JSON/CSV, CC BY 4.0) at [aipics/free-ai-quotas](https://github.com/aipics/free-ai-quotas)
- **628 AI/dev services with verified free tiers, checked daily** → [FreeQuota](https://freequota.pages.dev/) — Directory of free tiers beyond LLM APIs (hosting, databases, AI models and more) with limits, card requirement, expiry, models and benchmarks; a bot re-checks entries daily. MIT dataset at [Alain314159/freequota](https://github.com/Alain314159/freequota)

---
- **MCP server directory** → browse [BestMCPServers.ai](https://bestmcpservers.ai/) to discover Model Context Protocol servers for connecting LLMs to external tools

## Related Lists

More curated awesome lists from the same author:

### AI agents and automation

- [awesome-ai-agents](https://github.com/amardeeplakshkar/awesome-ai-agents) - AI agents and agent frameworks
- [awesome-long-running-ai-agents](https://github.com/amardeeplakshkar/awesome-long-running-ai-agents) - long-running autonomous AI agents
- [awesome-local-ai-coworkers](https://github.com/amardeeplakshkar/awesome-local-ai-coworkers) - local AI coworker tools
- [awesome-ai-agent-chatbots](https://github.com/amardeeplakshkar/awesome-ai-agent-chatbots) - AI agent chatbots
- [awesome-ai-email-agents](https://github.com/amardeeplakshkar/awesome-ai-email-agents) - AI email agents
- [awesome-ai-game-agents](https://github.com/amardeeplakshkar/awesome-ai-game-agents) - AI agents for games
- [awesome-agent-search-tools](https://github.com/amardeeplakshkar/awesome-agent-search-tools) - search tools for AI agents
- [awesome-agent-browser-tools](https://github.com/amardeeplakshkar/awesome-agent-browser-tools) - browser tools for AI agents
- [awesome-generative-ui-for-agents](https://github.com/amardeeplakshkar/awesome-generative-ui-for-agents) - generative UI for agents

### Coding agents and developer tools

- [awesome-remote-coding-agents](https://github.com/amardeeplakshkar/awesome-remote-coding-agents) - remote coding agents
- [awesome-cursor-coding-plugins](https://github.com/amardeeplakshkar/awesome-cursor-coding-plugins) - Cursor coding plugins
- [awesome-claude-code-agent-skills](https://github.com/amardeeplakshkar/awesome-claude-code-agent-skills) - Claude Code agent skills
- [awesome-coding-agent-video-tools](https://github.com/amardeeplakshkar/awesome-coding-agent-video-tools) - video tools for coding agents
- [awesome-agent-secrets-management](https://github.com/amardeeplakshkar/awesome-agent-secrets-management) - secrets management for agents
- [awesome-free-dev-tools](https://github.com/amardeeplakshkar/awesome-free-dev-tools) - free developer tools

### Free tools and resources

- [awesome-free-ai-tools](https://github.com/amardeeplakshkar/awesome-free-ai-tools) - free AI tools
- [awesome-free-hosting](https://github.com/amardeeplakshkar/awesome-free-hosting) - free hosting services
- [awesome-free-design-resources](https://github.com/amardeeplakshkar/awesome-free-design-resources) - free design resources
- [llmfreecredit.com](https://llmfreecredit.com) - Directory of permanently free LLM API tiers: 28 ongoing free tiers with resetting limits (27 with no credit card required), verified daily against official vendor pages. Disclosure: I maintain this site.
- [awesome-no-signup-tools](https://github.com/amardeeplakshkar/awesome-no-signup-tools) - tools with no sign-up
- [awesome-browser-extensions](https://github.com/amardeeplakshkar/awesome-browser-extensions) - browser extensions
- [awesome-open-source-alternatives](https://github.com/amardeeplakshkar/awesome-open-source-alternatives) - open source alternatives

### More awesome lists

- [awesome-run-llms-locally](https://github.com/amardeeplakshkar/awesome-run-llms-locally) - run LLMs locally
- [awesome-ai-diagram-tools](https://github.com/amardeeplakshkar/awesome-ai-diagram-tools) - AI diagram tools
- [awesome-ai-agent-3d-tools](https://github.com/amardeeplakshkar/awesome-ai-agent-3d-tools) - 3D tools for AI agents
- [awesome-ai-image-editing-tools](https://github.com/amardeeplakshkar/awesome-ai-image-editing-tools) - AI image editing tools
- [awesome-github-profile-tools](https://github.com/amardeeplakshkar/awesome-github-profile-tools) - GitHub profile tools
- [awesome-weekend-project-ideas](https://github.com/amardeeplakshkar/awesome-weekend-project-ideas) - weekend project ideas

## Contributing to awesome-free-llm-apis

See [contributing.md](contributing.md) for the full guide. The short version:

1. Fork this repo
2. Add your entry following the existing format (table + all fields)
3. Include a link to the provider's official rate limit documentation
4. Open a pull request — add the current month/year you verified it

**Rules:** No trial credits. No invite-only access. No entries missing rate limits without noting "undocumented". One entry per provider.

---

## License

[CC0 1.0](license) — public domain. Use freely, no attribution required.
