# Software development in late 2026

What changes for an experienced enterprise Java developer when agents write much of the code, and what to practise because of it.

Gathered with Gemini in December 2026 from surveys, articles and developer forums. Figures are quoted from the linked sources and were not independently re-checked.

## What is happening

**Agents are common, but trust is limited.** In the [2026 Stack Overflow survey](https://survey.stackoverflow.co/2026/ai/data), 66% of developers use coding assistants or agents, and 26% use automated agent workflows. Only [20% use AI to deploy, operate or troubleshoot production systems](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/).

**Java trails other languages.** About 21% of merged Java pull requests show AI involvement, against 44% for TypeScript and 41% for Python ([GitHub Octoverse figures](https://www.digitalapplied.com/blog/ai-coding-adoption-statistics-2026-50-data-points)).

**Review is the new bottleneck.** Pull requests per engineer rose 37% in one [500-company benchmark](https://www.digitalapplied.com/blog/ai-coding-adoption-statistics-2026-50-data-points), while developer experience scores fell. AI-written pull requests [wait 4.6 times longer](https://ingenire.com/blog/dora-2026-ai-amplifier) for a first review and [carry 1.7 times more issues](https://www.allstacks.com/blog/why-engineering-infrastructure-not-tools-drives-returns).

**Many senior developers feel like managers of agents.** Developers in a [July 2026 thread](https://www.reddit.com/r/ExperiencedDevs/comments/1v7kdgu/ask_experienced_devs_weekly_thread_a_weekly/) describe planning and reviewing more than writing. Several put the practical limit at two or three agents at once.

## Why keep coding by hand

A [widely discussed post](https://www.reddit.com/r/AI_Agents/comments/1ta2dfz/specdriven_agentic_coding_is_quietly_making_us/) argues that writing specs and skimming diffs slowly weakens the judgment both depend on. That judgment came from writing and debugging code. The author compares it to pilots, who still land by hand so they can step in when the autopilot fails.

[Mitchell Hashimoto's approach](https://podwise.ai/episodes/9941983) is to delegate work that is well specified, and stay hands-on where the design is unclear or a mistake would be costly.

Habits worth copying:

1. Keep agent changes small, around 40 to 50 lines, so they can be read properly.
2. Write core data models and tricky debugging by hand.
3. Trace one agent-written change a week from start to finish.
4. Write down why a decision was made, in your own words.

## What lasts

Tools and prompt tricks change every few months. These hold their value:

| Focus | Why | Watch out for |
|---|---|---|
| Evals | They separate a demo from something you can trust | Judging quality by feel |
| Lean context | In [Anthropic's tests](https://www.infoq.com/news/2026/12/anthropic-agent-harnesses/), one mandatory reviewer added 89% to cost with no accuracy gain | Piling up skills and agents without measuring them |
| MCP where it fits | Remote servers suit login, auditing and shared access; [local scripts are often simpler](https://news.ycombinator.com/item?id=49906637) | Treating it as one or the other |
| Clear specs and small batches | The gains come from [solid delivery foundations](https://www.allstacks.com/blog/why-engineering-infrastructure-not-tools-drives-returns), not the coding tool | Long specs nobody updates |
| Permissions, audit and cost | Few teams trust AI in production without them | Tools with no access control |
| Knowing the problem domain | It [outlasts any implementation layer](https://www.infoq.com/news/2026/12/software-developers-fundamentals/) | Building an identity around one vendor |

## Spring AI 2.1

[Spring AI 2.1](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now/) brings stateless MCP, sessions with memory, human approval for tool calls, and guardrails to Spring Boot. That makes it a natural route from enterprise Java into this work.

Its support for the newest MCP protocol is [not yet marked stable](https://github.com/danvega/mcp-coffee-orders), so choosing a protocol is a real decision.

## How this shaped the roadmap

- Two sessions a week are by hand, and one is a slow trace.
- Evals come in week 3, before any agent or search work.
- The flagship uses Spring AI and MCP, with login and an audit log.
