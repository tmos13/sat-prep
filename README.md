# SAT Prep

**A TMOS13 pack for adaptive SAT practice.**

Conversational SAT prep across all four sections. Adaptive difficulty.
Full explanations after every question. Scored performance report at the end.

[tmos13.ai](https://tmos13.ai) · [hello@tmos13.ai](mailto:hello@tmos13.ai)

---

### What it covers

- **Reading** — passage comprehension, inference, evidence-based questions
- **Writing & Language** — grammar, usage, expression of ideas
- **Math (no calculator)** — algebra, problem solving, heart of algebra
- **Math (calculator)** — data analysis, advanced math, additional topics

### How it works

The pack interviews you about which sections you want to work on,
your current score range, and how much time you have. Then it runs.

Questions adapt based on your answers — harder when you're getting
things right, diagnostic when you're not. Every wrong answer gets
a full explanation. Every right answer gets a one-line confirmation
and moves on.

At the end: a scored performance report with your strongest and weakest
areas, a recommended study focus, and your projected score range.

### The deliverable

`sat_performance_report` — scored by section, with weak areas flagged
and a recommended focus for your next session.

---

### Run it

On [tmos13.ai](https://tmos13.ai) — select SAT Prep from the pack library.

Or via the API:
```bash
curl -X POST https://joyful-dream-production-792d.up.railway.app/sessions \
  -H "Content-Type: application/json" \
  -d '{"pack_id": "sat_prep"}'
```

---

**TMOS13, LLC** · Deploy Yourself™
