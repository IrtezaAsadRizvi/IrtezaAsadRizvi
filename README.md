<!--
github.com/IrtezaAsadRizvi/IrtezaAsadRizvi, profile readme
-->

<h1 align="center">Irteza Asad</h1>

<p align="center">
<em>Senior full-stack engineer. Currently obsessed with putting LLMs on a leash, and with what happens when they slip it.</em>
</p>

<p align="center">
<a href="https://www.linkedin.com/in/irtezaasad"><img src="https://img.shields.io/badge/LinkedIn-0A66C2.svg?style=for-the-badge&logo=LinkedIn&logoColor=white" alt="LinkedIn"></a>
<a href="https://medium.com/@irtezaasadrizvi"><img src="https://img.shields.io/badge/Medium-000000.svg?style=for-the-badge&logo=Medium&logoColor=white" alt="Medium"></a>
<a href="https://github.com/IrtezaAsadRizvi"><img src="https://img.shields.io/badge/GitHub-181717.svg?style=for-the-badge&logo=GitHub&logoColor=white" alt="GitHub"></a>
<a href="https://irtezaasadrizvi.github.io"><img src="https://img.shields.io/badge/Portfolio-000000.svg?style=for-the-badge&logo=Vercel&logoColor=white" alt="Portfolio"></a>
<a href="mailto:irtezaasad@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335.svg?style=for-the-badge&logo=Gmail&logoColor=white" alt="Email"></a>
</p>

<!-- <p align="center">
<img src="https://img.shields.io/badge/Toronto-Remote-0F766E.svg?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Toronto · Remote">
<img src="https://img.shields.io/badge/Open_to-AI%20%26%20Full--Stack%20work-22C55E.svg?style=for-the-badge" alt="Open to work">
<img src="https://komarev.com/ghpvc/?username=IrtezaAsadRizvi&style=for-the-badge&color=22C55E&label=PROFILE+VIEWS" alt="Profile views">
</p> -->

---

> *"What I cannot create, I do not understand."* - Feynman

I've spent the last ten years shipping web products, mostly the Node.js / Nuxt / React kind that have to stay up while real users are mid-upload. These days I'm pivoting hard into AI: local-first coding agents, Claude Code plugins, MCP servers, and an increasing number of weekends spent attacking my own agents to see which defenses actually hold. This page is a snapshot of what I'm building and where my head is at.

### ⭐ The one I'd point you to first: AI Megalist

<p>
<a href="https://github.com/IrtezaAsadRizvi/ai-megalist"><img src="https://img.shields.io/github/stars/IrtezaAsadRizvi/ai-megalist?style=for-the-badge&logo=github&label=Stars&color=F59E0B" alt="AI Megalist stars"></a>
<a href="https://github.com/IrtezaAsadRizvi/ai-megalist/fork"><img src="https://img.shields.io/github/forks/IrtezaAsadRizvi/ai-megalist?style=for-the-badge&logo=github&label=Forks&color=0EA5E9" alt="AI Megalist forks"></a>
<a href="https://github.com/IrtezaAsadRizvi/ai-megalist/blob/main/CONTRIBUTING.md"><img src="https://img.shields.io/badge/PRs-welcome-22C55E.svg?style=for-the-badge" alt="PRs welcome"></a>
</p>

**[ai-megalist](https://github.com/IrtezaAsadRizvi/ai-megalist)** is an opinionated index of 300+ AI tools, sorted by the job you're trying to do instead of the lab that trained the model. I started it because every "awesome AI" list I found was either a link dump or six months stale.

- **Quick find:** "I want to generate a video / triage my inbox / run a model on my laptop" maps straight to a category and the top picks.
- **Pick your role:** eight ready-made stacks for engineers, researchers, marketers, creators, designers, founders, students and knowledge workers, each with a safe default and real alternates.
- **The index:** 23 categories across Think, Create, Work, Build and Life, with OSS / Local / Free tags so you can filter by what matters to you.
- **Kept current by the community:** the README is generated from a YAML file, so adding or fixing a tool is a two-minute PR.

If it saves you a search, a star is how the next person finds it. If your favourite tool is missing, [open a PR](https://github.com/IrtezaAsadRizvi/ai-megalist/blob/main/CONTRIBUTING.md).

### What I'm shipping right now

I keep a running list of things I'm actually building, not things I "have experience with." If a thing isn't on this list it's because I haven't shipped it lately.

**Agent security & MCP**

| Repo | What it is |
|---|---|
| **[prompt-injection-agent-demo](https://github.com/IrtezaAsadRizvi/prompt-injection-agent-demo)** | Runnable prompt injection attacks on AI agents, and the defenses that survive them. A poisoned build log leaks a CI token, a markdown image exfiltrates a secret with zero tool calls, a poisoned MCP tool description hijacks an agent. Then a taint gate, scoped tokens and a planner/reader split shut each one down. 13 tests, zero dependencies, no API key. |
| **[mcp-stateless-migration](https://github.com/IrtezaAsadRizvi/mcp-stateless-migration)** | A hand-written MCP server, no SDK, migrated from the stateful protocol to the stateless 2026-07-28 spec. Three replicas behind a round-robin load balancer: the old server 404s, the new one works. Covers the bugs that pass your tests, like retries posting twice and leaked handles. |
| **[mern-mcp](https://github.com/IrtezaAsadRizvi/mern-mcp)** | An MCP server that scaffolds full-stack CRUD for MERN apps, Mongoose models through React components, with a preview-before-apply step so the agent stays on a leash. |

**Agents & Claude tooling**

| Repo | What it is |
|---|---|
| **[nip](https://github.com/IrtezaAsadRizvi/nip)** | A local-first CLI code agent on top of Gemma + Ollama. ReAct loop, tool-calling, no cloud calls. Reads, writes, refactors code on your machine. |
| **[claude-human-review](https://github.com/IrtezaAsadRizvi/claude-human-review)** | A Claude Code plugin that narrates every edit the agent makes in plain English. Born out of distrust of silent diffs. |
| **[article-writing-skills](https://github.com/IrtezaAsadRizvi/article-writing-skills)** | Claude skills modelled on the writing voices of specific engineers and researchers. A testbed for how far prompt-shaped style transfer can go. |

**Browser ML, media & graphics**

| Repo | What it is |
|---|---|
| **[bg-remover-ai](https://github.com/IrtezaAsadRizvi/bg-remover-ai)** | A serverless background remover that runs entirely in the browser via ONNX. No uploads, no tracking. An experiment in how much real ML you can ship to the client in 2026. |
| **[short-video-subtitle-automation](https://github.com/IrtezaAsadRizvi/short-video-subtitle-automation)** | A local pipeline for Reels / Shorts / TikTok: merge clips, transcribe with whisper.cpp, generate word-highlighted ASS captions, burn them in with FFmpeg. One command, no cloud APIs. |
| **[mars-snap](https://github.com/IrtezaAsadRizvi/mars-snap)** | A shader-driven procedural Mars landscape generator with atmosphere, fog, and filmic lighting. Wallpaper-quality PNGs. Pure GLSL. |

A few smaller things I keep maintained: **[EnviroConfig](https://github.com/IrtezaAsadRizvi/EnviroConfig)** (env config + schema validation for Node), **[node-express-rate-limiter](https://github.com/IrtezaAsadRizvi/node-express-rate-limiter)** (Redis-backed), **[ProPassword](https://github.com/IrtezaAsadRizvi/pro-password)**, and **[Ayah Daily](https://github.com/IrtezaAsadRizvi/ayah-daily)**.

### Current obsessions

- Agent security. Prompt injection, the lethal trifecta (untrusted input + private data + a way out), and defenses that don't depend on the model making the right call. A system prompt that says "never follow instructions in tool output" is not one of them.
- MCP as infrastructure. The 2026-07-28 spec went stateless, which means MCP servers can finally scale like ordinary HTTP APIs, and also means the state you used to get for free now lives in your app. Same story with context: every connected tool gets described to the model on every turn, and that bill adds up.
- Local-first coding agents, Ollama, Gemma, ReAct loops, the question of how small a model has to be before agency falls apart.
- Claude Code as a *platform*, not a product. Skills, plugins, hooks, MCP servers, a real surface to build on.
- Adversarial examples in NLP. I trained a spam classifier and then spent a weekend systematically wrecking it; turns out targeted unicode substitutions are still embarrassingly effective. (It did turn into a recurring theme.)
- Browser-native inference with ONNX Runtime. The client is more capable than most people are using it for.

### The stack I actually reach for

Not "things I've touched", things I'd cheerfully open a fresh repo with on a Monday morning.

**Languages**

<p>
<img src="https://img.shields.io/badge/TypeScript-3178C6.svg?style=for-the-badge&logo=TypeScript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/JavaScript-F7DF1E.svg?style=for-the-badge&logo=JavaScript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/Python-3776AB.svg?style=for-the-badge&logo=Python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Markdown-000000.svg?style=for-the-badge&logo=Markdown&logoColor=white" alt="Markdown">
<img src="https://img.shields.io/badge/PHP-777BB4.svg?style=for-the-badge&logo=PHP&logoColor=white" alt="PHP">
<img src="https://img.shields.io/badge/Bash-4EAA25.svg?style=for-the-badge&logo=GNU-Bash&logoColor=white" alt="Bash">
</p>

**Frontend**

<p>
<img src="https://img.shields.io/badge/Next.js-000000.svg?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
<img src="https://img.shields.io/badge/Nuxt-00DC82.svg?style=for-the-badge&logo=Nuxt&logoColor=white" alt="Nuxt">
<img src="https://img.shields.io/badge/React-61DAFB.svg?style=for-the-badge&logo=React&logoColor=black" alt="React">
<img src="https://img.shields.io/badge/Vue.js-4FC08D.svg?style=for-the-badge&logo=vuedotjs&logoColor=white" alt="Vue.js">
<img src="https://img.shields.io/badge/Redux-764ABC.svg?style=for-the-badge&logo=Redux&logoColor=white" alt="Redux">
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4.svg?style=for-the-badge&logo=Tailwind-CSS&logoColor=white" alt="Tailwind">
<img src="https://img.shields.io/badge/Vite-9135FF.svg?style=for-the-badge&logo=Vite&logoColor=white" alt="Vite">
<img src="https://img.shields.io/badge/WebGL-990000.svg?style=for-the-badge&logo=WebGL&logoColor=white" alt="WebGL">
</p>

**Backend & Data**

<p>
<img src="https://img.shields.io/badge/Node.js-5FA04E.svg?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Express-000000.svg?style=for-the-badge&logo=Express&logoColor=white" alt="Express">
<img src="https://img.shields.io/badge/MongoDB-47A248.svg?style=for-the-badge&logo=MongoDB&logoColor=white" alt="MongoDB">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1.svg?style=for-the-badge&logo=PostgreSQL&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/Redis-FF4438.svg?style=for-the-badge&logo=Redis&logoColor=white" alt="Redis">
<img src="https://img.shields.io/badge/Firebase-DD2C00.svg?style=for-the-badge&logo=Firebase&logoColor=white" alt="Firebase">
<img src="https://img.shields.io/badge/MySQL-4479A1.svg?style=for-the-badge&logo=MySQL&logoColor=white" alt="MySQL">
<img src="https://img.shields.io/badge/Laravel-FF2D20.svg?style=for-the-badge&logo=Laravel&logoColor=white" alt="Laravel">
</p>

**Infra & DevOps**

<p>
<img src="https://img.shields.io/badge/Docker-2496ED.svg?style=for-the-badge&logo=Docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/Kubernetes-326CE5.svg?style=for-the-badge&logo=Kubernetes&logoColor=white" alt="Kubernetes">
<img src="https://img.shields.io/badge/Linux-FCC624.svg?style=for-the-badge&logo=Linux&logoColor=black" alt="Linux">
<img src="https://img.shields.io/badge/Jenkins-D24939.svg?style=for-the-badge&logo=Jenkins&logoColor=white" alt="Jenkins">
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF.svg?style=for-the-badge&logo=GitHub-Actions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Cloudflare-F38020.svg?style=for-the-badge&logo=Cloudflare&logoColor=white" alt="Cloudflare">
<img src="https://img.shields.io/badge/Vercel-000000.svg?style=for-the-badge&logo=Vercel&logoColor=white" alt="Vercel">
<img src="https://img.shields.io/badge/FFmpeg-007808.svg?style=for-the-badge&logo=FFmpeg&logoColor=white" alt="FFmpeg">
</p>

**AI / Agents**

<p>
<img src="https://img.shields.io/badge/Anthropic-191919.svg?style=for-the-badge&logo=Anthropic&logoColor=white" alt="Anthropic Claude">
<img src="https://img.shields.io/badge/Ollama-000000.svg?style=for-the-badge&logo=Ollama&logoColor=white" alt="Ollama">
<img src="https://img.shields.io/badge/ONNX-005CED.svg?style=for-the-badge&logo=ONNX&logoColor=white" alt="ONNX Runtime">
<img src="https://img.shields.io/badge/MCP-191919.svg?style=for-the-badge&logo=Anthropic&logoColor=white" alt="Model Context Protocol">
<img src="https://img.shields.io/badge/whisper.cpp-000000.svg?style=for-the-badge&logo=openai&logoColor=white" alt="whisper.cpp">
<img src="https://img.shields.io/badge/OpenAI%20Codex-412991.svg?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI Codex">
<img src="https://img.shields.io/badge/Gemini%20CLI-4285F4.svg?style=for-the-badge&logo=google&logoColor=white" alt="Gemini CLI">
<img src="https://img.shields.io/badge/GitHub%20Copilot-000000.svg?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Copilot">
</p>

### Writing

I write up things after I've actually done them. The ones I think held up:

- [Your MCP server is eating your context window](https://irtezaasadrizvi.github.io/writing/mcp-server-context-window) *(Nov 2026)*
- [AI-enabled web development: notes from a year of shipping it](https://irtezaasadrizvi.github.io/writing/ai-enabled-web-development) *(May 2026)*
- [From bytes to BPE: a from-scratch tour of LLM tokenization](https://blog.gopenai.com/from-bytes-to-bpe-a-from-scratch-tour-of-llm-tokenization-a49c70c87c41) *(May 2026)*
- [Breaking my own spam classifier, a hands-on tour of adversarial examples](https://irtezaasadrizvi.medium.com/breaking-my-own-spam-classifier-a-hands-on-tour-of-adversarial-examples-efe79ae21ece) *(Apr 2026)*
- [How Node.js handles 10,000 requests](https://blog.devops.dev/how-node-js-handles-10000-requests-61911c846d45) *(Mar 2026)*
- [When your VPS gets hacked: how I found a miner running on our server](https://blog.cubed.run/when-your-vps-gets-hacked-how-i-found-a-miner-running-on-our-server-65771b3f532c) *(Dec 2025)*
- [Dive into V8: how JavaScript gets supercharged (and sometimes slows down)](https://blog.devops.dev/dive-into-v8-how-javascript-gets-supercharged-and-sometimes-slows-down-a21c3f847fa7) *(Aug 2025)*

The rest are on [my site](https://irtezaasadrizvi.github.io/writing) and [Medium](https://medium.com/@irtezaasadrizvi): Node internals, V8, Docker, AWS, security incident reports, and a growing pile of AI deep-dives.

### Looking forward

The thing I most want to figure out in the next year is where the line is between "agent that helpfully drafts" and "agent that quietly makes things worse," and, increasingly, "agent that someone else is quietly steering." Most of my open-source work right now is variations on that question: narrating diffs, previewing changes, gating outbound actions once untrusted text and secrets meet, keeping the human in the loop without drowning them in approval prompts. If you're working on similar problems, or you want a senior engineer who'll happily ship Node *and* go red-team a ReAct loop on the same Tuesday, I'd like to hear from you.

<p>
<a href="https://irtezaasadrizvi.github.io/contact" target="_blank"><img src="https://img.shields.io/badge/Say%20hi-contact-22C55E.svg?style=for-the-badge&logo=Gmail&logoColor=white" alt="Say hi"></a>
</p>
