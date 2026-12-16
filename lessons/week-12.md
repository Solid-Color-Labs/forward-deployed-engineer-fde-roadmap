# Week 12: Governance, production FDE design & handover

Tasks are in this week's [issue](../../../issues). Session 1 is a dedicated `Study session` (≤ 45 minutes of reading/watching plus ~20 minutes mapping your flagship's risks); all other sessions keep required prep ≤ 10 minutes.

## 1. 📖 Study: AI governance & NIST AI RMF

Total study: **38 min** reading/watching + **20 min** drafting a four-function (`Govern`, `Map`, `Measure`, `Manage`) risk outline for your NHTSA flagship.

- 🎬 [Mastering AI Risk: NIST's Risk Management Framework Explained](https://www.youtube.com/watch?v=0oeD2Wf25wY) (IBM Technology, 9 min — watch `00:00–08:49`; the four core functions start at `03:00`): `Govern`, `Map`, `Measure`, and `Manage` in 9 minutes
- 🎬 [NIST AI RMF 2.0 Draft: What Changed and What It Means for You](https://www.youtube.com/watch?v=ZARCr7bjRXA) (Obi Ogbanufe, PhD, 14 min — watch `00:00–13:35`; operational evidence and authorization changes start at `10:30`): the December 2026 draft (SI RMF 2.0) and why logs, permissions, and kill-switch thresholds now count as governance evidence
- 📖 [AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/) (NIST, 15 min): browse one subcategory per function (`Govern`, `Map`, `Measure`, `Manage`) to map your flagship's risks and controls

If you have extra time:

- 📖 [AI governance best practices](https://www.databricks.com/blog/ai-governance-best-practices-how-build-responsible-and-effective-ai-programs) (Databricks, 15 min)
- 📖 [Generative AI profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) (NIST)

## 2. ✏️ Design: end-to-end production FDE system design

Prep: 8 min. Spend 37 minutes designing on paper with no AI — covering load, failure modes, observability (Arize Phoenix / OpenTelemetry), cost (local Ollama vs hosted trade-offs), and customer handover — then 15 minutes writing one page: the choices, the trade-offs, and what breaks first.

- 📖 [The seven-step answer](https://github.com/priyankavergadia/fde-cookbook/blob/main/02-engineering/seven-step-answer.md) (The FDE Cookbook, 8 min): structured framing for FDE architecture and trade-off discussions

If you have extra time:

- 🎬 [The delivery framework](https://www.youtube.com/watch?v=FkLAEAcQXcc) (Hello Interview, 14 min — watch `00:00–06:00` for time-boxing and concrete non-functional targets)

## 3. 🤖 Agentic: runbook, day-2 operations & UAT checklist

- 📖 [What are day-2 operations?](https://cloudthinker.io/what-is-day-2-operations) (CloudThinker, 4 min): what breaks and what must be monitored after go-live
- 📖 [User Acceptance Testing (UAT)](https://www.guru99.com/user-acceptance-testing.html) (Guru99, 6 min): skim the entry/exit criteria and sign-off checklist sections

If you have extra time:

- 📖 [Technical writing courses](https://developers.google.com/tech-writing/overview) (Google)

## 4. 💬 Customer: executive readout & UAT sign-off

- 📖 [Readout template](https://github.com/priyankavergadia/fde-cookbook/blob/main/03-soft-skills/templates/readout.md) (The FDE Cookbook, 5 min): structure the final readout around eval scores, measured impact, risks, and next steps

## 5. 🔍 Trace: fresh-clone handover & final AI risk record

Nothing new to study (0 min). Use the full hour to trace the fresh-clone install-to-query path as a new customer engineer, finalize the one-page AI risk record, and write up the week.
