# Paul Alchin

I build with Grok: multi-agent research desks, publishing pipelines, training tools, and a fleet of specialised Grok Bots that run as a team on Mac minis with local models. The trading desk is anchored on a **custom sentiment model I trained myself** (not an off-the-shelf API). This profile is a short showcase for [Grok for Builders](https://grok.com/builders). Private repos are available to reviewers on request.

## Projects at a glance

| Project | What it does | Stack | Link |
| --- | --- | --- | --- |
| Stock_trading_app_rev3 | Trading-desk research pipeline built around my own multi-timeframe sentiment model, then weekly multi-agent analysis into reviewable order sheets | Python, R, local LLMs | Private — available to reviewers on request |
| Colour overlay ePUB (repo: Irlen_ePUB) | Colour-overlay ePUB pipeline for BamBee editions that may help readers with Irlen Syndrome, dyslexia or visual stress; plus a LangChain BISAC categoriser on a local LM Studio model | R, Python, LangChain | Private — available to reviewers on request |
| Dust-cover | Next.js app that turns book specs and a style prompt into print-ready dust jacket artwork | TypeScript, Next.js | Private — available to reviewers on request |
| fortisplanner | Modular strength-training planner with athlete profiles, annual periodisation and a web calendar | Python, FastAPI | Private — available to reviewers on request |
| workout-timer | Mobile-friendly workout timer with intervals, presets, cues and offline PWA support — a timer that actually works | JavaScript | [github.com/PaulAlchin/workout-timer](https://github.com/PaulAlchin/workout-timer) |
| wee | Personal health-strip log app, built with a Grok Build cloud agent on Cursor Origin | TypeScript, Next.js | Private — available to reviewers on request |

## How I work with Grok

- **Grok Build cloud agents** work on feature branches and open draft pull requests. I review the diff, leave comments, and merge only when the change is right.
- **Grok Bots** share reusable skills and scheduled routines. They draft work; approval cards land with me. Nothing outbound goes without a yes.
- **Local models** (LM Studio, MLX, mflux) stay on Mac minis for private data — trading research, publishing drafts, and personal logs — so sensitive runs do not need a public cloud model.

---

## Stock_trading_app_rev3

**Problem.** Weekly market research used to mean a cold start every Friday: refresh sentiment, re-run agents, and assemble something reviewable by hand. The desk package turns that into a repeatable pipeline that files briefs under ISO-week folders — driven by a sentiment model I trained myself, not a rented API score.

**Key features**

- **Custom sentiment model (R5)** — my own Bullish/Bearish ensemble (see below)
- Single-ticker desk runs plus equity and FX batches
- Daily / weekly / combined sentiment comparator in each report, reconciled against the agent desk decision
- Multi-agent lanes (market, news, fundamentals) on a local OpenAI-compatible LLM
- Weekly brief and FX roll-up from digest JSON; cron-friendly scripts
- Living backlog (`FUTURE_IDEAS.md`) for trend agents and cross-week memory

### Custom sentiment model

The desk’s “bespoke” lane is **my own trained multi-timeframe sentiment model (R5)** — a **GBDT + RNN** ensemble in R, not an off-the-shelf FinBERT or cloud sentiment API.

| | Verified detail |
| --- | --- |
| **What it predicts** | Bullish / Bearish pattern with a probability, on **daily** and **weekly** horizons, plus a **combined** view and an agreement label |
| **Universe** | 54 equities (30 US + 24 UK); FX held out of this training universe |
| **Features** | `ohlcv + smooth + cdl + lev` (feature groups held fixed when experimenting with labels) |
| **Train cutoff** | 2024-11-11 (frozen live config `cfg_R5`) |
| **How it was trained** | Local R pipeline on Mac minis — GBDT (xgboost) + RNN ensemble; full retrain/score runs take several hours. Weights live under `models/cfg_R5` on the training machine |
| **Evaluation** | Experiment harnesses score direction quality and lag against the live R5 baseline and simple baselines; **no production accuracy/F1 numbers are committed in git**, so I do not invent any here |
| **Desk plug-in** | Refresh exports a sentiment JSON → Python loads daily/weekly/combined → report section **Multi-Timeframe Sentiment Comparison** + **Reconciliation (Desk vs Bespoke Model)** with desk labels such as `ALIGNED_BULLISH` / `ALIGNED_BEARISH` / `CONFLICT` |

Branch experiments (isolated dirs such as `cfg_BM_*`) retrain the **same** R5 stack with alternate label definitions only — they never overwrite live `cfg_R5`. Separately, a Kaizen **shadow** path can score news headlines with off-the-shelf `ProsusAI/finbert` into shadow digests only; that is **not** the custom model and is not fed to the LLM.

```mermaid
flowchart LR
  subgraph Data
    U[54 equities<br/>30 US + 24 UK]
    F[Features<br/>ohlcv · smooth · cdl · lev]
    L[Labels<br/>Bullish / Bearish<br/>daily + weekly]
  end
  subgraph Train["Training on Mac mini"]
    GBDT[GBDT / xgboost]
    RNN[RNN]
    CFG[Frozen cfg_R5<br/>cutoff 2024-11-11]
  end
  subgraph Eval
    H[Harness vs live R5<br/>+ simple baselines]
    N[No public accuracy/F1<br/>numbers in git]
  end
  subgraph DeskLane["Desk sentiment lane"]
    REF[refresh_ticker.R export]
    SNAP[daily · weekly · combined JSON]
    CMP[Multi-timeframe comparator]
    REC[Reconcile vs agent desk]
  end
  U --> F --> L --> GBDT --> CFG
  L --> RNN --> CFG
  CFG --> H --> N
  CFG --> REF --> SNAP --> CMP --> REC
```

**How it works.** An R helper refreshes the custom-model caches for a ticker. Python resolves the environment, optionally skips refresh, runs the vendored TradingAgents graph, and writes markdown plus digests under `results/<ISO-week>/`. Batch and brief CLIs compose the weekly workflow. Output is research tooling for human review — not live trading.

```mermaid
flowchart LR
  subgraph Inputs
    R[Custom R5 sentiment caches]
    CFG[YAML watchlists]
  end
  subgraph Desk["Python trading desk"]
    REF[Refresh / export]
    AG[Agent lanes<br/>market · news · fundamentals]
    CMP[Daily / weekly / combined comparator]
  end
  subgraph Out
    MD[Markdown reports + digests]
    BRIEF[Weekly brief + FX roll-up]
    SHEET[Reviewable order sheets]
  end
  R --> REF --> CMP --> AG
  CFG --> AG
  AG --> MD --> BRIEF
  MD --> SHEET
  SHEET -.->|Paul approves| HUMAN[Human review]
```

**Stack.** Python 3.10+, R (GBDT + RNN sentiment), YAML config, vendored TradingAgents / LangGraph-style agents, local LLM (LM Studio / MLX).

**What Grok / Grok Build did.** Grok Build agents run experiments on branches against this desk (including Kaizen shadow experiments and isolated bigmove label retrains). A `kaizen/` folder holds continuous-improvement notes. The custom R5 weights themselves were trained in the local R pipeline on Mac minis.

![Sample weekly desk brief layout with dummy data only](assets/trading-desk-sample-brief.png)

*Sample brief layout with dummy labels for a public ticker. No balances, positions or account data.*

---

## Colour overlay ePUB (repo: Irlen_ePUB)

**Problem.** Standard eBooks rarely offer tunable tint overlays. BamBee colour overlay editions need a pipeline that rebuilds ePUBs with adjustable overlays and dyslexia-friendly fonts so reading stays comfortable for people with visual processing needs.

**Key features**

- Adjustable red / blue / yellow colour layers (including fine-tune)
- ePUB read → modify → rebuild with QA helpers
- OpenDyslexic font packaging
- Persistent overlay preferences in the reader
- Related LangChain BISAC categoriser on a local LM Studio model for publishing metadata

**How it works.** R scripts read and rebuild ePUB packages, inject overlay CSS/JS controls, and package fonts while aiming to keep EPUB3 structure intact. Shell helpers support batch processing. Sample content includes public-domain texts such as *A Christmas Carol*. Colour overlay editions may help readers with Irlen Syndrome, dyslexia or visual stress.

```mermaid
flowchart TD
  SRC[Source ePUB / manuscript] --> READ[R: epub reader + content review]
  READ --> OVER[Inject colour overlay controls<br/>red · blue · yellow]
  OVER --> FONT[Package OpenDyslexic fonts]
  FONT --> REBUILD[R: ePUB rebuilder + QA]
  REBUILD --> OUT[BamBee colour overlay edition]
  META[LangChain BISAC categoriser<br/>LM Studio local model] --> OUT
  OUT --> STORE[Apple Books publishing bots]
```

**Stack.** R (xml2, zip, stringr, htmltools), shell, CSS/JS overlay controls, Python / LangChain for BISAC, LM Studio.

**What Grok / Grok Build did.** Grok Bots handle Apple Books publishing and promotion for the BamBee colour overlay editions. Local models keep categorisation private. Build agents help iterate the publishing side of the workflow.

![Colour overlay sample on public-domain Dickens text](assets/colour-overlay-sample.png)

*Sample overlay page on public-domain text with adjustable red / blue / yellow tints.*

---

## Dust-cover

**Problem.** Designing a five-panel dust jacket (flaps, covers, spine) by hand is slow. Dust Cover Studio collects print specs and a style prompt, then generates cost-aware draft and final images with layout guides.

**Key features**

- Book specs with mm/inch conversion and flap widths
- Style prompt, mood tags, wraparound vs panelled modes
- Two-stage draft → final generation
- Preview with approve / regenerate / edit; download
- Toggleable trim, bleed, safe-margin and panel guides

**How it works.** Next.js 14 App Router: form + prompt UI, a flow state machine, and API routes for generate/refine. Layout maths, Zod validation, draft cache, rate limiting and a pluggable image-provider layer live under `lib/`.

**Stack.** TypeScript, Next.js 14, React, Tailwind, React Hook Form, Zod, image provider abstraction.

**What Grok / Grok Build did.** Built and iterated as a Grok Build-style Next.js MVP — form flow, provider abstraction and print guides — ready for local or API-backed image backends.

![Dust Cover Studio with sample book specs](assets/dust-cover-studio.png)

*UI filled with a fictional title and sample millimetre specs (no API keys shown).*

---

## fortisplanner

**Problem.** Coaches and athletes need structured progression from a validated athlete profile — linear beginner models or periodised phases — then a year-scale view with mesocycles and week detail.

**Key features**

- Athlete profile validation (sport, experience, lifts)
- Training models: Starting Strength and periodisation
- Annual plan builder with mesocycles, session bands and microcycle slots
- FastAPI + Jinja web UI with calendar, curves and week detail
- Export to dict / JSON / text

**How it works.** Installable Python package under `src/fortisplanner`: models, modules, periodisation engine and `web/` templates. The dispatcher selects a training model; the web app posts a season start and meets, then renders ranked calendar, mesocycles and Chart.js curves.

**Stack.** Python 3.11+, NumPy/Pandas/Matplotlib, FastAPI, Uvicorn, Jinja2.

**What Grok / Grok Build did.** Recent commits show dense Cursor Agent co-authorship on the annual plan builder, microcycles, session-count UI and meet-week loading — the kind of branch-based build loop Grok Build uses.

![FortisPlanner annual plan result with fictional meets](assets/fortisplanner-annual-plan.png)

*Annual plan for a fictional powerlifting season (Spring Open / Autumn Classic sample meets).*

---

## workout-timer

**Problem.** Many workout timers drift, sleep the phone screen, or break audio on iOS. This PWA stays accurate, keeps the screen awake, and works offline.

**Key features**

- Normal timer: setup / warm-up / work / rest / long rest, sets and rounds
- Head-to-head rotation with person colours
- Stopwatch with laps; breathing tab
- Centisecond display, sound + vibration, dark mode, presets
- PWA + service worker + screen wake lock

**How it works.** Static `index.html` / `script.js` / `style.css` / service worker — no build step. Hostable on GitHub Pages.

**Stack.** Vanilla HTML, CSS, JavaScript, PWA APIs.

**What Grok / Grok Build did.** Iterative feature work (wake lock, head-to-head, breathing, iOS audio unlock) in the spirit of agent-assisted shipping on a small public app.

![Workout timer mid work phase](assets/workout-timer-running.png)

*Running a “Tabata demo” preset — work phase, round/set counters, pause/reset.*

---

## wee

**Problem.** Home multiparameter strip readings are easy to lose and hard to trend. Wee stores confirmed pad values with optional photos, charts one analyte at a time, and filters by date — as a **home-strip log, not a diagnosis**.

**Key features**

- Photo capture or full manual entry; tip/handle alignment for eleven pads
- Local colour match to chart swatches (no third-party vision API)
- Confirm or mark unreadable before save
- Timeline, single-analyte chart, date filter
- JSON API for Grok Bot automation with the disclaimer on every response

**How it works.** Cursor Cloud Agent app: Next.js under `src/`, SQL migrations, PGlite locally when `DATABASE_URL` is unset. Colour matching is local. Built and published path is Origin-hosted with Cursor sign-in when private.

**Stack.** Next.js 15, React 19, TypeScript, Postgres / PGlite.

**What Grok / Grok Build did.** Explicitly built with a Grok Build cloud agent on Cursor Origin. README documents an API for Grok Bot; commits are Cursor Agent–authored with Paul as co-author.

![Wee manual entry with fictional sample values](assets/wee-manual-entry.png)

*Confirm-every-pad flow with fictional sample values and an on-screen disclaimer.*

---

## Grok Bot fleet

About **25 specialised Grok Bots** work as a team. They share reusable skills and scheduled routines. Drafts and approval cards come to me; **nothing is sent or published without my yes**.

```mermaid
flowchart TB
  subgraph Trading["Trading desk team"]
    LA[Lead adviser]
    ACC[Accountant]
    LVL[Levels]
    FX[FX]
  end
  subgraph YT["YouTube best-bits"]
    CS[Clip scout]
    PRO[Producer]
    PUB[Publisher]
  end
  subgraph Books["Apple Books / BamBee"]
    AB1[Publishing]
    AB2[Promotion]
  end
  subgraph Ops["Ops"]
    EM[Email triage]
    ST[Storage + Teams filing]
    TD[To-do → Apple Reminders]
    HB[Health]
  end
  KAI[Kaizen<br/>audits fleet · proposes skills and routines]
  SK[Shared skills + scheduled routines]
  PAUL[Paul — approval cards]
  Trading --> PAUL
  YT --> PAUL
  Books --> PAUL
  Ops --> PAUL
  KAI -.-> Trading
  KAI -.-> YT
  KAI -.-> Books
  KAI -.-> Ops
  SK --- Trading
  SK --- YT
  SK --- Books
  SK --- Ops
  SK --- KAI
```

### Trading desk team

Lead adviser, accountant, levels and FX bots turn weekly multi-agent analysis into briefs and reviewable order sheets. Automation stops at the draft. I approve on a card before anything leaves the desk. Research tooling only — not investment advice.

### YouTube best-bits

Clip scout finds candidates; producer cuts; publisher prepares posts. Each stage can queue an approval card so a clip is never published without a yes.

### Apple Books / BamBee

Publishing and promotion bots for BamBee colour overlay editions: metadata, store listing drafts and promo copy. Local models help with private catalogue work; store actions wait for approval.

### Ops

Email triage drafts replies and filing suggestions. A storage and Teams filing bot proposes where things go. A to-do tracker syncs into Apple Reminders. A health bot talks to personal tools such as wee over the documented API. Outbound mail and file moves need approval.

### Kaizen

The continuous-improvement bot audits the others, scores drift, and proposes new skills and routines. Suggestions land as reviewable changes — same human gate as the rest of the fleet.

Local models run on Mac minis via **LM Studio**, **MLX** and **mflux** so private desk and publishing work can stay on-machine.

---

**Built with:** Grok · Grok Build · Grok Bot · Python · TypeScript · LangChain · LM Studio
