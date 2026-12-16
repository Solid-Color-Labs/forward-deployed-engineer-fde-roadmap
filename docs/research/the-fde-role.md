# What a forward deployed engineer does

A forward deployed engineer (FDE) works directly with the people who have a problem, builds the solution inside their systems, and stays until it is in real use.

Gathered with Gemini in December 2026, then compared with the public FDE guides linked below.

## How it differs from a backend tech lead

| | Backend tech lead | FDE |
|---|---|---|
| Starts from | A backlog | A vague problem and a person who has it |
| Works in | A codebase the team owns | Someone else's systems and constraints |
| Finishes when | The feature ships | People use it and can run it without you |
| Proves quality with | Tests and monitoring | Tests, monitoring and evals |

## What carries over from enterprise Java

- Production services, Kubernetes, CI/CD and observability
- Connecting old and new systems
- Batch and streaming data work
- Working within security, audit and change controls
- Breaking down work and mentoring

## What needs practice

- **Discovery.** Asking questions until a vague request becomes a small, measurable first step.
- **Evals.** Showing with numbers that a change helped.
- **Python.** The usual language for data work and evals.
- **Restraint.** Knowing when fixed steps are cheaper and easier to check than an agent.
- **Handover.** Leaving behind something another person can run.

## The shape of the work

Discovery → scoping → prototype → pilot → production → handover → feedback

This roadmap goes through it once, with one project:

| Stage | Weeks |
|---|---|
| Discovery and scoping | 1–2 |
| Learning to measure | 3–4 |
| Prototype | 5–7 |
| Improve with evidence | 8–9 |
| Harden, and absorb a change | 10–11 |
| Handover and feedback | 12–13 |

## Ordering

Popular FDE project lists often put evals near the end. Practitioners commenting on them suggest the opposite: without a golden set, you can't tell whether a change to a search or an agent made it better. So evals come first here.

## Further reading

- [FDE roadmap on roadmap.sh](https://roadmap.sh/forward-deployed-engineer)
- [The FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook)
- [Forward Deployed Engineer Roadmap](https://github.com/amitshekhariitbhu/forward-deployed-engineer-roadmap)
- [Awesome FDE Roadmap](https://github.com/pierpaolo28/Awesome-FDE-Roadmap)
