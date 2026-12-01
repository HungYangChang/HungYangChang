<h1 align="center">Hung-Yang (James) Chang</h1>

<p align="center">
  <strong>Senior AI Software Developer | LLM Infrastructure & ML Systems</strong><br/>
  Montreal, Canada
</p>

<p align="center">
  <a href="https://hungyangchang.github.io/">Website</a> ·
  <a href="https://james-portfolio-psi.vercel.app/">Portfolio</a> ·
  <a href="https://www.linkedin.com/in/hungyang">LinkedIn</a> ·
  <a href="https://scholar.google.com/citations?hl=en&user=TXVBQjYAAAAJ&view_op=list_works">Google Scholar</a> ·
  <a href="mailto:hychangee@gmail.com">Email</a>
</p>

---

Senior AI Software Developer with 5+ years of combined industry and applied ML research experience across LLM infrastructure, distributed systems, and inference optimization. I build production AI orchestration services handling 1 million+ monthly commands, with hands-on work in GPU fine-tuning, model evaluation, intelligent routing, quantization, and cloud observability. Published researcher in efficient AI inference and neural architecture search.

## Impact Highlights

- **1M+ monthly commands** — LLM function-calling orchestration for production automotive assistants across major OEM platforms
- **94% tool-call exact match** — LoRA fine-tuning and evaluation workflows on multi-node SLURM clusters with NVIDIA H200 GPUs
- **99.5% routing accuracy** — Two-stage, class-aware tool routing that narrows an 80-function catalog to 1–9 candidates per request
- **p95 latency 1,250 ms → 198.5 ms** — Hardware-aware INT8 classifier deployment with only a 0.4-point accuracy decrease
- **99.9% service uptime** — Asynchronous gRPC multi-agent microservices platform built on the A2A protocol
- **95%+ code coverage** — CI/CD quality gates with Pytest and ReportPortal
- **9× inference throughput** — Edge BERT inference via neural architecture search + pipeline parallelism (1.3% accuracy loss)

## Experience

### Cerence AI — Senior AI Software Developer, Media Domain Owner
_Cloud Platform Innovations · Montreal, Canada · Aug. 2023 – Present_

- Architected and shipped LLM function-calling orchestration for [production automotive assistants](https://www.cerence.com/platforms/cerence-xui), serving **1 million+** monthly media commands across major OEM platforms.
- Built LoRA fine-tuning and evaluation workflows on multi-node SLURM clusters with NVIDIA H200 GPUs; achieved **94%** full tool-call exact match for media operations.
- Designed two-stage, class-aware tool routing with T5Gemma2 and category-specific prompts; achieved **99.5%** category accuracy in a classifier experiment and designed tool filtering to narrow an **80-function** catalog to **1–9** candidates per request.
- Benchmarked hardware-aware INT8 classifier deployment, reducing single-request p95 latency from **1,250 ms** to **198.5 ms** across CPU configurations and reaching **20.1 requests/s** at concurrency 20, with a **0.4 percentage-point** accuracy decrease.
- Developed an automated LLM benchmark covering **68 tools** and **1,387 test cases** for model comparison, argument-level accuracy, latency profiling, and migration regression testing.
- Co-led Cerence AgentLink, an asynchronous gRPC-based multi-agent microservices platform built on Google's [A2A protocol](https://github.com/a2aproject/a2a), sustaining **99.9%** production service uptime.
- Built automated CI/CD quality gates with Pytest and ReportPortal (**95%+** code coverage), and Azure/Databricks latency and performance telemetry for **3 million+** monthly commands.

### Opentensor (Bittensor) — Machine Learning Engineer, Contractor
_Open-source ML · Ontario, Canada (Remote) · Mar. 2023 – Jul. 2023_

- Fine-tuned and ensembled LLMs for decentralized text generation, achieving top-tier scores under the [Bittensor network](https://github.com/opentensor/bittensor) reward mechanism.

### McGill University — Graduate Research Assistant
_Edge Intelligence Lab · Montreal, Canada · Sep. 2020 – Feb. 2023_

- Proposed a heterogeneous edge BERT inference pipeline, achieving **49%** higher throughput and **61%** lower energy-delay product versus the best homogeneous baseline ([JSPS'22](https://link.springer.com/article/10.1007/s11265-022-01814-y)).
- Integrated neural architecture search and pipeline parallelism for BERT, achieving **9×** inference throughput with only **1.3%** accuracy loss ([EIW'22](https://eiw2022.github.io/assets/Proceedings.pdf), [GLSVLSI'23](https://dl.acm.org/doi/pdf/10.1145/3583781.3590302)).

### IBM Research — Research Intern
_Neuromorphic Devices and Architectures · San Jose, CA, USA · Oct. 2018 – Apr. 2019_

- Optimized analog AI accelerator microarchitecture, achieving **12–14 TOPS/W** energy efficiency for deep neural network training workloads ([IBM Journal of R&D'19](https://ieeexplore.ieee.org/document/8792205)).

### National Chiao Tung University — Research Assistant
_DSML Group · Hsinchu, Taiwan · Oct. 2017 – Oct. 2018_

- Built ideal-linearity neuromorphic synapses on a FinFET platform with a wide (**20×**) weight-tuning window ([Symposium on VLSI'19](https://ieeexplore.ieee.org/document/8776488)).

## Featured Projects

### Open Source

| Project | Description | Stack |
|---------|-------------|-------|
| [**A2A Samples**](https://github.com/HungYangChang/a2a-samples-james) | Agent-to-Agent protocol samples for multi-agent AI systems | Python, Jupyter |
| [**Analog HW Acceleration**](https://github.com/HungYangChang/Applying-the-Analog-Hardware-Acceleration-Kit-for-In-memory-Computing-Design) | IBM analog hardware acceleration for in-memory computing ⭐ 7 | Python, Jupyter |
| [**Super-Convergence in Analog HW**](https://github.com/HungYangChang/Exploring-Super-Convergence-in-Analog-Hardware-Acceleration-Kit-for-In-memory-Computing-Design) | Exploring super-convergence for analog in-memory computing ⭐ 5 | Python, Jupyter |
| [**DataBrick Learning**](https://github.com/HungYangChang/DataBrickLearning) | Databricks platform learning and data engineering workflows | Python |

### Personal Projects

Side projects built out of personal interest — [full portfolio](https://james-portfolio-psi.vercel.app/).

| Project | Description |
|---------|-------------|
| [**Canada Count Down**](https://canada-count-down.vercel.app/) | Timeline tracker from Permanent Residency to Canadian Citizenship |
| [**FoundIt**](https://found-it-lac.vercel.app/) | QR-based lost-and-found tracker with real-time messaging |
| [**Subscribe Manager**](https://subscribe-manager-kohl.vercel.app/#/onboarding) | Recurring expense tracker with subscription insights |
| [**Puppy Step**](https://puppy-step.vercel.app) | Companion app tracking pet growth and milestones |

## Publications & Research

- [**PipeBERT: High-throughput BERT Inference for ARM Big.LITTLE Multi-core Processors**](https://link.springer.com/article/10.1007/s11265-022-01814-y)
  _Journal of Signal Processing Systems, 2022_
  H.-Y. Chang, S. Mozafari, C. Chen, J. Clark, B. Meyer, W. Gross

- [**High-Throughput Edge Inference for BERT Models via Neural Architecture Search and Pipeline**](https://dl.acm.org/doi/pdf/10.1145/3583781.3590302)
  _ACM GLSVLSI, 2023 (Poster)_
  H.-Y. Chang, S. Mozafari, J. Clark, B. Meyer, W. Gross

- [**AI Hardware Acceleration with Analog Memory: Micro-architectures for Low Energy at High Speed**](https://ieeexplore.ieee.org/document/8792205)
  _IBM Journal of Research and Development, 2019_
  H.-Y. Chang, G.W. Burr, P. Narayanan, S. Ambrogio et al.

- [**A Novel Architecture to Build Ideal-linearity Neuromorphic Synapses on a Pure Logic FinFET Platform**](https://ieeexplore.ieee.org/document/8776488)
  _Symposium on VLSI Technology, 2019 (Oral)_
  E.R. Hsieh, H.-Y. Chang, S.S. Chung, S.S. Wong et al.

## Tech Stack

**Programming & ML:** Python · SQL · PyTorch · TensorFlow · Async Python · LoRA/PEFT · RAG · FAISS · Function Calling · Model Evaluation

**AI Infrastructure:** SLURM · Distributed GPU Training · INT8 Quantization · Model Serving · Inference Benchmarking · Azure ML

**Backend & Cloud:** gRPC · FastAPI · Flask · REST APIs · Microservices · Azure · Docker · Kubernetes · Helm · Terraform · Linux · GitLab CI/CD · GitHub Actions

**Data & Reliability:** Databricks · Spark/PySpark · Telemetry · Observability · Pytest · ReportPortal · Automated Regression Testing

**AI Coding:** Claude Code (primary, since Dec. 2025) · Codex · Cursor · Windsurf (since Dec. 2024)

## Education

- **McGill University** — MSc, Electrical & Computer Engineering ([thesis](https://escholarship.mcgill.ca/concern/theses/bg257k93x)) · GPA 4.0/4.0 · _Sep. 2020 – Feb. 2023_
- **National Tsing Hua University, Taiwan** — B.S., Electrical Engineering · GPA 3.99/4.3 (3.87/4.0) · _Sep. 2014 – Jun. 2018_

## Awards & Honors

- **Cerence Alliance Team Award**, Cerence AI, 2026 — CAD 3,000, for agentic engineering
- **Graduate Excellence Fellowship**, McGill University, 2022 — CAD 4,600, one of 10 recipients
- **Outstanding Project Award**, NTHU EECS, 2018 — top 10 of 250+ competitors

## Currently

- 🔧 Owning the media domain and scaling LLM function-calling orchestration at **Cerence AI** for automotive assistants
- 🤝 Co-leading Cerence AgentLink, a multi-agent platform built on the A2A protocol
- 🧪 Fine-tuning, routing, and quantizing models for low-latency tool calling
- 📱 Building side projects and mobile apps

## Open To

- Technical collaborations on LLM tooling and orchestration
- Speaking and writing about production AI systems

---

<p align="center">
  <a href="mailto:hychangee@gmail.com">hychangee@gmail.com</a> · Montreal, Canada
</p>
