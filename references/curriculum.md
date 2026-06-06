# Curriculum Map — *AI Engineering* by Chip Huyen (O'Reilly, 2024)

This is the course spine. Each chapter is split into bite-sized lessons (~10 minutes each).
The book has 10 chapters; this map breaks them into ~40 lessons.

**How to read an entry:** each lesson lists the *learning objectives* (what the learner
should be able to do afterward) and the *key concepts* (the topics to cover). These are
your teaching targets — explain them in your own words and your own examples. Do NOT
reproduce the book's prose; the learner has the book for that.

Lesson IDs are `C.L` (Chapter.Lesson), e.g. `2.3`. Always tell the learner their current ID
so they can resume later.

**Figures:** each lesson's relevant figures (and how to use them) are in `references/figures.md`,
indexed by these same lesson IDs. Read it alongside this map when teaching a lesson.

---

## Chapter 1 — Introduction to Building AI Applications with Foundation Models

### 1.1 — The Rise of AI Engineering
- **Objectives:** explain the progression from language models → large language models → foundation models, and why this shift created a new discipline called "AI engineering."
- **Key concepts:** language models as next-token predictors; self-supervision and why it unlocked scale; what "large" changed; multimodality and the jump to "foundation" models; how building *on top of* models (vs training them) defines AI engineering.

### 1.2 — Foundation Model Use Cases
- **Objectives:** map the landscape of what foundation models are actually used for, and judge which categories fit a given product idea.
- **Key concepts:** coding, image/video, writing, education, conversational bots, information aggregation, data organization, workflow automation; consumer vs enterprise patterns.

### 1.3 — Planning AI Applications
- **Objectives:** decide whether an AI use case is worth building, and set realistic expectations and milestones.
- **Key concepts:** use-case evaluation (the role of AI, the cost of mistakes); setting expectations; milestone planning; maintenance as a first-class concern.

### 1.4 — The AI Engineering Stack
- **Objectives:** describe the three layers of the AI stack and how AI engineering differs from ML engineering and full-stack engineering.
- **Key concepts:** application development / model development / infrastructure layers; what shifts when the model is given vs trained; new skills AI engineers need.

---

## Chapter 2 — Understanding Foundation Models

### 2.1 — Training Data
- **Objectives:** explain why training data shapes a model's capabilities and biases, and reason about multilingual and domain-specific gaps.
- **Key concepts:** the role of web-scale data; data distribution → model behavior; multilingual performance gaps; why domain-specific models exist.

### 2.2 — Modeling: Architecture and Size
- **Objectives:** give an intuition for the transformer and what model "size" actually means.
- **Key concepts:** transformer at a conceptual level (attention as weighting relevant tokens); parameters; the relationship between scale, data, and compute; why bigger isn't automatically better.

### 2.3 — Post-Training
- **Objectives:** explain how a raw pretrained model becomes a helpful assistant.
- **Key concepts:** supervised finetuning (SFT); preference finetuning / RLHF and why human preferences are used; the difference between knowing language and being helpful/safe.

### 2.4 — Sampling Fundamentals and Strategies
- **Objectives:** explain how a model turns probabilities into actual text, and control that process.
- **Key concepts:** the probability distribution over the next token; greedy vs sampling; temperature; top-k; top-p (nucleus); how these knobs trade off coherence vs creativity.

### 2.5 — Test-Time Compute, Structured Outputs, and the Probabilistic Nature of AI
- **Objectives:** explain why the same prompt gives different answers, and techniques to get more reliable or structured outputs.
- **Key concepts:** test-time compute (sampling multiple answers, picking the best); structured outputs (JSON, constrained decoding); inconsistency and hallucination as consequences of probabilistic generation.

---

## Chapter 3 — Evaluation Methodology

### 3.1 — Why Evaluating Foundation Models Is Hard
- **Objectives:** articulate why open-ended generative models are far harder to evaluate than traditional ML models.
- **Key concepts:** open-ended outputs; no single ground truth; the gap between benchmark scores and real usefulness; evaluation as the bottleneck of AI engineering.

### 3.2 — Language Modeling Metrics
- **Objectives:** build intuition for entropy, cross-entropy, and perplexity, and read them correctly.
- **Key concepts:** entropy as "surprise"; cross-entropy; bits-per-character / bits-per-byte; perplexity and how to interpret it; what these do and don't tell you.

### 3.3 — Exact Evaluation
- **Objectives:** use objective, automatable evaluation where it's possible.
- **Key concepts:** functional correctness (does the code/answer work?); similarity to reference data (exact match, lexical, semantic); an introduction to embeddings as the basis for semantic similarity.

### 3.4 — AI as a Judge
- **Objectives:** use a model to evaluate another model's output, and know the pitfalls.
- **Key concepts:** why AI-as-a-judge scales; how to prompt a judge; biases (position, verbosity, self-preference); which models make good judges.

### 3.5 — Comparative Evaluation
- **Objectives:** rank models against each other when absolute scores are unreliable.
- **Key concepts:** pairwise comparison; preference rankings / Elo-style leaderboards; challenges and the future of comparative evaluation.

---

## Chapter 4 — Evaluate AI Systems

### 4.1 — Evaluation Criteria
- **Objectives:** define what "good" means for a specific application before measuring it.
- **Key concepts:** domain-specific capability; generation quality (factuality, safety, coherence); instruction-following; cost and latency as first-class criteria.

### 4.2 — Model Selection
- **Objectives:** run a disciplined process to pick a model, and read public benchmarks skeptically.
- **Key concepts:** the selection workflow; build vs buy (open vs commercial APIs); how to navigate and distrust public leaderboards.

### 4.3 — Designing an Evaluation Pipeline
- **Objectives:** build a repeatable evaluation pipeline for a real system.
- **Key concepts:** evaluate every component (not just the model); writing an evaluation guideline; choosing evaluation methods and assembling evaluation data.

---

## Chapter 5 — Prompt Engineering

### 5.1 — Introduction to Prompting
- **Objectives:** explain in-context learning and the anatomy of a prompt.
- **Key concepts:** zero-shot vs few-shot; in-context learning; system vs user prompt; context length and context efficiency (why where you put info matters).

### 5.2 — Best Practices, Part 1
- **Objectives:** write clearer, better-grounded prompts.
- **Key concepts:** clear and explicit instructions; providing sufficient context; breaking complex tasks into subtasks.

### 5.3 — Best Practices, Part 2
- **Objectives:** improve reliability with reasoning and good prompt hygiene.
- **Key concepts:** "give the model time to think" / chain-of-thought; iterating systematically; prompt-engineering tools; organizing and version-controlling prompts.

### 5.4 — Defensive Prompt Engineering
- **Objectives:** recognize and defend against prompt attacks.
- **Key concepts:** proprietary prompts and reverse prompt engineering; jailbreaking; prompt injection; information extraction; defenses.

---

## Chapter 6 — RAG and Agents

### 6.1 — RAG Architecture
- **Objectives:** explain why and how to give a model external knowledge at inference time.
- **Key concepts:** the limits of context/parametric memory; the retrieve-then-generate pattern; the indexing → retrieval → generation pipeline.

### 6.2 — Retrieval Algorithms
- **Objectives:** compare the main retrieval approaches.
- **Key concepts:** term-based retrieval (BM25, keyword); embedding-based (semantic) retrieval; vector databases; hybrid search.

### 6.3 — Retrieval Optimization and RAG Beyond Text
- **Objectives:** make RAG actually work well, and extend it past plain text.
- **Key concepts:** chunking strategies; reranking; query rewriting; multimodal and tabular RAG.

### 6.4 — Agents: Overview and Tools
- **Objectives:** define what an "agent" is and how tools extend a model.
- **Key concepts:** agent = model + tools + control loop; tool use / function calling; read vs write tools and the risk that comes with action.

### 6.5 — Planning and Agent Failure Modes
- **Objectives:** reason about how agents plan and why they fail.
- **Key concepts:** planning and decomposition; reflection; compounding errors over multi-step tasks; evaluating agents.

### 6.6 — Memory
- **Objectives:** explain how agents remember across steps and sessions.
- **Key concepts:** short-term (context) vs long-term memory; memory stores; what to remember and forget.

---

## Chapter 7 — Finetuning

### 7.1 — Finetuning Overview
- **Objectives:** explain what finetuning changes about a model.
- **Key concepts:** adapting a pretrained model to a task/domain/style by updating weights; how it differs from prompting and RAG.

### 7.2 — When to Finetune (and When Not To)
- **Objectives:** make a sound build decision about finetuning.
- **Key concepts:** good reasons to finetune; reasons not to (cost, data, maintenance); finetuning vs RAG vs prompting; combining them.

### 7.3 — Memory Bottlenecks
- **Objectives:** understand why finetuning is memory-hungry.
- **Key concepts:** backpropagation and trainable parameters; the memory math (weights, gradients, optimizer states, activations); numerical representations (FP32/FP16/BF16).

### 7.4 — Quantization
- **Objectives:** explain how lower precision shrinks memory and the trade-offs.
- **Key concepts:** quantization; precision vs quality; inference-time vs training-time quantization.

### 7.5 — Finetuning Techniques
- **Objectives:** choose an efficient finetuning method.
- **Key concepts:** parameter-efficient finetuning (LoRA/adapters); model merging; multi-task finetuning; practical tactics (hyperparameters, data size).

---

## Chapter 8 — Dataset Engineering

### 8.1 — Data Curation
- **Objectives:** reason about what makes a training dataset good.
- **Key concepts:** data quality; coverage/diversity; quantity (how much is enough); acquisition and annotation.

### 8.2 — Data Augmentation and Synthesis
- **Objectives:** generate data when you don't have enough.
- **Key concepts:** why synthesize; traditional augmentation; AI-powered synthesis; model distillation (teacher → student).

### 8.3 — Data Processing
- **Objectives:** turn raw data into training-ready data.
- **Key concepts:** inspecting data; deduplication; cleaning and filtering; formatting for training.

---

## Chapter 9 — Inference Optimization

### 9.1 — Understanding Inference Optimization
- **Objectives:** define the metrics that matter when serving a model.
- **Key concepts:** inference overview; latency vs throughput; time-to-first-token, time-per-token; AI accelerators (GPUs/TPUs) and why they matter.

### 9.2 — Model-Level Optimization
- **Objectives:** make the model itself cheaper to run.
- **Key concepts:** quantization (revisited for inference); distillation; pruning; attention/KV-cache optimizations.

### 9.3 — Inference-Service Optimization
- **Objectives:** optimize the serving system around the model.
- **Key concepts:** batching (incl. continuous batching); parallelism; prompt caching; scheduling.

---

## Chapter 10 — AI Engineering Architecture and User Feedback

### 10.1 — Building the Architecture Step by Step
- **Objectives:** assemble a production AI system from a simple call to a full pipeline.
- **Key concepts:** enhancing context (RAG/tools); guardrails (input/output safety); model router and gateway; caching for latency/cost; adding agent patterns.

### 10.2 — Monitoring, Observability, and Orchestration
- **Objectives:** keep a deployed AI system healthy.
- **Key concepts:** what to monitor (quality, cost, latency, drift); observability; pipeline orchestration.

### 10.3 — User Feedback
- **Objectives:** turn real usage into a data flywheel.
- **Key concepts:** extracting conversational (implicit) feedback; explicit feedback design; limitations and biases of feedback.

---

## Suggested learning paths

- **Full course (default):** 1.1 → 10.3 in order.
- **"I just want to build apps" fast track:** 1.1, 1.4, 2.4, 4.1, 5.1–5.3, 6.1–6.4, 10.1.
- **"The science" track:** 2.1–2.5, 3.1–3.5, 7.1–7.5, 8.1–8.3, 9.1–9.3.
- **"Evaluation deep dive":** 3.1–3.5, 4.1–4.3.

If the learner has a goal (e.g. "I'm a backend dev building a RAG chatbot"), recommend the
fast track but let them choose.
