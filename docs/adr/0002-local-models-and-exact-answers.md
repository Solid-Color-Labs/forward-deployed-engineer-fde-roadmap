# Local models, scored against known answers

All models run locally through Ollama, so there is no API cost. On a 16 GB laptop that means small models, which are unreliable judges of other models' answers. Evals therefore compare results with known correct answers instead of asking a model to grade them.

## Consequences

Scores here say how a small local model performs, not how a large hosted one would. Questions without a checkable answer stay out of the golden set.
