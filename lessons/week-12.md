# Week 12: Governance, production FDE design & handover

Tasks are in this week's [issue](../../../issues). Session 1 is a dedicated governance `Study session` (≤ 45 minutes of training plus ~20 minutes mapping your Python flagship's risks); all other sessions keep required prep ≤ 10 minutes, with references separated from primary training.

## 1. 📖 Study — AI governance & NIST AI RMF

**Training budget:** 23 min governance videos + 37 min hands-on flagship risk outline (`= 60 min`)

### Training

- 🎬 [Mastering AI Risk: NIST's Risk Management Framework Explained](https://www.youtube.com/watch?v=0oeD2Wf25wY) (IBM Technology, 9 min, Aug 2025): watch `00:00–08:49` (9 min; the four core functions start at `03:00`) — `Govern`, `Map`, `Measure`, and `Manage` in 9 minutes
- 🎬 [NIST AI RMF 2.0 Draft: What Changed and What It Means for You](https://www.youtube.com/watch?v=ZARCr7bjRXA) (Obi Ogbanufe, PhD, 14 min, Dec 2026): watch `00:00–13:35` (14 min; operational evidence and authorization changes start at `10:30`) — the December 2026 draft (SI RMF 2.0) and why logs, permissions, and kill-switch thresholds now count as governance evidence

**Hands-on governance check (37 min):** Using the NIST AI RMF Playbook below as lookup, draft a four-function (`Govern`, `Map`, `Measure`, `Manage`) risk outline for your Python NHTSA flagship, tying each control to concrete artifacts you built (bearer-token scopes, red-team `pytest` suite, PII-redacted `.jsonl` audit log).

### Reference (look up while drafting)

- 📖 [AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/) (NIST): lookup one subcategory per function (`Govern`, `Map`, `Measure`, `Manage`) while mapping your flagship's risks and controls
- 📖 [Generative AI Profile (NIST AI 600-1)](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) (NIST)

### If you have extra time

- 📖 [AI governance best practices](https://www.databricks.com/blog/ai-governance-best-practices-how-build-responsible-and-effective-ai-programs) (Databricks, 15 min)

## 2. ✏️ Design — End-to-end production FDE system design

**Prep:** `6 min` · **Design on paper (no AI):** `39 min` · **One-page write-up:** `15 min` (`= 60 min`)

### Training (code-along)

- 🎬 [How to Answer Any System Design Interview (The Delivery Framework)](https://www.youtube.com/watch?v=FkLAEAcQXcc) (Hello Interview, 14 min, Nov 2026): watch `00:00–06:00` (6 min) — time-boxing, concrete non-functional targets, and bottleneck-first framing before designing your production FDE system on paper (covering load, failure modes, observability with OpenTelemetry, cost trade-offs between local Ollama vs. hosted models, and customer handover)

### Reference (look up while coding)

- 📖 [Optional Track: Senior backend system design checklist](optional/backend-system-design.md): quick trade-off checklist while reviewing your one-page write-up

### If you have extra time

- 🎬 [How to Answer Any System Design Interview (The Delivery Framework)](https://www.youtube.com/watch?v=FkLAEAcQXcc&t=360s) (Hello Interview, 14 min): continue `06:00–14:22` (8 min) for deep-dive pacing and trade-off justification

## 3. 🤖 Agentic — Runbook, day-2 operations & UAT checklist

**Prep:** `10 min` · **Build & review:** `50 min`

### Training (code-along)

- 📖 [Incident Response](https://sre.google/workbook/incident-response/) (Google SRE Workbook, 10 min): skim the playbook structure, triage/mitigation steps, and handover checklists — then use your agent to build a runnable `RUNBOOK.md` (with copy-pasteable `uv run`, `pytest`, and local Ollama health-check commands) plus an automated UAT verification script for your Python flagship

### Reference (look up while coding)

- 📖 [Evolving SRE Engagement Model](https://sre.google/sre-book/evolving-sre-engagement-model/) (Google SRE Book): Production Readiness Review (PRR) checklist for day-2 handover

### If you have extra time

- 📖 [Technical writing courses](https://developers.google.com/tech-writing/overview) (Google)

## 4. 💬 Customer — Executive readout & UAT sign-off

**Prep:** `5 min` · **Readout & sign-off:** `55 min`

- 📖 [Readout template](https://github.com/priyankavergadia/fde-cookbook/blob/main/03-soft-skills/templates/readout.md) (The FDE Cookbook, 5 min): structure the final readout around eval scores, measured impact, risks, and next steps

## 5. 🔍 Trace — Fresh-clone handover & final AI risk record

**Prep:** `0 min` · **Trace & handover:** `60 min`

Nothing new to study. Use the full hour to trace the fresh-clone `uv sync` → local Ollama → FastMCP query path as a new customer engineer, finalize the one-page AI risk record, and write up the week.
