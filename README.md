# KURT KAAN — AI Marketing Studio for Local Businesses

**KURT KAAN** is an AI-powered digital marketing panel built by [Kurt Digital](https://kurtdigital.com.tr) in Kırşehir, Türkiye.
It lets a small agency run content, visuals, video and ads for many local businesses (salons, restaurants, wholesalers, clinics) from a single dashboard — in Turkish.

🌐 Live: [kurtkaan.com.tr](https://kurtkaan.com.tr) (private panel, login required)

> This repository is a public showcase of the product: what it does and how it is built.
> The production source code, customer data and credentials are kept private.

---

## Why

Local businesses in Türkiye need a steady flow of posts, visuals, short videos and ads, but they cannot afford a full agency team.
KURT KAAN turns one short brief ("15-second Instagram reel for a massage salon, calm tone, female voiceover") into finished, publish-ready content — and connects directly to the customer's Meta and Google Ads accounts.

## Features

### 🎨 Visual Studio (Görsel Stüdyo)
- Brief → **prompt agent** plans the composition, style, colors and text
- Multi-color input (HEX + ready palettes), styles, quality levels, reference image and logo upload
- **Automatic model selection** across several image models, scored by job type, quality, text rendering and reference needs
- **Quality control loop**: the output is checked by a vision model and auto-fixed if it fails
- Logo applied as a separate layer (never redrawn by the model)
- One design re-composed into **8 social formats** (post, story, reel cover, banner…) without cropping
- Live progress view, job history and per-job cost tracking

### 🎬 Video Production
- Script → scene plan → AI video clips → edit, in 5 / 10 / 15 / 30-second formats
- Turkish **AI voiceover** (ElevenLabs, with automatic fallback to a free TTS voice)
- Text-to-video, image-to-video and customer footage workflows
- Credit-based quota per customer package

### 📣 Ads & Social Integrations
- **Meta** (Facebook / Instagram): page + Instagram publishing, ad account access via Meta Business partner sharing
- **Google Ads**: customer accounts managed under an agency MCC
- Per-customer connection status and token handling

### 👥 Agency Operations
- Multi-customer management with packages and monthly quotas
- AI cost tracking per job (USD → TRY) to keep packages profitable
- Turkish-first UI, responsive (desktop / tablet / mobile)

## Architecture

```
            ┌────────────────────────────┐
 Browser ──▶│  FastAPI + Jinja2 panel     │
            │  (Python, SQLite)           │
            └──────┬───────────┬──────────┘
                   │           │
     background job runner    integrations
     (threads + semaphores)    │
                   │           ├─ Meta Graph API
                   ▼           └─ Google Ads API
        ┌─────────────────────────────┐
        │  AI provider layer           │
        │  • LLM: planning, prompts,   │
        │    scripts, quality checks   │
        │  • Image models (OpenAI,     │
        │    fal.ai: Flux, Nano Banana,│
        │    Seedream, NVIDIA NIM)     │
        │  • Video models (fal.ai)     │
        │  • TTS (ElevenLabs via fal)  │
        └─────────────────────────────┘
```

- **Backend:** Python, FastAPI, SQLAlchemy/SQLite
- **Frontend:** server-rendered Jinja2 templates, vanilla JS
- **Jobs:** background workers with concurrency limits, step-by-step progress, automatic retries and fallbacks
- **Deployment:** self-hosted, exposed through a Cloudflare Tunnel

## Building with Grok

We want to add Grok as a first-class provider in KURT KAAN:

| Area | Planned use of Grok |
|---|---|
| **Grok API (text)** | Campaign planning, Turkish ad copy, video scripts, prompt agent |
| **Grok Imagine** | New image + video provider in the model-selection engine |
| **Grok Voice** | Alternative Turkish voiceover engine |
| **Grok Build** | Faster development of new panel modules |

Results and comparisons will be shared publicly as we integrate.

## Roadmap

- [x] Visual Studio with auto model selection and quality control
- [x] Video production with AI voiceover
- [x] Meta + Google Ads account connections
- [ ] Grok API / Imagine / Voice integration
- [ ] Automatic ad campaign setup from a brief (Meta + Google)
- [ ] Customer self-service portal

## About

Built by **Mustafa Kurt** — founder of Kurt Digital, a digital marketing & web design agency in Kırşehir, Türkiye.

- 🌐 [kurtdigital.com.tr](https://kurtdigital.com.tr)
- 🌐 [kurtkaan.com.tr](https://kurtkaan.com.tr)

KAAN is named after my son.
