# How It Works

A deeper look at how the AI Engineering Tutor skill is structured and why it's built this way.

---

## The Skill System

Claude skills are instruction sets that shape how Claude behaves for a specific domain. This skill lives in three files:

```
SKILL.md                    ← The tutor's brain
references/curriculum.md    ← The course spine
references/figures.md       ← The figure index
```

When Claude loads this skill, it reads all three before teaching any lesson. The curriculum tells it *what* to teach; the figure index tells it *what to draw*; SKILL.md tells it *how to teach*.

---

## Why Teach From a Book?

Chip Huyen's *AI Engineering* (O'Reilly, 2024) is one of the most comprehensive resources on building production AI systems. But reading a technical book alone is a passive experience — you read, you highlight, you forget.

This skill converts that book into an **active learning loop**:

```
Read concept → See a diagram → Get asked a question → Retrieve from memory → Get corrected → Move on
```

The research on learning is clear: retrieval practice (being forced to recall) beats re-reading by a wide margin. That's why every lesson ends with questions, and why the tutor stops and waits for your answer before continuing.

---

## The Lesson Format in Detail

Each lesson follows five steps:

### 1. Locate
One line: lesson ID, title, and the single question the lesson answers. This primes the learner — they know what they're about to understand before they learn it.

### 2. Teach
The core. 2–4 key concepts, each explained with an analogy or example. The tutor draws its own original diagrams inline — one per relevant figure from the figure index — woven into the explanation at the moment they help, not listed at the end.

The figure index tags each figure as:
- **✏️ DRAW** — a conceptual diagram the tutor draws itself (e.g. transformer block, RAG pipeline)
- **🔎 POINT** — a data chart or benchmark where the specific numbers matter; the tutor draws a schematic of the concept, then points the learner to the book for the real data

### 3. Connect
One or two sentences on why an AI engineer who ships real systems actually cares about this. Keeps the learning grounded.

### 4. Check and wait
1–2 questions — one recall, one light application — then the tutor **stops**. It does not answer its own questions. It does not proceed. It waits. This is where learning happens.

When the learner replies, the tutor reacts to the actual answer: affirms what's right, corrects what's wrong, fills gaps — then moves on.

### 5. Next steps
Reminder of what's available: `next` for the next lesson (ID + title shown), or a request for notes, flashcards, or a quiz.

---

## Study Materials

### Flashcards
Generated as two artifacts simultaneously:
1. An interactive flippable deck rendered inline for immediate review
2. A `.tsv` file (tab-separated, front/back columns) importable into Anki, Mochi, or any SRS app

One fact per card — not five facts crammed into one. The constraint forces cleaner cards and better recall.

### Notes
A Markdown summary file capturing: the lesson's key question, core concepts in the tutor's own words, the main analogy, and a "why it matters" line. Saved to `/mnt/user-data/outputs/`. Per-lesson or consolidated per-chapter on request.

### Quizzes
5–8 questions mixing multiple choice and short answer. Rendered as an interactive widget with per-question immediate feedback and explanations. Getting something wrong and seeing *why* is some of the highest-value learning available. If interactive rendering isn't available, falls back to written quiz with answers hidden below a clear break.

---

## Session Continuity

Every lesson ends with the learner's current lesson ID. When a learner returns and says "continue" or "where did we leave off," the tutor:

1. Checks the current conversation for the last lesson ID
2. If not found, searches past conversations for the lesson ID
3. If still uncertain, asks "which lesson were you on?" rather than stalling

The lesson ID format (`chapter.lesson`, e.g. `6.4`) is stable — it's safe to write it down or bookmark it.

---

## Teaching Principles

The four principles the skill is built around:

| Principle | Why |
|-----------|-----|
| One idea at a time | Cognitive load; the learner should finish feeling they nailed one thing |
| Examples beat definitions | Concrete trumps abstract for durable understanding |
| Recall beats re-reading | Retrieval practice is the most evidence-backed learning technique |
| Keep momentum | Every response ends with one clear next action |

---

## What the Skill Doesn't Do

- **Reproduce book text.** The skill teaches concepts in original language. If you want the book's exact prose, open your copy.
- **Replace the book.** The figures especially — the tutor draws its own schematic of every concept, but for benchmark data and study results, the book's actual figures are worth examining.
- **Memorize conversation history.** Claude has no persistent memory between sessions by default. That's why lesson IDs exist — they let you resume without relying on Claude remembering.
