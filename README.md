# Applied AI portfolio

Case studies of the business systems I have built with AI tools for my own companies: what each one is, how it was built, what stack it runs on, and its real status. Source code for proprietary products stays private; the reusable engineering is published in the repos linked below.

Status labels: **Live** (in production and public), **In use** (running internally), **Pre-launch** (built, not yet open to users), **In development**, **Inactive**.

## Public repositories

| Repo | What it shows | Status |
|---|---|---|
| [multi-agent-content-ops](https://github.com/katherinesetaro/multi-agent-content-ops) | Chief of Staff orchestrator, 8 specialist and reviewer subagents, rule-injection hooks, work board | In use |
| [seamless-loop-video](https://github.com/katherinesetaro/seamless-loop-video) | Optical-flow video looping, RIFE / Demucs / Real-ESRGAN on Modal GPUs, streaming-spec gate, QA measurements | In use |
| [short-form-video-pipeline](https://github.com/katherinesetaro/short-form-video-pipeline) | Script to TTS to word-timed vertical video; reel builder with safe-zone gates; budget-capped image-to-video client | In use |
| [reverse-context](https://github.com/katherinesetaro/reverse-context) | Repo or website URL to LLM-ready context, no model key needed | In use |

## Case studies

### 1. KANSIQ Platform: "An AI partner that remembers every deal"
**Status: Pre-launch (private repository).** The public site lists it as coming soon with an early-access list.

A member workspace for small businesses and creators who want partnerships with larger companies. Built as a Next.js app on Vercel with Supabase for auth and data. The design turns each tool of the KANSIQ Partnership Bundle into an app module, with AI agents doing the research and drafting steps and the member reviewing and choosing; five buyer-persona agents and per-member memory are specified and in development. Private repo: 36 commits between July and November 2026 across a `main` and a `platform-v1` branch. Member routes are switched off in production behind a waitlist redirect until launch.

*Not published:* product logic, prompts, persona definitions, schema.

### 2. kansiq.com: company and product site
**Status: Live** at [www.kansiq.com](https://www.kansiq.com).

Landing page and sales site for the KANSIQ Partnership Bundle ("Find. Qualify. Pitch. Partner."), served from the same Next.js app on Vercel. Work includes Open Graph link previews, canonical URL, `robots.txt` and `sitemap.xml`, a privacy policy based on an audit of the site's real cookies, forms and third parties, a compact video sales card, buy buttons routed to the checkout provider, and member routes redirected to the waitlist pop-up. Deployed with the Vercel CLI after a local production build.

### 3. getkns-solutions.com: KNS Solutions
**Status: Live** at [www.getkns-solutions.com](https://www.getkns-solutions.com).

KNS Solutions supplies high-compute AI infrastructure to highly regulated environments (federal, enterprise and healthcare). Its site presents it as "a verified SDVOSB, WOSB, and VOSB strategic partner supporting enterprise, healthcare, and public-sector operations" (from the live site). Designed and built on Squarespace by me, with parts updated through ChatGPT Codex, including the capability content. The site presents six IT hardware categories and four service pillars (Responsive Sourcing, Authorized Product Access, Clear Documentation, Coordinated Fulfillment).

Behind the site, KNS runs on ChatGPT and Codex: a custom GPT for RFQ tracking and submission, solicitation analysis and quotations for high-end compute for federal agencies, a fixed seven-section quotation template, an independent checker agent before any deliverable, company governance, and a separate LinkedIn marketing agent. Quotations and client data stay private.

### 4. BF Beauty and BF Beauty Studio
**Status: Live** store at bestfriendbeauty.skin (Shopify).

Curated Korean skincare store. **BF Beauty Studio** is its creative and marketing arm: campaign creative, short-form video, product storytelling, UGC and AI-assisted production, with its own brand brief and a library of about 150 of its own images and videos. Around them: the Studio's campaign and portfolio site (a sandbox, not final) built with OpenAI's ChatGPT Sites and Codex (6 commits, September 2026: campaign videos, an inquiry form, product titles corrected against the store), a gated post builder that fetches the product live from the store and refuses to render unless every word on the image is the product page's own wording, and a weekly trend plan checked against the live catalog.

### 5. Capability Statement Readiness Scanner
**Status: Prototype, not live.** A free entry point for the KANSIQ Platform. A business uploads or pastes its capability statement and gets an IQ Score across 10 procurement levers that corporate and federal buyers screen for, with rewrite suggestions reserved for the paid plan. The first version was built in Overskill (an AI app builder). The scanner front end and scoring dashboard were then rebuilt in the platform's Next.js app, where they currently show a sample result while the AI scoring engine is connected. The route is switched off until launch.

### 6. Digital products
- **KANSIQ Partnership Bundle** (**Live**): a partnership system with 13 tools, a Target 100 Company Builder and 10 outreach emails. Sold through kansiq.com and marketplaces. Product content is not published here.

The listing images, covers and launch assets were produced with the pipelines above.

### 7. AI sales agent integration
**Status: In development (private).** A customized deployment of [Harvey](https://github.com/ethanplusai/harvey) (MIT, by Ethan Rogers), an autonomous outbound sales agent that runs on a Claude Code subscription. My additions: multi-mailbox SMTP sending, Apollo lead imports, a site-facts collector, a Docker vault for credentials and a watchdog. Prospect data and targeting rules stay private.

### 8. Context engineering and operating rules
**Status: In use.** One rule index loaded into every Claude Code session by hooks, a per-message checklist, per-brand `BRAND.md` / `SOURCES.md` files, a persistent memory store, and a work board where each scheduled job must point to a proof file. Templates are in [multi-agent-content-ops](https://github.com/katherinesetaro/multi-agent-content-ops/tree/main/context).

## Tools and services I build with

Claude Code (agents, skills, hooks, MCP), ChatGPT Codex, Modal (serverless GPU), Vercel, Supabase, Next.js, Shopify, Squarespace, Composio, Tavily, FFmpeg, OpenCV, faster-whisper, Fish Audio, Kie, RunComfy, Playwright.
