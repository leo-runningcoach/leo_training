<p align="center">
  <img src="https://leotraining.app/icon.png" alt="Leo Training" width="120" />
</p>

<h1 align="center">Leo Training</h1>

<p align="center">
  <strong>Leo, your coach for running, trail and triathlon. He reads your real training from Strava, Suunto, Polar, COROS, Garmin, Apple Health or Health Connect, builds your plan from what you actually ran, and adapts it every day to how you actually feel.</strong><br/>
  On iOS, Android, the web and Telegram, and inside ChatGPT, Claude and Mistral through MCP, in English, French, German and Spanish. Every recommendation is grounded in a knowledge base of 425 sports-science documents graded by level of evidence, across 14 domains.
</p>

<p align="center">
  <a href="https://leotraining.app">Website</a> ·
  <a href="https://leotraining.app/about">About</a> ·
  <a href="https://leotraining.app/lab">Lab (free science Q&A)</a> ·
  <a href="https://leotraining.app/docs">MCP documentation</a> ·
  <a href="https://smithery.ai/servers/coachleo/running-coach">Smithery</a>
</p>

> **Coach Leo is now Leo Training** (since 9 October 2026): same product, same team, same accounts. Leo is still the name of the coach. `coachleo.ai` and `mcp.coachleo.ai` keep working during the transition, but new integrations should use `leotraining.app` and `mcp.leotraining.app`.

---

## What is Leo Training?

Leo Training is a full coaching application at [leotraining.app](https://leotraining.app). It connects to your training data, reads your real history (pace, heart rate, elevation, cadence) and uses specialized coaching tools to make decisions, like a coach who has your training diary open in front of them.

Leo is not a chatbot that writes a generic plan from what you type. He deduces your patterns from your data, recalculates your paces every day from your real runs, and adapts the plan through conversation.

### How to get started

1. Create an account at [leotraining.app](https://leotraining.app) or download the app — email, Google, or Sign in with Apple
2. Connect a training source (Strava, Suunto, Polar, COROS, Garmin, Apple Health or Health Connect)
3. Talk to Leo — he already knows your training, and drafts the skeleton of your plan from your real runs before you enter a card

---

## What makes Leo different

### Data first
Leo never asks "what's your weekly mileage?" — he already knows. Strava activities arrive in real time via webhooks; the other sources sync automatically. When you open a conversation, Leo has already read your recent activities, your weekly volume and its trend, your rest days, your plan adherence and your target race.

### Paces from your real runs, updated every day
Easy, tempo, interval and long-run paces are derived from your recent training and recalculated every day — no generic templates, no frozen numbers. Your Zone 2 comes from your own heart-rate and pace distributions.

### Plans that fit your life
Hard constraints are enforced, not just noted: "I can only run Tuesday, Thursday and Sunday", "40 km a week maximum", "no intervals". When your schedule changes, Leo restructures the plan through conversation while keeping it coherent with your race.

### Readiness by feel, not by sensor
Fatigue and readiness come from how you actually feel — a short check-in and a one-tap effort log — not from HRV straps or sleep rings. Most overtraining is invisible to sensors and obvious in a 30-second conversation.

### Overtraining prevention on several indicators
Leo never relies on a single metric. He cross-references volume trend, how fast volume rises, rest days, subjective fatigue, recurring body signals and plan adherence. The response is graduated: observation, session change, week restructuring, referral to a professional.

### Safety first
Medical and age guards run before any plan is built, and a return-to-run protocol takes over after an injury or an illness.

### Running, trail and triathlon
Running comes first, on road and trail. When the goal asks for it, Leo also builds triathlon, duathlon, aquabike and swimrun plans: he sizes the plan on the legs of the race, writes bike sessions (in watts when your FTP is known, by heart rate and effort otherwise) and swim sessions (from your critical swim speed once tested), places brick sessions, and counts one training load across the three sports. He does not project an overall multi-leg finish time.

### Race preparation with web search
Say "I'm doing the UTMB CCC" and Leo finds the real race data: date, distance, elevation, terrain, GPX course. He analyzes the profile against your training and estimates your finish time with several models (a physiological endurance index, Riegel, Cameron, Tanda), trail-adjusted for elevation.

### Race-time estimates without a race
Leo keeps estimating your race times across distances from training data alone, and tracks them over time so you can see your fitness trend.

### Sports nutrition
Evidence-based race fueling adapted to your weight, duration, elevation and gut tolerance, following IOC/ISSN guidelines, plus recovery nutrition timing and carbohydrate periodization.

### A scientific knowledge base, graded by level of evidence
425 documents (consensus statements, meta-analyses, systematic reviews, controlled trials, cohort studies) across 14 domains: training methodology, running form and biomechanics, injury prevention, medical safety, nutrition, mental performance, physiology, runner populations, cross-training, sleep and recovery, environmental factors, load management, trail running and multisport. Each document carries its level of evidence and status, and search ranks a recent, better-supported recommendation above an older or weaker one. New documents are added weekly, after a human check of the consensus, and only from legal open-access texts.

Try it free, with no account, at [leotraining.app/lab](https://leotraining.app/lab): ask any running science question and get strictly cited answers.

### Persistent coaching memory
Leo searches past history before advising and references specific conversations: "Last week you mentioned calf tightness and your volume is up 30% — let's be careful." After three months, Leo holds a coaching record no new app can replicate.

### Shoe wear analysis
Not just mileage. Leo inspects six wear zones (outsole, lateral midsole, medial midsole, upper, heel, insole). Wear patterns reveal biomechanical signals, which feed back into body-signal tracking.

### VO2max and training zones
VO2max cross-validated from several methods with confidence intervals; pace and heart-rate zones derived from your physiology, with cycling power zones when an FTP is set.

### Running characters
Eleven animal archetypes (Wolf, Mountain Goat, Turtle, Phoenix, Hawk, Bear, Fox, Cheetah, Otter, plus Zebra and Alligator for cyclists and multisport athletes) computed from eleven real training dimensions — not a personality quiz. They evolve through three stages and shape how Leo talks to you.

### Cross-training with a purpose
Cycling, swimming, hiking, skiing: each session gets a role (recovery, aerobic development, muscular reinforcement, injury prevention) and counts in your weekly load.

---

## Connect your data

All sources connect from one hub in the app.

| Source | Status | What it does |
|--------|--------|--------------|
| **Strava** | Live | Read-only sync, activities arrive in real time via webhooks. |
| **Suunto** | Live | Reads your watch activities, and pushes structured sessions back to the watch via SuuntoPlus Guides. |
| **Polar** | Live | Reads your activities via Polar AccessLink (read-only). |
| **COROS** | Live | Reads your activities and their laps, with six months of history on first connection. |
| **Garmin** | Live | Reads your Garmin Connect activities. |
| **Apple Health / Health Connect** | Live | Imports workout history through the native iOS and Android apps. |

---

## Available everywhere

| Channel | Description |
|---------|-------------|
| **iOS & Android** | Native apps on the [App Store](https://apps.apple.com/app/id6776711556) and [Google Play](https://play.google.com/store/apps/details?id=ai.coachleo.app), with push notifications and health-data import. |
| **Web app** | Chat, training dashboard, character, race countdown and performance metrics at [leotraining.app](https://leotraining.app). Installable as a PWA. |
| **Telegram** | Message Leo from your everyday messaging app. Same memory, same tools, same coach. |
| **Four languages** | English, French, German and Spanish. The app opens in your phone's or browser's language, and Leo answers in yours. |
| **ChatGPT, Claude, Mistral** | Connect Leo through MCP and your assistant gets full access to your training. Leo is listed in the [official ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6a50c0e094c88191ac7b55aec73bd267?q=coach+Leo). |

---

## Community: the Arena

A league where holding your plan beats mileage, in three parts.

- **The League** — every week, each runner is ranked in a group of their league (Bronze, Silver, Gold, Platinum, Diamond). Points come from holding your own plan, not from distance: a runner training for a 5K plays on equal terms with a marathoner. Every Monday, the top five of each group move up a league and the bottom five move down. Shortcuts earn nothing: a session outside the plan, run longer than prescribed or typed in by hand adds no points.
- **The Route** — one collective road per season, currently "The Inca Messengers": 18,000 km across the Andes to Machu Picchu, in ten stages. Every plan session any runner holds (running, trail, cycling, swimming, strength) moves the whole community forward.
- **Challenges** — each month, four key sessions of your plan make your challenge of the month, and friends can start a duel, a shared goal or a first-to challenge, counted in held plan sessions, kilometres or elevation.

Race pages bring together the course and its profile, your race-day plan, and the other runners preparing the same event.

---

## Pricing

One subscription with all the coaching included. The amount is the same in USD, EUR, GBP and CHF.

- **Monthly**: 9.99 per month (founding-member rate; standard rate 12.99)
- **Quarterly**: 26.99 per quarter (8.99 per month)
- **Yearly**: 79.99 per year (6.67 per month)

Every new subscription starts with **7 free days**: a card is required, nothing is charged before day seven, and cancelling takes one tap. The 7 free days are granted once per account; a subscription that starts without them is covered by a 14-day money-back guarantee. Creating an account, connecting a source and the first conversation with Leo cost nothing.

> On iOS, subscriptions go through Apple In-App Purchase; web and Android use Stripe with a self-service portal.

**Invite a friend**: a subscriber shares their invite link; the friend gets a full month free instead of 7 days, and the subscriber gets a month too once the friend's first payment goes through (up to three a year).

---

## MCP server (for developers)

Leo Training is a **hosted remote MCP server** — nothing to install. Connect it to any MCP-compatible client (ChatGPT, Claude, Mistral, Cursor, Windsurf and more).

Connecting is open to any signed-in runner. A new account is offered the 7-day trial on the authorization page, once, when it links the assistant; after that the conversation never stops to ask for payment, and no purchase link is ever sent inside the assistant.

### Quick setup

1. Open your MCP client's settings
2. Add a remote server: `https://mcp.leotraining.app/mcp`
3. Sign in with your Leo Training account and approve the connection
4. Start talking — the coaching tools are ready

Step-by-step guides: [ChatGPT](https://leotraining.app/connect-chatgpt) · [Claude](https://leotraining.app/connect-claude) (custom connector, works on every plan) · [other clients](https://leotraining.app/docs)

### JSON config

```json
{
  "mcpServers": {
    "leo-training": {
      "url": "https://mcp.leotraining.app/mcp"
    }
  }
}
```

### Coaching tools

| Tool | Description |
|------|-------------|
| `get_coaching_briefing` | Full coaching context: profile, recent activities, training load, alerts, readiness, character. |
| `athlete` | Runner profile and character: body metrics, preferences, character recalculation. |
| `activity` | Query and annotate synced activities, record feedback. |
| `training` | Training plans and sessions: create, modify, track adherence. |
| `create_my_plan` | Builds a training plan from a short brief (goal, race, date); the server sizes it from the runner's real history. |
| `register_plan` | Imports the plan a runner already follows (own plan, club coach) so Leo can track and adapt it. |
| `body_signals` | Body observations, setbacks and daily readiness check-ins. |
| `shoes` | Shoe collection, six-zone wear inspections, mileage and retirement. |
| `race` | Full race lifecycle: discovery via web search, registration, preparation, results, debrief. |
| `race_performance` | Race-time estimates and VO2max from training data, trail-adjusted, tracked over time. |
| `knowledge` | Hybrid semantic and full-text search across the 425-document knowledge base. |
| `memory` | Coaching memory across sessions: decisions, context, consistency. |
| `get_skill_workflow` | Loads a coaching workflow that chains tools for a complex scenario. |

Clients that support MCP Apps also get visual cards: today's home view, plan week and block, session analysis, target race, race projection and training journal.

### Coaching workflows

- **Onboarding** — data first: Leo deduces your patterns before asking anything
- **Post-activity analysis** — debrief with shoe deduction and sensation logging
- **Adherence & feeling check** — quick readiness and adherence pulse
- **Body signal analysis** — injury-risk assessment backed by cited sources
- **Overtraining monitor** — multi-indicator load analysis with graduated alerts
- **Weekly review** — training summary, character update, plan adjustments
- **Adaptive training plan** — plans from real paces with constraint validation
- **Race planning** — race data from the web, GPX analysis, taper
- **Post-race debrief** and **post-race recovery** — result analysis and a safe return to training
- **Deep research** — knowledge-base search on a specific question
- **Shoe wear analysis** — six-zone inspection with biomechanical patterns
- **Character reveal** — running character assignment
- **Arena** — your League points of the week, the collective Route and your challenges

### Authentication

Full OAuth 2.1:

- Discovery: `https://mcp.leotraining.app/.well-known/oauth-authorization-server`
- Dynamic Client Registration (DCR)
- PKCE with S256
- Token refresh and revocation

---

## Privacy & data

- Hosted in **Finland** (Hetzner, EU)
- HTTPS/TLS encryption
- Training sources are read-only (except sessions you choose to push to your watch)
- Strict per-user data isolation
- GDPR compliant — export and deletion on request
- Your data is never used to train AI models

[Privacy policy](https://leotraining.app/privacy) · [Terms](https://leotraining.app/terms) · [Refund policy](https://leotraining.app/refund)

---

## Links

- [Website](https://leotraining.app)
- [iOS — App Store](https://apps.apple.com/app/id6776711556)
- [Android — Google Play](https://play.google.com/store/apps/details?id=ai.coachleo.app)
- [About](https://leotraining.app/about)
- [Lab — free running science Q&A](https://leotraining.app/lab)
- [MCP documentation](https://leotraining.app/docs)
- [Smithery](https://smithery.ai/servers/coachleo/running-coach)
- Contact: contact@leotraining.app

---

<p align="center">Made in the Alps.</p>
