# LLMOps Learning Journey

A 4-week, first-principles path into **production LLMOps** (serving, scaling, monitoring, cost, evals, CI/CD), plus the 3 best courses to support it.

- **Learner profile:** comfortable coding in Python
- **Goal:** production ops & deployment (full lifecycle)
- **Local lab:** Mac Mini M2 Pro, 32 GB unified memory, 16-core GPU
- **Time budget:** 4 weeks × 2–4 hrs/week (~8–16 hrs total)

---

## The mental model — what "LLMOps" actually is

An LLM in production is just **a stateful, memory-bound function server with probabilistic outputs**. Everything falls out of that sentence:

- *memory-bound* → serving, quantization, batching, KV cache (Weeks 1–2)
- *probabilistic* → you can't unit-test it, you must **evaluate** it (Week 3)
- *server* → deploy, monitor, scale, control cost (Week 4)

We build the stack bottom-up in exactly that order. Each week ≈ 1 hr concepts + 1–3 hrs hands-on, and each ends in a concrete artifact you keep.

---

## Week 1 — What inference *is*, and the metrics that govern everything

**Goal:** Understand a forward pass well enough that serving decisions stop being magic.

**Concepts (~1 hr):**
- Tokenization → autoregressive decoding (prefill vs decode phases)
- Why memory ≈ params × bytes-per-param, and what the **KV cache** costs as context grows
- **Quantization** (FP16 → Q8 → Q4; GGUF/AWQ/GPTQ) — the core latency/quality/memory lever
- The four metrics you'll live by: **TTFT** (time-to-first-token), **ITL/TPOT** (inter-token latency), **throughput** (tokens/s and req/s), **context window**

**Lab (~2 hr) on your Mac:**
1. `brew install ollama`, then `ollama run qwen2.5:7b`
2. Hit its OpenAI-compatible API (`localhost:11434/v1`) from Python using the `openai` SDK
3. Write a script that measures TTFT and tokens/sec; compare the same model at Q4 vs Q8 and watch memory (Activity Monitor) + speed trade off

**Deliverable:** `benchmark.py` that prints TTFT, tok/s, and peak RAM for a given model+quant.

---

## Week 2 — Serving infrastructure: batching, concurrency, the throughput/latency curve

**Goal:** Understand *why* production uses vLLM/TGI, not a laptop app.

**Concepts (~1 hr):**
- **Continuous (in-flight) batching** and **PagedAttention** — how one GPU serves many users at once
- The throughput ↔ latency tradeoff; why single-request speed ≠ production performance
- The **OpenAI-compatible API** as the de-facto interface standard

**Lab (~2–3 hr):**
- Locally: run `llama-server` (from llama.cpp) and fire **concurrent** requests — plot how p95 latency degrades as concurrency rises. This teaches batching viscerally.
- Cloud reality check: vLLM needs an NVIDIA GPU, so rent one for ~$1 on **Modal** or **RunPod**, serve a model with vLLM, and re-run your load test. Note the difference.

**Deliverable:** `loadtest.py` producing a latency-vs-concurrency curve for local vs cloud serving.

---

## Week 3 — Evaluation & observability (what separates ops from demos)

**Goal:** You cannot operate what you cannot measure. Build the measurement layer.

**Concepts (~1 hr):**
- Offline evals: golden datasets, **LLM-as-judge**, and its pitfalls
- Regression testing & prompt versioning (treat prompts like code)
- Tracing/observability: spans, logging every prompt/response/token-count

**Lab (~2 hr):**
- Use **promptfoo** to build an eval suite over a task (e.g., extraction or classification), scored automatically, wired so a prompt change that regresses quality *fails the run*
- Add tracing with **Langfuse** (open-source, self-host via Docker) — see latency, cost, and traces per request

**Deliverable:** an eval suite + a Langfuse dashboard showing traced, scored requests.

---

## Week 4 — Production lifecycle: deploy, monitor, cost, CI/CD

**Goal:** Ship one real service with a feedback loop.

**Concepts (~1 hr):**
- Containerizing a serving stack; autoscaling & scale-to-zero economics
- Prod monitoring: p50/p95/p99 latency, **cost per request**, error/fallback rates, drift
- Safety & reliability: rate limiting, timeouts, fallback models, CI/CD for prompts+evals

**Capstone lab (~2–3 hr):**
- Dockerize a small FastAPI gateway in front of your model (validation, logging, rate limit)
- Deploy it to **Modal** (or RunPod/Replicate) with scale-to-zero
- Wire Week 3's evals into a GitHub Action so every change is auto-evaluated before deploy

**Deliverable:** a deployed, monitored inference endpoint with an automated eval gate — a portfolio-grade LLMOps project.

---

## How to not overwhelm yourself

- **One deliverable per week beats reading five blog posts.** Short on time? Cut concepts, keep the lab.
- Reuse the same model (**Qwen2.5 7B**) across all 4 weeks so you isolate *ops* variables, not model variables.
- It compounds: Week 4's service is literally Weeks 1–3 stacked together.

---

## The 3 courses

Chosen to complement the plan (theory + hands-on, production/deployment focus). Together they cover the whole stack; none overlaps wastefully.

### 1. Serving internals (inference / first-principles layer) → *free, Australia-available*
Best for **Weeks 1–2**. This is the *systems* layer — memory-bound serving, KV cache, throughput-vs-latency, batching.

> **Note (Australia):** NVIDIA's **paid** self-paced DLI courses can't be *purchased* from Australia (billing/region restriction — free courses are enrollable worldwide). So the paid NVIDIA options are swapped below for free, un-restricted material that covers the same ground.

- **NVIDIA DLI — free courses only:** *"Introduction to NVIDIA NIM Microservices"* (~2 hrs, free, worldwide) — filter the [DLI catalog](https://www.nvidia.com/en-us/training/self-paced-courses/) for free courses
- **vLLM docs + the PagedAttention paper** (free) — the actual production-standard serving stack: <https://docs.vllm.ai/>
- **Hugging Face free LLM course** (free, worldwide) — solid on inference & deployment: <https://huggingface.co/learn>
- **Your own Week 1–2 labs** (Ollama benchmarking + `llama-server` load testing) teach TTFT/throughput/batching directly on your Mac — arguably the best way to internalize these.

### 2. DeepLearning.AI — *LLMOps* + *Automated Testing for LLMOps* → *free, focused hands-on*
Best for **Week 3** (evals, testing, pipelines). Short (~1–2 hrs each), notebook-based, practitioner-taught. Free during platform beta.
- Links: <https://www.deeplearning.ai/short-courses/llmops/> · <https://www.deeplearning.ai/short-courses/automated-testing-llmops>

### 3. Duke University — *LLMOps Specialization* (Coursera) → *comprehensive, deployment-heavy*
Best for the **full arc + capstone**. 6 courses, 20+ hands-on projects deploying LLMs on AWS, Azure, Databricks, and locally. It's large (~181 hrs full) — **cherry-pick** *Operationalizing LLMs on Azure* and *Open Source LLMOps Solutions*. Paid (Coursera Plus; financial aid available, no free audit).
- Link: <https://www.coursera.org/specializations/large-language-model-operations>

### Course → week mapping
| Week | Theme | Course to lean on |
|---|---|---|
| 1–2 | Inference & serving internals | Free: NVIDIA NIM course + vLLM/HF docs + your own labs |
| 3 | Evals, testing, observability | DeepLearning.AI (free) |
| 4 | Deploy, monitor, cloud lifecycle | Duke (Coursera, cherry-picked) |

**On Google Gen AI courses:** left off the top 3 on purpose — Google Cloud Skills Boost's Gen AI path is free and good for *concepts*, but intro-level and GCP-product-flavored, lighter on vendor-neutral production-ops depth. Worth a free skim, not a top-3 slot.

**Tight-on-time sequencing:** start with the **free** DeepLearning.AI courses → cover serving theory with **free vLLM/HF material + your own labs** (NVIDIA's paid courses aren't purchasable from Australia) → only pay for **Duke** if you want the structured cloud-deployment capstone.
