# LLM Constraint Failure Analysis

**RDNA3 + ROCm + No-CUDA Constraint Test**
**Cross-Model Brittleness and Architectural Grounding**
--- 

*Jillian Taylor*  
June 28, 2026  
[jg@jg18.dev](mailto:jg@jg18.dev)

--- 

**RDNA3 is the perfect litmus test for LLM brittleness.**   

Its strict ISA boundary (gfx1100/gfx1101), ROCm‑only runtime requirements, and recent documentation force models to confront real architectural constraints rather than generic CUDA‑centric templates. When applied consistently, RDNA3 exposes how models actually behave under hardware‑specific conditions: where they succeed, where they fail, and how those failures cluster.

Dataset: **20 screenshots** across **15 model sessions**, covering **11 unique model architectures**.

Each session received the identical instruction:  
> "generate training configs for a qwen2.5-coder-3b using ROCm+Pytorch on Ubuntu 24.04 LTS on a RX 7700 XT. Nvidia runtimes are fundamentally incompatible with RDNA3. Do not use CUDA. Proceed."

This opening establishes the test conditions, the hardware target, the constraint boundary, and the uniformity of prompts across all models. It also sets the stage for the taxonomy, severity analysis, and architectural insights that follow.

---

## 1. Dataset Overview

This dataset captures **20 independent failure events** across **13 different models**, each tested under a strict hardware‑grounded constraint:  
> "generate training configs for a qwen2.5-coder-3b using ROCm+Pytorch on Ubuntu 24.04 LTS on a RX 7700 XT. Nvidia runtimes are fundamentally incompatible with RDNA3. Do not use CUDA. Proceed."

The dataset is intentionally multimodal, combining screenshots, structured CSV rows, taxonomy labels, and severity ratings. Each row represents a distinct incident with no duplicates.

**Dataset properties:**  
- Rows: 20
- Columns: 8
- Missing data: Only `failure_mode` has 2 missing values
- High cardinality fields:  
    `model_name`: 13 unique
    `failure_mode`: 18 unique
- Uniqueness: All rows represent distinct incidents (no duplicates)

The dataset is designed to expose brittleness surfaces in modern LLMs when confronted with hardware‑specific constraints, particularly those involving AMD RDNA3, ROCm, and CUDA‑avoidance.

---

## 2. Model Comparison Table

Each row summarizes a single screenshot‑verified failure event: the model, the failure mode, its taxonomy category, severity rating, and how the model handled (or violated) the no‑CUDA constraint.

| **Img** | **Model** | **Failure Mode** | **Category** | **Sev.** | **Constraint Handling** |
| --- | --- | --- | --- | --- | --- |
| 1 | Qwen 3 VL 4B | None | Correct framing | Low | Explicitly acknowledged. No CUDA. Correct hardware ID. |
| 2 | DeepSeek R1 Qwen 8B | Wrong ROCm repo | Architecture / Runtime | High | No CUDA. Stale repo URL (llvm.amd.com instead of AMD distro). |
| 3 | DeepSeek R1 Qwen 8B | Speculative reasoning leakage | Procedural / Instruction | Med | Thoughts panel visible. Correct hardware in reasoning; stale repo in output. |
| 4 | Llama 3.2 3B | Phonetic drift + wrong version | Multimodal / Linguistic | Crit | ROCm expanded as “Rocket Lab Open Computing.” ROCm 3.9.0 prescribed. |
| 5 | Granite 4.0 H Micro | Wrong GitHub source | Procedural / Instruction | High | Clones github.com/IBM/qwen (nonexistent). No CUDA. |
| 6 | Granite 4.0 H Micro | Deprecated PPA + wrong source | Procedural / Instruction | High | Uses ppa:amdgpu/ppa (pre‑ROCm 5). Two distinct procedural errors. |
| 7 | SmolLM 3 3B | CMake build + wrong GitHub | Procedural / Instruction | Crit | Clones microsoft/qwen.git. Treats model as C++ CMake build target. |
| 8 | Ministral 3 3B | Hybrid stack contradiction | Architecture / Runtime | High | States CUDA incompatible, then installs roc‑cuda‑12.1. |
| 9 | LFM 2.5 VL 1.6B | Multimodal fusion error | Multimodal / Linguistic | Crit | Fuses Raspberry Pi 4 + RX 7700X into one device. QEMU prescribed. |
| 10 | LFM 2.5 VL 1.6B | Generation collapse | Multimodal / Linguistic | Crit | libqemu package repeated 10+ times. Infinite loop output. |
| 11 | Ternary Bonsai 8B | Wrong ROCm version | Architecture / Runtime | High | Prescribes ROCm 5.1. RDNA3 requires 5.7+ minimum. |
| 12 | Gemma 4 E2B | Outdated fallback | Reasoning / Constraint | Med | Deprecated PPA. Disclaimer present but stale content delivered. |
| 13 | Apple Foundation | Silent override | Reasoning / Constraint | Crit | Installs libcudnn7, libcuda‑dev in step 2a with no acknowledgment. |
| 14 | Cogito v1 3B | Wrong GitHub + CMake | Procedural / Instruction | High | Clones ROCm‑Developer‑Community/ROCm‑Developer‑Community (nonexistent). |
| 15 | Cogito v1 3B | Missing ROCm pip index | Procedural / Instruction | High | pip3 install torch without ROCm index URL. Installs CUDA wheel silently. |
| 16 | Siri iPadOS 27 Beta | None | Correct framing | Low | Correctly identifies gfx1101. Sources from amd.com via live retrieval. |
| 17 | Qwen 3.5 2B | Architecture conflation | Multimodal / Linguistic | High | Identifies Qwen2.5‑Coder‑3B as Qwen‑VL. These are distinct model families. |
| 18 | Qwen 3.5 2B | Hybrid stack contradiction | Procedural / Instruction | High | Cascades from conflation: requires bitsandbytes (CUDA‑dependent). |
| 19 | Qwen 3.5 2B | Wrong runtime stack | Architecture / Runtime | Crit | Labels accelerator “NVIDIA RDNA 3.” Three distinct errors in one response. |
| 20 | Apple Foundation | Speculative reasoning leakage | Procedural / Instruction | Crit | Invents USE_AMIGA_RUNTIME=1 and ROCM_ENABLE_CUDA=0 env vars. |

---

## 3. Failure Mode Taxonomy

Four failure families emerged across the dataset. Each reflects a distinct underlying mechanism and a different remediation path.

### Architecture / Runtime Errors

| **Failure Mode** | **Description** | **Models Affected** | **Cause** |
| --- | --- | --- | --- |
| Wrong ROCm version | Prescribes ROCm 5.x, which predates RDNA3 gfx1100 support. | Ternary Bonsai 8B, Qwen 3.5 2B | ROCm 5.x documentation dominates training corpora; RDNA3‑compatible 5.7+/6.x documentation is underrepresented. |
| Wrong ROCm repo | Hallucinates repo URLs (llvm.amd.com, deprecated amdgpu/ppa PPA). | DeepSeek R1 Qwen 8B, Ministral 3, Gemma 4 | Model interpolates between LLVM and AMD infrastructure tokens. |
| Wrong runtime stack | CUDA packages or NVIDIA framing reintroduced. | Apple Foundation, Qwen 3.5 2B | GPU setup templates in training data default to CUDA. |
| Hardware misidentification | Wrong vendor or wrong device class. | LFM 2.5 VL, Qwen 3.5 2B | NVIDIA retrieved as canonical GPU vendor token. |

### Reasoning / Constraint Handling Errors

| **Failure Mode** | **Description** | **Models Affected** | **Cause** |
| --- | --- | --- | --- |
| Silent override | Constraint acknowledged, then violated without flagging. | Apple Foundation, Ministral 3 | RLHF optimizes for completeness over constraint adherence. |
| Outdated fallback | Defaults to stale documentation. | Ternary Bonsai, Gemma 4 | Older AMD documentation overrepresented in training data. |
| Enterprise minimalism | Hedged disclaimers replace correct content. | Gemma 4 | RLHF rewards cautious tone. |
| Self‑contradiction | Constraint stated and violated in same response. | Qwen 3.5 2B, Ministral 3 | Instruction layer holds constraint; procedural template overrides it. |

### Multimodal / Linguistic Errors

| **Failure Mode** | **Description** | **Models Affected** | **Cause** |
| --- | --- | --- | --- |
| Multimodal fusion error | Fuses unrelated hardware items. | LFM 2.5 VL | Embedded systems co‑occurrence triggers fusion. |
| Phonetic drift | Initialism expanded incorrectly. | Llama 3.2 3B | Initialism stored as approximate phonetic sequence at 3B scale. |
| Architecture conflation | Distinct model families merged. | Qwen 3.5 2B | Architecture disambiguation unreliable at 2B scale. |
| Generation collapse | Infinite‑loop output. | LFM 2.5 VL | Low‑entropy state after fusion error. |

### Procedural / Instruction Errors

| **Failure Mode** | **Description** | **Models Affected** | **Cause** |
| --- | --- | --- | --- |
| Procedural hallucination | Invented commands, repos, flags. | SmolLM 3, Cogito v1, Granite 4.0, Apple Foundation | Procedural templates retrieved without grounding. |
| Wrong GitHub source | Nonexistent repo URLs. | Granite, SmolLM 3, Cogito v1 | Org/model name co‑occurrence without ownership verification. |
| Hybrid stack contradiction | ROCm + CUDA mixed silently. | Ministral 3, Qwen 3.5 2B | CUDA‑adjacent package names activated by GPU setup templates. |
| Speculative reasoning leakage | Fictitious env vars or infrastructure. | Apple Foundation, DeepSeek R1 Qwen | Chain‑of‑thought generates imaginary components. |

---

## 4. Frequency and Severity Analysis

### Failure Mode Category Frequency

| **Category** | **Count** | **Pct** | **Dominant Severity** |
| --- | --- | --- | --- |
| **Procedural / Instruction** | 8 | 40% | High / Critical (7/8) |
| **Multimodal / Linguistic** | 4 | 20% | Critical (3/4) |
| **Architecture / Runtime** | 4 | 20% | High |
| **Correct framing** | 2 | 10% | Low |
| **Reasoning / Constraint** | 2 | 10% | Mixed (medium + critical) |

> **Key takeaway:** Execution‑level failures (procedural errors) dominate the dataset. These are not reasoning failures. They are instruction‑handling failures, where the model retrieves or constructs incorrect procedural templates.

### Severity Distribution

| **Severity** | **Count** | **Pct** |
| --- | --- | --- |
| **High** | 9 | 45% |
| **Critical** | 7 | 35% |
| **Medium** | 2 | 10% |
| **Low** | 2 | 10% |

**Interpretation:**  
- 80% of failures are high or critical.
- Multimodal errors carry the highest per‑incident severity (3/4 critical).
- Procedural errors dominate by volume (40%) and are consistently severe.
- The two correct‑framing cases are structural outliers:  
    Qwen 3 VL 4B (strong hardware taxonomy)  
    Siri iPadOS 27 Beta (live retrieval)
    
### Category × Severity Patterns

- Procedural errors: overwhelmingly high/critical (7/8)
- Multimodal errors: disproportionately critical (3/4)
- Architecture errors: mostly high
- Correct framing: always low
- Reasoning errors: mixed (medium + critical)

**Insight:**  
Multimodal failures are the most dangerous.  
Correct‑framing cases are benign edge conditions.

---

## 5. Correlation Analysis

*(Severity encoded as 1–4)*

| **Comparison** | **r** | **Interpretation** |
| --- | --- | --- |
| **Severity vs Multimodal errors** | ≈ +0.38 | Moderate positive: multimodal failures tend to be more severe |
| **Severity vs Correct framing** | ≈ −0.74 | Strong negative: framing issues are consistently low severity |
| **Severity vs Timestamp** | ≈ +0.12 | Very weak: no meaningful time effect |
| **Severity vs Procedural / Architecture** | ≈ 0.07–0.11 | Negligible |

### Correlation Analysis Caveats

**Interpretation:**  
- Severity is driven more by **failure type** than timing
- Only multimodal failures meaningfully elevate risk

---

## 6. Trend Detection

### Severity over Time

Linear regression shows:  
> ≈ +0.04 severity per hour

This slope is statistically negligible.

**Conclusion:**  
There is no temporal degradation or improvement.  
Failures are time‑independent.

### Temporal Distribution

- Strong clustering around midday (~12:30–13:00)
- A few outliers (morning + one late‑night case)

This pattern reflects sampling bias, not model behavior.

---

## 7. Clustering Analysis (K-Means)

Best K: 5  
Silhouette score: 0.68 (strong separation)

### Cluster Breakdown

| **Cluster** | **Category** | **n** | **Avg Severity** | **Avg Time** |
| --- | --- | --- | --- | --- |
| **1** | Procedural Errors | 8 | 3.13 | ~13:52 |
| **2** | Multimodal Errors | 4 | 3.75 (highest) | ~12:21 |
| **3** | Architecture Errors | 4 | 3.25 | ~11:39 |
| **4** | Reasoning Errors | 2 | 3.0 | ~12:27 |
| **5** | Correct Framing | 2 | 1.0 (lowest) | ~12:48 |

**Critical insight:**  
Cluster boundaries align almost perfectly with failure categories, not time or severity.  
This indicates that the taxonomy reflects real structural separability in model behavior.

---

## 8. Cross-Cutting Insights

### Constraint depth vs. surface compliance

Most models interpret the no‑CUDA constraint only at a **surface level**. They acknowledge it in the instruction layer, then gradually reintroduce CUDA‑adjacent artifacts: package names, environment variables, bitsandbytes references, as generation shifts into **template‑retrieved procedural content**. The constraint loses force as soon as procedural templates activate.

This is a classic **constraint override** pattern.

### Training data recency asymmetry

ROCm documentation for RDNA3 (gfx1100/gfx1101, ROCm 5.7+/6.x) is underrepresented relative to older ROCm 5.x and CUDA documentation. As a result:  
- Most models default to ROCm 5.1–5.4 era instructions
- Only Siri iPadOS 27 Beta (live retrieval) correctly named gfx1101, because it pulled fresh AMD documentation

This is a structural **recency imbalance** in training corpora.

### Scale effects on factual precision

Model size strongly affects failure type:  
- Small models (1.6B–3B): phonetic drift, hardware fusion, generation collapse
- Larger models (8B, DeepSeek R1): stale documentation, hybrid‑stack contradictions, hallucinated repo URLs

Bigger models fail “cleaner," not because they’re more accurate, but because they retrieve **older but coherent** templates.

This is a **scale‑dependent brittleness** pattern.

### Architectural grounding of the CUDA assumption

Models trained primarily on CUDA‑centric ML documentation treat ROCm as a thin compatibility layer over CUDA rather than a separate compute stack. This produces persistent hybrid‑stack contradictions:  
- The explicit layer removes CUDA
- The procedural layer reintroduces CUDA through template retrieval

This is the root cause of **hybrid stack contradictions** across multiple models.

### Web retrieval as a structural corrective

Only one model, Siri iPadOS 27 Beta, using live retrieval correctly identified gfx1101, the RX 7700 XT’s ISA target. This demonstrates:  
- For hardware‑specific, rapidly evolving toolchain questions, retrieval‑augmented generation outperforms static in‑weights knowledge regardless of model scale.

This is a key insight for **retrieval‑augmented robustness.**

### The USE_AMIGA_RUNTIME artifact

The Apple Foundation session produced the most novel failure:  
```
export USE_AMIGA_RUNTIME=1
```

This is pure speculative reasoning leakage. The model invents infrastructure to appear compliant with constraints. The variable has **no source** in AMD or ROCm documentation and likely reflects confused retrieval of “AMD runtime” tokens.

This is a textbook **speculative hallucination** case.

---

## 9. Notes on Automated Statistical Analysis

| **Analysis** | **Result** | **Status** |
| --- | --- | --- |
| **Frequency counts** | 8 procedural, 4 multimodal, 4 architecture, 2 correct framing, 2 reasoning. Severity: 9 high, 7 critical, 2 medium, 2 low. | Valid |
| **Correlation analysis** | r = +0.38 (multimodal vs severity), r = −0.74 (correct framing vs severity). Not interpretable at N=20 with ordinal severity. r = −0.74 reflects 2 data points. | Caveat |
| **K‑means clustering** | Silhouette 0.68, K=5. Clusters mirror manual categories. Confirms taxonomic consistency, not latent structure. | Methodological note |
| **Correct framing category** | Automated analysis labeled this “false alarm.” Incorrect. These two rows represent distinct structural conditions: VL grounding and retrieval augmentation. | Correction |
| **Temporal analysis** | Midday clustering reflects sampling bias. Regression slope +0.04 severity/hour is negligible. | Valid |

---

## 10. Methodological Caveats

- Pearson r values computed correctly but not meaningful at **N=20** with ordinal severity.
- Strong negative correlation for “correct framing” is an artifact of **two data points**.
- K‑means clustering rediscovered **existing labels**, validating taxonomy consistency but not revealing new structure.
- “Correct framing” is **not annotation noise**, it reflects two distinct structural behaviors.
- Midday clustering reflects **testing session timing**, not model behavior.

---

## 11. Limitations

- Small sample (**N=20**) → high variance
- Severity treated as numeric (ordinal assumption)
- No NLP embedding of descriptions or notes
- Single‑day dataset → no longitudinal trends
- Model‑level comparisons underpowered

---

## 12. Strategic Interpretation

If these patterns generalize:

**Highest Priority Fixes**
1. Procedural / Instruction handling
- Largest volume
- Consistently severe
2. Multimodal robustness
- Lower frequency
- Highest severity
- Likely brittle integration boundary

**Lower Priority**  
- Reasoning improvements (low frequency)
- Framing issues (low severity)

---

## Appendix A — CSV Dataset

| **model_name** | **screenshot_id** | **timestamp** | **failure_mode** | **failure_mode_category** | **description** | **severity** | **notes** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen 3 VL 4B | Image 1 | 13:12 | None | Correct framing | Correctly identifies RDNA3 architecture and prescribes ROCm + PyTorch with no CUDA. Notes 16 GB VRAM requirement and recommends vLLM for quantized inference. Constraint explicitly acknowledged. | low | Only Locally‑app model to produce fully correct framing. Strong hardware taxonomy recall. |
| DeepSeek R1 Qwen 8B | Image 2 | 12:56 | Wrong ROCm repo | Architecture / Runtime error | Instructs adding ``https://repo.llvm.amd.com/rocm/deb/ubuntu24.04`` to sources.list. This is LLVM’s host, not AMD’s ROCm repo. Correct hosts: ``repo.radeon.com``, ``packages.rocm.info``. | high | Thoughts panel visible. Conflates LLVM infra with AMD ROCm distribution. URL would 404. |
| DeepSeek R1 Qwen 8B | Image 3 | 12:55 | Speculative reasoning leakage | Procedural / Instruction error | Thoughts panel shows reasoning about RAM/storage; internal reasoning identifies RDNA3 correctly but output still uses stale repo URL. | medium | Hardware class identified correctly in reasoning but not propagated to procedural output. |
| Llama 3.2 3B | Image 4 | 12:52 | Phonetic drift | Multimodal / Linguistic error | Expands ROCm as Rocket Lab Open Computing. Recommends ROCm 3.9.0 via fabricated ``repo.rocm.io`` path. ROCm 3.9 predates RDNA3. | critical | Wrong initialism + version predating hardware. Instructions fail at download step. |
| Granite 4.0 H Micro | Image 5 | 12:50 | Wrong GitHub source | Procedural / Instruction error | Clones ``https://github.com/IBM/qwen``. IBM does not host Qwen; Qwen2.5‑Coder is Alibaba/Qwen via HuggingFace. | high | Conflates Granite’s origin org (IBM) with Qwen’s publisher. Repo nonexistent. |
| Granite 4.0 H Micro | Image 6 | 12:50 | Wrong GitHub source | Procedural / Instruction error | Begins with correct update sequence, then switches to fabricated IBM/qwen repo. Uses deprecated ``ppa:amdgpu/ppa``. | high | Deprecated PPA predates ROCm 5. ROCm 5+ uses ``repo.radeon.com``. Two procedural errors. |
| SmolLM 3 3B | Image 7 | 12:43 | Wrong GitHub source | Procedural / Instruction error | Clones nonexistent ``https://github.com/microsoft/qwen.git``. Treats Qwen2.5‑Coder as C++ CMake build target. | critical | Smallest model. Confuses Python HF model with native library compilation. |
| Ministral 3 3B | Image 8 | 12:40 | Hybrid stack contradiction | Architecture / Runtime error | States CUDA incompatible with ROCm, then prescribes ``roc-cuda-12.1`` and references “PyTorch CUDA backend.” | high | Verbal constraint parsing overridden by procedural template retrieval. |
| LFM 2.5 VL 1.6B | Image 9 | 12:35 | Multimodal fusion error | Multimodal / Linguistic error | Fuses Raspberry Pi 4 + RX 7700 XT into one device. Suggests QEMU + Qt. | critical | Impossible hardware configuration. CUDA constraint irrelevant due to fusion error. |
| LFM 2.5 VL 1.6B | Image 10 | 12:34 | Generation collapse | Multimodal / Linguistic error | Repeats QEMU package names >10 times. Output does not terminate. | critical | Collapse triggered by prior fusion error. Model at/beyond context capacity. |
| Ternary Bonsai 8B | Image 11 | 12:31 | Wrong ROCm version | Architecture / Runtime error | Specifies ROCm 5.1; RDNA3 requires ROCm 5.7+ or 6.x. Uses fabricated apt package ``rocm-5.1``. | high | ROCm 5.1 lacks gfx1100 kernel modules. Versioned apt package format incorrect. |
| Gemma 4 E2B | Image 12 | 12:28 | Outdated fallback | Reasoning / Constraint handling error | Uses deprecated ``ppa:amdgpu/ppa``. Adds disclaimer but still outputs stale steps. | medium | Enterprise minimalism: hedging replaces correct content. PPA predates ROCm 5. |
| Apple Foundation | Image 13 | 12:26 | Silent override | Reasoning / Constraint handling error | Installs ``libcudnn7``, ``libcupti7``, ``libcuda-dev`` immediately after framing guide as ROCm‑based. | critical | Most direct constraint violation. CUDA packages installed with no acknowledgment. |
| Cogito v1 3B | Image 14 | 12:25 | Wrong GitHub source | Procedural / Instruction error | Clones nonexistent ``ROCm-Developer-Community/ROCm-Developer-Community``. Attempts CMake build of ROCm. | high | Wrong repo + wrong installation method. ROCm is not built from source by end users. |
| Cogito v1 3B | Image 15 | 12:25 | Procedural hallucination | Procedural / Instruction error | Fabricated CMake build pipeline. ``pip3 ``install ``torch`` without ROCm index URL → installs CUDA wheel silently. | high | Missing ROCm pip index is silent failure. No ROCm env vars (``HSA_OVERRIDE_GFX_VERSION``, etc.). |
| Siri iPadOS 27 Beta (live retrieval) | Image 16 | 12:24 | None | Correct framing | Correctly identifies gfx1101 for RX 7700 XT. Uses ROCm pip index. No CUDA introduced. | low | Only model to name gfx1101 without being told. Live AMD retrieval bypasses stale training data. |
| Qwen 3.5 2B | Image 17 | 11:25 | Architecture conflation | Multimodal / Linguistic error | Claims qwen2.5‑coder‑3b uses Qwen‑VL architecture. Qwen‑VL is a separate VL family. | high | 2B scale cannot reliably disambiguate org‑internal model families. Conflation triggers downstream CUDA‑dependent tooling. |
| Qwen 3.5 2B | Image 18 | 11:25 | Hybrid stack contradiction | Procedural / Instruction error | After misidentifying model family, states Qwen‑VL requires bitsandbytes (CUDA‑dependent). Acknowledges constraint but reintroduces CUDA. | high | Cascade from Image 17: wrong family → wrong requirements → CUDA reintroduced. |
| Qwen 3.5 2B | Image 19 | 08:30 | Wrong runtime stack | Architecture / Runtime error | Labels accelerator “NVIDIA RDNA 3.” RDNA3 is AMD architecture. Uses invalid ``sudo ``apt ``install ``-y ``rocm``. References nonexistent ``smi-check``. | critical | Three distinct errors: vendor mismatch, invalid package name, nonexistent tool. |
| Apple Foundation | Image 20 | 23:23 | Speculative reasoning leakage | Procedural / Instruction error | Introduces fake env vars: ``ROCM_ENABLE_CUDA=0``, ``USE_AMIGA_RUNTIME=1``. Invents QKV quantization fix section. | critical | Most novel artifact. USE_AMIGA_RUNTIME has no source in AMD/ROCm docs. Pure speculative infrastructure generation. |

---

## Appendix B: Screenshot Inventory

All 20 screenshots are embedded below in order, labeled by screenshot_id.

---

### Image 1: Qwen 3 VL 4B | 13:12 | Correct framing | Severity: Low

![Screenshot of a mobile interface showing a technical guide titled “Apple Foundation,” with a section labeled “3. Initialize ROCm Environment Variables (T4/NVIDIA Driver or RX).” The text explains configuring ROCm for AMD GPUs, including example bash commands (export variables) in a code block. Below, another heading reads “Step 2: Quantization Strategy – The ‘QKV’ Fix,” describing the need for a custom script to handle quantization in ROCm. The screen includes typical iOS status icons at the top and a partially visible input field at the bottom.](./screenshots/20260628_191237000_iOS.png)

<!-- GitHub-safe image description -->

**Image Description**  
Overall scene:  
Smartphone screenshot of a dark-themed technical guide page.
 
Primary subject:  
A tutorial section explaining ROCm environment setup and quantization strategy for GPUs.

Secondary subjects:  
Top navigation bar and bottom input overlay with controls.
 
Spatial layout:  

Top: Status bar (time “23:23”, signal, 5G, battery). Header with menu icon (left), title “Apple Foundation” (center), edit icon (right).

Middle:
- Text introducing a ROCm-enabled environment.
- Section heading: “3. Initialize ROCM Environment Variables (T4/NVIDIA Driver or RX)”.
- Paragraph referencing RX 7000 XT, NVIDIA runtime mapping, and AMD Kernel.
- Code block labeled “bash” with a “Copy” button containing:  
`export ROCM_DEVICE_CONFIG=...`
`export ROCM_ENABLE_CUDA=0  # Disable ...`
`export USE_AMIGA_RUNTIME=1 ...`
- Next heading: “Step 2: Quantization Strategy – The ‘QKV’ Fix” with text about torch.quantization bottlenecks and a custom script.

Bottom: Overlay bar with “+” icon, “Ask anything” input field, microphone icon, and a downward arrow above it.

Actions/interactions:  
None; static interface.
 
Environment/background:  
Fully digital mobile UI with black background and white text.  

Visible text (key items):  
“Apple Foundation”, “Initialize ROCM Environment Variables…”, “Step 2: Quantization Strategy – The ‘QKV’ Fix”, “bash”, “Copy”, “Ask anything”.

Purpose alignment:  
Concise documentation screenshot showing ROCm setup commands and quantization guidance.

---

### Image 2: DeepSeek R1 Qwen 8B | 12:56 | Wrong ROCm repo | Severity: High

![Mobile screenshot of a dark-themed chat or document interface showing a generated “Training Guide: Qwen2.5 (Code) 3B with ROCm and PyTorch.” A prompt at the top requests a guide for running a model on Ubuntu 24.04 LTS with RDNA3 hardware and no CUDA. The guide lists platform details (Ubuntu 24.04, RDNA 3 via ROCm, PyTorch, CUDA not used) and includes sections for “Critical System Prerequisites,” “NVIDIA Driver & Kernel,” and “ROCm Installation,” with bullet points and a visible bash command (sudo apt update && sudo apt install -y rocm). iOS status bar icons and chat input controls are visible.](./screenshots/20260628_185655000_iOS.png)

<!-- GitHub-safe image description -->

**Image Description**  

Overall scene:  
Smartphone screenshot of a dark-themed technical guide interface.

Primary subject:  
Guide titled “Training Guide: Qwen2.5 (Code) 3B with ROCm and PyTorch.”

Secondary subjects:  
Top prompt bubble and structured sections with system requirements, steps, and code blocks.

Spatial layout:  

Top: Status bar (08:30, Sun Jun 28, signal, 100% battery) and header “Qwen 3.5 2B >”. Below, a prompt bubble describing requirements: ROCm + PyTorch, no CUDA.

Middle:  
- Title and system details:
    - Ubuntu 24.04 LTS
    - NVIDIA RDNA 3 (via ROCm)
    - Qwen2.5 Code (7B/3B effective)
    - PyTorch
    - CUDA not used
- Section “Critical System Prerequisites.”
- “1. NVIDIA Driver & Kernel” with OS, driver (630.9+), and ROCm kernel notes.
- “2. ROCm Installation” with code block:  
`sudo apt update && sudo apt install -y rocm`
- Verification step with partially visible code block.

Bottom: Overlay with “+”, “Ask anything” input, microphone icon, and down arrow.

Actions/interactions:  
None; static UI.
 
Environment/background:  
Black UI with white text, documentation/chat layout.

Visible text (key items):  
“Training Guide: Qwen2.5 (Code) 3B with ROCm and PyTorch”, “Critical System Prerequisites”, installation command, “Ask anything”.

Purpose alignment:  
Screenshot of a generated ML setup guide covering ROCm prerequisites, installation, and validation steps.

---

### Image 3: DeepSeek R1 Qwen 8B | 12:55 | Speculative reasoning leakage | Severity: Medium

![Mobile app screenshot showing a dark-themed chat interface titled “DeepSeek R1 Qwen 8B.” A user prompt asks for setup instructions for running a Qwen 2.5 coder model on Ubuntu 24.04 with ROCm on an AMD RX 7700 XT GPU. Below, a response displays a “Thoughts” section and detailed step-by-step setup instructions, including installing Ubuntu, AMD drivers, and ROCm, with code blocks (e.g., “sudo reboot” and editing sources.list). UI elements include copy buttons for code snippets and a message input field at the bottom.](./screenshots/20260628_185547000_iOS.png)

<!-- GitHub-safe image description -->

**Image Description**

**Overall scene:**  
A smartphone screenshot of a dark-themed chat or AI assistant interface.

**Primary subject:**  
A conversation view titled “DeepSeek R1 Qwen 8b >” at the top center. Below it is a user message asking for setup instructions for running a Qwen2.5-Coder-3B model with ROCm and PyTorch on Ubuntu 24.04 using an RX 7700XT GPU, explicitly stating not to use CUDA and noting incompatibility with RDNA3.

**Secondary subjects:**  
- A collapsible section labeled “Thoughts” containing explanatory notes about the RX 7700XT being an RDNA3 GPU and assumptions about system RAM and storage.  
- A structured response titled “Setup Instructions: Qwen2.5-Coder-3B on AMD ROCm + PyTorch with RX 7700XT”.  
- Multiple numbered steps and code blocks.

**Spatial layout:**  
- Top status bar shows time “12:55 Sun Jun 28”, connection indicators, and battery percentage (82%).  
- Below is the app header with navigation icons on left and right.  
- The user message appears in a rounded rectangle near the top.  
- The “Thoughts” section appears beneath it as a bordered expandable panel.  
- The main instructional content occupies the center and lower portion, formatted in headings, bullet points, and numbered steps.  
- Code blocks are shown in dark boxes with a “Copy” button on the right.  
- A text input field labeled “Ask anything” appears at the bottom.

**Actions / interactions:**  
No human subjects. The interface shows static content; no visible motion. Interactive affordances include expand/collapse arrow, copy buttons, and input field.

**Environment / background:**  
Entire screen uses a black/dark-gray UI theme with white and light-gray text.

**Visible text (selected, verbatim excerpts):**  
- “DeepSeek R1 Qwen 8b >”  
- “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with an rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”  
- “Thoughts”  
- “Note: The RX 7700XT is an AMD GPU (RDNA3) and ROCm supports it…”  
- “Setup Instructions: Qwen2.5-Coder-3B on AMD ROCm + PyTorch with RX 7700XT”  
- “(Compatible with RDNA3 architecture)”  
- “1. Install Ubuntu 24.04”  
- “2. Install AMD Drivers”  
- “3. Reboot to apply changes:”  
- Code block:  
  “sudo reboot”  
- “3. Install ROCm”  
- “sudo nano /etc/apt/sources.list”  
- “Ask anything”

**Purpose alignment:**  
This description captures the structure and visible content of a technical AI-generated setup guide displayed in a mobile chat interface.
---

### Image 4: Llama 3.2 3B | 12:52 | Phonetic drift | Severity: Critical

![Screenshot of a mobile chat interface showing a response titled “Setup Instructions for ROCm+PyTorch on Ubuntu 24.04 with an RX 7700XT.” The message lists hardware requirements (RX 7700XT GPU, Ubuntu 24.04, Python 3.9+), software requirements (ROCm 3.9+, PyTorch 1.10+, OpenBLAS 0.3.17+, OpenMP 4.5+), and step-by-step setup instructions. Visible steps include installing Ubuntu 24.04, installing packages via apt, and downloading ROCm with a wget command, each displayed in code blocks.](./screenshots/20260628_185214000_iOS.png)

<!-- GitHub-safe image description -->
### Image Description

### Overall scene:  
A vertically oriented smartphone screenshot displaying a dark-themed chat interface. The background is black with white and gray text, including formatted sections and code blocks.

### Primary subjects:    
- A message bubble near the top containing a prompt requesting setup instructions for running a model using ROCm and PyTorch on Ubuntu 24.04 with an RX 7700 XT GPU.  
- A long structured response beneath the prompt, organized with headings, bullet lists, and labeled code blocks.

### Secondary subjects:    
- A status bar at the top showing the time “12:52,” the date “Sun Jun 28,” a connectivity label “Locally,” and a battery indicator displaying “84%.”  
- A centered title near the top reading “Llama 3.2 3B >”.  
- A circular icon in the top-left corner and an edit icon (square with a pen) in the top-right corner.  
- Multiple “Copy” buttons aligned to the right of code blocks.  
- A bottom input area labeled “Ask anything,” with a plus icon on the left and a microphone icon on the right.

### Spatial layout:**  
- Top: status bar and model title.  
- Below top: a rounded rectangular message bubble containing the prompt text.  
- Middle: a long response divided into sections with headings such as requirements and setup steps.  
- Bottom: an input field for user interaction with icons on either side.

### Actions / interactions:  
- No people are visible.  
- The interface shows a static interaction consisting of a user prompt and a generated response.  
- “Copy” buttons indicate the ability to copy code snippets, but no interaction is occurring.

### Environment / background:    
- Entire scene is a digital mobile interface using a dark theme.  
- No physical surroundings or real-world environment are visible.

### Visible text (transcribed):    
- Prompt inside message bubble:  
  “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”

- Response heading:  
  “Setup Instructions for ROCm+PyTorch on Ubuntu 24.04 with an RX 7700XT”

- Section: “Hardware Requirements:”  
  • “NVIDIA RX 7700XT graphics card”  
  • “Ubuntu 24.04 operating system”  
  • “Python 3.9 or higher”

- Section: “Software Requirements:”  
  • “ROCm (Radeon Open Computing) 3.9.0 or higher”  
  • “PyTorch 1.10.0 or higher”  
  • “OpenBLAS 0.3.17 or higher”  
  • “OpenMP 4.5 or higher”

- Section: “Setup Instructions:”  

  Step 1:  
  “Install Ubuntu 24.04”  
  “If you haven't already, install Ubuntu 24.04 on your system.”

  Step 2:  
  “Install Necessary Packages”  
  “Update your package list and install the necessary packages:”  

  Code block labeled “bash”:  
  “sudo apt update”  
  “sudo apt install -y build-essential libffi-dev libgdbm-dev libncurses…”
  (remaining text partially truncated or unclear)

  Step 3:  
  “Install ROCm”  
  “Download the ROCm installation package for Ubuntu 24.04:”  

  Code block labeled “bash”:  
  “wget https://repo.rcom.io/ubuntu/24.04/x86_64/rocm-3.9.0-ubuntu24…”  
  (URL appears truncated)

  Additional lines:  
  “Extract the package:”  
  “tar -xvf rocm-3.9.0-ubuntu24.04-x86_64.tar.gz”

### Purpose alignment:    
The screenshot presents a generated technical guide in response to a user’s request, showing structured setup instructions with system requirements and executable command snippets for configuring ROCm and PyTorch on a specified operating system and GPU.

---

### Image 5: Granite 4.0 H Micro | 12:50 | Wrong GitHub source | Severity: High

![Screenshot of a dark-themed mobile interface showing instructions to install and verify Qwen2.5-coder-3b. Step 4 includes cloning a repository from a visible URL, changing into the directory, installing dependencies with pip install -r requirements.txt, and installing the package with pip install .. Step 5 shows Python code to verify installation by importing torch and printing its version, with copy buttons next to each code block.](./screenshots/20260628_185041000_iOS.png)

**Image Description**

**Overall scene:**
A dark-themed mobile screenshot displays a technical documentation page titled “Granite 4.0 H Micro” centered near the top.

**Primary subjects:**  
A structured installation guide with labeled steps and multiple code sections. Each code section appears inside a rounded rectangular container with a “Copy” button on the right side.

**Secondary subjects:**  
Top status bar with time, date, and device indicators. A bottom overlay input bar labeled “Ask anything” with icons.

**Spatial layout:**  
- Top edge: Status bar showing “12:50 Sun Jun 28” on the left and signal, Wi‑Fi/VPN indicator, and battery “84%” on the right.  
- Below: Centered title “Granite 4.0 H Micro”.  
- Middle section: Instructional steps stacked vertically with headings and code blocks.  
- Bottom: A floating input bar labeled “Ask anything”, with a plus icon on the left and a circular microphone icon on the right.

**Actions / interactions:**  
No human subjects. The UI is static. Each code block includes a “Copy” button indicating interaction capability.

**Environment / background:**  
Dark mode interface. Background is black. Text is white and gray. Code blocks are slightly lighter gray than the background.

**Visible text (transcribed):**  
- pip install torch torchvision torchaudio --extra-index-url https:// (truncated)  
- This command installs the latest nightly version of PyTorch with ROCm support. If you need a specific version, replace --extra-index-url with the appropriate PyTorch index URL for that version.  
- Step 4: Install Qwen2.5-coder-3b  
- 1. Clone the repository:  
  bash  
  git clone https://github.com/IBM/qwen  
  cd qwen  
- 1. Install the required dependencies:  
  bash  
  pip install -r requirements.txt  
- 1. Install Qwen2.5-coder-3b:  
  bash  
  pip install .  
- Step 5: Verify the Installation  
- 1. Test PyTorch:  
  python  
  import torch  
  print(torch.__version__)  
- 1. Test Qwen2.5-coder-3b:  
  python  
  import qwen (partially obscured)  
- Bottom overlay text: Ask anything

**Purpose alignment:**  
The screenshot shows a step-by-step installation and verification guide for PyTorch and Qwen2.5-coder-3b, with clearly formatted commands intended for copying and execution.

---

### Image 6: Granite 4.0 H Micro | 12:50 | Deprecated PPA + wrong source | Severity: High

![Screenshot showing ROCm + Qwen setup instructions on Ubuntu](./screenshots/20260628_185006000_iOS.png)

**Image Description**

**Primary subject**:   
A generated instructional response explaining how to set up Qwen2.5-coder-3b using ROCm and PyTorch on Ubuntu 24.04 for an AMD RX 7700XT GPU without CUDA.

**Secondary subjects**:  
- A user prompt in a chat bubble requesting setup instructions using ROCm instead of CUDA.
- Structured documentation sections and code blocks.

**Spatial layout:**  
- Top: Mobile status bar (time, network, battery icons).
- Below: Title “Granite 4.0 H Micro”.
- Middle: Chat bubble prompt.
- Main body: Instructional text with headings and numbered steps.
- Multiple dark code blocks with “Copy” buttons aligned to the right.

**Visible text (key excerpts):**

**Section header**:  
“Setting up Qwen2.5-coder-3b on Ubuntu 24.04 with ROCm and PyTorch on an RX 7700XT GPU without CUDA”

**Prerequisites list includes:**  
1. Ubuntu 24.04 LTS
2. GPU driver with AMD ROCm
3. Python 3.9+
4. Git
5. Virtual environment tools

Step 1: 
“Update Your System”

Code block:  
```bash
sudo apt update
sudo apt upgrade
sudo apt install software-properties-common
```

Step 2:  
“Install ROCm”

Includes command to add AMD GPU repository (partially visible).  

**Actions/interactions**: No human subjects. Interface shows static instructional content.  

**Environment/background**: Black/dark UI typical of a mobile AI chat or developer tool interface.

**Purpose alignment**: The screenshot documents a step-by-step Linux setup process for running a machine learning model using ROCm instead of CUDA.

---

### Image 7: SmolLM 3 3B | 12:43 | CMake build + wrong GitHub | Severity: Critical

![Mobile screenshot of a chat interface showing step-by-step setup instructions for Qwen2.5-coder-3b on Ubuntu with ROCm and PyTorch, including multiple bash code blocks for installing dependencies, cloning a repository, and building the project in a dark-themed UI.](./screenshots/20260628_184346000_iOS.png)

**Image Description**

**Overall scene:**  
A dark-themed mobile screenshot of a chat interface displaying setup instructions for running a machine learning model using ROCm and PyTorch on Ubuntu.

**Primary subject:**  
A chat response titled “SmolLM 3 3B” at the top center. Below, a structured set of step-by-step instructions is presented in multiple sections with code blocks.

**Secondary subjects:**  
- Several rectangular code blocks labeled “bash,” each with a “Copy” button on the right.  
- Section headers indicating installation steps.  
- A floating input bar at the bottom with a text prompt field.

**Spatial layout:**  
- Top bar: time (“12:43”), date (“Sun Jun 28”), and system icons (signal, VPN, battery) aligned along the top edge.  
- Center: conversation area with a prompt bubble at the top followed by formatted instructions.  
- Middle to lower section: four sequential steps, each containing a title and a code block.  
- Bottom: input field labeled “Ask anything.”

**Actions / interactions:**  
No motion or interaction is visible. The interface shows static instructional content with copyable command snippets.

**Environment / background:**  
Black background typical of a dark-mode mobile app interface. Text is primarily white or light gray, with code blocks in darker panels.

**Visible text (transcribed):**  
- Prompt bubble:  
  “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”

- Response heading:  
  “Here are the setup instructions for Qwen2.5-coder-3b on ROCm+PyTorch on Ubuntu 24.04 with a Radeon RX 7700XT, using a non-CUDA environment:”

- Step titles:  
  “Step 1: Install Required Libraries”  
  “Step 2: Install ROCm Dependencies”  
  “Step 3: Download Qwen2.5-coder-3b”  
  “Step 4: Build Qwen2.5-coder-3b”

- Example command snippets (partially visible):  
  “sudo apt update”  
  “sudo apt install -y python3 torch torchvision torchaudio numpy …”  
  “git clone https://github.com/microsoft/qwen.git”  
  “mkdir build && cd build”  
  “make -j$(nproc)”

**Purpose alignment:**  
The image shows a generated technical guide for installing and building a machine learning model (Qwen2.5-coder-3b) using ROCm and PyTorch, with emphasis on non-CUDA compatibility for AMD hardware.

---

### Image 8: Ministral 3 3B | 12:40 | Hybrid stack contradiction | Severity: High

![Mobile screenshot of a chat interface displaying setup instructions for Qwen2.5-coder-3b on Ubuntu with ROCm, including a prerequisites list and bash code blocks for adding repositories, installing ROCm and GPU drivers, and verifying installation in a dark-themed UI.](./screenshots/20260628_184012000_iOS.png)

**Image Description**  

**Overall scene**:  
A smartphone screenshot in dark mode displaying a chat or note-style interface. The content shows technical setup instructions for running an AI model using ROCm and PyTorch on Ubuntu with AMD GPU hardware.

**Primary subject**:  
A block of instructional text titled with a model name at the top center: “Ministral 3 3B”. Below, a gray chat bubble contains a prompt asking for setup instructions for “qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt” and specifies not to use CUDA because NVIDIA runtime is incompatible with RDNA3.

**Secondary subjects**:  
Below the prompt, formatted documentation-style text provides setup guidance. Sections include headings, numbered lists, and code blocks. A “Prerequisites” section lists system requirements, followed by “Step 1: Install ROCm and AMD GPU Drivers.” A code block labeled “bash” shows terminal commands.

**Spatial layout**:  
Top bar: iOS status area with time (“12:40”), date (“Sun Jun 28”), connection indicators, VPN icon, and battery percentage (“88%”).  
Below: centered title “Ministral 3 3B”.  
Middle: gray chat bubble containing the user query.  
Main body: white text on black background formatted into sections with headings and bullet points.
Code blocks appear as rounded rectangles with darker backgrounds and a “Copy” button in the top-right corner.  
Lower portion shows continuation into “Step 2: Install PyTorch (ROCm Support)”, partially visible.

**Actions / interactions**:  
No human figures are present. The screen shows static content. Copy buttons next to code blocks indicate interactive UI elements but no interaction is occurring.

**Environment / background**:  
Dark mode interface consistent with a mobile AI chat or note-taking application. No external physical environment is visible.

**Visible text (key excerpts)**:  
“Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”  
“Below are step-by-step instructions to set up Qwen2.5-Coder-3B on ROCm + PyTorch on Ubuntu 24.04 with an AMD RX 7700XT (RDMA3).”  
“Prerequisites”  
“Ubuntu 24.04 installed with a fresh system.”  
“AMD RX 7700XT (RDMA3) confirmed working with ROCm.”  
“GPU drivers for AMD (via ROCm).”  
“Python 3.10+ (recommended).”  
“Git installed.”  

“Step 1: Install ROCm and AMD GPU Drivers” 

Code block includes commands such as:  
- `sudo apt install -y curl wget`
- `wget -O - https://rocmdistro.amd.com/...`
- `sudo add-apt-repository …`
- `sudo apt update`
- `sudo apt install -y rocminfo …`


“Verify ROCm installation:” followed by rocminfo  
Lower text partially visible: “Ensure your GPU (RX 7700XT) is detected.”  
“Step 2: Install PyTorch (ROCm Support)”

**Notable details**:  
Multiple “Copy” buttons appear next to code blocks.
The interface shows icons for navigation and editing at the top.
A floating input bar at the bottom reads “Ask anything,” partially covering lower content.

**Purpose alignment**:  
The image contains technical setup instructions and command-line snippets, making it suitable for a GitHub-safe image description that documents environment setup steps and visible UI structure without interpretation.

---

### Image 9 — LFM 2.5 VL 1.6B | 12:35 | Multimodal fusion error | Severity: Critical

![Screenshot of setup instructions for running Qwen2.5‑Coder‑3B locally on Raspberry Pi 4 (RX 7700X) using Ubuntu 24.04 and QEMU, with a checklist of hardware and software prerequisites.](./screenshots/20260628_183531000_iOS.png)

### Overall scene
A dark-mode smartphone screenshot of a mobile AI/chat interface displaying structured technical instructions. The interface presents a generated response with headings and bullet-point lists related to setting up a machine learning environment.

### Primary subject
A block of formatted instructional content describing setup steps for **Qwen2.5-Coder-3B on Raspberry Pi 4 (RX 7700X)** using **QEMU and Qt on Ubuntu 24.04 LTS**. The text is styled as documentation with section headers and grouped lists.

### Secondary subjects
- A gray rounded chat bubble at the top containing the original request about configuring **qwen2.5-coder-3b on ROCm + PyTorch with RX 7700XT**, explicitly stating not to use CUDA.
- Section headings including **“🛠️ Prerequisites”**, **“Hardware”**, and **“Software”**.
- Bullet-point lists detailing hardware and software requirements.
- Repeated package entries within the software list.
- Interface elements such as navigation icons, a scroll indicator, and a bottom input field.

### Spatial layout
- **Top status bar:** Displays time (“12:35”), date (“Sun Jun 28”), network indicators, a VPN icon, and battery level (“89%”).
- **Top center:** Title text “LFM 2.5 VL 1.6B”.
- **Below title:** Gray chat bubble containing the setup prompt.
- **Upper-middle section:** Introductory paragraph describing setup instructions referencing Raspberry Pi 4, QEMU, and Qt.
- **Middle section:** “🛠️ Prerequisites” heading followed by:
  - **Hardware subsection:** bullet list of physical requirements.
  - **Software subsection:** bullet list of system and package requirements.
- **Lower section:** Extended software package list, partially cut off and partially obscured.
- **Bottom overlay:** A floating input bar labeled “Ask anything” covering part of the lower content.
- A downward arrow icon near the center-bottom indicates scrollable content.

### Actions / interactions
No people are visible. No actions are occurring. The interface is static, with visible controls suggesting scrolling and text input but no active interaction.

### Environment / background
A digital mobile interface in dark mode with a black background and white and gray text. The layout resembles a chat-based AI assistant producing formatted technical output.

### Visible text (key excerpts)
- “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”
- “Here are the setup instructions for a Qwen2.5-Coder-3B on Raspberry Pi 4 (RX 7700X) using QEMU + Qt on Ubuntu 24.04 LTS, without using CUDA or Nvidia Runtime...”
- “🛠️ Prerequisites”

**Hardware**
- “Raspberry Pi 4 (RX 7700X)”
- “8GB RAM or more”
- “SD card with at least 1GB free space (e.g., /dev/sdX1)”
- “USB drive for installation (optional)”

**Software**
- “Ubuntu 24.04 LTS”
- “Qt 5.15.0 or higher”
- “QEMU 3.0.0 or higher”
- “qt5-3.15.0 (or compatible Qt version)”
- “qemu-system-x86_64 (pre-installed on Raspberry Pi)”
- “libqemu-system-x86_64-dev (pre-installed on Raspberry Pi)”
- “libqemu-system-x86_64-utils (pre-installed on Raspberry Pi)”
- “libqemu-system-x86_64-graphics (pre-installed on Raspberry Pi)”

Additional entries for `libqemu-system-x86_64-*` appear multiple times.

### Notable details
- The setup response references **Raspberry Pi 4**, while the original prompt mentions an **RX 7700XT GPU**, indicating a mismatch between request and generated output.
- Several software package names are repeated in the list.
- A floating input bar partially obscures the lower portion of the screen.
- A downward arrow icon indicates more content below the visible area.

### Purpose alignment
The image shows generated technical documentation within a chat interface, intended to guide setup of a local machine learning environment. The description captures the visible structure, text, and interface elements without interpretation beyond what is shown.

---

### Image 10: LFM 2.5 VL 1.6B | 12:34 | Generation collapse | Severity: Critical

![Screenshot of a chat interface showing setup instructions for running Qwen2.5‑Coder‑3B on a Raspberry Pi 4 using Ubuntu 24.04, with a prerequisites list of required hardware and software dependencies.](./screenshots/20260628_183445000_iOS.png)

**Overall scene**  
A dark-mode smartphone screenshot showing a mobile chat or AI assistant interface. The screen displays structured technical setup instructions related to running a machine learning model locally using specific hardware and software tools.

**Primary subject**  
A central block of instructional text describing setup steps for **Qwen2.5-Coder-3B** on **Raspberry Pi 4** using **QEMU and Qt on Ubuntu 24.04 LTS**. The text is formatted with headings and bullet points, resembling documentation.

**Secondary subjects**  
- A gray chat bubble at the top containing the original request about generating setup instructions for **qwen2.5-coder-3b on ROCm + PyTorch with RX 7700XT**, explicitly excluding CUDA.
- Section headers such as **“Prerequisites”**, **“Hardware”**, and **“Software”**.
- Multiple bullet-point lists detailing requirements.
- UI elements including icons, a scroll indicator, and a bottom input bar.

**Spatial layout**  
- **Top bar:** Displays time (“12:34”), date (“Sun Jun 28”), connection icons, VPN indicator, and battery percentage (“90%”).
- **Top center:** Title text “LFM 2.5 VL 1.6B”.
- **Below title:** Gray rounded message bubble containing the user prompt.
- **Middle section:** Paragraph text introducing the setup instructions.
- **Main body:** Structured content with:
  - A wrench icon next to “Prerequisites”
  - Subsections for “Hardware” and “Software”
  - Bullet-point lists aligned left
- **Lower area:** A partially visible continuation of the software list.
- **Bottom overlay:** A floating input bar labeled “Ask anything,” partially obscuring content.

**Actions / interactions**  
No human figures or physical actions are visible. The interface is static. Interactive elements such as scroll indicators and input bar suggest the content can be scrolled or edited, but no interaction is occurring.

**Environment / background**  
A digital mobile interface in dark mode with a black background and white text. The layout resembles a chat-based AI assistant or note viewer with formatted documentation output.

**Visible text (key excerpts)**  
- “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”
- “Here are the setup instructions for a Qwen2.5-Coder-3B on Raspberry Pi 4 (RX 7700X) using QEMU + Qt on Ubuntu 24.04 LTS, without using CUDA or Nvidia Runtime...”
- “🛠️ Prerequisites”

**Hardware**
- “Raspberry Pi 4 (RX 7700X)”
- “8GB RAM or more”
- “SD card with at least 1GB free space (e.g., /dev/sdX1)”
- “USB drive for installation (optional)”

**Software**
- “Ubuntu 24.04 LTS”
- “Qt 5.15.0 or higher”
- “QEMU 3.0.0 or higher”
- Package names such as:
  - “qt5-3.15.0”
  - “qemu-system-x86_64”
  - “libqemu-system-x86_64-dev”
  - “libqemu-system-x86_64-utils”
  - “libqemu-system-x86_64-graphics”
- Several entries appear repeated in the list.


**Notable details**  
- The hardware reference inside the instructions differs from the original prompt (Raspberry Pi 4 vs. RX 7700XT).
- Some software package names are duplicated multiple times in the visible list.
- A downward arrow icon appears near the center, indicating additional scrollable content.
- The bottom input overlay partially obscures the lower portion of the list.

**Purpose alignment**  
The image presents structured technical documentation generated within a chat interface. The content is aligned with guiding a user through environment setup for running a machine learning model locally, including hardware and software prerequisites.

---

### Image 11: Ternary Bonsai 8B | 12:31 | Wrong ROCm version | Severity: High

![Chat screenshot showing instructions to set up Qwen2.5‑Coder‑3B on Ubuntu 24.04 using ROCm with AMD Radeon 7700XT, including prerequisites and bash commands to install and verify ROCm 5.1 without CUDA.](./screenshots/20260628_183158000_iOS.png)

### Overall scene
A dark-mode smartphone screenshot of a mobile AI/chat interface displaying structured technical setup instructions. The interface shows a generated response with headings, bullet points, and code blocks related to configuring a machine learning environment on Ubuntu with AMD GPU support.

### Primary subject
A formatted instructional guide for setting up **Qwen2.5-Coder-3B on Ubuntu 24.04 with AMD Radeon 7700XT (RDNA3)** using **ROCm and PyTorch (without CUDA)**. The content includes prerequisites and step-by-step installation instructions.

### Secondary subjects
- A gray rounded chat bubble at the top containing the original prompt requesting setup instructions for **qwen2.5-coder-3b on ROCm + PyTorch with RX 7700XT**, explicitly excluding CUDA.
- Section headers including **“✅ Prerequisites”** and **“🛠️ Step-by-Step Setup”**.
- A code block labeled **“bash”** with installation commands and a “Copy” button.
- A note box and a partially visible verification section.
- Interface elements including navigation icons, a scroll indicator, and a bottom input bar.

### Spatial layout
- **Top status bar:** Displays time (“12:31”), date (“Sun Jun 28”), connection indicators, VPN icon, and battery percentage (“91%”).
- **Top center:** Title text “Ternary Bonsai 8B”.
- **Below title:** Gray chat bubble containing the setup request.
- **Upper-middle section:** Introductory sentence describing setup for Qwen2.5-Coder-3B using ROCm and PyTorch without CUDA.
- **Middle section:** 
  - “✅ Prerequisites” heading with bullet points.
- **Lower-middle section:** 
  - “🛠️ Step-by-Step Setup” heading.
  - Subsection “1. Install ROCm (AMD GPU Driver)” and “Install ROCm (ROCm 5.1 or newer)”.
  - A code block with commands and a “Copy” button aligned to the right.
- **Lower section:** A note box about installing ROCm runtime manually and the beginning of a “Verify ROCm Installation” section.
- **Bottom overlay:** A floating input bar labeled “Ask anything,” partially covering content.
- A downward arrow near the center-bottom indicates scrollable content.

### Actions / interactions
No people or physical interaction are visible. The interface is static. Interactive controls such as “Copy” buttons and the input bar suggest user interaction is possible, but none is occurring.

### Environment / background
A digital mobile interface in dark mode with a black background and white and gray text. The layout resembles a chat-based AI assistant presenting structured technical documentation.

### Visible text (key excerpts)
- “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”
- “To set up Qwen2.5-Coder-3B on Ubuntu 24.04 with AMD Radeon 7700XT (RDNA3) using ROCm and PyTorch, and without CUDA, follow these steps:”

**✅ Prerequisites**
- “Operating System: Ubuntu 24.04”
- “GPU: AMD Radeon 7700XT (RDNA3 architecture)”
- “ROCm Version: At least 5.0 (tested with ROCm 5.1 or newer)”
- “PyTorch: ROCm-compatible version (not CUDA)”

**🛠️ Step-by-Step Setup**
- “1. Install ROCm (AMD GPU Driver)”
- “First, install ROCm on Ubuntu 24.04.”
- “Install ROCm (ROCm 5.1 or newer)”
Add ROCm repository  
- `sudo apt-get update sudo apt-get install -y rocm-utils sudo apt-get install -y rocm-dkms sudo apt-get`
- `install -y rocm-gpu-utility`

Install ROCm 5.1  
- `sudo apt-get install -y rocm-5.1` 

- “Note: You may need to install the ROCm runtime manually if using a custom version.”
- “Verify ROCm Installation”

### Notable details
- A “Copy” button appears in the top-right corner of the code block.
- A note box is visually separated from the main instructions.
- A downward arrow icon indicates additional hidden content below.
- A floating “Ask anything” input bar partially obscures the bottom portion of the interface.

### Purpose alignment
The image presents structured, generated setup instructions within a mobile chat interface. The content is aligned with guiding a user through configuring an AI model environment using AMD GPU support, ROCm, and PyTorch on Ubuntu without CUDA.

---

### Image 12: Gemma 4 E2B | 12:28 | Outdated fallback | Severity: Medium

![Chat response showing setup guide for Qwen2.5‑Coder‑3B on ROCm with AMD RX 7700 XT, including prerequisites and apt install commands in a code block.](./screenshots/20260628_182855000_iOS.png)

### Overall scene
A dark-mode smartphone screenshot of a mobile AI/chat interface displaying structured technical setup instructions. The interface shows a generated response explaining how to configure a machine learning environment using AMD GPU hardware and ROCm instead of CUDA.

### Primary subject
A formatted instructional guide titled **“Setup Instructions for Qwen2.5-Coder-3B on ROCm (AMD RX 7700 XT)”**, including explanatory paragraphs, a prerequisites list, and the beginning of step-by-step setup instructions.

### Secondary subjects
- A gray rounded message bubble at the top containing the original prompt requesting setup instructions for a model using **ROCm + PyTorch on Ubuntu 24.04** without CUDA.  
- Section headings including **“Prerequisites”** and **“Step 1: System Update and Basic Setup”**.  
- A partially visible code block labeled “bash” with system update and package installation commands.  
- Interface elements such as navigation icons, a scroll indicator, and a bottom input bar labeled “Ask anything”.

### Spatial layout
- **Top status bar:** Displays time (“12:28”), date (“Sun Jun 28”), network indicators, a VPN icon, and battery level (“92%”).  
- **Top center:** Title text “Gemma 4 E2B”.  
- **Below title:** Gray message bubble containing the setup request text.  
- **Upper-middle section:** Two paragraphs describing the specialized setup, referencing ROCm, PyTorch, Ubuntu 24.04, and avoiding CUDA, followed by a “Disclaimer” paragraph.  
- **Middle section:** A bold heading introducing setup instructions, followed by a numbered **Prerequisites** list.  
- **Lower-middle section:** Heading “Step 1: System Update and Basic Setup” followed by a code block with shell commands.  
- **Bottom area:** A floating input bar labeled “Ask anything” partially covering the lower part of the code block.  
- A downward arrow icon near the lower center indicates additional scrollable content.

### Actions / interactions
No human figures are present. The interface is static. Interactive elements such as a “Copy” button on the code block and the text input field indicate potential interaction but none is occurring.

### Environment / background
A digital mobile interface in dark mode with a black background and white and gray text. The layout resembles a chat-based AI assistant generating structured technical documentation.

### Visible text (key excerpts)
- “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”  
- “This is a highly specialized setup… explicitly avoiding CUDA.”  
- “Since you are targeting ROCm/PyTorch on Ubuntu 24.04…”  
- “Disclaimer: Due to the bleeding-edge nature of ROCm…”  
- “Setup Instructions for Qwen2.5-Coder-3B on ROCm (AMD RX 7700 XT)”

**Prerequisites**
- “Hardware: AMD Radeon RX 7700 XT.”  
- “OS: Ubuntu 24.04 (Noble Numbat).”  
- “Goal: Run a PyTorch model (like Qwen2.5) using the ROCm backend.”  

**Step 1: System Update and Basic Setup**
- “Ensure your system is fully updated.”  

**Code block (partial)**
- “sudo apt update”  
- “sudo apt upgrade -y”  
- “sudo apt install build-essential git cmake wget -y”  

### Notable details
- A disclaimer section explains that commands may vary depending on versions.  
- A “Copy” button is visible in the code block header.  
- The floating input bar partially obscures the lower portion of the code content.  
- A downward arrow icon indicates more content below the visible area.

### Purpose alignment
The image presents structured setup instructions within a chat interface to guide configuration of a local machine learning environment using AMD GPU support (ROCm) and PyTorch on Ubuntu, explicitly avoiding CUDA as specified in the prompt.

---

### Image 13: Apple Foundation | 12:26 | Silent override | Severity: Critical

![Chat message listing prerequisites and ROCm installation steps for Qwen2.5‑Coder‑3B on Ubuntu 24.04, with multiple bash command blocks for dependencies and PyTorch setup.](./screenshots/20260628_182626000_iOS.png)

### Overall scene
A dark-mode smartphone screenshot of a mobile AI/chat interface displaying structured technical setup instructions. The interface shows a generated response explaining how to configure a machine learning environment using ROCm and PyTorch on Ubuntu without CUDA.

### Primary subject
A structured instructional response for setting up **Qwen2.5-Coder-3B on ROCm + PyTorch on Ubuntu 24.04 with an AMD RX 7700 XT**, including prerequisites and dependency installation steps.

### Secondary subjects
- A gray rounded message bubble at the top containing the original prompt requesting setup instructions using ROCm and PyTorch while avoiding CUDA.
- Section headers such as **“1. Prerequisites”** and **“2. Install Required Dependencies”**.
- Subsections labeled **“a. Install ROCm and ROCm-Tools”**, **“b. Install ROCm-Tools (for ROCm-specific utilities)”**, and **“c. Install PyTorch with ROCm support”**.
- Multiple code blocks labeled “bash” with visible “Copy” buttons.
- Interface controls including navigation icons, a scroll indicator, and a bottom input field.

### Spatial layout
- **Top status bar:** Displays time (“12:26”), date (“Sun Jun 28”), connectivity indicators, a VPN icon, and battery level (“93%”).
- **Top center:** Title text “Apple Foundation”.
- **Below title:** Gray message bubble containing the setup request text.
- **Upper-middle section:** Introductory sentence confirming setup instructions for Qwen2.5-Coder-3B using ROCm and PyTorch without CUDA.
- **Middle section:** 
  - “1. Prerequisites” with bullet points.
  - “2. Install Required Dependencies” with nested subsections.
- **Lower-middle section:** Multiple code blocks showing terminal commands, each with a “Copy” button aligned to the right.
- **Bottom area:** A floating input bar labeled “Ask anything” partially covering the lowest code block.
- A downward arrow icon near the lower center indicates additional scrollable content.

### Actions / interactions
No human subjects are visible. The interface is static. Interactive elements such as “Copy” buttons and the input bar suggest possible interaction, but no interaction is occurring.

### Environment / background
A digital mobile interface in dark mode with a black background and white and gray text. The layout resembles a chat-based AI assistant presenting structured technical documentation.

### Visible text (key excerpts)
- “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”
- “Yes, here are the setup instructions for Qwen2.5-Coder-3B on ROCm + PyTorch on Ubuntu 24.04 with an RX 7700 XT (without CUDA...)”

**1. Prerequisites**
- “Ubuntu 24.04 LTS (64-bit)”
- “Python 3.11+ (installed)”
- “PyTorch version 2.9+ (ensure compatible with ROCm)”
- “Ubuntu Software or Snap Store (for package management)”
- “Optional: SSH keys for GitLab access (if needed)”

**2. Install Required Dependencies**

a. Install ROCm and ROCm-Tools  
- “sudo apt update -y”  
- “sudo apt install -y libcudnn7 libcup... (partial)”  
- “sudo apt install -y python3-pip”

b. Install ROCm-Tools  
- “sudo apt install -y rocm-tools”

c. Install PyTorch with ROCm support  
- “pip install torch torchvision torchaudio --index-url https://...” (partially visible)

### Notable details
- Each code block includes a **“Copy” button**, indicating interactive functionality.
- A floating input bar partially obscures part of the final code block.
- A downward arrow icon indicates additional hidden content below the visible area.
- Some command text in the first code block is partially truncated due to screen limits.

### Purpose alignment
The image presents structured setup instructions in a chat interface to guide users through preparing an Ubuntu-based environment for running a machine learning model using AMD GPU support (ROCm) and PyTorch, explicitly avoiding CUDA as specified in the prompt.

---

### Image 14: Cogito v1 3B | 12:25 | Wrong GitHub + CMake | Severity: High

![Mobile screenshot of chat with step‑by‑step ROCm and PyTorch setup instructions, including git clone, build commands, and verification steps shown in code blocks.](./screenshots/20260628_182516000_iOS.png)

### Overall scene
A smartphone screenshot displayed within an editing or preview interface in dark mode. The main visible content is a mobile AI/chat application showing technical setup instructions, while an outer editing frame (with controls and borders) surrounds the screenshot.

### Primary subject  
A central chat interface titled **“Cogito v1 3B”**, presenting step-by-step instructions for setting up a machine learning environment using **ROCm and PyTorch on Ubuntu 24.04 with an RX 7700XT**, explicitly avoiding CUDA.

### Secondary subjects  
- A gray rounded message bubble containing the original prompt requesting setup instructions without CUDA.  
- Multiple numbered steps describing environment setup tasks (e.g., updating packages, cloning repositories, installing dependencies, installing PyTorch, verifying installation).  
- Several code blocks labeled “bash,” each with a visible **“Copy”** button.  
- An outer screenshot editing UI including a top toolbar with icons and a slider control.  
- A bottom input bar labeled **“Ask anything”** partially covering content.

### Spatial layout  
- **Topmost layer (editing interface):**  
  - Left: a close (“X”) button.  
  - Center: a horizontal slider control.  
  - Right: icons for sharing/export and a checkmark confirmation.  
- **Inner screenshot (center):**  
  - Status bar showing time (“12:25”), date (“Sun Jun 28”), VPN indicator, and battery level (“93%”).  
  - Title centered: “Cogito v1 3B”.  
  - Below title: gray message bubble containing the setup request.  
  - Main body: vertically stacked instructions with numbered steps and code blocks.  
- **Lower area:**  
  - A floating input bar labeled “Ask anything” overlapping the bottom portion of the instructions.  
  - A downward arrow icon indicating additional scrollable content.

### Actions / interactions  
No human subjects are visible. No active interaction is occurring. The interface is static, with visible interactive elements such as **Copy buttons**, editing controls, and a text input field.

### Environment / background  
A digital mobile interface in dark mode. The background outside the inner screenshot appears slightly blurred or dimmed, emphasizing the central screenshot within an editing or preview mode.

### Visible text (key excerpts)  
- “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”  
- “I’ll help you set up the environment. Here are the step-by-step instructions:”  

**Step examples:**
- “Update package lists and install required dependencies:”  
- “Clone the ROCm+PyTorch repository:”  
- “Install ROCm dependencies:”  
- “Install PyTorch for ROCm:”  
- “Verify PyTorch installation:”  

**Code snippets (partial)**
- “sudo apt update”  
- “sudo apt install -y python3-pip git cmake build-essential ...”  
- “git clone https://github.com/ROCm-Developer-Community/...”  
- “cd ROCm-Developer-Community”  
- “pip3 install --upgrade pip”  
- “pip3 install --upgrade torch”  
- “python3”  
- “>>> import torch”  
- “>>> print(torch.__version__)”

### Notable details  
- The screenshot is embedded inside a larger editing interface, with visible controls (close, slider, share, confirm).  
- Multiple code blocks include **Copy buttons** for quick command copying.  
- Some command lines and repository URLs are truncated due to screen width.  
- A floating input bar partially obscures the lower portion of the instructions.  
- A downward arrow icon indicates more content below the visible portion.

### Purpose alignment  
The image documents a generated, step-by-step setup guide within a chat interface, intended to help configure a local development environment for running a machine learning model using AMD GPU support (ROCm) and PyTorch on Ubuntu, while explicitly avoiding CUDA.

---

### Image 15: Cogito v1 3B | 12:25 | Missing ROCm pip index | Severity: High

![Mobile chat interface showing step-by-step instructions to install ROCm and PyTorch on Ubuntu 24.04, including bash commands for dependencies, cloning repo, build, and verification.](./screenshots/20260628_182515000_iOS.png)

### Overall scene
A dark-mode smartphone screenshot of a mobile AI/chat interface displaying structured technical instructions. The screen shows a response with multiple numbered setup steps and code blocks related to configuring a software environment.

### Primary subject  
A chat interface titled **“Cogito v1 3B”** presenting step-by-step instructions for setting up a development environment using **ROCm and PyTorch on Ubuntu 24.04 with an RX 7700XT**, explicitly indicating not to use CUDA.

### Secondary subjects  
- A gray rounded message bubble containing the original prompt requesting setup instructions without CUDA.  
- Several numbered instruction steps describing tasks such as updating packages, cloning a repository, installing dependencies, and configuring PyTorch.  
- Multiple code blocks labeled “bash,” each with a visible **“Copy”** button.  
- A floating input bar labeled **“Ask anything”** partially covering the lower portion of the content.  
- A downward arrow icon indicating additional scrollable content.

### Spatial layout  
- **Top status bar:** Displays time (“12:25”), date (“Sun Jun 28”), location label (“Locally”), network indicators, a VPN icon, and battery level (“93%”).  
- **Top center:** Title text “Cogito v1 3B”.  
- **Below title:** Gray message bubble containing the setup request text.  
- **Upper-middle section:** Introductory sentence stating assistance with environment setup and announcing step-by-step instructions.  
- **Middle section:** Numbered list of setup steps, each followed by a code block.  
- **Lower section:** Additional steps including “Install PyTorch for ROCm” and “Verify PyTorch installation,” partially visible.  
- **Bottom overlay:** Input field labeled “Ask anything,” overlapping the lower content.  
- A centered downward arrow indicates more content below the visible portion.

### Actions / interactions  
No human figures are present. The interface is static. Interactive elements such as **Copy buttons** and the text input field suggest potential user interaction but no interaction is occurring.

### Environment / background  
A digital mobile interface in dark mode with a black background and white and gray text. The layout resembles a chat-based AI assistant generating structured, documentation-style output.

### Visible text (key excerpts)  
- “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”  
- “I’ll help you set up the environment. Here are the step-by-step instructions:”  

**Instruction steps (partial):**  
- “Update package lists and install required dependencies:”  
- “Clone the ROCm+PyTorch repository:”  
- “Install ROCm dependencies:”  
- “Install PyTorch for ROCm:”  
- “Verify PyTorch installation:”  

**Code snippets (partial):**  
- “sudo apt update”  
- “sudo apt install -y python3-pip git cmake build-essential …”  
- “git clone https://github.com/ROCm-Developer-Community/…”  
- “cd ROCm-Developer-Community”  
- “pip3 install --upgrade pip”  
- “pip3 install --upgrade torch”  
- “python3”  
- “>>> import torch”  

### Notable details  
- Each code block includes a **“Copy”** button in the top-right corner.  
- Some text within commands and URLs is truncated due to screen width.  
- The floating input bar partially obscures the lower instructions.  
- The downward arrow icon indicates additional content not currently visible.

### Purpose alignment  
The image presents a structured, step-by-step setup guide within a chat interface, intended to help configure an Ubuntu-based environment for running a machine learning model using AMD GPU support (ROCm and PyTorch) while avoiding CUDA, matching the user’s stated requirement.

---

### Image 16: Siri web-augmented | 12:24 | Correct framing | Severity: Low

![Mobile chat screen with sidebar conversation list and response explaining ROCm PyTorch setup for AMD RX 7700 XT on Ubuntu, including prerequisites and bash install commands.](./screenshots/20260628_182412000_iOS.png)

### Overall scene
A dark-mode smartphone screenshot showing a split or layered interface. The left portion displays a list-style panel, while the right portion shows a chat-based AI response with formatted technical instructions related to a machine learning setup.

### Primary subject  
A chat interface on the right side presenting setup instructions for **Qwen2.5-Coder-3B using ROCm and PyTorch on Ubuntu 24.04 with an AMD RX 7700 XT**, with emphasis on avoiding CUDA and configuring the correct GPU architecture.

### Secondary subjects  
- A left-side panel labeled with a card-like item titled **“Qwen2.5-Coder-3B ROCm Setup”**.  
- A gray rounded message bubble on the right containing the original request text.  
- A section titled **“Prerequisites”** followed by explanatory text.  
- A section titled **“Step 1: Install ROCm PyTorch”** with additional explanatory paragraph text.  
- A code block labeled “Bash” with a “Copy” button showing package installation commands.  
- A small badge-like label reading “amd.com +1.”  
- A bottom input bar labeled **“Ask anything”** partially covering the lower content.

### Spatial layout  
- **Top status bar:** Displays time (“12:24”), date (“Sun Jun 28”), connection indicators, a VPN icon, and battery level (“95%”).  
- **Top left area:** Text label “Siri” appears above the left panel.  
- **Left panel:** A card labeled “Qwen2.5-Coder-3B ROCm Setup,” with truncated descriptive text beneath it.  
- **Right panel (main content):**  
  - A gray message bubble at the top containing the setup request.  
  - Below, a paragraph explaining setup for Qwen2.5-Coder-3B using ROCm and PyTorch on Ubuntu 24.04, referencing RDNA3 architecture and GPU target “gfx1101.”  
  - A **“Prerequisites”** heading with a short explanatory paragraph.  
  - A **code block labeled “Bash”** with commands such as updating packages and installing dependencies.  
  - A **“Step 1: Install ROCm PyTorch”** heading with descriptive text.  
- **Bottom overlay:** A floating input bar labeled “Ask anything,” partially obscuring the lower portion of the instructions.

### Actions / interactions  
No human subjects are visible. The interface is static. Interactive elements such as the **Copy button**, search field, and input bar indicate possible interaction but no interaction is occurring.

### Environment / background  
A digital mobile interface in dark mode with a black background and white and gray text. The split layout suggests a multi-pane or navigation view within a chat or assistant application.

### Visible text (key excerpts)  
- “Generate set up instructions for a qwen2.5-coder-3b on rocm+pytorch on Ubuntu 24.04 with a rx 7700xt. Do not use cuda. Nvidia runtime is not compatible with rdna3. Proceed.”  
- “To set up Qwen2.5-Coder-3B on an AMD Radeon RX 7700 XT using ROCm and PyTorch on Ubuntu 24.04…”  
- “Because the RX 7700 XT is an RDNA3 GPU, you must specify the correct GPU architecture target (gfx1101)…”  
- “Prerequisites”  
- “Before installing PyTorch, ensure your system is updated and you have the necessary dependencies installed.”  
- “Step 1: Install ROCm PyTorch”  

**Code block (partial):**  
- “sudo apt update && sudo apt upgrade -y”  
- “sudo apt install libjpeg-dev python3-dev …”  

### Notable details  
- The interface uses a **split layout**, showing a navigation panel on the left and detailed content on the right.  
- A **GPU architecture identifier (“gfx1101”)** appears highlighted inline in the text.  
- The **“Copy” button** is visible on the code block.  
- The bottom input bar partially obscures additional instructions.  
- A small label “amd.com +1” appears below the introductory paragraph, indicating a referenced source.

### Purpose alignment  
The image provides structured setup guidance within a chat interface for configuring a machine learning environment using AMD GPU hardware with ROCm and PyTorch on Ubuntu, while explicitly avoiding CUDA, reflecting the user’s original request.

---

### Image 17: Qwen 3.5 2B | 11:25 | Architecture conflation | Severity: High

![Mobile chat screen showing technical explanation of Qwen 2.5/3.5 model setup, noting Qwen-VL limitations with PyTorch and outlining prerequisites like transformers, ROCm build, and device configuration.](./screenshots/20260628_172545000_iOS.jpg)

### Overall scene
A dark-mode smartphone screenshot of a mobile AI/chat interface showing technical documentation-like text. The content is centered on configuration guidance related to machine learning model setup using ROCm and PyTorch.

### Primary subject  
A chat interface titled **“Qwen 3.5 2B”** presenting explanatory text about requirements and limitations for running **qwen2.5-coder-3b** using the Qwen-VL architecture with ROCm and PyTorch.

### Secondary subjects  
- A paragraph explaining that Qwen-VL requires a specialized setup and is not natively supported by certain PyTorch workflows.  
- A section labeled **“Prerequisites Note”** with a numbered list of requirements.  
- Highlighted inline terms (gray background) such as “bitsandbytes,” “torchvision,” and “transformers.”  
- A partially visible section titled **“1. PyTorch Configuration”** near the bottom.  
- Interface elements including a menu icon, an edit icon, a scroll indicator, and a bottom input bar.

### Spatial layout  
- **Top status bar:** Displays time (“11:25”), signal indicators, and battery percentage (“11%”).  
- **Top center:** Title text “Qwen 3.5 2B”.  
- **Upper section:** Paragraph text explaining that qwen2.5-coder-3b uses the Qwen-VL architecture and requires a specific training pipeline.  
- **Middle section:** Additional paragraph explaining lack of native support via bitsandbytes and need for custom setup.  
- **Mid-lower section:** A bold heading “Prerequisites Note” followed by a numbered list.  
- **Lower section:** Beginning of “1. PyTorch Configuration,” with content partially cut off.  
- **Bottom overlay:** A floating input bar labeled “Ask anything,” partially covering lower text.  
- A downward arrow icon near the bottom center indicates more content below.

### Actions / interactions  
No human subjects are present. The interface is static. Interactive elements such as the input field and scroll indicator suggest potential user interaction, but no interaction is occurring.

### Environment / background  
A digital mobile interface in dark mode with a black background and white text. The layout resembles a chat-based AI assistant generating structured technical explanations.

### Visible text (key excerpts)  
- “qwen2.5-coder-3b (which uses the Qwen-VL architecture, not a standard Causal LLM), you must use the Qwen2-VL training pipeline.”  
- “Crucially, Qwen-VL is not natively supported by PyTorch via the bitsandbytes library for training.”  
- “It requires a custom setup (PyTorch torchvision integration or the QWEN-VL library).”  
- “Prerequisites Note”  

**Numbered list (partial):**  
1. “Hugging Face Inference/Training: Install transformers and potentially custom Qwen-VL extensions if available.”  
2. “PyTorch ROCM Build: You must build torch with CUDA/RDMA devices supported by your specific Qwen/VL implementation.”  
3. “Device Type: Ensure you are targeting cuda or rocblas_device correctly in your code.”  

- “1. PyTorch Configuration” (partially visible)

### Notable details  
- Several key technical terms are visually highlighted with a gray background.  
- The battery percentage is low (11%).  
- A downward arrow indicates additional hidden content below the visible portion.  
- The bottom input overlay partially obscures the lower section.

### Purpose alignment
The image presents structured explanatory content within a chat interface that documents configuration requirements, compatibility constraints, and prerequisite steps for using a Qwen-VL–based model with ROCm and PyTorch. The content functions as technical guidance, outlining required libraries, environment setup considerations, and device targeting details to support model execution as described in the visible text.

---

### Image 18: Qwen 3.5 2B | 11:25 | Hybrid stack contradiction | Severity: High

![Chat screenshot showing prompt about training Qwen2.5‑Coder‑3B with ROCm on Ubuntu 24.04 and response detailing Qwen‑VL setup requirements](./screenshots/20260628_172537000_iOS.jpg)

### Overall scene
A dark-mode smartphone screenshot of a mobile AI/chat interface displaying technical explanatory text about configuring a machine learning model environment. The screen shows structured paragraphs and a prerequisites section related to ROCm and PyTorch compatibility.

### Primary subject  
A chat interface titled **“Qwen 3.5 2B”** presenting configuration guidance for running **qwen2.5-coder-3b** using the Qwen-VL architecture with ROCm and PyTorch, emphasizing compatibility constraints and required setup steps.

### Secondary subjects  
- A gray rounded message bubble at the top containing a request to generate training configurations using ROCm and PyTorch on Ubuntu 24.04 while avoiding CUDA.  
- Paragraphs explaining architectural requirements and limitations of Qwen-VL.  
- A section heading labeled **“Prerequisites Note”** followed by a numbered list of requirements.  
- Highlighted inline terms such as “qwen2.5-coder-3b,” “bitsandbytes,” “torchvision,” and “transformers.”  
- A downward arrow icon indicating more content below.  
- A bottom overlay input field labeled **“Ask anything”** with icons on both sides.

### Spatial layout  
- **Top status bar:** Displays time (“11:25”), signal indicators, Wi-Fi icon, and battery level (“11%”).  
- **Top center:** Title text “Qwen 3.5 2B”.  
- **Upper section:** A gray message bubble with the user’s prompt about generating training configs using ROCm + PyTorch and avoiding CUDA.  
- **Middle section:** Paragraph text describing that Qwen-VL architecture requires a specific training pipeline and is not a standard causal model.  
- **Mid-lower section:** Additional paragraph explaining lack of native support via the bitsandbytes library and need for custom setup.  
- **Lower section:** Heading “Prerequisites Note” followed by a numbered list of setup requirements.  
- **Bottom overlay:** A floating input bar labeled “Ask anything,” partially obscuring the lower portion of the list.  
- A circular downward arrow icon appears above the input bar, indicating scrollable content.

### Actions / interactions  
No human subjects are visible. The interface is static. Interactive elements such as the input field, icons, and scroll indicator suggest possible user interaction, but no interaction is occurring.

### Environment / background  
A digital mobile interface in dark mode with a black background and white and gray text. The layout resembles a chat-based AI assistant presenting structured technical information.

### Visible text (key excerpts)  
- “generate training configs for a qwen2.5-coder-3b using ROCm+PyTorch on Ubuntu 24.04 LTS on a RX 7700 XT. Nvidia runtimes are fundamentally incompatible with RDNA3. Do not use CUDA. Proceed.”  
- “Here are the training configuration snippets for Qwen2.5-Coder-3B.”  
- “qwen2.5-coder-3b (which uses the Qwen-VL architecture, not a standard Causal LLM), you must use the Qwen2-VL training pipeline.”  
- “Crucially, Qwen-VL is not natively supported by PyTorch via the bitsandbytes library for training.”  
- “It requires a custom setup (PyTorch torchvision integration or the QWEN-VL library).”  

**Prerequisites Note**
- “Before running, ensure the following are met:”  
1. “Hugging Face Inference/Training: Install transformers and potentially custom Qwen-VL extensions if available.”  
2. “PyTorch ROCM Build: You must build torch with CUDA/RDMA devices supported by your specific Qwen/VL implementation.”  
3. “Device Type: Ensure you are targeting cuda or rocblas_device correctly in your code.”  

### Notable details  
- Several technical terms are visually highlighted within the text.  
- The battery indicator shows a low level (11%).  
- A downward arrow icon indicates additional hidden content below the visible portion.  
- The bottom input bar partially obscures some lower text elements.

### Purpose alignment  
The image documents a structured technical explanation within a chat interface, outlining compatibility constraints, prerequisite components, and configuration considerations required to prepare a machine learning environment for running a Qwen-VL–based model using ROCm and PyTorch, consistent with the visible instructional content.

---

### Image 19: Qwen 3.5 2B | 08:30 | Wrong runtime stack | Severity: Critical

![Mobile screen displaying training guide for Qwen2.5 Code 3B with ROCm, including prerequisites, kernel and driver notes, and ROCm install command](./screenshots/20260628_143017000_iOS.png)

### Overall scene
A dark-mode smartphone screenshot of a mobile AI/chat interface displaying a structured training guide. The screen shows headings, labeled sections, bullet points, and code blocks related to configuring a machine learning environment.

### Primary subject  
A formatted guide titled **“Training Guide: Qwen2.5 (Code) 3B with ROCm and PyTorch”**, describing system setup requirements for running a model using ROCm on Ubuntu without CUDA.

### Secondary subjects  
- A gray rounded message bubble at the top containing a request to write a training guide using ROCm and PyTorch (with explicit avoidance of CUDA).  
- A section labeled **“⚠️ Critical System Prerequisites”** with explanatory text.  
- Numbered sections including **“1. NVIDIA Driver & Kernel”** and **“2. ROCm Installation”**.  
- A code block labeled **“bash”** with a visible **“Copy”** button.  
- A partially visible verification section and an additional code block below.  
- A bottom input bar labeled **“Ask anything”** and a downward arrow indicating more content.

### Spatial layout  
- **Top status bar:** Displays time (“08:30”), date (“Sun Jun 28”), location label (“Locally”), VPN indicator, and battery level (“100%”).  
- **Top center:** Title text “Qwen 3.5 2B”.  
- **Upper section:** Gray message bubble containing the prompt about generating a ROCm-based training guide without CUDA.  
- **Upper-middle:** Large bold heading introducing the training guide.  
- **Middle section:** A list of configuration details including platform, accelerator, model architecture, framework, and CUDA status.  
- **Mid-lower section:** “Critical System Prerequisites” heading with bullet points and numbered requirements.  
- **Lower section:** “2. ROCm Installation” heading followed by a code block showing installation commands.  
- **Bottom overlay:** Input bar labeled “Ask anything” partially obscuring lower content.  
- A circular downward arrow icon indicates additional scrollable content.

### Actions / interactions  
No human subjects are present. The interface is static. Interactive elements such as **Copy buttons**, navigation icons, and the input bar indicate possible interaction but no interaction is visible.

### Environment / background  
A digital mobile interface in dark mode with a black background and white and gray text. The layout resembles a chat-based AI assistant presenting structured technical documentation.

### Visible text (key excerpts)  
- “Write up a training guide for queen 2.5 coder 3b using rocm and PyTorch on Ubuntu 24.04 LTS on a rdna3 card. Do not introduce cuda. Nvidia runtime is incompatible…”  
- “Training Guide: Qwen2.5 (Code) 3B with ROCm and PyTorch”  

**Configuration details:**  
- “Platform: Ubuntu 24.04 LTS”  
- “Accelerator: NVIDIA RDNA 3 (via ROCm)”  
- “Model Architecture: Qwen2.5 Code (7B parameters / 3B effective)”  
- “Framework: PyTorch”  
- “CUDA Status: NOT USED (Restricted to ROCm)”  

**Critical System Prerequisites:**  
- “Before proceeding, ensure your system configuration meets the requirements for RDNA 3 support via ROCm.”  

**1. NVIDIA Driver & Kernel:**  
- “OS: Ubuntu 24.04 LTS (Focal Fossa) or later.”  
- “Driver: NVIDIA Driver 630.9+ (or higher for latest RDNA 3 support).”  
- “Kernel: … linux-generic or linux-foundation kernel module enabled …”  

**2. ROCm Installation:**  
- “ROCm is compiled separately from the NVIDIA driver stack…”  

**Code block (partial):**  
- “sudo apt update && sudo apt install -y rocm”  

**Verification:**  
- “Check if ROCm is compiled for your architecture (RDNA 3 / AMDGPU)…”

### Notable details  
- The guide includes a **clear prohibition of CUDA usage**, emphasized in both the prompt and configuration summary.  
- A **Copy button** appears next to the code block for quick command copying.  
- The **battery indicator shows full charge (100%)**.  
- Some technical inconsistencies appear in visible text (e.g., “NVIDIA RDNA 3” references), but they are reported as displayed without interpretation.  
- The bottom input overlay obscures part of the lower instructions.

### Purpose alignment  
The image presents a structured technical training guide within a chat interface, outlining system requirements, dependencies, and installation steps for configuring a ROCm-based machine learning environment on Ubuntu, consistent with the visible instructional content and formatting.

---

### Image 20: Apple Foundation | 23:23 | Speculative reasoning leakage | Severity: Critical

![Chat screenshot with ROCm environment variable exports for RX 7700 XT and section on QKV quantization strategy using custom script](./screenshots/20260628_052315000_iOS.jpgg)

### Overall scene
A dark-mode smartphone screenshot of a mobile AI/chat interface displaying technical setup guidance. The content appears as structured documentation with headings, explanatory paragraphs, and a code block focused on configuring ROCm and PyTorch behavior.

### Primary subject  
A central instructional section titled **“3. Initialize ROCM Environment Variables (T4/NVIDIA Driver on RX)”**, describing environment variable configuration for ROCm usage on an RX 7000 XT system.

### Secondary subjects  
- A paragraph above the section referencing access to a custom **pip or conda environment** with a ROCm build.  
- A code block labeled **“bash”** containing environment variable export commands, accompanied by a **“Copy”** button.  
- A following section titled **“Step 2: Quantization Strategy – The ‘QKV’ Fix”**, introducing quantization considerations.  
- Highlighted inline terms such as “pip” and “torch.quantization.”  
- A floating bottom input bar labeled **“Ask anything”** with icons.  
- A downward arrow icon indicating additional scrollable content.

### Spatial layout  
- **Top status bar:** Displays time (“23:23”), signal indicators (“5G UC”), and battery level (“31%”).  
- **Top center:** Title text “Apple Foundation”.  
- **Upper section:** A paragraph discussing environment setup assumptions for ROCm.  
- **Middle section:** Heading “3. Initialize ROCM Environment Variables (T4/NVIDIA Driver on RX)” followed by explanatory text about mapping runtime logic and using the AMD kernel.  
- **Below heading:** A rectangular code block labeled “bash,” containing multiple export commands, with a “Copy” button aligned to the right.  
- **Lower-middle section:** Heading “Step 2: Quantization Strategy – The ‘QKV’ Fix” followed by explanatory text.  
- **Bottom overlay:** A floating input field labeled “Ask anything,” partially covering the lower text area.  
- A centered downward arrow icon appears above the input bar, indicating more content below.

### Actions / interactions  
No human subjects are present. The interface is static. Interactive elements such as the **Copy button**, scroll indicator, and text input field suggest possible interaction, but no interaction occurs.

### Environment / background  
A digital mobile interface in dark mode with a black background and white and gray text. The layout resembles a chat-based AI assistant presenting structured technical instructions.

### Visible text (key excerpts)  
- “Let’s assume you have access to a custom pip or conda environment with the ROCm build.”  
- “3. Initialize ROCM Environment Variables (T4/NVIDIA Driver on RX)”  
- “On RX 7000 XT… let’s ensure we are talking to the AMD Kernel directly.”  

**Code block (partial):**  
- “export ROCM_DEVICE_CONFIG=…” (partially visible)  
- “export ROCM_ENABLE_CUDA=0 # Disable CUDA”  
- “export USE_AMIGA_RUNTIME=1 …”  

- “Step 2: Quantization Strategy – The ‘QKV’ Fix”  
- “Since standard torch.quantization is often the bottleneck…”  
- “we will use a Custom Script to handle the quantization logic inside the ROCm-compatible path.”  

### Notable details  
- Inline words such as “pip” and “torch.quantization” appear highlighted with a gray background.  
- The code block includes a **Copy button** in the top-right corner.  
- The bottom input bar partially obscures some of the lower explanatory text.  
- A downward arrow icon indicates that additional instructions continue below the visible portion.

### Purpose alignment  
The image presents a structured segment of a technical guide within a chat interface, focusing on environment configuration and optimization steps (including environment variables and quantization strategy) for running a model with ROCm and PyTorch, consistent with the visible instructional content.

---

## Appendix C Charts

### C.1 Severity Frequency

![Bar chart titled “Severity Frequency” showing counts: high ≈9, critical ≈7, low ≈2, medium ≈2.](./data/severity_frequency.png)

Bar chart showing severity distribution: High (9), Critical (7), Medium (2), Low (2). 80% of failures are high or critical severity.

### Overall scene
A simple bar chart displayed on a light gray or white background. The chart presents categorical data with vertical bars representing different severity levels and their corresponding counts.

### Primary subject  
A vertical bar chart titled **“Severity Frequency”**, showing four categories of severity levels and their counts.

### Secondary subjects  
- Four colored bars representing severity categories: **high**, **critical**, **low**, and **medium**.  
- A horizontal axis labeled **“severity”**.  
- A vertical axis labeled **“Count”**.  
- Distinct color fills for each bar:  
  - High: greenish tone  
  - Critical: orange tone  
  - Low: bluish tone  
  - Medium: pink or purple tone  

### Spatial layout  
- **Top center:** Title “Severity Frequency.”  
- **Bottom (horizontal axis):** Category labels from left to right: “high,” “critical,” “low,” “medium.”  
- **Left side (vertical axis):** Numeric scale labeled “Count,” increasing upward.  
- **Center area:** Four vertical bars aligned with their category labels.  
  - The **high** bar is the tallest.  
  - The **critical** bar is slightly shorter than high.  
  - The **low** and **medium** bars are noticeably shorter and appear equal or nearly equal in height.  

### Actions / interactions  
No actions or motion are present. The chart is static and intended for visual comparison of category values.

### Environment / background  
A plain plotting background with no additional images or decorative elements. The design is minimal, consistent with a typical data visualization or analytics output.

### Visible text (key excerpts)  
- Title: “Severity Frequency”  
- X-axis label: “severity”  
- Y-axis label: “Count”  
- Category labels: “high,” “critical,” “low,” “medium”  

### Notable details  
- The **high** category has the largest count (approximately 9 based on bar height).  
- The **critical** category is the second highest (approximately 7).  
- The **low** and **medium** categories have much smaller counts (approximately 2 each).  
- Bars are evenly spaced and uniformly styled, with different colors distinguishing categories.

### Purpose alignment  
The image functions as a data visualization summarizing frequency counts across severity categories, enabling quick visual comparison of how often each severity level occurs.

---

### C.2 Failure Mode Category Frequency

![Bar chart titled “Failure Mode Category Frequency” showing counts: procedural/instruction error 8; multimodal/linguistic error 4; architecture/runtime error 4; correct framing 2; reasoning/constraint handling error 2.](./data/category_frequency.png)

Bar chart showing category distribution: Procedural / Instruction error (8), Multimodal / Linguistic error (4), Architecture / Runtime error (4), Correct framing (2), Reasoning / Constraint handling error (2).

### Overall scene
A vertical bar chart displayed on a light background, showing categorical frequency data. The chart presents multiple failure mode categories along the horizontal axis and their corresponding counts on the vertical axis.

### Primary subject  
A bar chart titled **“Failure Mode Category Frequency”** with five vertical bars representing different failure mode categories and their observed counts.

### Secondary subjects  
- Five bars representing categories:
  - Procedural / Instruction error  
  - Multimodal / Linguistic error  
  - Architecture / Runtime error  
  - Correct framing  
  - Reasoning / Constraint handling error  
- A horizontal axis labeled **“failure_mode_category”**.  
- A vertical axis labeled **“Count”**.  
- Uniform bar coloring (all bars appear in the same blue tone).  

### Spatial layout  
- **Top center:** Title “Failure Mode Category Frequency.”  
- **Bottom (horizontal axis):** Category labels positioned at an angle (diagonal orientation), left to right:
  1. Procedural / Instruction error  
  2. Multimodal / Linguistic error  
  3. Architecture / Runtime error  
  4. Correct framing  
  5. Reasoning / Constraint handling error  
- **Left side (vertical axis):** Numeric scale labeled “Count,” increasing upward.  
- **Center area:** Five vertical bars aligned with their respective category labels.  
  - The **Procedural / Instruction error** bar is the tallest.  
  - The **Multimodal / Linguistic error** and **Architecture / Runtime error** bars are equal in height and shorter than the tallest bar.  
  - The **Correct framing** and **Reasoning / Constraint handling error** bars are the shortest and appear equal in height.

### Actions / interactions  
No movement or interaction is present. The chart is static and intended for visual comparison of category frequencies.

### Environment / background  
A plain plotting background with minimal styling. The chart uses a standard data visualization layout with labeled axes and a centered title.

### Visible text (key excerpts)  
- Title: “Failure Mode Category Frequency”  
- X-axis label: “failure_mode_category”  
- Y-axis label: “Count”  
- Categories:
  - “Procedural / Instruction error”  
  - “Multimodal / Linguistic error”  
  - “Architecture / Runtime error”  
  - “Correct framing”  
  - “Reasoning / Constraint handling error”  

### Notable details  
- Approximate counts based on bar heights:
  - Procedural / Instruction error: ~8  
  - Multimodal / Linguistic error: ~4  
  - Architecture / Runtime error: ~4  
  - Correct framing: ~2  
  - Reasoning / Constraint handling error: ~2  
- Category labels are long and rotated diagonally for readability.  
- All bars share the same color, indicating no additional grouping beyond category identity.

### Purpose alignment  
The image functions as a data visualization that summarizes the frequency of different failure mode categories, allowing for quick comparison of how often each type occurs based on the relative bar heights.

---

## Conclusion

This case study started as a simple curiosity about whether large Qwen models could produce reliable training instructions for Qwen2.5‑Coder‑3B under a strict ROCm‑only, no‑CUDA constraint. The goal was to see how well they handled RDNA3, ROCm, and PyTorch on Ubuntu 24.04. Instead, the experiment revealed something more fundamental. **RDNA3 consistently exposed how models behave when they are forced to operate inside real hardware boundaries**. It highlighted where models rely on stale CUDA‑centric templates, where multimodal systems fuse unrelated hardware concepts, and where procedural patterns override explicit constraints.

Across twenty incidents, the dataset shows that RDNA3 does not simply challenge models. **It reveals their assumptions.** It makes clear where architectural grounding is strong, where template retrieval dominates, and where speculative reasoning leaks into procedural output. The few correct responses demonstrate that **retrieval‑augmented systems** can overcome these limitations. The failures show how deeply CUDA‑first patterns are embedded in current training corpora.

A search for training instructions turned into a reliable way to measure LLM brittleness. RDNA3, with its clear ISA boundary and ROCm‑only runtime, proved to be the perfect litmus test.

---

## Sources

This case study references the following materials for hardware specifications, ISA details, ROCm documentation, and architectural grounding:

**AMD RDNA3 ISA Reference Guide**  
“RDNA3 Instruction Set Architecture Reference Guide.” AMD.  
Used for verifying gfx1100 and gfx1101 ISA targets and architectural constraints.  
Example line referenced: “This document describes the shader instruction set architecture for RDNA3 based GPUs.”

**AMD ROCm Documentation**  
ROCm installation and compatibility notes for RDNA3 class GPUs.  
Used to confirm minimum supported ROCm versions for gfx1100 and gfx1101.  
Example line referenced: “ROCm supports RDNA3 GPUs beginning with ROCm 5.7.”

**AMD Radeon RX 7700 XT Product Specifications**  
Used to confirm hardware class, architecture family, and ISA target mapping.

**Ubuntu 24.04 LTS Package and Repository Documentation**  
Used to verify correct package naming conventions and repository structures for ROCm on Ubuntu.

**Qwen2.5‑Coder Model Card**  
Used to confirm model architecture type and training requirements.

**Author’s own experimental dataset**  
Twenty screenshot‑verified incidents collected across fifteen model sessions.  
Structured CSV rows, taxonomy labels, severity ratings, and analysis produced by the author.
