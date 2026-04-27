# LinkedIn Post — Google Cloud Next 2026 agentic stack, built on a weekend

> Final draft for posting to LinkedIn.
> Save target: ~2,400 characters body + hashtags (well within LinkedIn's 3,000 char limit).
> Best posting time: Tuesday morning, 8–9am ET.

---

Google Cloud Next 2026 pitched a 4-pillar agentic platform.

I went home with $300 in credits and built the whole thing in 48 hours.

The 4 pillars Google laid out: BUILD → EVALUATE → DEPLOY → DISCOVER (with A2A as the connective tissue). Most "I built an agent" demos cover pillar 1. I wanted all four. Here's what shipped:

🪨 **caveman-agent** — text compression agent
Crushes verbose technical text into ALL-CAPS grunts while preserving every error code, file name, and function identifier. Uses the Gemini `google_search` tool for live facts.
↳ Live: https://caveman-agent-768432456747.us-central1.run.app
↳ Code: https://github.com/naveen-kalakata/caveman-agent

🔮 **oracle-agent** — A2A protocol server
Speaks in cryptic-but-technically-correct prophecies. Other agents (in any language, any framework) can summon it over the open Agent2Agent protocol.
↳ Agent card: https://oracle-agent-768432456747.us-central1.run.app/a2a/app/.well-known/agent-card.json
↳ Code: https://github.com/naveen-kalakata/oracle-agent

📚 **docs-agent** — RAG with Vertex AI Search (in build)
↳ Code: https://github.com/naveen-kalakata/docs-agent

**The killer demo: the caveman autonomously calls the oracle.**
Type "Oracle, give me wisdom on REST vs gRPC for internal microservices" into caveman's chat. Behind the scenes:
1. Caveman's Gemini decides to invoke the oracle tool
2. ADK dispatches a JSON-RPC call to oracle's Cloud Run service
3. Oracle responds with a flowery prophecy
4. Caveman crushes it into "GRPC. INTERNAL. BINARY. FAST."

Two agents. Two Cloud Run services. One open standard. Zero custom protocol code.

**The stack that made this small:**
✅ Google ADK (Agent Development Kit) — the agent runtime + auto-mounted FastAPI routes
✅ Vertex AI for Gemini 2.5 Flash with workload-identity auth (no API keys in production)
✅ Cloud Run scale-to-zero with Cloud Build source-to-container deploys
✅ A2A protocol (open spec, vendor-neutral) for inter-agent calls
✅ ADK's eval framework with rubric-based LLM-as-judge scoring (5/6 cases passing)
✅ Cloud Trace + Logging + Monitoring auto-instrumented by ADK

**The unfiltered story (because nobody warns you):**
- `agents-cli` v0.1.1 has Windows-specific subprocess detachment bugs — `start_new_session=True` is POSIX-only
- Python's `subprocess.Popen` on Windows doesn't resolve `.cmd` extensions, so `agents-cli deploy` fails to find gcloud
- Fresh GCP projects (post-2024) need explicit IAM grants for Cloud Build's default service account
- `gemini-flash-latest` works in AI Studio but NOT in Vertex AI — pick a versioned name like `gemini-2.5-flash`
- ADK's `_OriginCheckMiddleware` blocks cross-origin POSTs by default — set `ALLOW_ORIGINS` or you get 403s
- PowerShell execution policy blocks `gcloud.ps1` until you `Set-ExecutionPolicy`

None are in the docs. I logged each one so the next person on Windows skips the 2-hour discovery loop.

**The takeaway:**
Google's agentic platform is real and working. The 4 pillars from the Cloud Next keynote map 1:1 to actual CLI commands. Vertex AI workload identity is genuinely elegant — no keys to rotate, just service accounts. A2A as an open protocol means your agents can talk to anyone's agents.

It's also v0.1.1. Friction is proportional to how off-Linux your dev environment is. The platform itself is production. The tools around it are catching up.

**Next up:** I'm porting the caveman to Java/Spring Boot with virtual threads (JEP 444) to test concurrent-conversation scaling. Banks run Java; the agentic stack should too.

Code is all open source. Demos are live. Try them, break them, fork them.

#GoogleCloud #GoogleCloudNext #AI #Agents #ADK #VertexAI #CloudRun #A2A #Gemini #AIEngineering #LLM #JavaSpringBoot
