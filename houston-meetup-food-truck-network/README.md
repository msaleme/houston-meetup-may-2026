# Houston Meetup Food Truck Rescue Agent Network

## Demo Purpose

Demonstrates MuleSoft Agent Fabric's **broker + multi-agent coordination** pattern using a fun, relatable Houston meetup scenario. A single broker orchestrates five A2A agents in sequence to produce a food truck recommendation that satisfies venue rules, dietary needs, and a $1,200 budget.

---

## Architecture

```
User Prompt
    │
    ▼
meetup-planning-broker  (OpenAI gpt-4o-mini)
    │
    ├─▶ 1. venue-policy-agent         (A2A)  – venue constraints
    ├─▶ 2. attendee-preference-agent  (A2A)  – dietary needs
    ├─▶ 3. food-options-agent         (A2A)  – food categories
    ├─▶ 4. budget-check-agent         (A2A)  – $1,200 budget check
    └─▶ 5. recommendation-agent       (A2A)  – final recommendation
```

**Files**
| File | Purpose |
|---|---|
| `agent-network.yaml` | Agent network definition (broker, agents, LLM, connections) |
| `exchange.json` | Anypoint Exchange asset metadata and variable declarations |
| `README.md` | This file |

---

## Test Prompt

```
We have 60 attendees coming to our Houston tech meetup at Midtown Arts Center.
Budget is $1,200. About 15 people are vegan or gluten-free, and 5 have nut allergies.
The venue does not allow open flames. What food trucks should we book?
```

Expected response sections:
1. **Recommended Plan** — 2-3 food truck categories with estimated cost
2. **Why It Fits the Venue** — how options respect the no-open-flame policy
3. **Why It Fits the Budget** — cost math at ~$20/person
4. **How Dietary Needs Were Handled** — vegan, gluten-free, nut-safe options
5. **Agent Network Trace Summary** — which agent contributed what

---

## Variables to Replace Before Deployment

Set these in your Anypoint deployment configuration. **Never commit real values.**

| Variable | Description |
|---|---|
| `ingressgw.url` | Flex Gateway or CloudHub 2.0 ingress base URL |
| `openai.apiKey` | OpenAI API key (secret) |
| `venuePolicyAgent.url` | A2A endpoint for venue-policy-agent |
| `attendeePreferenceAgent.url` | A2A endpoint for attendee-preference-agent |
| `foodOptionsAgent.url` | A2A endpoint for food-options-agent |
| `budgetCheckAgent.url` | A2A endpoint for budget-check-agent |
| `recommendationAgent.url` | A2A endpoint for recommendation-agent |

---

## 25-Minute Run of Show

| Time | Segment |
|---|---|
| 0:00 – 2:00 | **Hook** – "Your food caterer just cancelled 48 hours before the Houston meetup. 60 people. $1,200 budget. Let's fix it with AI agents." |
| 2:00 – 5:00 | **Concept** – What is Agent Fabric? Broker pattern vs. single agent. A2A protocol in 60 seconds. |
| 5:00 – 8:00 | **Tour the YAML** – Walk through `agent-network.yaml`: broker card, skills, instructions, links, connections, variables. |
| 8:00 – 10:00 | **Exchange metadata** – Show `exchange.json`: classifier, variable declarations, no hardcoded secrets. |
| 10:00 – 18:00 | **Live Demo** – Submit the test prompt. Narrate each agent step as the broker calls them in sequence. Show the final structured response. |
| 18:00 – 21:00 | **Publish to Exchange** – `anypoint-cli-v4 exchange asset upload` live or pre-recorded. Show asset in Exchange UI. |
| 21:00 – 23:00 | **Q&A Setup** – When would you use a broker vs. a single agent? How do you add more agents? How do you swap LLMs? |
| 23:00 – 25:00 | **Close** – Resources, MuleSoft docs link, next steps for the audience. |

---

## Next Step: Publish to Exchange

```bash
anypoint-cli-v4 exchange asset upload \
  --organization ffcd3f71-5bc6-4b00-b035-dceddd86fc80 \
  --asset-id houston-meetup-food-truck-network \
  --version 1.0.0 \
  --classifier agent-network \
  --files '{"agent-network.yaml":"agent-network.yaml"}'
```

Or use the **Publish to Exchange** action in Anypoint Code Builder.

---

> **MuleSoft Documentation:** https://docs.mulesoft.com/general/
>
> *Built for the Houston MuleSoft Meetup — May 2026*