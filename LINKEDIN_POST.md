# LinkedIn post — draft

---

I built 3 production-grade AI agents on Google's new agentic stack in a weekend. Here's the unfiltered journey, including the bugs nobody told me about.

**The setup**
At Google Cloud Next, Google pitched a 4-pillar agentic platform: BUILD → EVALUATE → DEPLOY → DISCOVER. I had $300 in GCP credits, a Java/Spring Boot background, zero Python experience, and one weekend.

**What I shipped**

🪨 **CAVEMAN AGENT** — compresses verbose technical text into terse, ALL-CAPS grunts.
- Custom prompt engineering with explicit output rules + worked examples
- Google Search tool integration for live facts
- 6 evaluation cases, LLM-as-judge scoring across 5 rubrics, 5/6 passing
- Live: https://caveman-agent-768432456747.us-central1.run.app
- Code: https://github.com/naveen-kalakata/caveman-agent

🔮 **ORACLE AGENT** — a mystic agent that exposes the Agent2Agent (A2A) protocol so other agents can summon technical wisdom.
- Built on the `adk_a2a` template — interoperable with agents in any framework that speaks A2A
- Vertex AI authentication via Cloud Run service account (no API keys in production)
- Live: https://oracle-agent-768432456747.us-central1.run.app
- Code: https://github.com/naveen-kalakata/oracle-agent

📚 **DOCS AGENT (scaffolded)** — RAG agent for grounded Q&A using Vertex AI Search. Code complete; datastore provisioning is next session.
- Code: https://github.com/naveen-kalakata/docs-agent

**The stack**
- Google ADK (Agent Development Kit) for agent definitions
- Gemini 2.5 Flash via Vertex AI
- FastAPI + Uvicorn (auto-mounted by ADK)
- Cloud Run (scale-to-zero) with Cloud Build for source-to-container deploys
- A2A protocol for inter-agent communication
- ADK eval framework with rubric-based LLM-as-judge

**The unfiltered story — what nobody warned me about**

The marketing slides make it look like 4 commands. The reality on Windows in April 2026:
- `agents-cli` v0.1.1 has a Windows-specific subprocess detachment bug — `start_new_session=True` is POSIX-only, the background `adk api_server` never actually starts. Workaround: use `playground` (foreground) instead of `run` (background).
- Python's `subprocess.Popen` on Windows doesn't resolve `.cmd` extensions, so `agents-cli deploy` can't find `gcloud`. Workaround: read the printed gcloud command and run it manually with the full path.
- Fresh GCP projects (post-2024) have stricter IAM defaults — Cloud Build's default service account is missing `roles/cloudbuild.builds.builder` and `roles/logging.logWriter`. First deploy fails with cryptic 403s on storage.
- gcloud's bundled Python can't update its own components in non-interactive mode — needs `CLOUDSDK_PYTHON` pointed at a copy.
- The model name `gemini-flash-latest` works in AI Studio but NOT in Vertex AI — pick a versioned name like `gemini-2.5-flash`.
- ADK's `_OriginCheckMiddleware` blocks cross-origin POSTs by default — set `ALLOW_ORIGINS` env var or you'll get 403 "Forbidden: origin not allowed" the moment you try to chat.
- PowerShell's default execution policy blocks `gcloud.ps1` until you `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`.

None of these are in the tutorial. I logged each in a memory file so the next person on Windows doesn't lose 2 hours.

**The takeaway**

Google's agentic stack is real and powerful — Vertex AI auth via Cloud Run service accounts is genuinely elegant (no key rotation), and `agents-cli` collapses what used to be a week of YAML into a `create` + `deploy` flow. But it is **v0.1.1**. The four marketing pillars work, with friction proportional to how off-Linux your dev environment is.

If you're a Java dev like me eyeing this: ADK Java exists, ships alongside Python, and the concepts map 1:1 to Spring Boot beans. You can build agents in Java today — just be aware Python ADK is ~6 months ahead in template/example coverage.

If you've been waiting to ship an agent: stop waiting. The barrier is now an afternoon, not a quarter. The friction is real but local. The platform itself is production.

#GoogleCloud #AI #Agents #ADK #VertexAI #CloudRun #GCP #AIEngineering #LLM #Gemini

---

## Notes for editing

- Hook line is the boast — drop or soften if it feels too loud.
- The "unfiltered story" section is honest dirt — keep it; people scroll for war stories, not glossy success.
- URLs are live as of writing. Cloud Run services are scale-to-zero so they cold-start in 5–10s on first hit; subsequent hits are fast.
- If the Cloud Run links go private later (e.g. you remove `allUsers` invoker role), they'll 403 — set expectations or remove the URL.
- LinkedIn caps posts around 3000 chars; this is ~2400. Add 1–2 personal lines (why you started, what you'll build next) to make it feel less like a press release.
- Tag people if relevant: @Google Cloud Developers, ADK contributors, etc.
