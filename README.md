<div align="center">

<img src="assets/rodin-le-penseur-banner.jpg" alt="Rodin's The Thinker between clipped yews in the garden of the Musée Rodin, Paris" width="100%" />

# Anton Chernov

### I build AI companies from zero, and I'm the person teams call when the technology is unclear.

Production AI since Amazon's deep learning days · CTO who tripled a consumer business and exited · Co-founder of an AI research lab with open code, data and papers

[![Website](https://img.shields.io/badge/Website-chernov.io-1f2937?style=flat-square&logo=googlechrome&logoColor=white)](https://chernov.io) [![LinkedIn](https://img.shields.io/badge/LinkedIn-antonchernov-0a66c2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/antonchernov) [![Aenima Labs](https://img.shields.io/badge/Lab-aenimalabs.com-456564?style=flat-square&logo=github&logoColor=white)](https://aenimalabs.com) [![Location](https://img.shields.io/badge/Based_in-Lisbon-c9956b?style=flat-square&logo=googlemaps&logoColor=white)](#)

</div>

## About Me

- **Twenty-two years** from first line of code to CTO. C++ games and maps at Nokia and HERE, deep learning at Amazon, ML platforms at Sony, then the business side.
- **Partner & CTO at Hugly** (2024–2026): co-owned the P&L of a 5M-user consumer platform and took recurring revenue from **US$150K to US$530K+ a month** (US$6M+ ARR) in two years, then sold my stake.
- **Amazon's AI expertise centre** (2016–2020): led deep learning framework and ML infrastructure work, and cut CI/CD costs from **US$600K to US$150K a month** while scaling to hundreds of daily jobs.
- **Co-founder of [Aenima Labs](https://aenimalabs.com)**, an AI research lab that began as my INSEAD Global Executive MBA'27 final project. We research agent memory, agent evaluation and persona stability, and publish every experiment with its code, data and paper in [**Science**](https://github.com/aenima-labs/science). The testing framework behind it, [Circumstances](https://github.com/aenima-labs/circumstances), is open source. The lab's first product is Kodama, a consented way to preserve how a person thinks.
- Since 2020 I run **Chernov Consulting**: AI platform builds and technology turnarounds for Sony, Verisk Maplecroft and Silicon Valley startups, every client through referrals.

## Current Work

| Research & Open Source | Building |
| :--- | :--- |
| **[Circumstances](https://github.com/aenima-labs/circumstances)** <br><br> Open-source situational testing for whole agent systems: put an agent in a scripted situation and grade how it behaves, not just what it returns. <br><br> `Python` · `Agents` · `Evaluation` · `Apache-2.0` <br><br> [Source](https://github.com/aenima-labs/circumstances) · **[Website](https://circumstances.aenimalabs.com)** | **Kodama** <br><br> Aenima Labs' first product: a voice companion in a bonsai, built to preserve a person's knowledge and way of thinking, with consent at the centre. <br><br> `Voice` · `Agent memory` · `GDPR` · `EU AI Act` <br><br> **[aenimalabs.com](https://aenimalabs.com)** |
| **[Science](https://github.com/aenima-labs/science)** <br><br> Aenima Labs' open research: every experiment with its design, data, code, results and paper, designed before the first trial, run on local models, negative results reported in full. <br><br> · **[Stale but on Time](https://github.com/aenima-labs/science/tree/main/experiments/stale-but-on-time)**: what never-wait memory recall costs a real-time voice agent. Paper draft aimed at TMLR, every number generated from committed results. <br> · **[Search ablation](https://github.com/aenima-labs/science/tree/main/experiments/search-ablation)**: does each leg of a hybrid memory search earn its place? <br> · **[Persona steering](https://github.com/aenima-labs/science/tree/main/experiments/persona-steering)**: can persona vectors and adapters keep an agent itself while it portrays a person whose personality changes across a life? <br><br> `Python` · `Go` · `Agent memory` · `Hybrid retrieval` · `Persona vectors` · `TeX` <br><br> [Experiments, data & papers](https://github.com/aenima-labs/science) | **Chernov Consulting** <br><br> Hands-on partner for growing and portfolio companies: assessing technology organisations, directing AI platform builds, and the product decisions that move revenue. <br><br> `AI strategy` · `ML platforms` · `Due diligence` <br><br> **[chernov.io](https://chernov.io)** |

## Open Source

What I publish through Aenima Labs, and what I contribute upstream. At Amazon that was the frameworks and infrastructure that shipped deep learning to AWS customers. Now it is Google's Agent Development Kit, the framework Kodama's agent runs on.

| Project | What I did |
| :--- | :--- |
| **[Circumstances](https://github.com/aenima-labs/circumstances)** <br><sub>Author · Aenima Labs</sub> | Situational testing for whole agent systems: scripted multi-step situations, repeated seeded trials, and sealed results that can be regraded without re-running the agent. On PyPI as [`circumstances`](https://pypi.org/project/circumstances/). |
| **[Science](https://github.com/aenima-labs/science)** <br><sub>Author · Aenima Labs</sub> | Open research repository: one folder per experiment with its own lockfile, design committed before data, sealed result bundles and a paper whose numbers are generated from them. First paper draft: *Stale but on Time*, on memory recall latency in voice agents. |
| **[aenimalabs.com](https://github.com/aenima-labs/aenimalabs) · [kodama.house](https://github.com/aenima-labs/kodama-website)** <br><sub>Author · Aenima Labs</sub> | The lab's and Kodama's public websites: hand-written HTML, CSS and JS with no build step, served by GitHub Pages. |
| **[Google Agent Development Kit](https://github.com/search?q=is%3Apr+author%3Alebeg+repo%3Agoogle%2Fadk-go+repo%3Agoogle%2Fadk-python&type=pullrequests)** | **ADK Go:** [`exp/fallbackmodel`](https://github.com/google/adk-go/pull/2553), a port of adk-python's `FallbackModel`. When a model fails with a rate limit or a server error, the agent's turn moves on to the next model instead of failing. **ADK Python, in review:** [reasoning tokens counted once](https://github.com/google/adk-python/pull/8413) for OpenAI models, and [a switch to turn off Claude's reasoning summaries](https://github.com/google/adk-python/pull/8379). |
| **[Apache MXNet](https://github.com/search?q=repo%3Aapache%2Fmxnet+author%3Alebeg+is%3Amerged&type=pullrequests)** | Release work for v1.3.1, ARM and Raspberry Pi builds (armv6/7/8, OpenMP, hard-float ABI), faster Windows CI and the CI reliability work behind the cost cut. |
| **[Benchmark AI (Anubis)](https://github.com/search?q=repo%3Aawslabs%2Fbenchmark-ai+author%3Alebeg+is%3Amerged&type=pullrequests)** | Kubernetes-native benchmarking of ML workloads: metrics extraction, MLPerf samples, Grafana and Helm setup. |
| **[CMake](https://github.com/Kitware/CMake/commits?author=lebeg)** | CUDA 10 (Turing) detection in the GPU architecture selection of `FindCUDA`. |
| **[dockcross](https://github.com/search?q=repo%3Adockcross%2Fdockcross+author%3Alebeg+is%3Amerged&type=pullrequests)** | OpenMP for ARM and MIPS cross-compilers, a pinned armv7 hard-float ABI, Fortran support. |
| **[dmlc mshadow · ps-lite](https://github.com/search?q=author%3Alebeg+is%3Amerged+org%3Admlc&type=pullrequests)** | Small fixes to the tensor and parameter-server libraries under MXNet. |

**[All merged PRs](https://github.com/search?q=is%3Apr+author%3Alebeg+is%3Amerged&type=pullrequests)**

## Tech Stack

<div align="center">

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" alt="Python" title="Python" width="38" height="38" /> &nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/go/go-original-wordmark.svg" alt="Go" title="Go" width="38" height="38" /> &nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/cplusplus/cplusplus-original.svg" alt="C++" title="C++" width="38" height="38" /> &nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript" width="38" height="38" /> &nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pytorch/pytorch-original.svg" alt="PyTorch" title="PyTorch" width="38" height="38" /> &nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kubernetes/kubernetes-original.svg" alt="Kubernetes" title="Kubernetes" width="38" height="38" /> &nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" alt="Docker" title="Docker" width="38" height="38" /> &nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/googlecloud/googlecloud-original.svg" alt="Google Cloud" title="Google Cloud" width="38" height="38" /> &nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/terraform/terraform-original.svg" alt="Terraform" title="Terraform" width="38" height="38" /> &nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" width="38" height="38" />

</div>

**AI & Agents:** `LLM agents` · `Google ADK` · `Agent memory` · `RAG` · `Hybrid retrieval` · `Agent evaluation` · `Voice` · `Deep learning frameworks` · `Edge AI`

**Platforms & Infrastructure:** `Kubernetes` · `MLOps` · `CI/CD at scale` · `AWS` · `GCP` · `Cloud-agnostic ML` · `Terraform` · `Cross-compilation`

**Business:** `P&L ownership` · `Pricing` · `JTBD discovery` · `Experimentation` · `Technology due diligence` · `Hiring`

## Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lebeg/lebeg/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lebeg/lebeg/output/github-snake.svg" />
  <img src="https://raw.githubusercontent.com/lebeg/lebeg/output/github-snake.svg" alt="Animated snake eating Anton Chernov's GitHub contribution graph" width="100%" />
</picture>

<sub>Refreshed daily by GitHub Actions. Photo: <i>Le Penseur</i>, Musée Rodin, Paris.</sub>

</div>

---

<div align="center">

[chernov.io](https://chernov.io) · [LinkedIn](https://linkedin.com/in/antonchernov) · [Aenima Labs](https://aenimalabs.com)

</div>
