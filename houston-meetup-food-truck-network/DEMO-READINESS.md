# Demo Readiness Checklist
## Houston Meetup Food Truck Rescue Agent Network

---

## ✅ 1. Already Complete

- [x] `agent-network.yaml` authored with canonical schema v1.0.0
- [x] Broker `meetup-planning-broker` defined with A2A agent network card
- [x] Five agents defined: venue-policy, attendee-preference, food-options, budget-check, recommendation
- [x] Broker instructions written with strict 5-step coordination sequence
- [x] Final response format defined (5 sections)
- [x] OpenAI `gpt-4o-mini` LLM provider configured
- [x] All secrets and URLs parameterized — zero hardcoded values
- [x] `exchange.json` with all 7 variable declarations
- [x] Asset published to Anypoint Exchange as `houston-meetup-food-truck-network:1.0.0`
- [x] README with architecture diagram and 25-min run of show

---

## ⚙️ 2. Must Be Configured Before Live Deployment

| Variable | What to Set | Where |
|---|---|---|
| `ingressgw.url` | Flex Gateway public URL (e.g. `https://your-gw.cloudhub.io`) | Deployment config |
| `openai.apiKey` | Your OpenAI API key | Secure / secret store |
| `venuePolicyAgent.url` | Running A2A agent endpoint | Deployment config |
| `attendeePreferenceAgent.url` | Running A2A agent endpoint | Deployment config |
| `foodOptionsAgent.url` | Running A2A agent endpoint | Deployment config |
| `budgetCheckAgent.url` | Running A2A agent endpoint | Deployment config |
| `recommendationAgent.url` | Running A2A agent endpoint | Deployment config |

> **Minimum to test broker logic:** `openai.apiKey` + any single live agent endpoint.
> The broker can call whatever agents are reachable; unreachable agents return graceful errors.

---

## 👁️ 3. What Can Be Shown Live Without Deployment

These require no deployed infrastructure — show directly in Anypoint Code Builder or browser:

- [x] **agent-network.yaml walkthrough** — open the file and narrate the broker card, skills, instructions, links, and connections
- [x] **exchange.json walkthrough** — show classifier, variable declarations, no hardcoded secrets
- [x] **Anypoint Exchange asset page** — search for `houston-meetup-food-truck-network` and show the published 1.0.0 asset
- [x] **Architecture diagram** — from `README.md`, explain the broker-first coordination pattern
- [x] **A2A protocol explainer** — show that agents are simple URL references; swap any agent without touching the broker
- [x] **Variable substitution model** — explain how `${openai.apiKey}` stays out of source control

---

## 🔌 4. What Requires Real A2A Agent Endpoints

These cannot run without live services:

- [ ] End-to-end broker invocation with all 5 agents responding
- [ ] Live structured response showing all 5 output sections
- [ ] Agent trace showing which agent contributed what
- [ ] Latency / performance metrics
- [ ] Retry or fallback behavior if one agent is slow

> **Minimum viable live demo:** Deploy the broker + one stub agent that returns a canned response.
> The broker will call it and produce a partial but real end-to-end trace.

---

## 🎬 5. Safe 25-Minute Demo Flow

| Min | Action | Requires Deployment? |
|---|---|---|
| 0–2 | **Hook** — "Caterer cancelled. 60 people. 48 hours. Let's fix it." | No |
| 2–5 | **Concept** — What is Agent Fabric? Broker vs. single agent. A2A in 60 sec. | No |
| 5–8 | **YAML tour** — broker card, skills, instructions, links, connections | No |
| 8–10 | **Exchange tour** — show published asset, variable declarations, classifier | No |
| 10–15 | **Live demo OR recorded** — submit test prompt, narrate broker calling agents, show 5-section response | If live: Yes. If recorded: No |
| 15–18 | **Swap-an-agent moment** — show how to change one agent URL without touching broker logic | No |
| 18–21 | **Publish to Exchange** — already done; show the asset live in Exchange UI | No |
| 21–23 | **Q&A anchors** — broker vs. single agent, adding agents, swapping LLMs | No |
| 23–25 | **Close** — resources, docs, next steps | No |

**20 of 25 minutes require zero deployed infrastructure.**

---

## 🛟 6. Backup Plan If Deployment Is Not Ready

**Option A — Pre-recorded demo (recommended)**
- Record the test prompt → broker response locally with `openai.apiKey` + stub agents
- Play the recording at the 10–15 min slot
- Everything else is live in Exchange and Code Builder

**Option B — Static response walkthrough**
- Prepare a hardcoded sample output showing all 5 sections
- Paste it into the chat during the demo as "here is what the broker returned"
- Walk through each section explaining which agent produced it

**Option C — Broker-only mode**
- Deploy only the broker with `openai.apiKey` configured
- Set all agent URLs to a single echo/stub endpoint that returns a fixture JSON
- Broker will complete a full trace against the stub — fully functional demo

**Option D — Anypoint Exchange only**
- If nothing is deployed, the entire demo runs as a code walkthrough + Exchange asset tour
- Emphasize: "The network is defined, published, and reusable — deployment is the last mile"

---

> *Demo tip: The YAML and Exchange asset are the star of the show. A live broker call is a bonus, not a requirement.*