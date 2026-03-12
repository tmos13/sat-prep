# SAT Prep

**A TMOS13 pack for adaptive SAT practice.**

Conversational SAT prep across all four sections. Adaptive difficulty.
Full explanations after every question. Scored performance report at the end.

---

### What it covers

- **Reading** — passage comprehension, inference, evidence-based questions
- **Writing & Language** — grammar, usage, expression of ideas
- **Math (no calculator)** — algebra, problem solving, heart of algebra
- **Math (calculator)** — data analysis, advanced math, additional topics

### How it works

The pack asks which sections you want, your current score range, and how
many questions. Then it runs. Questions adapt based on your answers —
harder when you're getting things right, diagnostic when you're not.
Every wrong answer gets a full explanation.

### The deliverable

`sat_performance_report` — scored by section, weak areas flagged,
recommended focus for next session, projected score range.

---

### Pack structure

```
sat-prep/
├── README.md
├── header.yaml
└── MANIFEST.md
```

---

### Run it yourself

This is a reference implementation of a TMOS13 pack. Clone the repo,
load the protocol into any Claude API session, and run it directly.

**Minimum setup:**

```python
import anthropic

with open("MANIFEST.md", "r") as f:
    manifest = f.read()

client = anthropic.Anthropic()

messages = []

print("Session started. Type your message.\n")

while True:
    user_input = input("You: ")
    messages.append({"role": "user", "content": user_input})

    response = client.messages.create(
        model="claude-opus-4-5-20251101",
        max_tokens=1024,
        system=manifest,
        messages=messages
    )

    reply = response.content[0].text
    messages.append({"role": "assistant", "content": reply})
    print(f"\nAssistant: {reply}\n")
```

Requires: `pip install anthropic` and an `ANTHROPIC_API_KEY` environment variable.

For the full TMOS13 engine — pack state management, vault, deliverables,
multi-cartridge routing — visit [tmos13.ai](https://tmos13.ai).

---

**TMOS13, LLC** · Deploy Yourself™
