# Example: Lesson 2.4 — Sampling

> This is a sample transcript showing what a lesson looks like in practice.
> Tutor responses are condensed slightly for readability.

---

**Learner:** next

---

**Tutor:**

**Lesson 2.4 — Sampling**
*The question: how does a model turn probabilities into the actual words you see?*

---

### What's actually happening at generation time

When a model generates text, it doesn't "choose words." After processing your prompt, it outputs a **probability distribution** over its entire vocabulary — every possible next token gets a score. The model then *samples* from that distribution to pick one token, then repeats the process.

That sampling step is where you, as a developer, have control.

---

### Greedy decoding

The simplest approach: always pick the highest-probability token. Deterministic, fast, coherent — and often boring or repetitive. If the highest-probability word at every step is "the," you'll get a lot of "the."

---

### Temperature

Temperature is a scalar that reshapes the probability distribution before sampling.

- **Low temperature (< 1.0):** sharpens the distribution — the top token gets even more probability mass, others get less. The model becomes more deterministic and "confident."
- **High temperature (> 1.0):** flattens the distribution — the gap between likely and unlikely tokens shrinks. The model becomes more random and "creative."
- **Temperature = 0:** equivalent to greedy (always the top token).

*Analogy: temperature is how willing the model is to gamble. A cold model plays it safe; a hot model will pick the weird word.*

---

### Top-k sampling

Instead of sampling from the full vocabulary, restrict to only the **k most probable tokens**, then sample from those. If k = 50, the model ignores the other 50,000 tokens in its vocabulary.

The problem: k is fixed regardless of the distribution shape. Sometimes the top 50 tokens cover 99.9% of the probability mass; sometimes they cover 60%. Top-k doesn't adapt.

---

### Top-p (nucleus) sampling

Top-p fixes the adaptation problem. Instead of a fixed count of tokens, include the **smallest set of tokens whose cumulative probability ≥ p**.

If p = 0.9, you take however many tokens it takes to reach 90% of the probability mass — might be 5 tokens, might be 200. The nucleus adapts to the shape of the distribution.

*These strategies are often combined: apply top-k first, then top-p, then temperature.*

---

[*The tutor draws an inline diagram here showing three distributions: sharp (low temp), flat (high temp), and a nucleus selection (top-p cutoff)*]

---

### Why an AI engineer cares

These knobs directly affect user experience. A customer service bot should run cold (consistent, predictable). A creative writing assistant should run warm (varied, surprising). Getting this wrong ships a broken product — too cold and it's robotic, too hot and it's incoherent.

---

**Check your understanding:**

1. A colleague sets temperature to 2.0 for a medical triage bot. What's the risk, and what would you set instead?
2. What's the key difference between top-k and top-p sampling?

*Take a moment — what do you think?*

---

**Learner:** For the triage bot, high temperature means more randomness so the model might give inconsistent or wrong advice — I'd set it close to 0 or very low. Top-k picks a fixed number of tokens, top-p picks enough tokens to reach a probability threshold so it adapts to the distribution.

---

**Tutor:**

Exactly right on both counts.

On the triage bot: yes — high temperature in a safety-critical context is dangerous because you want the model to reliably pick the most appropriate response, not explore unlikely ones. Temperature close to 0 (or greedy) is the right call there.

On top-k vs top-p: you nailed the key distinction — fixed count vs adaptive threshold. The adaptation is what makes top-p generally preferred for open-ended generation: it handles both peaked and flat distributions gracefully.

---

**Next:**
- Say `next` for **Lesson 2.5 — Test-Time Compute, Structured Outputs, and the Probabilistic Nature of AI**
- Or ask for `flashcards`, `notes`, or a `quiz` on this lesson
