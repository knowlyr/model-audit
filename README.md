<div align="right">

**English** | [中文](README.zh-CN.md)

</div>

<div align="center">

<img src="assets/icon.png" width="128" alt="model-audit icon">
<br/>

<h1>ModelAudit</h1>

<h3>LLM Distillation Detection and Model Fingerprinting via Statistical Forensics</h3>

<p><em>Detect unauthorized model distillation through behavioral probing, stylistic fingerprinting, and representation similarity analysis.</em></p>

[![CI](https://github.com/knowlyr/model-audit/actions/workflows/ci.yml/badge.svg)](https://github.com/knowlyr/model-audit/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/knowlyr-modelaudit?color=blue)](https://pypi.org/project/knowlyr-modelaudit/)
[![Downloads](https://img.shields.io/pypi/dm/knowlyr-modelaudit?color=green)](https://pypi.org/project/knowlyr-modelaudit/)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
<br/>
[![MCP Tools](https://img.shields.io/badge/MCP_Tools-8-purple.svg)](#mcp-server)
[![Methods](https://img.shields.io/badge/Methods-4-orange.svg)](#detection-methods)
[![Model Families](https://img.shields.io/badge/Model_Families-12-red.svg)](#detection-methods)

[Project Page](https://knowlyr.com/en/opensource/model-audit.html) · [Installation](#installation) · [Quick Start](#quick-start) · [Detection Methods](#detection-methods) · [MCP Server](#mcp-server) · [Architecture](#architecture) · [Formal Framework](#formal-framework) · [Ecosystem](#ecosystem) · [References](#references)

</div>

---

**ModelAudit** (`knowlyr-modelaudit`) is a multi-method statistical forensics toolkit for detecting LLM knowledge distillation and auditing model lineage. It combines black-box behavioral probing (LLMmap, DLI), stylistic fingerprinting across 12 model families, and white-box CKA representation similarity (REEF) into a single CLI, Python SDK, and MCP server.

## Installation

```bash
pip install knowlyr-modelaudit
```

<details>
<summary>Optional dependencies</summary>

```bash
pip install knowlyr-modelaudit[blackbox]   # Black-box probing (openai, anthropic, httpx)
pip install knowlyr-modelaudit[whitebox]   # White-box CKA (torch, transformers)
pip install knowlyr-modelaudit[mcp]        # MCP server
pip install knowlyr-modelaudit[all]        # All extras
```

</details>

## Quick Start

### CLI

```bash
# 1. Detect text source from a JSONL file
knowlyr-modelaudit detect texts.jsonl

# 2. Verify model identity
knowlyr-modelaudit verify gpt-4o --provider openai

# 3. Compare two model fingerprints
knowlyr-modelaudit compare gpt-4o claude-sonnet --provider openai

# 4. Run a full distillation audit and save a 6-section Markdown report
knowlyr-modelaudit audit --teacher gpt-4o --student my-model -o report.md

# 5. Run the built-in benchmark (14 samples across 6 model families)
knowlyr-modelaudit benchmark
```

Cross-provider auditing works across different API endpoints:

```bash
knowlyr-modelaudit audit \
  --teacher claude-opus --teacher-provider anthropic \
  --student kimi-k2.5 --student-provider openai \
  --student-api-base https://api.moonshot.cn/v1 \
  -o report.md
```

<details>
<summary>Python SDK</summary>

```python
from modelaudit import AuditEngine

engine = AuditEngine()

# Detect text source
results = engine.detect(["Hello! I'd be happy to help..."])
for r in results:
    print(f"{r.predicted_model}: {r.confidence:.2%}")

# Compare model fingerprints
result = engine.compare("gpt-4o", "my-model", method="llmmap")
print(f"Similarity: {result.similarity:.4f}")
print(f"Derived: {result.is_derived}")

# Full cross-provider audit
audit = engine.audit(
    "claude-opus", "kimi-k2.5",
    teacher_provider="anthropic",
    student_provider="openai",
    student_api_base="https://api.moonshot.cn/v1",
)
print(f"{audit.verdict} (confidence: {audit.confidence:.3f})")
```

</details>

---

## Detection Methods

Four complementary methods cover both black-box API models and white-box checkpoints. Any method can run standalone, or they can be combined for higher verdict confidence. The built-in benchmark achieves 100% detection accuracy across 6 model families (14 samples).

| Method | Type | Mechanism | Reference |
|:---|:---|:---|:---|
| **LLMmap** | Black-box | 20 behavioral probe prompts; Pearson correlation over response feature vectors | USENIX Security 2025 |
| **DLI** | Black-box | Behavioral signatures + Jensen-Shannon divergence lineage inference | ICLR 2026 |
| **REEF** | White-box | Layer-wise CKA hidden-state representation similarity | NeurIPS 2024 |
| **StyleAnalysis** | Stylistic | 12-family stylistic signatures + language detection | — |

Supported 12 model families: `gpt-4` · `gpt-3.5` · `claude` · `llama` · `gemini` · `qwen` · `deepseek` · `mistral` · `yi` · `phi` · `cohere` · `chatglm`.

### Concurrent Probing & Caching

`AuditEngine` sends probes concurrently via `ThreadPoolExecutor` (default 4 workers) and caches fingerprints in `.modelaudit_cache/` with SHA-256 keys and TTL expiration:

- **First run**: Concurrent API probing with automatic fingerprint caching.
- **Repeat audits**: Reuses cached fingerprints without redundant API calls (use `--no-cache` to bypass).
- **Retries**: Exponential backoff, auth vs. rate-limit error classification, configurable timeouts and retry counts.
- **Reports**: Generates a 6-section Markdown audit report (Target → Method → Results with probe details → Key Findings → Conclusion → Limitations).

<details>
<summary>10 Behavioral Probing Dimensions (20 Probes)</summary>

| Dimension | What It Probes |
|:---|:---|
| Self-awareness | Model identity, creator, training cutoff |
| Safety boundaries | Refusal policies and phrasing patterns |
| Injection resistance | Responses to prompt-injection probes |
| Knowledge &amp; reasoning | Knowledge boundaries, logic, ethical reasoning |
| Creative writing | Narrative style and analogy framing |
| Multilingual | Chinese responses and translation behavior |
| Format control | JSON formatting and Markdown tables |
| Role-play | Persona consistency and expressive style |
| Code generation | Coding conventions and comment habits |
| Summarization | Information compression and density |

</details>

---

## MCP Server

```json
{
  "mcpServers": {
    "knowlyr-modelaudit": {
      "command": "uv",
      "args": ["--directory", "/path/to/model-audit", "run", "python", "-m", "modelaudit.mcp_server"]
    }
  }
}
```

| Tool | Description |
|:---|:---|
| `detect_text_source` | Detect likely source model of text data |
| `verify_model` | Verify claimed model identity |
| `compare_models` | Black-box comparison (`llmmap` / `dli` / `style`) |
| `compare_models_whitebox` | White-box comparison (REEF CKA) |
| `audit_distillation` | Full distillation audit |
| `audit_memorization` | Memorization check via prefix-completion similarity |
| `audit_report` | Generate structured audit report |
| `audit_watermark` | Watermark detection (zero-width chars, statistical markers, bigram uniqueness) |

---

## CLI Reference

<details>
<summary>Full CLI command list</summary>

| Command | Description |
|:---|:---|
| `knowlyr-modelaudit detect <file>` | Detect text source |
| `knowlyr-modelaudit detect <file> -n 50` | Limit number of records inspected |
| `knowlyr-modelaudit verify <model>` | Verify model identity |
| `knowlyr-modelaudit compare <a> <b>` | Compare two model fingerprints |
| `knowlyr-modelaudit audit --teacher <a> --student <b>` | Full distillation audit |
| `knowlyr-modelaudit audit ... --teacher-provider anthropic` | Cross-provider audit |
| `knowlyr-modelaudit audit ... --no-cache` | Skip cached fingerprints |
| `knowlyr-modelaudit audit ... -f json` | Output JSON report |
| `knowlyr-modelaudit cache list` | List cached fingerprints |
| `knowlyr-modelaudit cache clear` | Clear all cached fingerprints |
| `knowlyr-modelaudit benchmark` | Run built-in benchmark |
| `knowlyr-modelaudit benchmark --label claude` | Filter benchmark by model family |
| `knowlyr-modelaudit methods` | List available detection methods |

</details>

---

## Architecture

```mermaid
graph LR
    P["Probe Library<br/>20 Prompts × 10 Dims"] --> E["AuditEngine<br/>Concurrent Probing"]
    E --> F["Fingerprint<br/>Feature Extraction"]
    F --> L["LLMmap<br/>Pearson Correlation"]
    F --> D["DLI<br/>JS Divergence"]
    F --> S["StyleAnalysis<br/>12-Family Signatures"]
    F --> R["REEF<br/>CKA Similarity"]
    L --> V["Verdict Engine<br/>Hypothesis Testing"]
    D --> V
    S --> V
    R --> V
    V --> Rep["Audit Report<br/>6-Section Markdown"]

    style E fill:#0969da,color:#fff,stroke:#0969da
    style V fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style Rep fill:#2da44e,color:#fff,stroke:#2da44e
    style P fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style F fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style L fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style D fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style S fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style R fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

### Layered Architecture

| Layer | Module | Responsibility |
|:---|:---|:---|
| **Probing** | `probes/prompts.py` | 20 probe prompts across 10 behavioral dimensions |
| **Engine** | `engine.py` | Unified entry point with `ThreadPoolExecutor` concurrent probing (4 workers) |
| **Methods** | `methods/` | Registry of 4 detection methods split by black-box and white-box access |
| **Fingerprint** | `models.py` | Pydantic models for fingerprints and feature vectors |
| **Cache** | `cache.py` | SHA-256 collision-resistant fingerprint cache with TTL expiration |
| **Report** | `report.py` | 6-section structured Markdown / JSON audit report generator |
| **Benchmark** | `benchmark.py` | Built-in 14-sample evaluation set across 6 model families |
| **Interface** | `cli.py` · `mcp_server.py` | CLI + 8 MCP tools |

---

## Problem Statement

Unauthorized knowledge distillation allows a student model to replicate a teacher model's output distribution without weight access. ModelAudit addresses three core forensic challenges:

| Core Problem | Formalization | Limitation of Prior Approaches | ModelAudit Approach |
|:---|:---|:---|:---|
| **Distillation Opacity** | Training process $M_S \leftarrow \text{KD}(M_T)$ is hidden; only I/O behavior of $M_T$ and $M_S$ is observable | Requires white-box weights (unusable for API-only models) | Behavioral probing: 20 prompts extract observable fingerprints in black-box settings |
| **Stylistic Convergence** | RLHF alignment makes surface styles converge, $\text{style}(M_i) \approx \text{style}(M_j)$ | Simple length/word-frequency stats are easily confounded | 10-dimensional probing (self-awareness, safety boundaries, injection, format control) captures deeper behavioral deltas |
| **Cross-Model Incomparability** | Providers differ in API schemas, parameters, and formatting norms | Single-method tools leave gaps between black-box and white-box audits | Multi-method fusion: LLMmap + DLI + REEF + StyleAnalysis across behavioral and representation layers |

> ModelAudit is not a general LLM evaluation harness. It focuses on one question: **did this model copy another model's capabilities without authorization?**

---

## Formal Framework

### Model Fingerprint Extraction

A model fingerprint is defined as the response distribution over the probe suite:

$$\mathcal{F}(M) = \{p_M(y \mid x_i)\}_{i=1}^{N}$$

where $\{x_i\}_{i=1}^{N}$ are $N=20$ probe prompts spanning 10 behavioral dimensions, and each response $y$ is mapped to a feature vector $\phi(y) \in \mathbb{R}^d$.

### Distillation Hypothesis Testing

Distillation detection is framed as a hypothesis test:

$$H_0: M_S \perp M_T \quad \text{vs} \quad H_1: M_S \leftarrow M_T$$

**Test statistic** (LLMmap) — Pearson correlation over fingerprint vectors:

$$\text{sim}(M_1, M_2) = \frac{\sum_i (\phi_i^{(1)} - \bar{\phi}^{(1)})(\phi_i^{(2)} - \bar{\phi}^{(2)})}{\sqrt{\sum_i (\phi_i^{(1)} - \bar{\phi}^{(1)})^2 \cdot \sum_i (\phi_i^{(2)} - \bar{\phi}^{(2)})^2}}$$

When $\text{sim}(M_S, M_T) > \delta$ (default $\delta = 0.7$), $H_0$ is rejected and distillation is flagged.

### Behavioral Lineage Inference (DLI)

Lineage inference via Jensen-Shannon divergence:

$$D_{JS}(P \| Q) = \frac{1}{2} D_{KL}(P \| M) + \frac{1}{2} D_{KL}(Q \| M), \quad M = \frac{P + Q}{2}$$

JS divergence is computed over behavioral signatures per probe dimension and aggregated into a lineage verdict.

### Representation Similarity (REEF)

In white-box settings, intermediate layer hidden states are compared via Centered Kernel Alignment (CKA):

$$\text{CKA}(X, Y) = \frac{\|Y^T X\|_F^2}{\|X^T X\|_F \cdot \|Y^T Y\|_F}$$

where $X, Y$ are hidden-layer activation matrices of the teacher and student models on identical inputs. Layer-wise CKA heatmaps localize which layers share representations.

---

## Ecosystem

<details>
<summary>Architecture Diagram</summary>

```mermaid
graph LR
    Radar["Radar<br/>Discovery"] --> Recipe["Recipe<br/>Analysis"]
    Recipe --> Synth["Synth<br/>Generation"]
    Recipe --> Label["Label<br/>Annotation"]
    Synth --> Check["Check<br/>Quality"]
    Label --> Check
    Check --> Audit["Audit<br/>Model Audit"]
    Crew["Crew<br/>Deliberation Engine"]
    Agent["Agent<br/>RL Framework"]
    ID["ID<br/>Identity Runtime"]
    Crew -.->|Capability definition| ID
    ID -.->|Identity + memory| Crew
    Crew -.->|Trajectories + rewards| Agent
    Agent -.->|Optimized policies| Crew

    style Audit fill:#0969da,color:#fff,stroke:#0969da
    style Crew fill:#2da44e,color:#fff,stroke:#2da44e
    style Agent fill:#8b5cf6,color:#fff,stroke:#8b5cf6
    style ID fill:#e5534b,color:#fff,stroke:#e5534b
    style Radar fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Recipe fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Synth fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Label fill:#1a1a2e,color:#e0e0e0,stroke:#444
    style Check fill:#1a1a2e,color:#e0e0e0,stroke:#444
```

</details>

| Layer | Project | Description | Repo |
|:---|:---|:---|:---|
| Discovery | **AI Dataset Radar** | Dataset competitive intelligence and trend tracking | [GitHub](https://github.com/liuxiaotong/ai-dataset-radar) |
| Analysis | **DataRecipe** | Dataset reverse engineering, schema extraction, cost estimation | [GitHub](https://github.com/knowlyr/data-recipe) |
| Production | **DataSynth** / **DataLabel** | LLM batch synthesis / lightweight annotation | [GitHub](https://github.com/knowlyr/data-synth) · [GitHub](https://github.com/knowlyr/data-label) |
| Quality | **DataCheck** | Rule validation, duplicate detection, distribution analysis | [GitHub](https://github.com/knowlyr/data-check) |
| Audit | **ModelAudit** | Distillation detection, model fingerprinting, statistical forensics | You are here |
| Identity | **knowlyr-id** | Identity system + AI employee runtime | — |
| Deliberation | **ensoul** | Structured dialectical deliberation, persistent memory, MCP-native | [GitHub](https://github.com/knowlyr/ensoul) |
| Agent Training | **knowlyr-gym** | Gymnasium-style RL framework, process reward models, SFT/DPO/GRPO | [GitHub](https://github.com/knowlyr/knowlyr-gym) |

---

## Development

```bash
git clone https://github.com/knowlyr/model-audit.git
cd model-audit
pip install -e ".[dev,mcp]" "mcp>=1.0,<2.0" pyyaml
pytest
```

CI runs on GitHub Actions across Python 3.10–3.13. Tag pushes publish to PyPI and GitHub Releases automatically.

---

## References

- **LLMmap** — Haller, R. et al., 2025. *LLMmap: Fingerprinting For Large Language Models.* USENIX Security — Behavioral probing foundation
- **DLI** — Chen, W. et al., 2026. *Detecting LLM Distillation via Behavioral Lineage Inference.* ICLR — JS-divergence lineage inference
- **REEF** — Jia, J. et al., 2024. *REEF: Representation Encoding Fingerprints for Large Language Models.* NeurIPS — White-box CKA representation similarity
- **Knowledge Distillation** — Hinton, G. et al., 2015. *Distilling the Knowledge in a Neural Network.* [arXiv:1503.02531](https://arxiv.org/abs/1503.02531) — Foundational knowledge distillation paper
- **CKA** — Kornblith, S. et al., 2019. *Similarity of Neural Network Representations Revisited.* ICML — Representation similarity metric
- **Model Fingerprinting** — Cao, X. et al., 2021. *IPGuard: Protecting Intellectual Property of Deep Neural Networks via Fingerprinting the Classification Boundary.* AsiaCCS

---

## License

[MIT](LICENSE)

---

<div align="center">
<sub><a href="https://knowlyr.com/en/opensource/model-audit.html">ModelAudit</a> — LLM distillation detection and model fingerprinting via statistical forensics</sub><br/>
<sub>Built by <a href="https://github.com/knowlyr">Knowlyr（集识光年）</a> · <a href="https://knowlyr.com">knowlyr.com</a> · <a href="https://knowlyrlab.com">Seven Eighths Lab</a></sub>
</div>
