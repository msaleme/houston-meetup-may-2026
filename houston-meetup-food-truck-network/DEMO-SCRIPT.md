# 25-Minute Demo Script
## Houston Meetup Food Truck Rescue — MuleSoft Agent Fabric

> **Presenter guide:** Speaker notes are in *italics*. Screen actions are in `code blocks`. Spoken words are in plain text.

---

## SEGMENT 1 — The Hook (0:00 – 2:00)

**Screen:** Nothing open yet. Start with a blank VS Code or slide.

---

"Picture this. It's Thursday night. You get a text from your Houston meetup venue contact:
'Hey — the catering company just cancelled. 60 people. Tomorrow at 7pm. $1,200 budget.
Several attendees are vegan, gluten-free, or have nut allergies. And your venue doesn't allow open flames.'

You have 24 hours. What do you do?"

*Pause.*

"Today I'm going to show you how a MuleSoft Agent Fabric network — five AI agents coordinated by a single broker — can solve this in seconds. Not because AI is magic, but because the network is *designed* to coordinate the right expertise in the right order."

*Open VS Code. Navigate to the `houston-meetup-food-truck-network` workspace folder.*

---

## SEGMENT 2 — What Is Agent Fabric? (2:00 – 5:00)

**Screen:** `agent-network.yaml` — top of file, `schemaVersion` and `label` visible.

---

"MuleSoft Agent Fabric is the platform layer for building and governing networks of AI agents. Think of it like API-led connectivity — but for agents."

"In API-led, you have Experience, Process, and System layers. In Agent Fabric, you have **agents** and **brokers**."

*Scroll slowly to the `brokers` section.*

"An **agent** is a specialist. It knows one thing deeply — venue rules, dietary preferences, budget math. Each agent is an independent service with an A2A endpoint."

"A **broker** is the coordinator. It holds the orchestration logic, the instructions, and the sequence. It decides which agents to call, in what order, and how to assemble the final answer."

"The key insight: **the broker owns the workflow. The agents own the expertise.** You can swap any agent without touching the broker. You can add a new agent — say, a 'parking availability agent' — with two lines of YAML."

*Point to the `links` section in the broker spec.*

"This is the agent network. Five links. One broker. Let's walk through it."

---

## SEGMENT 3 — YAML Walkthrough (5:00 – 8:00)

**Screen:** `agent-network.yaml` — scroll through the file section by section.

---

### Broker Card (5:00 – 6:00)

*Scroll to `card:` inside `meetup-planning-broker`.*

"Every broker publishes an A2A agent card — this is the broker's identity document. It says: here's my name, here's my URL, here's what I can do, here are examples of questions I can answer."

"The `skills` block is what Agentforce or any consuming application uses to discover this broker. The `food-truck-rescue` skill has example prompts baked in."

`Show the examples block:`
```
"We have 60 attendees at Midtown Arts Center. Budget is $1,200..."
```

"An orchestrating system sees this example and knows to route food planning questions here."

### Broker Instructions (6:00 – 7:00)

*Scroll to `spec.instructions`.*

"This is the broker's brain. Natural language instructions that tell the LLM — in this case OpenAI gpt-4o-mini — exactly how to coordinate the five agents."

"Step 1: venue-policy-agent. Step 2: attendee-preference-agent. And so on, in strict sequence. The final response must be returned in five labeled sections."

"No code. No Mule flows for the orchestration logic. Just instructions."

### Agents and Connections (7:00 – 8:00)

*Scroll to `agents:` section.*

"The five agents are simple references. Label, protocol A2A, platform CloudHub2. That's it. The agent doesn't live here — it lives at its own URL. The network just knows how to reach it."

*Scroll to `connections:`.*

"Connections wire the references to real URLs — all parameterized. `${venuePolicyAgent.url}`. `${openai.apiKey}`. Nothing hardcoded. No secrets in source control."

---

## SEGMENT 4 — Exchange Asset Tour (8:00 – 10:00)

**Screen:** Switch to browser. Open Anypoint Exchange. Search for `houston-meetup-food-truck-network`.

---

"Let's look at what we published. The asset is live in Anypoint Exchange right now."

*Open the asset page. Show the asset name, version 1.0.0, classifier `agent-network`.*

"This is a first-class Exchange asset — same as an API spec, a connector, or a Mule template. It has a version, a classifier, and it's discoverable by your entire organization."

*Switch back to VS Code. Open `exchange.json`.*

"The `exchange.json` is the asset's manifest. Look at the `metadata.variables` section."

*Scroll to `metadata.variables`.*

"Seven variables declared. Each one has a description. The `openai.apiKey` is marked `secret: true`. This is the contract between the network definition and the deployment team."

"When someone deploys this network, they don't read the YAML looking for what to configure. They read this file. The variables are self-documenting."

"And notice: no values. No URLs. No keys. The YAML ships clean, the secrets live in your secure config store."

---

## SEGMENT 5 — Live Demo OR Recording (10:00 – 15:00)

**Screen:** Anypoint Code Builder agent chat, or pre-recorded video.

---

"Now let's actually run it. I'm going to submit the exact scenario from the hook."

*Type or paste the test prompt:*

```
We have 60 attendees coming to our Houston tech meetup at Midtown Arts Center.
Budget is $1,200. About 15 people are vegan or gluten-free, and 5 have nut allergies.
The venue does not allow open flames. What food trucks should we book?
```

*As the broker responds, narrate each agent step:*

"The broker is now calling venue-policy-agent first — venue constraints: no open flames, loading dock available, 30-minute setup window."

"Next — attendee-preference-agent. 15 vegan or gluten-free, 5 nut allergies. The broker now knows what to avoid."

"food-options-agent proposes three categories: Mediterranean bowls, plant-based tacos, and cold-served Korean BBQ — all no-flame, all customizable."

"budget-check-agent runs the math: 60 people × $20 = $1,200. Exactly on budget. No adjustments needed."

"recommendation-agent assembles the output. Watch the five sections come back:"

*Point to each section as it appears:*

1. **Recommended Plan** — three truck categories
2. **Why It Fits the Venue** — no-flame options, fits loading dock
3. **Why It Fits the Budget** — $20/person math
4. **How Dietary Needs Were Handled** — vegan, GF, nut-safe confirmed
5. **Agent Network Trace Summary** — which agent said what

"That's the network in action. Five specialists. One coordinator. One structured answer."

---

## SEGMENT 6 — The Swap-An-Agent Moment (15:00 – 18:00)

**Screen:** `agent-network.yaml` — `connections` section.

---

"Here's the part that matters for production. Imagine the Houston venue changes — you're now at a different location with different rules. Or you want a better dietary-preference agent that queries a real attendee database instead of using LLM reasoning."

*Point to `venue-policy-agent-connection`.*

```yaml
venue-policy-agent-connection:
    kind: agent
    ref:
        name: venue-policy-agent
    spec:
        url: ${venuePolicyAgent.url}
```

"This is the only line that changes. Update the URL. Redeploy. The broker doesn't change. The other four agents don't change. The Exchange asset version bumps from 1.0.0 to 1.1.0."

"This is what API-led taught us about system APIs — encapsulate the implementation, expose the interface. Agent Fabric applies the same principle to AI agents."

"Your agents become reusable services. A budget-check-agent built for this meetup network can be reused by a conference planning network, a catering procurement network, or any workflow that needs budget validation."

---

## SEGMENT 7 — Why Agent Fabric Matters (18:00 – 21:00)

**Screen:** Anypoint Exchange — asset page. Or `target/network/` folder in VS Code.

---

*Optional: open the `target/` folder briefly to show what was compiled and published.*

"Before I wrap up, let me tell you why this architecture matters beyond the demo."

"Today, most AI agent implementations are bespoke — one team builds one agent, hardcoded connections, no governance, no versioning. You can't discover it, you can't reuse it, and when the LLM changes, everything breaks."

"Agent Fabric gives you three things the industry is missing right now:"

**1. Governance.**
"Every agent network is a versioned Exchange asset. Ops knows exactly what's deployed, what version, and who published it."

**2. Reusability.**
"The budget-check-agent I showed you today is already an Exchange asset. Your finance team can link to it from their own network without rebuilding it."

**3. Separation of concerns.**
"The broker owns orchestration. The agents own expertise. The connection layer owns routing. Each layer can evolve independently."

"MuleSoft built this platform because the same hard lessons from service-oriented architecture are about to repeat themselves with AI agents — unless you put governance in place now."

---

## SEGMENT 8 — Deployment Variables Q&A (21:00 – 23:00)

**Screen:** `DEMO-READINESS.md` — section 2, or `exchange.json` variables.

---

*Anticipate the audience question: "How do I actually deploy this?"*

"You're probably wondering — what does it take to go from this Exchange asset to a running network?"

"Seven variables. That's it."

*Walk through the table:*

| Variable | What It Is |
|---|---|
| `ingressgw.url` | Your Flex Gateway URL — the public entry point for the broker |
| `openai.apiKey` | Your OpenAI key, stored in Anypoint Secrets Manager |
| Five agent URLs | The A2A endpoints for each specialist agent — can be CloudHub 2.0 apps or any HTTP service |

"The network compiles to a Mule application — you can see it in `target/` right now. Deploy that JAR to CloudHub 2.0, supply the seven variables, and the network is live."

"If you don't have all five agents ready yet, start with one. A stub agent that returns a canned response is enough to prove end-to-end broker flow."

*If asked about cost:*
"gpt-4o-mini is the most cost-efficient OpenAI model for broker reasoning. For a 60-person event query, you're talking fractions of a cent per invocation."

*If asked about other LLMs:*
"Swap the `llmProviders` entry and the `openai-gpt4o-mini-connection` URL. The broker instructions are LLM-agnostic — they're plain English."

---

## SEGMENT 9 — Close (23:00 – 25:00)

**Screen:** Anypoint Exchange asset page, or `README.md` in VS Code.

---

"Here's where we landed today."

"We defined a five-agent network coordinated by a single broker — in YAML, in about 120 lines."

"We published it to Anypoint Exchange as a versioned, discoverable, reusable asset — same as any API or connector your team already manages."

"The compiled Mule application is sitting in `target/`. Seven variables stand between this YAML and a running production network."

*Final line — say this slowly:*

"The food truck problem is solved. But more importantly — you now have a pattern. Swap the scenario, swap the agents, keep the broker model. That's how you build AI agent infrastructure that doesn't become technical debt in six months."

---

**Resources:**
- MuleSoft Documentation: https://docs.mulesoft.com/general/
- Exchange Asset: `houston-meetup-food-truck-network` v1.0.0
- Project files: `agent-network.yaml`, `exchange.json`, `DEMO-READINESS.md`

*Thank the audience. Take questions.*

---

## Quick Reference Card

| Segment | Min | Screen | Key Line |
|---|---|---|---|
| Hook | 0–2 | Blank | "Caterer cancelled. 60 people. 24 hours." |
| Agent Fabric concept | 2–5 | `agent-network.yaml` top | "Broker owns workflow. Agents own expertise." |
| YAML walkthrough | 5–8 | `agent-network.yaml` full | "No code. Just instructions." |
| Exchange tour | 8–10 | Exchange UI + `exchange.json` | "Seven variables. Zero hardcoded secrets." |
| Live demo | 10–15 | Broker chat | Narrate each agent step |
| Swap-an-agent | 15–18 | `connections:` section | "One URL change. Everything else unchanged." |
| Why it matters | 18–21 | Exchange or `target/` | "Governance. Reusability. Separation of concerns." |
| Deployment Q&A | 21–23 | `DEMO-READINESS.md` | "Seven variables to production." |
| Close | 23–25 | Exchange asset page | "The pattern is what matters." |
