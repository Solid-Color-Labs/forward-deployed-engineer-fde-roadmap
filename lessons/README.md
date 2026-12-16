# Lessons

One study list per week. Each session has a short list to start with, and sometimes a longer one for going deeper.

| Icon | Meaning |
|---|---|
| 🎬 | Video |
| 📖 | Reading |
| 📓 | Notebook with exercises |
| ⌨️ | Coding exercise |

Reading times are estimates from the word count. Pages without a time are reference docs: read the named part, not the whole page.

## How I picked

Every topic on [roadmap.sh's FDE roadmap](https://roadmap.sh/forward-deployed-engineer) has a verdict in [topics.md](topics.md). For the ones worth learning, I chose official docs, people known for the subject, and material with exercises over general introductions. Everything here is free.

## Running the notebooks locally

The [AI Engineer Notebooks](https://github.com/calmrocks/ai-engineer-notebooks) can be read on GitHub. To run one without an API key, skip its setup cells, install `openai`, and use a local model:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
MODEL = "qwen3.5:4b"
```

Some notebooks use extra helpers or packages from their setup cells, so expect small fixes.
