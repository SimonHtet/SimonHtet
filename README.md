# Hi, I'm Simon 👋

**Manufacturing AI & Data Engineer** — building production-scale data platforms.

Currently Manufacturing Systems Engineer at DairyPlus Co., Ltd. — self-taught across PLC integration, SQL Server, Python pipelines, machine learning, and Power BI. Transitioning into data engineering and manufacturing IT.

---

## What I've Built

### 🏭 Smart Factory Platform
Built in-house after a vendor MES was quoted at ฿3M+ — the purchase was never needed. Python event pipeline for 28 filling machines from 3 manufacturers (23 Tetra Pak, 4 SIG, 1 Sidel PET) across 3 dairy production plants; production-operations core delivered in 6 months against an 18-month internal plan.

- Eliminates SQL Server trigger race conditions that blocked PLC writes under concurrent load
- Polls machine state at 1-second intervals, routes step transitions to event handlers with in-memory cooldowns
- **Reel → pallet recall traceability**: reverse-maps any finished pallet back to the supplier reel that fed it — and every other pallet that reel touched. Built around recall safety, deliberately choosing a method with bounded, predictable error over one that could fail silently
- **Downtime attribution / data integrity**: isolates upstream-line stalls from the filler's own downtime via PLC signal edge-detection, so efficiency KPIs reflect each machine's true performance instead of blaming it for an idle feed
- Data flows from multiple sources: PLC signals, SQL Server, and 16+ Budibase low-code apps (100+ daily active users) built in-house for production floor operations
- Designed layered data flows separating raw machine signals, event processing, and KPI reporting for manufacturing analytics
- Power BI dashboard tracking efficiency, waste%, and yield — reviewed weekly at director level
- Predictive maintenance prototype: Random Forest classifier (scikit-learn) scoring breakdown risk from running hours, temperature, and vibration — same signals the live pipeline collects
- Formalized into the company's official Digital Transformation SOP (ISO/IEC 27001 aligned), approved at management level

→ *Private repo (live employer system, IP-protected) — architecture walkthrough available on request*

### 🚛 Warehouse Dock Planner — "ML estimates, rules decide" (live demo)
An XGBoost dock-duration model exported to **ONNX and running entirely in the browser** — no backend, no API — feeding a deterministic dock-assignment engine. The public mini-version of a private production planner, built to show both halves of the judgment: ML where patterns are learned, rules where logic must be trusted.

- **Duration model**: truck class × cartons × SKUs × hand-vs-pallet arrange method × time-of-day × warehouse state (ASRS picking rate, forklifts, sortation rate) — the warehouse-state sliders re-predict the entire plan live
- **Rules engine**: 07:00 gate-open wave, then event-driven backfill (a dock is refilled the moment its truck exits), exports load first on dedicated docks, trailers span 2 docks, exit-to-gate occupancy by truck size, hourly planned-cartons vs capacity strip
- **Human in charge**: click-to-move with rule blocking (illegal moves name the violated rule), 📌 pins that survive re-plans, 📥 yard/staging to park trucks off a packed board
- **Train ↔ deploy parity**: pytest proves ONNX ≡ sklearn to ±0.1 min, and the page re-verifies a fixture prediction on every load — the "model verified" badge means the browser matches the training machine

→ [Live demo](https://simonhtet.github.io/warehouse-dock-planner-demo/) · [Repo](https://github.com/SimonHtet/warehouse-dock-planner-demo) · synthetic data only

### 🚁 Drone Follow Person — Reinforcement learning in NVIDIA Isaac Lab
A custom **Isaac Lab 3.0 / Isaac Sim 6.2** task where a quadrotor learns from scratch to follow a walking person, holding a point 1.5 m behind and 2 m above them while facing them. The policy drives the **four propeller thrusts directly** (no position controller underneath), so it has to learn stabilization, tracking and heading control together.

<img src="https://raw.githubusercontent.com/SimonHtet/isaac-drone-follow/main/docs/demo.gif" width="480" alt="Trained drone policy following a walking person in Isaac Sim">

- **Environment design**: simulated walker with random speed, turns and stops; body-frame observations with sensor noise; randomized resets (tilt, velocity, position) so the policy learns recovery, not just hover
- **Reward shaping**: coarse + fine distance kernels (gradient from far away, precision up close), velocity matching, heading-to-person, smoothness penalties, crash penalty
- **Result**: PPO (rsl_rl) on **1,024 parallel environments** — follow error **2.53 m → 0.22 m** in 500 iterations (~19 min on one RTX 5070), full 20 s episodes with no crashes
- Packaged as a pip-installable Isaac Lab extension (`isaaclab.tasks` entry point) — no changes to the Isaac Lab source tree

→ [Repo](https://github.com/SimonHtet/isaac-drone-follow) · trained checkpoint and training curves included

### 🤖 Jarvis for the Factory Floor — GenAI over production data (Databricks)
Hackathon build (*Build Intelligent Apps on Databricks*, APJ): a conversational plant assistant over real dairy production data — ask "which machine had the most downtime last week?" in plain language, no SQL needed. Built entirely with native Databricks tools, end to end in under a week.

- Production runs across 8 machine groups in a **Delta Lake** table under **Unity Catalog** (full lineage), queried through a **Genie Space** tuned with column descriptions and a curated natural-language question set
- **AI/BI Dashboard** with Z-score anomaly detection · **SQL alert** on efficiency drops · scheduled **Workflows** job (Monday 7am)
- `ai_query()` notebook that generates a weekly OEE report — in English *and* Thai — and writes it back to a Delta table: the LLM works inside the pipeline, not as a chatbot bolted on
- Deliberately skipped AutoML for predictive maintenance — the honest call given event-driven, partially synthetic history — and shipped an `ai_query()` trend-based risk forecast instead

→ *Private Databricks workspace (real production data) — demo walkthrough available on request*

### 🏨 Staywise — Hotel PMS (SaaS)
Property-management system for boutique hotels — Next.js 14, Supabase/Postgres via Prisma, deployed on Vercel. 3-step check-in, folios & group billing with checkout settlement enforcement, night audit, multi-currency, role-based access, PDPA-compliant guest handling.

→ [Repo](https://github.com/SimonHtet/staywise) · live demo available on request

---

## Repositories

| Repo | What it is |
|------|------------|
| 🏭 `smart-factory-platform` 🔒 | Flagship — Python event pipeline + SQL trigger engine + dbt + Power BI for 28 filling machines (Tetra Pak, SIG, Sidel) across 3 plants. Private (live employer system); architecture walkthrough on request |
| 🤖 [`warehouse-dock-planner-demo`](https://github.com/SimonHtet/warehouse-dock-planner-demo) | **ML estimates, rules decide** — XGBoost dock-duration model → ONNX, running in-browser, feeding a rule-based dock assigner · [live demo](https://simonhtet.github.io/warehouse-dock-planner-demo/) |
| 🚁 [`isaac-drone-follow`](https://github.com/SimonHtet/isaac-drone-follow) | Reinforcement learning in **NVIDIA Isaac Lab 3.0** — quadrotor learns to follow a walking person via direct thrust control (PPO, 1,024 parallel envs, 0.22 m follow error) |
| 🏨 [`staywise`](https://github.com/SimonHtet/staywise) | Staywise — hotel PMS SaaS. Next.js 14, Prisma, Supabase/Postgres, NextAuth, Vercel |
| 🚛 `fleet-planning` 🔒 | Continuous dock-timeline planner — SAP + WMS → auto dock assignment across 16 docks with variable durations and carton caps. Private (employer system) |
| 🥛 `UHT-Work` 🔒 | Offline-first app migration prototype for UHT filling operations. Private (employer system) |
| 🔧 [`preventive-maintenance-tracker`](https://github.com/SimonHtet/preventive-maintenance-tracker) | Mobile-friendly preventive maintenance tracker — photo uploads, signatures, PDF reporting (React + Vite) |
| 📊 [`hotel-analysis`](https://github.com/SimonHtet/hotel-analysis) | Hotel data analysis dashboard — Next.js, Prisma, Tailwind |
| 📓 `experiments` 🔒 | Scratch space — prototypes and notebook experiments. Private |
| 👋 [`SimonHtet`](https://github.com/SimonHtet/SimonHtet) | This profile |

---

## Stack

```
Data & Backend    Python · SQL Server · PostgreSQL · Databricks (Delta Lake · Unity Catalog) · pyodbc · Prisma · dbt
Frontend          Next.js · React · TypeScript · JavaScript · Tailwind
Low-Code          Budibase (16+ apps, 100+ daily active users)
ML & Analytics    Power BI · DAX · scikit-learn · XGBoost · ONNX · pandas
Integration       PLC · WMS · SAP · REST APIs
Robotics & Sim    NVIDIA Isaac Sim 6.2 · Isaac Lab 3.0 · PyTorch · reinforcement learning (PPO / rsl_rl)
DevOps            Vercel · Git · GitHub
```

---

## Currently

- 📍 Bangkok, Thailand — open to relocation
- 🎯 Looking for Manufacturing Automation / Controls Integration, MES / Manufacturing IT and Data Engineering roles — in Bangkok or abroad
- 🌱 Building Python and cloud skills alongside production work
- 🤖 Learning robotics simulation and reinforcement learning with NVIDIA Isaac Lab
- 📚 Expanding skills in pipeline orchestration, cloud platforms, and scalable data architecture

---

## Lessons Learned

Things production systems taught me that tutorials didn't:

- **Instrument before you theorize.** When PLC counters kept turning up NULL, no amount of reading the trigger code found it. A write-audit trap on the table caught the real culprit in days: a second writer (a low-code app doing full-row saves) silently overwriting machine-owned columns.
- **Guard system-owned data at the database layer.** Low-code apps are great for operator UIs, but the database is the last line of defense — a guard trigger that blocks 0/NULL regressions on PLC-owned columns turned a recurring silent corruption into an impossible one.
- **For recall traceability, a bounded predictable error beats a silent catastrophic one.** I chose supplier-declared counts (monotonic by construction, small bounded error) over the more precise live counter (which resets mid-run — one missed reset points a recall at the wrong product).
- **Never rewrite what production depends on.** The event trigger evolved V3 → V6 with each version strictly additive — every KPI that worked yesterday still works today, and any version can be diffed against the last.
- **Ship a package, not a notebook.** Production Python means a `src/` layout, separated config, and something a reviewer can run end-to-end — a notebook proves the idea, a package proves you can operate it.
- **Governance is part of engineering.** Getting the platform formalized into an approved SOP (ISO/IEC 27001 aligned) mattered as much as the code — it's what turns a side project into company infrastructure.

---

*Open to opportunities at manufacturing, automotive, FMCG, and tech companies — in Bangkok or abroad (open to relocation).*
