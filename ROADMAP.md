# Roadmap

Five one-hour sessions a week, for 65 hours in total. The tasks for each week are in its [issue](../../issues), and the study material is in [lessons/](lessons/README.md). Studying happens inside the hour.

| Week | Dates (2027) | Focus | Result |
|---|---|---|---|
| 0 | Before Jan 4 | Python basics, six extra sessions | Small tested Python program |
| 1 | Jan 4–8 | Meet the customer, load practice data | Superstore data in Postgres, call notes |
| 2 | Jan 11–15 | Define the problem and what "correct" means | One-page problem brief, 20-question golden set |
| 3 | Jan 18–22 | Build an eval harness | First scores from a local model |
| 4 | Jan 25–29 | Agent loop, inference speed, model choice | A model choice backed by numbers |
| 5 | Feb 1–5 | Start the flagship | Flagship repo, vehicle complaints loaded |
| 6 | Feb 8–12 | MCP server in Spring AI 2.1 | Tested, read-only data tools |
| 7 | Feb 15–19 | Eval pipeline and tracing | Baseline score, traces, halfway review |
| 8 | Feb 22–26 | RAG: embeddings and pgvector | Search by meaning |
| 9 | Mar 1–5 | RAG: measure the search | Before-and-after scores |
| 10 | Mar 8–12 | The customer changes their mind, add login | New scope, secured server |
| 11 | Mar 15–19 | Break it on purpose | Audit log, failure notes |
| 12 | Mar 22–26 | Governance and handover | Runbook, AI risk record, customer sign-off |
| 13 | Mar 29–Apr 3 | Catch up and review | Retrospective and next steps |

## The flagship

An MCP server that answers questions about vehicle safety complaints and recalls, using public data from the US National Highway Traffic Safety Administration (NHTSA). Java and Spring AI for the server, Python for loading data and running evals, and local models throughout.

## How a week works

| | Sessions | What it means |
|---|---|---|
| ✋ By hand | 2 | No agent, chat or AI autocomplete. Docs are fine, and AI may review afterwards. |
| ✏️ Design | in place of one hand session | 45 minutes designing a system on paper with no AI, then 15 minutes writing one page: the choices, the trade-offs, what breaks first. |
| 🤖 Agentic | 2 | I write the spec, the agent builds, and I review every line. |
| 🔍 Trace | 1 | I follow one piece of agent-written code end to end, then write up the week. |

In three of the weeks, a 💬 customer conversation replaces one agentic session.

## System design practice

| Week | Topic |
|---|---|
| 3 | Caching and stale data |
| 4 | Running Redis: memory limits, eviction, saving to disk, recovery |
| 6 | Replication, consistency and transaction isolation |
| 8 | Indexes and query plans, as part of the pgvector work |
| 12 | One full design: load, caching, partitioning, failure and cost |

## Weekly Python problem (optional)

One 30-minute problem a week, on top of the five sessions. Try it for 20 minutes without AI. If stuck, read a solution, close it, and write it again from memory. In a bad week, skip it.

| Week | Pattern | Problem |
|---|---|---|
| 1 | Hash maps | Group words that are anagrams of each other |
| 2 | Two pointers | Find two numbers in a sorted list that add up to a target |
| 3 | Sliding window | Find the longest stretch of a string with no repeated characters |
| 4 | Binary search | Find the first failing item in a sorted list |
| 5 | Stacks | Check that brackets match, and report where the mistake is |
| 6 | Linked lists | Reverse a linked list |
| 7 | Trees | Find the depth of a binary tree |
| 8 | Depth-first search | Count the islands in a grid |
| 9 | Heaps | Merge several sorted lists into one |
| 10 | Intervals | Merge overlapping time ranges |
| 11 | Backtracking | List every subset of a set |
| 12 | Dynamic programming | Make an amount with the fewest coins |

Week 13 has a session for redoing the hardest one.

## Rules

- **Evals come before features.** If I can't measure a change, I don't make it.
- **A bad day is 15 minutes.** It still counts, and it still gets a log entry.
- **Never miss two weekdays in a row.**
- **A missed week is dropped, not stacked.** Week 13 is for catching up.

## Reading and courses

Each session's material is in [lessons/](lessons/README.md). These run through the whole plan:

- *Designing Data-Intensive Applications* by Martin Kleppmann: read the matching chapter before a design session
- [FDE roadmap on roadmap.sh](https://roadmap.sh/forward-deployed-engineer): every topic has a verdict in [lessons/topics.md](lessons/topics.md)
- [The FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook): system design recipes and customer skills
- [AI Engineer Notebooks](https://github.com/calmrocks/ai-engineer-notebooks): RAG and evals without a framework
- [Claude Certified Architect course](https://www.udemy.com/course/certified-claude-architect-masterclass-2026/): taken alongside this plan, outside the 65 hours
