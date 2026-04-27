# LinkedIn Launch Kit — Google Cloud Next 2026 Agentic Stack

> Final post + first comment + architecture diagram spec.
> **Best post time:** Tuesday morning, 8–9 AM ET.
> Body is ~2,800 chars (well within LinkedIn's 3,000 limit).

---

## 📋 STEP 1 — POST BODY (paste into LinkedIn composer)

```
Google Cloud gives every new account $300 in credits.

That's enough to build, deploy, load-test, and observe 3 production AI agents on the platform Google announced at Cloud Next 2026.

I did it this weekend. Here's what the future of agents actually looks like.

═══════════════════════════════════════
THE 4-PILLAR PROMISE FROM CLOUD NEXT 2026
═══════════════════════════════════════
Google's pitch was simple: BUILD → EVALUATE → DEPLOY → DISCOVER, glued by the open A2A (Agent2Agent) protocol.

Most demos cover pillar 1. I went after all four.

═══════════════════════════════════════
WHAT SHIPPED
═══════════════════════════════════════

🪨 caveman-agent — text compression with a chat UI
Verbose prose IN. Terse, technically-faithful ALL-CAPS grunts OUT. Has access to Google Search for live facts.
↳ Live: https://caveman-agent-768432456747.us-central1.run.app

🔮 oracle-agent — pure A2A protocol server
Other agents (any framework, any language) can summon it over JSON-RPC. Returns mystic prophecies that are technically correct.
↳ Agent card: https://oracle-agent-768432456747.us-central1.run.app/a2a/app/.well-known/agent-card.json

📚 docs-agent — RAG over Vertex AI Search (in build)

═══════════════════════════════════════
THE KILLER DEMO — TWO AGENTS, ONE PROTOCOL
═══════════════════════════════════════
Type into caveman: "Oracle, give me wisdom on REST vs gRPC for internal microservices"

Behind the scenes:
1. Caveman's Gemini decides to call the oracle tool
2. ADK dispatches a JSON-RPC call to oracle's separate Cloud Run service
3. Oracle returns a flowery prophecy
4. Caveman crushes it into "GRPC. INTERNAL. BINARY. FAST."

Two agents. Two services. One open standard. Zero custom protocol code.

═══════════════════════════════════════
THE PLATFORM THAT MADE IT TINY
═══════════════════════════════════════
Google ADK (Agent Development Kit) is a real productivity multiplier. Each agent's logic is ~30 lines of Python. The framework gives you:

▸ get_fast_api_app() — auto-mounts ~40 HTTP endpoints (chat UI, /run_sse streaming, A2A server, eval, sessions CRUD)
▸ Runner.run_async() — the multi-turn tool-calling loop with parallel tool dispatch, retries, telemetry
▸ RemoteA2aAgent + AgentTool — call any A2A agent as if it were a local function
▸ Eval framework with rubric-based LLM-as-judge (5 rubrics, 6 cases, 5/6 passing)
▸ Vertex AI auth via Cloud Run workload identity — NO API keys in production
▸ OpenTelemetry → Cloud Trace + Logging + Monitoring (auto-instrumented)
▸ Cloud Build source-to-container deploy with one command

Skills the platform plugs in for you: scaffold, build, evaluate, deploy, publish, observe. You write what's unique. The platform writes the boilerplate.

═══════════════════════════════════════
WHAT THIS SIGNALS ABOUT THE FUTURE
═══════════════════════════════════════
1. Multi-agent systems are now a one-developer weekend project, not a team's quarter
2. A2A as an open protocol kills vendor lock-in — your Google ADK agent can talk to a LangChain agent talks to a Spring AI agent
3. Workload identity makes API keys obsolete in production
4. The bottleneck is no longer infrastructure or HTTP plumbing — it's product thinking and agent design

═══════════════════════════════════════
THE UNFILTERED STORY
═══════════════════════════════════════
Because nobody warns you, on Windows in April 2026:

▸ agents-cli v0.1.1 has POSIX-only subprocess code; "agents-cli run" silently fails
▸ Python's subprocess.Popen on Windows doesn't resolve .cmd extensions; "agents-cli deploy" can't find gcloud
▸ Fresh GCP projects need explicit IAM grants for Cloud Build's compute SA
▸ gemini-flash-latest works in AI Studio but NOT in Vertex AI — pick versioned names
▸ ADK's _OriginCheckMiddleware blocks cross-origin POSTs by default
▸ PowerShell execution policy blocks gcloud.ps1 until you Set-ExecutionPolicy

I logged each one so the next person on Windows skips the 2-hour discovery loop.

═══════════════════════════════════════
NEXT
═══════════════════════════════════════
Porting caveman to Java/Spring Boot with virtual threads (JEP 444). Because banks run Java, and the agentic stack should too. Benchmark post incoming.

All code open source. All demos live. Try them, fork them, break them. Links to repos + the official Google tutorials in the first comment 👇

@GoogleCloud @Google for Developers

#GoogleCloud #GoogleCloudNext #AI #Agents #ADK #VertexAI #CloudRun #A2A #Gemini #AIEngineering #LLM #Java #SpringBoot
```

---

## 💬 STEP 2 — FIRST COMMENT (paste right after posting)

LinkedIn buries posts with too many links in the body. Putting them in the first comment recovers ~2× reach.

```
🔗 Code repos:
↳ caveman-agent: https://github.com/naveen-kalakata/caveman-agent
↳ oracle-agent: https://github.com/naveen-kalakata/oracle-agent
↳ docs-agent: https://github.com/naveen-kalakata/docs-agent

🔗 Live demos:
↳ caveman chat UI: https://caveman-agent-768432456747.us-central1.run.app
↳ oracle agent card (A2A discovery): https://oracle-agent-768432456747.us-central1.run.app/a2a/app/.well-known/agent-card.json

🔗 Official Google tutorials & repos that made this possible:
↳ Google agents-cli quickstart: https://google.github.io/agents-cli/guide/quickstart-tutorial/
↳ google/agents-cli: https://github.com/google/agents-cli
↳ Google-Cloud-AI/agent-platform: https://github.com/Google-Cloud-AI/agent-platform
↳ A2A Inspector (test any A2A agent): https://github.com/a2aproject/a2a-inspector

Got Google Cloud's $300 free credits sitting in your account? That's literally enough to do everything I did. Start at the quickstart link above.
```

---

## 🎬 STEP 3 — VIDEO (the engagement multiplier)

LinkedIn ranks native video > image > text. A 30-second clip will 3–5× the reach of the same post without one.

**What to record:**
1. Open https://caveman-agent-768432456747.us-central1.run.app in a fresh browser tab
2. Wait for the chat UI to load
3. Type: `Oracle, give me wisdom on REST vs gRPC for internal microservices`
4. Hit send. Pause briefly while the agent thinks.
5. Watch the grunt response stream in.
6. Stop recording.

**How to record on Windows:**
- Press `Win + G` to open Xbox Game Bar → click the record button
- Or use OBS Studio (free, https://obsproject.com/)
- Or just screen-record on your phone pointed at the laptop screen — totally fine, "raw" feel often performs better

**Editing (optional, 5 min):**
- Trim the dead air at the start/end
- Add a 1-second text overlay at the start: "Two agents talking via A2A protocol — live demo"
- Export as MP4

**Upload:**
LinkedIn composer → click the video icon → upload the MP4 → post. The video plays auto-muted in feed; people will tap to unmute when intrigued.

---

## 🎨 STEP 4 — STATIC IMAGE BACKUP (if no video)

If the video doesn't happen, attach an architecture diagram instead. Build it in Excalidraw (https://excalidraw.com/) in 5 minutes — hand-drawn aesthetic outperforms polished PowerPoint on LinkedIn.

```
┌──────────────────┐
│  USER'S BROWSER  │
│   (chat UI)      │
└────────┬─────────┘
         │ HTTPS (Server-Sent Events)
         ▼
┌──────────────────────────────┐
│  CAVEMAN-AGENT (Cloud Run)   │
│                              │
│  • Google ADK runtime        │
│  • Gemini 2.5 Flash via      │
│    Vertex AI (workload ID)   │
│  • Tools: google_search,     │
│           oracle (remote A2A)│
└────────┬─────────────────────┘
         │ JSON-RPC over HTTPS (A2A protocol)
         ▼
┌──────────────────────────────┐
│  ORACLE-AGENT (Cloud Run)    │
│                              │
│  • Pure A2A server           │
│  • /.well-known/agent-card   │
│  • /a2a/app JSON-RPC endpoint│
│  • Gemini 2.5 Flash          │
└──────────────────────────────┘

   All telemetry → Cloud Trace + Logging + Monitoring
   Auth → Vertex AI workload identity (no API keys)
```

In Excalidraw:
- 3 rounded rectangles stacked vertically (browser → caveman → oracle)
- 2 arrows between them, labeled with the protocol (HTTPS/SSE on top, JSON-RPC/A2A bottom)
- A horizontal arrow on the right: "telemetry → Cloud Trace + Logging"
- Sketchy hand-drawn style on (default in Excalidraw)
- Export as PNG, attach to post.

---

## ✅ POSTING CHECKLIST

- [ ] Tuesday 8–9 AM ET (best engagement window)
- [ ] Verify both live URLs work in incognito (caveman + oracle agent card)
- [ ] Record 30-second screen capture (or skip → use static diagram)
- [ ] Paste post body, attach video/image
- [ ] Click "Post"
- [ ] Immediately add the first comment with all the links
- [ ] DM Muzaffar (JPM AM Tech CTO) the post link with: "Saw your JPM AM Technology hiring post — wrote up what I've been building. 15 min to walk through any of it?"
- [ ] Refresh after 2 hours; reply to any comments quickly (boosts algorithm)

---

## 🏷️ WHO **NOT** TO @-TAG

Avoid tagging individual Googlers (Addy Osmani, Director-level execs) without an existing connection — reads as spam, can hurt reach.

**Safe tags:** `@GoogleCloud`, `@Google for Developers` (company pages with social teams that watch for community content to amplify).

If the post takes off and someone like Addy reshares organically, that's the win. Don't reach for it manually.
