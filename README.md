# 🧠 AI Engineering Tutor

> A structured, chapter-by-chapter Claude skill that teaches *[AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/)* by **Chip Huyen** (O'Reilly, 2024) — one bite-sized lesson at a time.

---

## What Is This?

**AI Engineering Tutor** is a custom Claude skill that turns Chip Huyen's landmark book into an interactive, Socratic learning experience. Instead of passively reading, you get:

- 📖 **~40 bite-sized lessons** (~10 min each) spanning all 10 chapters
- 🎨 **Inline diagrams** drawn fresh for every concept — no need to flip through the book
- 🃏 **Flashcards** (interactive + Anki-importable TSV)
- 📝 **Lesson notes** saved as Markdown files
- 🧪 **Interactive quizzes** with immediate feedback and explanations
- 💬 **Socratic check-ins** — the tutor asks, you answer, it corrects and moves on

The skill is built *around* the book, not as a copy of it. Every explanation is in the tutor's own words, with fresh examples and analogies — you bring the book for the prose; the tutor builds your understanding.

---

## Quick Start

1. Create a [Claude Project](https://claude.ai) and upload `SKILL.md`, `references/curriculum.md`, and `references/figures.md`
2. Start a conversation and type: **`Teach me AI engineering`**

→ See [docs/loading-the-skill.md](docs/loading-the-skill.md) for full setup options including API usage.

---

## Course Structure

The curriculum covers all 10 chapters of the book, broken into ~40 lessons:

| Chapter | Title | Lessons |
|---------|-------|---------|
| 1 | Introduction to Building AI Applications | 1.1 – 1.4 |
| 2 | Understanding Foundation Models | 2.1 – 2.5 |
| 3 | Evaluation Methodology | 3.1 – 3.5 |
| 4 | Evaluate AI Systems | 4.1 – 4.3 |
| 5 | Prompt Engineering | 5.1 – 5.4 |
| 6 | RAG and Agents | 6.1 – 6.6 |
| 7 | Finetuning | 7.1 – 7.5 |
| 8 | Dataset Engineering | 8.1 – 8.3 |
| 9 | Inference Optimization | 9.1 – 9.3 |
| 10 | AI Engineering Architecture & User Feedback | 10.1 – 10.3 |

Each lesson has a unique ID (`chapter.lesson`, e.g. `6.4`) so you can **resume exactly where you left off** across sessions.

---

## Suggested Learning Paths

| Goal | Path |
|------|------|
| 🎓 Full course | `1.1 → 10.3` in order |
| 🚀 "I just want to build apps" fast track | `1.1, 1.4, 2.4, 4.1, 5.1–5.3, 6.1–6.4, 10.1` |
| 🔬 "The science" deep dive | `2.1–2.5, 3.1–3.5, 7.1–7.5, 8.1–8.3, 9.1–9.3` |
| 📊 Evaluation specialist | `3.1–3.5, 4.1–4.3` |

---

## How a Lesson Works

Every lesson follows the same rhythm:

```
1. Locate     — lesson ID, title, and the one question this lesson answers
2. Teach      — 2–4 key concepts with analogies, examples, and inline diagrams
3. Connect    — why an AI engineer actually cares about this
4. Check      — 1–2 questions; tutor stops and waits for your answer
5. Next steps — "next" for the next lesson, or request notes / flashcards / quiz
```

The tutor **stops after asking questions** — no steamrolling. Active recall is the point.

→ See [examples/lesson-2.4-sampling.md](examples/lesson-2.4-sampling.md) for a full lesson transcript.

---

## Study Materials

Request any of these at any time (or the tutor will offer them at chapter ends):

### 🃏 Flashcards
- Interactive flippable deck rendered inline
- Downloadable `.tsv` file importable into **Anki** or any spaced-repetition app
- 5–10 cards per lesson; one fact per card

→ See [examples/chapter-2-flashcards.md](examples/chapter-2-flashcards.md) for an example.

### 📝 Notes
- Clean Markdown summary: key question, core concepts, the analogy, and "why it matters"
- Saved to your outputs directory; one file per lesson or consolidated per chapter

### 🧪 Quizzes
- 5–8 questions: multiple choice + short answer
- Interactive with immediate per-question feedback and explanations

---

## Topics Covered

- **Foundation models** — self-supervision, scale, multimodality, post-training (SFT, RLHF)
- **Sampling** — temperature, top-k, top-p, greedy decoding, test-time compute
- **Evaluation** — perplexity, exact match, semantic similarity, AI-as-a-judge, Elo rankings
- **Prompt engineering** — in-context learning, chain-of-thought, prompt injection, jailbreaking
- **RAG** — retrieval pipelines, BM25 vs semantic search, chunking, reranking, hybrid search
- **Agents** — tool use, planning, reflection, memory, compounding failure modes
- **Finetuning** — LoRA, quantization, memory bottlenecks, when NOT to finetune
- **Dataset engineering** — curation, synthesis, distillation, deduplication
- **Inference optimization** — latency vs throughput, KV-cache, continuous batching, parallelism
- **Production architecture** — guardrails, routers, caching, monitoring, feedback flywheels

---

## Project Structure

```
ai-engineering-tutor/
├── README.md                          # This file
├── SKILL.md                           # Core tutor instructions (load this into Claude)
├── CONTRIBUTING.md                    # How to contribute
├── CHANGELOG.md                       # Version history
├── LICENSE                            # MIT
├── .gitignore
│
├── references/
│   ├── curriculum.md                  # Full lesson map: ~40 lessons, all objectives + concepts
│   └── figures.md                     # Index of 161 book figures → lesson + DRAW/POINT tags
│
├── docs/
│   ├── loading-the-skill.md           # How to set up in Claude Projects or via API
│   └── how-it-works.md                # Deep dive on the skill architecture
│
├── examples/
│   ├── lesson-2.4-sampling.md         # Sample lesson transcript (Sampling)
│   └── chapter-2-flashcards.md        # Sample flashcard output
│
└── .github/
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

---

## Example Interactions

```
You:    Teach me AI engineering
Tutor:  [Orients you to the course, shows chapter list, recommends a starting path]

You:    next
Tutor:  [Teaches lesson 1.2, draws a diagram, ends with 2 questions — then waits]

You:    make me flashcards for chapter 2
Tutor:  [Renders an interactive deck + offers a downloadable TSV]

You:    quiz me on RAG
Tutor:  [Delivers an interactive 6-question quiz on lessons 6.1–6.3]

You:    where did we leave off?
Tutor:  [Searches past conversations, finds your last lesson ID, resumes]
```

---

## Teaching Principles

The skill is built around four core ideas:

| Principle | Why |
|-----------|-----|
| One idea at a time | Finish a lesson feeling you nailed one thing, not glimpsed ten |
| Examples beat definitions | Concrete analogies build durable understanding |
| Recall beats re-reading | Retrieval practice is the most evidence-backed learning technique |
| Keep momentum | Every response ends with one clear next action |

---

## Prerequisites

- Access to **Claude** (claude.ai or API) with this skill loaded
- A copy of *AI Engineering* by Chip Huyen (O'Reilly, 2024) — recommended but not required to start

---

## Contributing

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Good places to start:
- Sharper learning objectives in the curriculum
- Better figure takeaways in the figure index
- Additional learning paths
- More example transcripts

---

## Book Reference

> **AI Engineering: Building Applications with Foundation Models**
> Chip Huyen · O'Reilly Media · 2024
> [O'Reilly page](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) · [Chip Huyen's site](https://huyenchip.com)

This skill teaches the book's concepts in original language and examples. It is not affiliated with or endorsed by the author or publisher. Buy the book — it's worth it.

---

## License

[MIT](LICENSE) — with a note that the underlying book is copyright Chip Huyen / O'Reilly Media.
