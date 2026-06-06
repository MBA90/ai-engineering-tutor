# Example: Study Materials — Chapter 2 Flashcards

> This shows what flashcard generation looks like after completing Chapter 2.

---

**Learner:** make me flashcards for chapter 2

---

**Tutor:**

Here are 12 flashcards covering Chapter 2 (Lessons 2.1–2.5). I'll render the interactive deck below, and the downloadable Anki-importable file is saved to your outputs.

---

*[Interactive flippable deck renders inline in Claude — tap a card to flip]*

---

### Cards (text format)

| Front | Back |
|-------|-------|
| Why does training data distribution matter for model behavior? | The model learns to predict patterns in its training data — biases, gaps, and domain imbalances in that data directly shape what the model knows and gets wrong |
| What does "self-supervised" mean in the context of LLM training? | The model generates its own labels from raw text (predict the next token) — no human annotation needed, which is why web-scale data is usable |
| What is temperature in LLM sampling? | A scalar that reshapes the probability distribution before sampling — low values sharpen it (more deterministic), high values flatten it (more random) |
| What does top-p (nucleus) sampling do? | Samples from the smallest set of tokens whose cumulative probability ≥ p — adapts to distribution shape unlike fixed top-k |
| What is the difference between top-k and top-p sampling? | Top-k takes the k highest-probability tokens (fixed count); top-p takes however many tokens sum to probability p (adaptive count) |
| What is SFT in the context of post-training? | Supervised Fine-Tuning — training the pretrained model on curated (prompt, response) pairs to make it follow instructions |
| What problem does RLHF solve that SFT alone cannot? | SFT optimizes for producing outputs that look like good responses; RLHF optimizes for what humans actually prefer — a subtle but important difference for helpfulness and safety |
| What is "test-time compute" scaling? | Generating multiple candidate outputs at inference time and selecting the best one — trading compute for quality without changing the model weights |
| Why does the same prompt produce different outputs each time? | LLMs sample from a probability distribution — generation is stochastic by design unless temperature = 0 |
| What is structured output generation? | Constraining the model's output to a schema (e.g. JSON) using constrained decoding or prompting — reduces hallucination of format, not just content |
| What does "parameters" mean in the context of model size? | The learned weights of the model — the numbers adjusted during training. More parameters = more capacity, but also more compute and memory |
| What is the practical difference between a "language model" and a "foundation model"? | Language models predict next tokens over text; foundation models are trained on multimodal data at scale and serve as a base for many downstream tasks |

---

*The `.tsv` file (Anki-importable) has been saved to your outputs directory.*

---

**Next:** say `next` to continue to Chapter 3 — Evaluation Methodology (Lesson 3.1), or `quiz` to test yourself on Chapter 2 first.
