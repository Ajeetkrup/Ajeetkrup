<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Ajeet Kumar Upadhyay — AI Engineer" src="assets/hero-dark.svg" width="100%">
</picture>

<br/><br/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ajeet--kumar--upadhyay-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ajeet-kumar-upadhyay)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Ajeet--001-FFD21E?style=flat-square&logo=huggingface&logoColor=111827)](https://huggingface.co/Ajeet-001)
[![X](https://img.shields.io/badge/X-@ajeetkrup401-111827?style=flat-square&logo=x&logoColor=white)](https://x.com/ajeetkrup401)
[![Email](https://img.shields.io/badge/Email-ajeetkrup429%40gmail.com-0F766E?style=flat-square&logo=gmail&logoColor=white)](mailto:ajeetkrup429@gmail.com)

</div>

---

### About

AI Engineer with **3+ years of experience** building and deploying production LLM applications, stateful agents, RAG pipelines, fine-tuned decision models, and low-latency speech systems. Proficient in **Python, FastAPI, LangGraph, LangChain, PyTorch, vector & graph databases**, and **LLM evaluation and observability**.

Available for short contract sprints on LLM cost/latency optimization, routing, and agent reliability ([ajeetkrup429@gmail.com](mailto:ajeetkrup429@gmail.com)).

---

### Shipped Models & Systems — Measured Benchmarks

| Project | Domain | Architecture & Stack | Verified Result | Links |
| :--- | :--- | :--- | :--- | :--- |
| **[Spasht (स्पष्ट)](https://github.com/Ajeetkrup/Spasht)** | Offline Hindi & Hinglish TTS | `6.12M` FastSpeech2 + `25.8k` Cepstral DSP head · ONNX · NVDA 2026.1+ | **27.5×–37.4×** 1-thread CPU · **23.9 MiB** · **1.82%** multi-word CER · **+14.17 dB** HNR | [Repo](https://github.com/Ajeetkrup/Spasht) · [Weights & Audio](https://huggingface.co/Ajeet-001/Spasht) |
| **[Nischay-1](https://huggingface.co/Ajeet-001/nischay-1)** | Multimodal Decision Model | `Gemma-4 E4B-IT` · PyTorch · LoRA · WiSE-FT · Single forward pass | **#27 / 346 (top 8%)** Jev Index 0.4 Text (**45.78**, **43.9 ms** median) · **48.52** Vision (+6.46) | [Weights](https://huggingface.co/Ajeet-001/nischay-1) · [Leaderboard](https://huggingface.co/spaces/multimodalart/jev-decision-index) |
| **[GemmaRouter](https://github.com/Ajeetkrup/gemmarouter)** | Tool & Intent Router | `11.6M` Set Transformer on `EmbeddingGemma 2` · ONNX INT8 · GGUF · MCP | **0.00%** order-flip · **90.35%** seen / **85.44%** unseen · **0.9163** AUROC · **1.6 ms** GPU | [Repo](https://github.com/Ajeetkrup/gemmarouter) · [Weights](https://huggingface.co/Ajeet-001/embeddinggemma2-decision-router) |
| **[PursuitGuard](https://github.com/Ajeetkrup/pursuitguard)** | AEC Bid Go/No-Go Agent | Stateful LangGraph · Read-only per-tenant MCP · SQLite FTS5 · Langfuse | **−72.4%** input tokens (`7,040 → 1,940`) · **100%** offline evals (`14/14` vs `28.6%` v1) · `12/14` live | [Repo](https://github.com/Ajeetkrup/pursuitguard) |
| **[Documind](https://github.com/Ajeetkrup/Documind)** | Legal Contract Graph RAG | FastAPI · LangGraph · Qdrant + Memgraph · Docling · RAGAS · Phoenix | Multi-hop contract dependency & superseding-clause tracing · Live SSE reasoning stream | [Repo](https://github.com/Ajeetkrup/Documind) |

---

### Featured Release — Offline Speech AI

#### [Spasht (स्पष्ट) — Tiny 6.12M Offline Hindi & Hinglish Screen-Reader Voice](https://github.com/Ajeetkrup/Spasht)

<a href="https://github.com/Ajeetkrup/Spasht">
  <img src="https://raw.githubusercontent.com/Ajeetkrup/Spasht/main/docs/assets/spasht-banner.jpg" alt="Spasht — Offline Hindi Screen-Reader Voice" width="100%" />
</a>

- **No Heavy Neural Vocoder:** Pairs a compact non-autoregressive phoneme-to-frame transformer with a **25,862-parameter cepstral source-filter DSP head** (`24 kHz` mono, `10 ms` hop), exporting to a **23.90 MiB** FP32 ONNX graph (45 standard ops, zero cloud calls).
- **Screen-Reader Speed & Precision:** Runs **27.5×–37.4× faster than real time** on a single CPU thread (`13.8 ms` for isolated character `क`, `56.2 ms` for a 2.1 s UI phrase), with dedicated `"char"` vs `"utterance"` modes and consonant-protected rate scaling up to `6.0×` via Sonic.
- **Verified Quality (612-clip val set):** **1.817%** multi-word CER (`1.774%` ground truth), **+14.17 dB** voiced `1–4 kHz` HNR after fixing GAN harmonic alignment, and **0.9826** WavLM speaker seam between studio Rasa and cloned IndicF5 UI audio.
- **Ships Everywhere:** Single TypeScript/JS frontend (`hindi_frontend.js`) powers both the offline browser demo (**ONNX Runtime Web**) and a self-contained **64-bit NVDA 2026.1+ add-on** ([`spasht-0.1.0.nvda-addon`](https://huggingface.co/Ajeet-001/Spasht/resolve/main/spasht-0.1.0.nvda-addon), `48.72 MiB`).
- **Audio Samples (CPU ONNX):** [Hindi News (1.0×)](https://huggingface.co/Ajeet-001/Spasht/resolve/main/samples/01_hindi_weather_news.wav) · [Hinglish UPI & OTP (1.0×)](https://huggingface.co/Ajeet-001/Spasht/resolve/main/samples/07_hinglish_upi_otp.wav) · [Fast Screen-Reader Mode (2.0×)](https://huggingface.co/Ajeet-001/Spasht/resolve/main/samples/09_hindi_fast_2x.wav) · [Full Model Card](https://huggingface.co/Ajeet-001/Spasht)

---

### Open-Weight Models & Fast Inference

<table>
<tr>
<td width="50%" valign="top">

#### [Nischay-1 — Multimodal Decision Model (Gemma-4 E4B)](https://huggingface.co/Ajeet-001/nischay-1)
`PyTorch` · `LoRA` · `WiSE-FT` · `Safetensors`

- Fine-tuned **Gemma-4 E4B-IT** into a decision model answering binary, multiple-choice, and ordinal questions from text or 1–4 images in a **single forward pass** — no autoregressive decoding or output parsing.
- Ranked **#27 of 346 models (top 8%)** on the [Jev Decision Index 0.4 Text Leaderboard](https://huggingface.co/spaces/multimodalart/jev-decision-index) (**45.78** score, 100% coverage) with the **lowest median latency in its tier (43.9 ms)**.
- Scored **48.52** on Vision (**+6.46** above the same-base model).

[Model Card](https://huggingface.co/Ajeet-001/nischay-1) · [Text Evals](https://huggingface.co/datasets/Ajeet-001/nischay-1-text-decision-index-results) · [Vision Evals](https://huggingface.co/datasets/Ajeet-001/nischay-1-vision-decision-index-results)

</td>
<td width="50%" valign="top">

#### [GemmaRouter — Order-Invariant Tool & Intent Router](https://github.com/Ajeetkrup/gemmarouter)
`PyTorch` · `EmbeddingGemma 2` · `Set Transformer` · `ONNX` · `GGUF` · `MCP`

- **11.6M-parameter Set Transformer** head over frozen `EmbeddingGemma 2` with **0.00% option-order flip rate**, reaching **90.35%** seen and **85.44%** unseen tool accuracy.
- **6-feature Null Gate** delivers calibrated *"none of the above"* abstention (**AUROC 0.9163** vs. `0.7793` baseline) and ambiguous-twin clarification.
- Cached option embeddings hit **~1.6 ms GPU / 7–12 ms CPU**; includes `@router.tool` **MCP circuit-breaker**, CLI, playground, and quantized **ONNX INT8 (272 MB)** & **GGUF Q8_0 (319 MB)** builds.

[GitHub SDK](https://github.com/Ajeetkrup/gemmarouter) · [Hugging Face Weights](https://huggingface.co/Ajeet-001/embeddinggemma2-decision-router)

</td>
</tr>
</table>

---

### Agentic Systems & Graph RAG

<table>
<tr>
<td width="50%" valign="top">

#### [PursuitGuard — AEC Bid Go/No-Go Agent](https://github.com/Ajeetkrup/pursuitguard)
`Python` · `FastAPI` · `LangGraph` · `MCP` · `SQLite FTS5` · `Gemini` · `Langfuse`

<a href="https://github.com/Ajeetkrup/pursuitguard">
  <img src="https://raw.githubusercontent.com/Ajeetkrup/pursuitguard/main/docs/ui-preview.png" alt="PursuitGuard Qualification Desk" width="100%" />
</a>

- Stateful LangGraph agent scoring AEC bid opportunities over a **read-only per-tenant MCP server** (`crm.db?mode=ro`) with SQLite FTS5/BM25 search to prevent cross-tenant leaks and numeric retrieval errors.
- **Zero-LLM HITL checkpoints** flag stale CRM data (`>7d`), conflicting metrics, and duplicates; deterministic scorecard invariants block `GO` whenever mandatory criteria fail.
- Context pruning cut 4-turn input tokens by **72.4%** (`7,040 → 1,940`) and lifted offline evals from **28.6% → 100% (`14/14`)** (`12/14` live Gemini).

</td>
<td width="50%" valign="top">

#### [Documind — Legal Contract Graph RAG](https://github.com/Ajeetkrup/Documind)
`Python` · `FastAPI` · `LangGraph` · `Qdrant` · `Memgraph` · `Docling` · `RAGAS` · `Phoenix` · `React`

<a href="https://github.com/Ajeetkrup/Documind">
  <img src="https://raw.githubusercontent.com/Ajeetkrup/Documind/main/docs/Legal%20Intelligence%20%E2%80%93%20Query.jpg" alt="Documind Legal Graph RAG UI" width="100%" />
</a>

- Hybrid **Qdrant** semantic search + **Memgraph** knowledge-graph traversal tracing cross-contract dependencies and superseding obligations, with structural PDF/DOCX parsing via **Docling**.
- Self-correcting **LangGraph** agent (routing, relevance grading, query rewriting) streaming live reasoning steps over **SSE**.
- Background **RAGAS** quality evaluation and **Arize Phoenix / OpenTelemetry** execution tracing without blocking user latency.

</td>
</tr>
</table>

---

### Production Experience

#### **AI Engineer** · **Febi.ai** `July 2026 – November 2026 · India`
- Redesigned multi-page invoice extraction into a single-pass **Gemini (Vertex AI)** workflow with page-level fallback and structured outputs, reducing LLM costs and API calls by **60%**.
- Improved field-extraction completeness by combining **QR code parsing** (invoice number, GSTIN, IRN), **RapidOCR**, and vendor-based **MongoDB** prefill.
- Built a multi-tenant invoice-processing pipeline (**FastAPI, Redis, message queue, Kubernetes**) that ingests client invoices, runs extraction jobs, and returns verified results to each client's dedicated server.

#### **Software Engineer (AI)** · **InnovationM** `March 2024 – May 2026 · Noida, Uttar Pradesh`
- Developed a multi-source supplier research agent generating analyst-ready supplier profiles, cutting manual research effort by **85%**.
- Built an HR assistant using **LangChain, LangGraph, Deepgram STT**, and structured JSON outputs, cutting query resolution time by **40%** across **200+ daily requests**, paired with a **Neo4j Graph RAG** pipeline over the company HR manual.
- Built **FastAPI + WebSocket** services for a real-time AI interview platform, reducing latency by **40%** while supporting **150+ daily live sessions**.
- Set up LLM tracing and quality monitoring (**OpenTelemetry, Arize Phoenix, New Relic**) and CI/CD (**Bitbucket Pipelines, SonarQube, Docker**).

#### **Full Stack Developer** · **Klimb.io** `May 2023 – March 2024 · Remote`
- Implemented a distributed **Redis** caching layer for a B2B recruitment platform, cutting cached API response time from **~800 ms to 250 ms (~69% faster)**.
- Scaled backend services for **500+ concurrent connections** at **99.9% availability** during 3× traffic spikes.
- Built analytics event pipelines (**10,000+ daily events**) with virtualized UI rendering and optimized **PostgreSQL** models for reporting and audit trails.

---

### Technical Stack

| Category | Technologies |
| :--- | :--- |
| **Generative AI & LLMs** | LLM Applications, RAG, Graph RAG, AI Agents, Prompt Engineering, Fine-Tuning (LoRA, QLoRA, WiSE-FT), Structured Outputs, Tool Calling, MCP, Human-in-the-Loop Workflows |
| **Frameworks, Models & Speech** | LangGraph, LangChain, LlamaIndex, PyTorch, ONNX Runtime, GGUF, Gemini (Vertex AI), OpenAI, Anthropic, LLaMA, Qwen, Groq, FastSpeech2 / Cepstral DDSP |
| **Data & Retrieval** | Qdrant, FAISS, Pinecone, ChromaDB, Neo4j, Memgraph, PostgreSQL, MongoDB, SQLite (FTS5 / BM25), Redis |
| **Evaluation & Monitoring** | Langfuse, RAGAS, DeepEval, Arize Phoenix, OpenTelemetry, MLflow |
| **Backend, DevOps & Frontend** | Python, FastAPI, REST APIs, WebSockets, Server-Sent Events (SSE), Docker, Kubernetes, AWS, CI/CD, Bitbucket Pipelines, SonarQube, Git, React, Next.js, TypeScript |

---

### Education & Certifications

- **B.Tech, Computer Science & Engineering** — I.K. Gujral Punjab Technical University *(2019–2023 · CGPA: **8.67 / 10.0**)*
- **IBM RAG & Agentic AI Professional Certificate** — Coursera *(Nov 2025)* · [Verify Credential](https://www.coursera.org/account/accomplishments/specialization/HKNP7HJXI88M)
- **IBM Generative AI Professional Certificate** — Coursera *(Oct 2025)* · [Verify Credential](https://www.coursera.org/account/accomplishments/specialization/XEAK059BC73J)

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/footer-light.svg">
  <img alt="State machines over chains. Benchmarks over vibes. Traces over guesses." src="assets/footer-dark.svg" width="100%">
</picture>

</div>