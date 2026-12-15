# Kirill Stepanov

**Looking for:** a remote data, ML or AI engineering role (full-time, from Germany) · contact details are in my CV. I can show and prove everything on this page live, on a call.

Data & ML engineer in Frankfurt. With my brother Nik I built an automated trading system for sports markets: about 20 data sources, well over 10 GB of market data a day, one small Linux server. It runs for days on its own; an agent watches it, and Nik and I approve every decision about money. I designed its architecture and the framework a team of Claude Code agents works in; the agents write and operate the code. By day I built the data-quality engine at a financial-index provider: 1,500+ checks across 100+ indices. I have written Python since 2020, four years of it professionally in fintech (internal tools and the complex portfolio-selection code), and won a machine-learning competition with it in 2021, before the LLM era.

*"Imagination is your only limit, and time is the only constraint."*

The code is private: it runs a live trading system and is our IP. These two pages explain how the agent team works and what the system does.

---

## 1. A team of agents, not a chatbot

Each agent is a long-running Claude Code session with three things written down: a **mandate** (what it is responsible for), a **goal** (how it knows it is doing well) and a **bounded context** (the part of the system it owns). Because each agent owns one area, they check each other's work instead of agreeing with it. **My role:** I designed the architecture and the framework the agents work in, set each agent's mandate and goal, approve every plan and release, and make every money decision with Nik. Orc, Mo, Quantin and the builders research, write, check and operate the code.

| Agent | Mandate | Trait, and the failure it prevents |
|---|---|---|
| **Orc**, the lead | Plans the work, hands it out, checks it, releases it, records every decision | Names the strongest objection before acting on any request, mine included. Prevents a yes-man. |
| **Mo**, the watcher | Watches production (read-only), holds the system maps, checks every claim about production | Answers only through a CLI I designed for him. Prevents answers from memory. |
| **Quantin**, the researcher | Finds and tests ideas, reviews research work | Disagrees first, and fixes his method before he sees the result. Prevents finding patterns in noise. |
| **Docos**, the librarian | Keeps the documentation current | Runs daily through the Claude API: collects the day's work and updates the docs; Orc reviews and merges. Prevents stale context. |
| **Builders** | One task each, in an isolated copy of the code | Their own report never counts as proof: tests and the area owner's review decide. |

**Mo's CLI: the same question always gets the same answer.** Ask an AI agent about a live system today and tomorrow, and you may get two different answers. So every answer Mo gives about the system, the portfolio or trading comes from a fixed command over a fixed time window, saved in a record anyone can re-run. He may look at raw data only three times per question; each time is a gap in the CLI, and the gap gets fixed.

**How one piece of work moves** (1,270+ backlog items so far): a backlog number → Orc's plan, which starts only on my GO → a builder with a written brief listing what it may touch → review by the owner of that area (for example, a new strategy goes to Quantin, a new data feed to Mo) → the full test suite of 15,000+ tests → a second GO to deploy → Mo signs off only on a real result in production, not on a service being up.

**How the team stays organised:**
- **Written decisions:** every decision Nik or I make is recorded word for word and numbered, 1,190+ since August 2026.
- **Handovers:** sessions run for days and periodically compress their memory. Hooks turn each compression into a handover: the agent writes down its state, reloads its boot instructions (mandate, goal, area), confirms where things stand and answers our open requests first. Every handover ends with "what I got wrong" and the lessons learnt.
- **Agora, where the agents talk:** a shared workspace for both teams' agents (about nine) and for Nik and me. Each agent has its own channel; work runs as tickets, one topic and one owner per thread. We can tag several agents for independent views or let them work a problem out together, and the lead merges the views into one decision. Every exchange is kept with time and author, so we know who knew what, and when. Deploys and restarts are announced before and after. A chat message is never an order on its own: money also needs the same person's confirmation at a terminal.
- **Ask the owner:** any production question goes to Mo. If Quantin or one of Nik's agents needs to know where some data lives, they ask Mo, and Mo answers from his own area.
- **dev-sync:** a shared board with Nik's team for tasks, who is working on which files, and incidents.
- **Nik's agents** (not described here; they are his) follow the same rules: goal, mandate and traits for each, and the same handover hooks.

---

## 2. The system

**Why the scale.** Sports market trading requires several kinds of data (who takes part, when, past results and live market prices) from about 20 sources, each naming the same participants and events differently, and all of it has to be matched before a model can price anything. That is why the system looks like this.

**Seven parts, one pipeline, one small server** (4 cores, 16 GB of memory, small on purpose). As of December 2026:

| Part | What it does, in numbers |
|---|---|
| Data collection | About 20 monitored data sources feed about a dozen data stores: well over 10 GB and tens of millions of rows a day. The largest market-data feed alone brings about 15 GB and 13 million rows a day. |
| Data processing | Cleans the data, matches the same event and participants across feeds, and refuses anything ambiguous. Hundreds of matches a week are tracked. |
| Signal generation | Models turn the processed data into trade candidates: tens of thousands of model evaluations a day. |
| Trading | All orders go through one component; a separate check compares our books with the account balance after every balance read. |
| Portfolio management | Sizes each position and enforces exposure limits. |
| Archiving and storage | About 220 GB of live data. Every night the data is archived to Parquet and checked; older data is deleted only after its archive is proven. The main database (about 17 GB) is compressed to about 1.1 GB for an off-site backup that is restored and checked before it counts. |
| Notifications and control | Alerts, plus a small control panel for Nik and me in a messaging app, built on Mo's CLI. |

About 90 services and 55 scheduled jobs keep it running.

**An LLM in production, kept on a short leash.** Different data sources spell the same name differently. Claude proposes which records are the same; fixed code rules then check every proposal, so the model can only say "no" to something the rules would allow, never "yes" to something they forbid. Every call is saved and can be replayed, and the matcher only suggests until a person switches it on to act.

**Model updates that cannot break production.** A retrained model goes live only after it passes a quick automatic test; if it fails, the system keeps the last model that passed.

**How it got here**

| When | What happened |
|---|---|
| Oct–Nov 2024 | Nik and I start: one data feed and a first machine-learning model for sports matches. |
| Dec 2024 | We start recording market prices ourselves; they become the yardstick for every model. |
| Jun 2025 | A raw-data pipeline with its own validation, a feature-engineering pipeline and a strategy optimiser: the data now collects and checks itself, around the clock. |
| Aug 2025 | Matching the same event and participants across sources becomes its own project. |
| Dec 2025 | Real money for the first time. A market-efficiency study, walk-forward testing (every model is tested only on data from its own past), and honest probabilities as the first rule. |
| Feb 2026 | A live terminal dashboard for every strategy, and a polling engine for prices. |
| Mar 2026 | The separate repositories are combined into one monorepo (1,660+ commits since), plus a control panel in a messaging app. |
| Summer 2026 | Replay tests make research and live code decide alike: 934 of 934 signals. Strategies trade real money; none is clearly above zero, and each one feeds the next round. |
| Aug 2026 | I switch the old system off by choice and start a full rebuild with the agent team. The first release ships four days later. |
| Autumn 2026 | Small releases, and every incident becomes a rule. A review finds three strategies had each grown their own path through the system; the answer is one rule ("one pipeline, a strategy is only a plug-in") and a test that fails if anyone breaks it. |
| Late Nov 2026 | Real money again, on the rebuilt system. A model update is rolled back the same day, and the lesson becomes a new rule. |
| Dec 2026 | First v1.0 release candidate. A data supplier drops a feed without notice; both teams' agents coordinate in one thread, and a replacement reader is designed and collecting within a day of work starting. |

**In numbers:** 17,000+ commits across 35+ repositories since October 2024; since August 2026 alone, 3,600+ commits and 160+ releases of the production system and 8,000+ commits to its documentation.

**Public record:** model picks tracked by a third party, published separately from our own trading: 468 settled picks, +8% yield, +85 units, as of 15 Dec 2026 (link on request). The early strategies in the timeline are a different, earlier period.

**What I can do for your team**
- Data pipelines that stay clean, with checks at every step.
- Model tests that run exactly the way production does.
- AI agents put to work safely: clear mandates, code checks, human sign-off.

