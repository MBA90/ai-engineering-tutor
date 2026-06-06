# Figure Index — *AI Engineering* by Chip Huyen

This maps **every figure in the book** to the lesson it supports, so each lesson can be
*figure-aware*: you name the relevant figures, tell the learner where to find them in their
own copy, and teach what they show.

## How to use this file

The book contains 161 figures. **You do not have the images** — so you always draw your own.
For every figure in a lesson, generate an original diagram inline using the visualization tool.
The tags tell you *how* to draw:

- **✏️ DRAW** — a conceptual or architectural diagram of a standard idea (transformer block, RAG
  pipeline, prefill/decode split). Draw it clean and labeled. This is your own illustration of
  the concept — never a copy of the book's specific layout.
- **🔎 POINT** — a data chart, benchmark result, screenshot, or paper-specific figure where the
  exact numbers are the value. **Still draw your own schematic of the concept** (e.g. a simple
  bar chart or architecture sketch of what's being compared), then note that the book's Figure X-Y
  has the real data worth checking. The learner gets the visual from you; the book supplies the
  precise empirics.

In both cases: draw something, reference the figure by number, explain its takeaway in plain
language, and fold it into the lesson at the moment it helps — not as a bolt-on at the end.
Pull only the figures for the lesson you're teaching. The descriptions below are your summaries
to teach from, not captions to recite.

The book's **notes, tips, and warnings** (the boxed asides) are taught the same way: convey
the idea in your own words and your own example. Never transcribe a note box.

---

## Chapter 1 — Introduction to Building AI Applications with Foundation Models

### Lesson 1.1 — The Rise of AI Engineering
- **Fig 1-1** 🔎 — how a sentence gets split into tokens (a word like a contraction breaking into pieces); grounds "models predict the next *token*, not the next word."
- **Fig 1-2** ✏️ — autoregressive (predict next token left-to-right) vs masked (fill in a blank in the middle) language models, side by side.
- **Fig 1-3** ✏️ — a multimodal model producing the next token using both text and image inputs; the conceptual jump from "language" to "foundation" model.
- **Fig 1-5** 🔎 — count of S&P 500 companies mentioning AI in earnings calls climbing steeply; evidence of the industry-wide shift.
- **Fig 1-6** 🔎 — open-source AI tooling growing faster than other software categories.
- **Fig 1-11** 🔎 — the cost per unit of AI capability dropping sharply over time; why building on models got economically viable.

### Lesson 1.2 — Foundation Model Use Cases
- **Fig 1-4** 🔎 — the breadth of task types covered by a large instruction benchmark; illustrates how general these models are.
- **Fig 1-7** 🔎 — distribution of use-case categories across a sample of open-source AI repos.
- **Fig 1-8** 🔎 — how internal/enterprise applications differ in their adoption pattern.
- **Fig 1-9** 🔎 — observations from developers of AI coding tools about how the tools get used.
- **Fig 1-10** 🔎 — AI woven through the four stages of course creation at an ed-tech company; a concrete end-to-end use case.
- **Fig 1-15** 🔎 — cumulative growth of AI repos by category over time.

### Lesson 1.3 — Planning AI Applications
- **Fig 1-16** 🔎 — the new build-fast workflow and how it rewards rapid iteration; sets up "plan for maintenance and iteration."

### Lesson 1.4 — The AI Engineering Stack
- **Fig 1-12** 🔎 — companies that fold AI engineering and ML engineering into one role.
- **Fig 1-13** 🔎 — companies that split them into separate job descriptions; the role is still being defined.
- **Fig 1-14** ✏️ — the three layers of the AI engineering stack (application development / model development / infrastructure). The anchor diagram for the whole chapter.

---

## Chapter 2 — Understanding Foundation Models

### Lesson 2.1 — Training Data
- **Fig 2-1** 🔎 — a model scoring higher on a knowledge benchmark in English than in other languages; data distribution → capability.
- **Fig 2-2** 🔎 — the same English-vs-other-languages gap on math problems.
- **Fig 2-3** ✏️ — the domain mix of a big web-scraped training set (how much is web text, code, etc.).
- **Fig 2-9** 🔎 — the "if it's on the internet, assume it's in the training data" point.

### Lesson 2.2 — Modeling: Architecture and Size
- **Fig 2-4** ✏️ — older sequence-to-sequence architecture vs the transformer, side by side.
- **Fig 2-5** ✏️ — attention as a query attending to keys/values; how a token "looks at" other tokens.
- **Fig 2-6** ✏️ — how the weights of a transformer are composed across its components.
- **Fig 2-7** 🔎 — transformer vs Mamba vs Jamba layer structures; alternatives to pure attention.
- **Fig 2-8** 🔎 — scaling-law curves relating loss, model size, data, and compute.

### Lesson 2.3 — Post-Training
- **Fig 2-10** ✏️ — the full pipeline: pre-training → supervised finetuning → RLHF. Anchor diagram for the lesson.
- **Fig 2-11** 🔎 — the "shoggoth with a smiley face" meme; pretraining is the vast creature, post-training is the friendly mask.
- **Fig 2-12** 🔎 — the mix of prompt types used to instruction-finetune an early model.
- **Fig 2-13** 🔎 — the labeling interface humans used to rank outputs into preference data.
- **Fig 2-26** 🔎 — a case where preference finetuning didn't straightforwardly improve a behavior; alignment isn't free.

### Lesson 2.4 — Sampling Fundamentals and Strategies
- **Fig 2-14** ✏️ — the model computing a probability for every possible next token.
- **Fig 2-15** ✏️ — the logit vector a model emits before it's turned into probabilities.
- **Fig 2-16** ✏️ — how the softmax curve flattens or sharpens as temperature changes; the core temperature intuition.
- **Fig 2-17** 🔎 — the relationship between logits, probabilities, and log-probs.
- **Fig 2-18** ✏️ — top-p (nucleus) sampling: keep the smallest set of tokens whose probability sums to p.
- **Fig 2-19** 🔎 — a hypothesis about how sampling behavior changes with scale.

### Lesson 2.5 — Test-Time Compute, Structured Outputs, and the Probabilistic Nature of AI
- **Fig 2-20** ✏️ — using a guidance/grammar layer to force outputs into a fixed structure.
- **Fig 2-21** ✏️ — masking out logits that violate a constraint so only valid tokens can be sampled.
- **Fig 2-22** ✏️ — bolting a classifier head onto a base model to turn it into a classifier.
- **Fig 2-23** ✏️ — the same prompt yielding different outputs from the same model; why AI is probabilistic.
- **Fig 2-24** 🔎 — an example of a vision-language model "hallucinating" detail that isn't there.
- **Fig 2-25** 🔎 — how one wrong early assumption snowballs into a confidently wrong answer.

---

## Chapter 3 — Evaluation Methodology

### Lesson 3.1 — Why Evaluating Foundation Models Is Hard
- **Fig 3-1** 🔎 — the rising volume of LLM-evaluation papers; the field scrambling to keep up.
- **Fig 3-2** 🔎 — count of open-source evaluation repos among the most popular AI repos.
- **Fig 3-3** 🔎 — what the most popular AI repos reveal about where effort goes.

### Lesson 3.2 — Language Modeling Metrics
- **Fig 3-4** 🔎 — how vocabulary/structure of a language affects perplexity-style metrics; why raw perplexity isn't comparable across settings.

### Lesson 3.3 — Exact Evaluation
- **Fig 3-5** 🔎 — a model that produced a correct answer yet was scored low by an exact-match metric; the limits of exact matching.
- **Fig 3-6** ✏️ — the dual-encoder architecture that maps text and images into a shared embedding space (the basis for semantic similarity).

### Lesson 3.4 — AI as a Judge
- **Fig 3-7** 🔎 — an AI judge not just scoring but explaining its reasoning.
- **Fig 3-8** ✏️ — the AI-as-judge setup: a judge model scoring an answer against a question/criteria.
- **Fig 3-9** 🔎 — an example judge comparing two generated answers to one prompt.

### Lesson 3.5 — Comparative Evaluation
- **Fig 3-10** 🔎 — a product asking users to pick the better of two responses; how preference data gets collected in the wild.

---

## Chapter 4 — Evaluate AI Systems

### Lesson 4.1 — Evaluation Criteria
- **Fig 4-1** ✏️ — a factuality pipeline that breaks an answer into atomic claims and checks each against a search.
- **Fig 4-2** 🔎 — different models' scores on a truthfulness benchmark.
- **Fig 4-3** 🔎 — the political/economic leanings detected across several foundation models; bias is measurable.
- **Fig 4-4** 🔎 — a role-play / persona evaluation setup.

### Lesson 4.2 — Model Selection
- **Fig 4-6** 🔎 — clarifying an often-confused selection term.
- **Fig 4-7** 🔎 — the shrinking gap between open and proprietary models over time.
- **Fig 4-8** 🔎 — the reasons enterprises give for caring about open-source models.
- **Fig 4-9** 🔎 — how a model's measured performance shifted between versions/conditions.
- **Fig 4-10** 🔎 — how scores move when you change only the evaluation method; benchmarks are fragile.

### Lesson 4.3 — Designing an Evaluation Pipeline
- **Fig 4-5** ✏️ — the end-to-end workflow for evaluating models for your own application. Anchor diagram.

---

## Chapter 5 — Prompt Engineering

### Lesson 5.1 — Introduction to Prompting
- **Fig 5-1** 🔎 — a simple prompt for an extraction task; the anatomy of a basic prompt.
- **Fig 5-2** 🔎 — context windows expanding by orders of magnitude over a few years.
- **Fig 5-3** 🔎 — the "needle in a haystack" test: a fact hidden in a long context.
- **Fig 5-4** 🔎 — how retrieval accuracy changes depending on *where* in the context the fact sits (the "lost in the middle" effect).

### Lesson 5.2 — Best Practices, Part 1
- **Fig 5-5** 🔎 — asking the model to adopt a persona to get the right perspective.

### Lesson 5.3 — Best Practices, Part 2
- **Fig 5-6** 🔎 — chain-of-thought lifting accuracy on math word problems across several models.
- **Fig 5-7** 🔎 — a model writing a prompt for you (AI-assisted prompt generation).
- **Fig 5-8** ✏️ — an automated prompt-optimization loop that mutates an initial prompt over generations.
- **Fig 5-9** 🔎 — typos found in a popular library's default prompt; even pros ship sloppy prompts.

### Lesson 5.4 — Defensive Prompt Engineering
- **Fig 5-10** 🔎 — a model leaking a user's location despite being told not to; information extraction risk.
- **Fig 5-11** ✏️ — an attacker model auto-generating jailbreak prompts against a target model.
- **Fig 5-12** ✏️ — how a prompt-injection attack smuggles malicious instructions into the model's input.
- **Fig 5-13** 🔎 — a "divergence" attack where an innocuous prompt makes a model dump memorized data.
- **Fig 5-14** 🔎 — generated images that are near-duplicates of training images; memorization risk.
- **Fig 5-15** 🔎 — a model wrongly refusing, then complying after being argued with; jailbreak via persistence.
- **Fig 5-16** ✏️ — the proposed instruction hierarchy (system > developer > user > tool) for resolving conflicting instructions.

---

## Chapter 6 — RAG and Agents

### Lesson 6.1 — RAG Architecture
- **Fig 6-1** ✏️ — the retrieve-then-generate pattern at its simplest.
- **Fig 6-2** ✏️ — a basic RAG architecture: indexing, retrieval, and generation. Anchor diagram.

### Lesson 6.2 — Retrieval Algorithms
- **Fig 6-3** ✏️ — how an embedding-based (semantic) retriever works: embed query and docs, find nearest neighbors.

### Lesson 6.3 — Retrieval Optimization and RAG Beyond Text
- **Fig 6-4** ✏️ — using a generative model to rewrite/expand the user query before retrieval.
- **Fig 6-5** 🔎 — augmenting each chunk with a short context blurb to make retrieval more accurate (contextual retrieval).
- **Fig 6-6** ✏️ — multimodal RAG augmenting a query with both text and images.

### Lesson 6.4 — Agents: Overview and Tools
- **Fig 6-7** 🔎 — the system requirements to run an agentic tool-use workflow.
- **Fig 6-8** 🔎 — a coding agent (SWE-agent) operating on a repository.
- **Fig 6-14** 🔎 — how different models/tasks settle into different tool-use patterns.
- **Fig 6-15** 🔎 — a tree of which tools tend to follow which, learned from agent traces.

### Lesson 6.5 — Planning and Agent Failure Modes
- **Fig 6-9** ✏️ — decoupling planning from execution so only validated plans run.
- **Fig 6-10** 🔎 — pseudocode illustrating an agent's control loop.
- **Fig 6-11** ✏️ — different orders in which the steps of a plan can be executed (sequential, parallel, etc.).
- **Fig 6-12** ✏️ — a ReAct agent alternating reasoning and acting steps in a loop.
- **Fig 6-13** ✏️ — how a Reflexion-style agent critiques and retries after a failure.

### Lesson 6.6 — Memory
- **Fig 6-16** ✏️ — the hierarchy of information available to an agent (context vs short-term vs long-term memory).

---

## Chapter 7 — Finetuning

### Lesson 7.1 — Finetuning Overview
- **Fig 7-1** 🔎 — the chain of finetuning techniques used to produce a family of code models from one base.
- **Fig 7-3** 🔎 — example application-development flows that do or don't include finetuning.

### Lesson 7.2 — When to Finetune (and When Not To)
- **Fig 7-2** ✏️ — finetuning to bake in behavior vs stuffing examples into every prompt (the cost/latency trade-off).
- **Fig 7-4** 🔎 — the author's personal decision flow for whether to finetune.

### Lesson 7.3 — Memory Bottlenecks
- **Fig 7-5** ✏️ — how activation memory can dwarf the memory for the weights themselves during training.
- **Fig 7-6** ✏️ — common numerical formats (FP32/FP16/BF16/INT8) and their range-vs-precision trade-offs.

### Lesson 7.4 — Quantization
- *(Covered by the numerical-format figure 7-6 above; quantization is the act of moving to a lower-precision format.)*

### Lesson 7.5 — Finetuning Techniques
- **Fig 7-7** 🔎 — how few trainable parameters partial/parameter-efficient finetuning needs vs full finetuning.
- **Fig 7-8** ✏️ — adapter modules inserted into each transformer layer.
- **Fig 7-9** ✏️ — combining hard prompts and soft (learned) prompts.
- **Fig 7-10** 🔎 — relative popularity of different finetuning techniques (by issue volume).
- **Fig 7-11** ✏️ — LoRA: approximating a weight update as the product of two small low-rank matrices. Anchor diagram for PEFT.
- **Fig 7-12** ✏️ — keeping LoRA adapters separate so one base model serves many tasks.
- **Fig 7-13** ✏️ — ensembling vs model merging, contrasted.
- **Fig 7-14** ✏️ — three merging approaches: summing weights, stacking layers, and concatenation.
- **Fig 7-15** ✏️ — merging by averaging parameters.
- **Fig 7-16** ✏️ — spherical interpolation (SLERP) between two weight vectors.
- **Fig 7-17** 🔎 — "resetting" certain parameters as part of a merge recipe.
- **Fig 7-18** ✏️ — building a mixture-of-experts model from a pretrained dense model.
- **Fig 7-19** ✏️ — depthwise scaling: growing a 32-layer model into a 48-layer one.
- **Fig 7-20** 🔎 — what happens to the rank when you concatenate two LoRA adapters.

---

## Chapter 8 — Dataset Engineering

### Lesson 8.1 — Data Curation
- **Fig 8-1** 🔎 — a small model finetuned on high-quality + diverse data punching above its weight; quality beats raw size.
- **Fig 8-2** 🔎 — how much a stronger base model benefits from even ~100 good examples.
- **Fig 8-3** ✏️ — the performance-vs-dataset-size curve and how to read it to estimate how much data you need.
- **Fig 8-4** 🔎 — how task diversity in the finetuning set affects generalization.

### Lesson 8.2 — Data Augmentation and Synthesis
- **Fig 8-5** 🔎 — a seed task being expanded into a generated task (self-instruct style synthesis).

### Lesson 8.3 — Data Processing
- **Fig 8-6** 🔎 — analyzing the distribution of (verb, object) pairs to inspect what a dataset actually covers.
- **Fig 8-7** 🔎 — using that same distributional analysis to evaluate data quality and coverage.

---

## Chapter 9 — Inference Optimization

### Lesson 9.1 — Understanding Inference Optimization
- **Fig 9-1** ✏️ — the anatomy of a simple inference service.
- **Fig 9-2** ✏️ — the roofline chart: when you're compute-bound vs memory-bandwidth-bound.
- **Fig 9-3** ✏️ — the two phases of autoregressive inference: prefill (process the prompt) then decode (generate token by token). Key diagram.
- **Fig 9-4** 🔎 — why raw throughput can mislead when only some requests meet the latency target (SLO).
- **Fig 9-5** 🔎 — memory-bandwidth utilization for a large model across different chips.
- **Fig 9-6** ✏️ — different compute primitives an accelerator offers.
- **Fig 9-7** ✏️ — the memory hierarchy of an AI accelerator (registers → SRAM → HBM); why data movement dominates.

### Lesson 9.2 — Model-Level Optimization
- **Fig 9-8** 🔎 — how a provider stacks several optimization techniques together.
- **Fig 9-9** ✏️ — speculative decoding: a small draft model proposes K tokens, the big model verifies them in one pass.
- **Fig 9-10** ✏️ — inference-with-reference: reusing chunks of a known reference to skip generation.
- **Fig 9-11** 🔎 — the Medusa approach to predicting multiple tokens at once.
- **Fig 9-12** ✏️ — the KV cache: store past keys/values so each new token doesn't recompute them.
- **Fig 9-13** ✏️ — FlashAttention fusing several attention operations into one kernel to cut memory traffic.

### Lesson 9.3 — Inference-Service Optimization
- **Fig 9-14** 🔎 — throughput gains attributable to each optimization technique.
- **Fig 9-15** ✏️ — dynamic batching and its latency trade-off.
- **Fig 9-16** ✏️ — continuous batching: finished requests leave the batch immediately so new ones can join.
- **Fig 9-17** ✏️ — the prefix/context cache reusing a shared prompt prefix across requests.
- **Fig 9-18** ✏️ — tensor parallelism: splitting a single matrix multiply across devices.
- **Fig 9-19** ✏️ — pipeline parallelism: splitting the model's layers across devices to run in a pipeline.

---

## Chapter 10 — AI Engineering Architecture and User Feedback

### Lesson 10.1 — Building the Architecture Step by Step
*(This lesson is built directly on the figure sequence — walk the learner through them in order, since each one adds a component.)*
- **Fig 10-1** ✏️ — the simplest possible architecture: app → model API.
- **Fig 10-2** ✏️ — add context construction (RAG/tools) in front of the model.
- **Fig 10-3** 🔎 — masking and unmasking PII via a reversible step (a guardrail example).
- **Fig 10-4** ✏️ — where output scorers sit in the system.
- **Fig 10-5** ✏️ — a router (smaller than the main model) directing requests.
- **Fig 10-6** ✏️ — a model gateway giving one unified interface over many model providers.
- **Fig 10-7** ✏️ — the architecture after adding routing + gateway.
- **Fig 10-8** ✏️ — adding a KV/response cache.
- **Fig 10-9** ✏️ — feeding the generated response back into the system (the agent/write loop begins).
- **Fig 10-10** ✏️ — the full architecture enabling write actions. The capstone diagram of the whole book.

### Lesson 10.2 — Monitoring, Observability, and Orchestration
- **Fig 10-11** 🔎 — a request trace visualized in an observability tool.

### Lesson 10.3 — User Feedback
- **Fig 10-12** 🔎 — a user terminating generation early and rephrasing — a strong implicit "that was wrong" signal.
- **Fig 10-13** 🔎 — turning better/worse signals into preference data.
- **Fig 10-14** 🔎 — an image-editing (inpainting) interaction that yields feedback.
- **Fig 10-15** 🔎 — side-by-side response comparison as an explicit feedback mechanism.
- **Fig 10-16** 🔎 — how users express feedback in practice.
- **Fig 10-17** 🔎 — a product asking for feedback only when the model is unsure.
- **Fig 10-18** 🔎 — a creative tool collecting implicit feedback from which outputs users keep/upscale.
- **Fig 10-19** 🔎 — accept-a-suggestion (Tab to accept) as a low-friction implicit signal.
- **Fig 10-20** 🔎 — a gap in a product's feedback design the author wishes existed.
- **Fig 10-21** 🔎 — how the placement/wording of a rating widget biased the feedback collected.

---

## Coverage note

Every figure in the book (Ch.1: 16, Ch.2: 26, Ch.3: 10, Ch.4: 10, Ch.5: 16, Ch.6: 16,
Ch.7: 20, Ch.8: 7, Ch.9: 19, Ch.10: 21 = **161 total**) is listed above and tied to a
lesson. If a figure's number ever doesn't match what the learner sees (editions differ),
go by the *subject* and the lesson it belongs to.
