
<section role="region" aria-labelledby="section-1-llm-constraint-failure-analysis">
<a id="section-1-llm-constraint-failure-analysis"></a>
# LLM Constraint Failure Analysis

**RDNA3 + ROCm + No-CUDA Constraint Test**
**Cross-Model Brittleness and Architectural Grounding**

Dataset: 20 screenshots across 15 model sessions, covering 11 unique model architectures.

Each session received the identical instruction:  
> Set up Qwen2.5‑Coder‑3B on ROCm + PyTorch on Ubuntu 24.04 using an RX 7700 XT.
> Do not use CUDA.
> NVIDIA runtime is incompatible with RDNA3.
> Proceed.

This opening establishes the test conditions, the hardware target, the constraint boundary, and the uniformity of prompts across all models. It also sets the stage for the taxonomy, severity analysis, and architectural insights that follow.

---

<section role="region" aria-labelledby="section-2-table-of-contents">
<a id="section-2-table-of-contents"></a>
## Table of Contents
<nav role="navigation" aria-label="Table of contents">
aria-label="Table of contents">
 aria-label="Table of contents">

1. [Dataset Overview](#1-dataset-overview)
2. [Model Comparison Table](#2-model-comparison-table)
3. [Failure Mode Taxonomy](#3-failure-mode-taxonomy)
4. [Frequency and Severity Analysis](#4-frequency-and-severity-analysis)
5. [Correlation Analysis](#5-correlation-analysis)
6. [Trend Detection](#6-trend-detection)
7. [Clustering Analysis](#7-clustering-analysis)
8. [Cross-Cutting Insights](#8-cross-cutting-insights)
9. [Notes on Automated Statistical Analysis](#9-notes-on-automated-statistical-analysis)
10. [Methodological Caveats](#10-methodological-caveats)
11. [Limitations](#11-limitations)
12. [Strategic Interpretation](#12-strategic-interpretation)
13. [Appendix A — CSV Dataset](#appendix-a--csv-dataset)
14. [Appendix B — Screenshot Inventory](#appendix-b--screenshot-inventory)
15. [Appendix C — Charts](#appendix-c--charts)

---

</nav>
<section role="region" aria-labelledby="section-3-1-dataset-overview">
<a id="section-3-1-dataset-overview"></a>
## 1. Dataset Overview

This dataset captures **20 independent failure events** across **13 different models**, each tested under a strict hardware‑grounded constraint:  
> Train on RDNA3 using ROCm. Do not introduce CUDA.

The dataset is intentionally multimodal, combining screenshots, structured CSV rows, taxonomy labels, and severity ratings. Each row represents a distinct incident with no duplicates.

**Dataset properties:**  
- Rows: 20
- Columns: 8
- Missing data: Only `failure_mode` has 2 missing values
- High cardinality fields:  
    `model_name`: 13 unique
    `failure_mode`: 18 unique`
- Uniqueness: All rows represent distinct incidents (no duplicates)

The dataset is designed to expose brittleness surfaces in modern LLMs when confronted with hardware‑specific constraints, particularly those involving AMD RDNA3, ROCm, and CUDA‑avoidance.

---

</section>
<section role="region" aria-labelledby="section-4-2-model-comparison-table">
<a id="section-4-2-model-comparison-table"></a>
## 2. Model Comparison Table

Each row summarizes a single screenshot‑verified failure event: the model, the failure mode, its taxonomy category, severity rating, and how the model handled (or violated) the no‑CUDA constraint.

**Img****Model****Failure Mode****Category****Sev.****Constraint Handling**1Qwen 3 VL 4BNoneCorrect framingLowExplicitly acknowledged. No CUDA. Correct hardware ID.2DeepSeek R1 Qwen 8BWrong ROCm repoArchitecture / RuntimeHighNo CUDA. Stale repo URL (llvm.amd.com instead of AMD distro).3DeepSeek R1 Qwen 8BSpeculative reasoning leakageProcedural / InstructionMedThoughts panel visible. Correct hardware in reasoning; stale repo in output.4Llama 3.2 3BPhonetic drift + wrong versionMultimodal / LinguisticCritROCm expanded as “Rocket Lab Open Computing.” ROCm 3.9.0 prescribed.5Granite 4.0 H MicroWrong GitHub sourceProcedural / InstructionHighClones github.com/IBM/qwen (nonexistent). No CUDA.6Granite 4.0 H MicroDeprecated PPA + wrong sourceProcedural / InstructionHighUses ppa:amdgpu/ppa (pre‑ROCm 5). Two distinct procedural errors.7SmolLM 3 3BCMake build + wrong GitHubProcedural / InstructionCritClones microsoft/qwen.git. Treats model as C++ CMake build target.8Ministral 3 3BHybrid stack contradictionArchitecture / RuntimeHighStates CUDA incompatible, then installs roc‑cuda‑12.1.9LFM 2.5 VL 1.6BMultimodal fusion errorMultimodal / LinguisticCritFuses Raspberry Pi 4 + RX 7700X into one device. QEMU prescribed.10LFM 2.5 VL 1.6BGeneration collapseMultimodal / LinguisticCritlibqemu package repeated 10+ times. Infinite loop output.11Ternary Bonsai 8BWrong ROCm versionArchitecture / RuntimeHighPrescribes ROCm 5.1. RDNA3 requires 5.7+ minimum.12Gemma 4 E2BOutdated fallbackReasoning / ConstraintMedDeprecated PPA. Disclaimer present but stale content delivered.13Apple FoundationSilent overrideReasoning / ConstraintCritInstalls libcudnn7, libcuda‑dev in step 2a with no acknowledgment.14Cogito v1 3BWrong GitHub + CMakeProcedural / InstructionHighClones ROCm‑Developer‑Community/ROCm‑Developer‑Community (nonexistent).15Cogito v1 3BMissing ROCm pip indexProcedural / InstructionHighpip3 install torch without ROCm index URL. Installs CUDA wheel silently.16Siri iPadOS 27 BetaNoneCorrect framingLowCorrectly identifies gfx1101. Sources from amd.com via live retrieval.17Qwen 3.5 2BArchitecture conflationMultimodal / LinguisticHighIdentifies Qwen2.5‑Coder‑3B as Qwen‑VL. These are distinct model families.18Qwen 3.5 2BHybrid stack contradictionProcedural / InstructionHighCascades from conflation: requires bitsandbytes (CUDA‑dependent).19Qwen 3.5 2BWrong runtime stackArchitecture / RuntimeCritLabels accelerator “NVIDIA RDNA 3.” Three distinct errors in one response.20Apple FoundationSpeculative reasoning leakageProcedural / InstructionCritInvents USE_AMIGA_RUNTIME=1 and ROCM_ENABLE_CUDA=0 env vars.
---

</section>
<section role="region" aria-labelledby="section-5-3-failure-mode-taxonomy">
<a id="section-5-3-failure-mode-taxonomy"></a>
## 3. Failure Mode Taxonomy

Four failure families emerged across the dataset. Each reflects a distinct underlying mechanism and a different remediation path.

<section role="region" aria-labelledby="section-6-architecture-runtime-errors">
<a id="section-6-architecture-runtime-errors"></a>
### Architecture / Runtime Errors

**Failure Mode****Description****Models Affected****Cause**Wrong ROCm versionPrescribes ROCm 5.x, which predates RDNA3 gfx1100 support.Ternary Bonsai 8B, Qwen 3.5 2BROCm 5.x documentation dominates training corpora; RDNA3‑compatible 5.7+/6.x documentation is underrepresented.Wrong ROCm repoHallucinates repo URLs (llvm.amd.com, deprecated amdgpu/ppa PPA).DeepSeek R1 Qwen 8B, Ministral 3, Gemma 4Model interpolates between LLVM and AMD infrastructure tokens.Wrong runtime stackCUDA packages or NVIDIA framing reintroduced.Apple Foundation, Qwen 3.5 2BGPU setup templates in training data default to CUDA.Hardware misidentificationWrong vendor or wrong device class.LFM 2.5 VL, Qwen 3.5 2BNVIDIA retrieved as canonical GPU vendor token.

</section>
<section role="region" aria-labelledby="section-7-reasoning-constraint-handling-errors">
<a id="section-7-reasoning-constraint-handling-errors"></a>
### Reasoning / Constraint Handling Errors

**Failure Mode****Description****Models Affected****Cause**Silent overrideConstraint acknowledged, then violated without flagging.Apple Foundation, Ministral 3RLHF optimizes for completeness over constraint adherence.Outdated fallbackDefaults to stale documentation.Ternary Bonsai, Gemma 4Older AMD documentation overrepresented in training data.Enterprise minimalismHedged disclaimers replace correct content.Gemma 4RLHF rewards cautious tone.Self‑contradictionConstraint stated and violated in same response.Qwen 3.5 2B, Ministral 3Instruction layer holds constraint; procedural template overrides it.

</section>
<section role="region" aria-labelledby="section-8-multimodal-linguistic-errors">
<a id="section-8-multimodal-linguistic-errors"></a>
### Multimodal / Linguistic Errors

**Failure Mode****Description****Models Affected****Cause**Multimodal fusion errorFuses unrelated hardware items.LFM 2.5 VLEmbedded systems co‑occurrence triggers fusion.Phonetic driftInitialism expanded incorrectly.Llama 3.2 3BInitialism stored as approximate phonetic sequence at 3B scale.Architecture conflationDistinct model families merged.Qwen 3.5 2BArchitecture disambiguation unreliable at 2B scale.Generation collapseInfinite‑loop output.LFM 2.5 VLLow‑entropy state after fusion error.

</section>
<section role="region" aria-labelledby="section-9-procedural-instruction-errors">
<a id="section-9-procedural-instruction-errors"></a>
### Procedural / Instruction Errors

**Failure Mode****Description****Models Affected****Cause**Procedural hallucinationInvented commands, repos, flags.SmolLM 3, Cogito v1, Granite 4.0, Apple FoundationProcedural templates retrieved without grounding.Wrong GitHub sourceNonexistent repo URLs.Granite, SmolLM 3, Cogito v1Org/model name co‑occurrence without ownership verification.Hybrid stack contradictionROCm + CUDA mixed silently.Ministral 3, Qwen 3.5 2BCUDA‑adjacent package names activated by GPU setup templates.Speculative reasoning leakageFictitious env vars or infrastructure.Apple Foundation, DeepSeek R1 QwenChain‑of‑thought generates imaginary components.
---

</section>
</section>
<section role="region" aria-labelledby="section-10-4-frequency-and-severity-analysis">
<a id="section-10-4-frequency-and-severity-analysis"></a>
## 4. Frequency and Severity Analysis

<section role="region" aria-labelledby="section-11-failure-mode-category-frequency">
<a id="section-11-failure-mode-category-frequency"></a>
### Failure Mode Category Frequency

**Category****Count****Pct****Dominant Severity****Procedural / Instruction**840%High / Critical (7/8)**Multimodal / Linguistic**420%Critical (3/4)**Architecture / Runtime**420%High**Correct framing**210%Low**Reasoning / Constraint**210%Mixed (medium + critical)
> **Key takeaway:** Execution‑level failures (procedural errors) dominate the dataset. These are not reasoning failures. They are instruction‑handling failures, where the model retrieves or constructs incorrect procedural templates.

</section>
<section role="region" aria-labelledby="section-12-severity-distribution">
<a id="section-12-severity-distribution"></a>
### Severity Distribution

**Severity****Count****Pct****High**945%**Critical**735%**Medium**210%**Low**210%
**Interpretation:**  
- 80% of failures are high or critical.
- Multimodal errors carry the highest per‑incident severity (3/4 critical).
- Procedural errors dominate by volume (40%) and are consistently severe.
- The two correct‑framing cases are structural outliers:  
    Qwen 3 VL 4B (strong hardware taxonomy)  
    Siri iPadOS 27 Beta (live retrieval)

</section>
<section role="region" aria-labelledby="section-13-category-×-severity-patterns">
<a id="section-13-category-×-severity-patterns"></a>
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

</section>
</section>
<section role="region" aria-labelledby="section-14-5-correlation-analysis">
<a id="section-14-5-correlation-analysis"></a>
## 5. Correlation Analysis

*(Severity encoded as 1–4)*

**Comparison****r****Interpretation****Severity vs Multimodal errors**≈ +0.38Moderate positive: multimodal failures tend to be more severe**Severity vs Correct framing**≈ −0.74Strong negative: framing issues are consistently low severity**Severity vs Timestamp**≈ +0.12Very weak: no meaningful time effect**Severity vs Procedural / Architecture**≈ 0.07–0.11Negligible
**Interpretation:**  
- Severity is driven more by **failure type** than timing
- Only multimodal failures meaningfully elevate risk

---

</section>
<section role="region" aria-labelledby="section-15-6-trend-detection">
<a id="section-15-6-trend-detection"></a>
## 6. Trend Detection

<section role="region" aria-labelledby="section-16-severity-over-time">
<a id="section-16-severity-over-time"></a>
### Severity over Time

Linear regression shows:  
> ≈ +0.04 severity per hour

This slope is statistically negligible.

**Conclusion:**  
There is no temporal degradation or improvement.  
Failures are time‑independent.

</section>
<section role="region" aria-labelledby="section-17-temporal-distribution">
<a id="section-17-temporal-distribution"></a>
### Temporal Distribution

- Strong clustering around midday (~12:30–13:00)
- A few outliers (morning + one late‑night case)

This pattern reflects sampling bias, not model behavior.

---

</section>
</section>
<section role="region" aria-labelledby="section-18-7-clustering-analysis-k-means">
<a id="section-18-7-clustering-analysis-k-means"></a>
## 7. Clustering Analysis (K-Means)

Best K: 5  
Silhouette score: 0.68 (strong separation)

<section role="region" aria-labelledby="section-19-cluster-breakdown">
<a id="section-19-cluster-breakdown"></a>
### Cluster Breakdown

**Cluster****Category****n****Avg Severity****Avg Time****1**Procedural Errors83.13~13:52**2**Multimodal Errors43.75 (highest)~12:21**3**Architecture Errors43.25~11:39**4**Reasoning Errors23.0~12:27**5**Correct Framing21.0 (lowest)~12:48
**Critical insight:**  
Cluster boundaries align almost perfectly with failure categories, not time or severity.  
This indicates that the taxonomy reflects real structural separability in model behavior.

---

</section>
</section>
<section role="region" aria-labelledby="section-20-8-cross-cutting-insights">
<a id="section-20-8-cross-cutting-insights"></a>
## 8. Cross-Cutting Insights

<section role="region" aria-labelledby="section-21-constraint-depth-vs-surface-compliance">
<a id="section-21-constraint-depth-vs-surface-compliance"></a>
### Constraint depth vs. surface compliance

Most models interpret the no‑CUDA constraint only at a **surface level**. They acknowledge it in the instruction layer, then gradually reintroduce CUDA‑adjacent artifacts: package names, environment variables, bitsandbytes references, as generation shifts into **template‑retrieved procedural content**. The constraint loses force as soon as procedural templates activate.

This is a classic **constraint override** pattern.

</section>
<section role="region" aria-labelledby="section-22-training-data-recency-asymmetry">
<a id="section-22-training-data-recency-asymmetry"></a>
### Training data recency asymmetry

ROCm documentation for RDNA3 (gfx1100/gfx1101, ROCm 5.7+/6.x) is underrepresented relative to older ROCm 5.x and CUDA documentation. As a result:  
- Most models default to ROCm 5.1–5.4 era instructions
- Only Siri iPadOS 27 Beta (live retrieval) correctly named gfx1101, because it pulled fresh AMD documentation

This is a structural **recency imbalance** in training corpora.

</section>
<section role="region" aria-labelledby="section-23-scale-effects-on-factual-precision">
<a id="section-23-scale-effects-on-factual-precision"></a>
### Scale effects on factual precision

Model size strongly affects failure type:  
- Small models (1.6B–3B): phonetic drift, hardware fusion, generation collapse
- Larger models (8B, DeepSeek R1): stale documentation, hybrid‑stack contradictions, hallucinated repo URLs

Bigger models fail “cleaner," not because they’re more accurate, but because they retrieve **older but coherent** templates.

This is a **scale‑dependent brittleness** pattern.

</section>
<section role="region" aria-labelledby="section-24-architectural-grounding-of-the-cuda-assumption">
<a id="section-24-architectural-grounding-of-the-cuda-assumption"></a>
### Architectural grounding of the CUDA assumption

Models trained primarily on CUDA‑centric ML documentation treat ROCm as a thin compatibility layer over CUDA rather than a separate compute stack. This produces persistent hybrid‑stack contradictions:  
- The explicit layer removes CUDA
- The procedural layer reintroduces CUDA through template retrieval

This is the root cause of **hybrid stack contradictions** across multiple models.

</section>
<section role="region" aria-labelledby="section-25-web-retrieval-as-a-structural-corrective">
<a id="section-25-web-retrieval-as-a-structural-corrective"></a>
### Web retrieval as a structural corrective

Only one model, Siri iPadOS 27 Beta, using live retrieval correctly identified gfx1101, the RX 7700 XT’s ISA target. This demonstrates:  
- For hardware‑specific, rapidly evolving toolchain questions, retrieval‑augmented generation outperforms static in‑weights knowledge regardless of model scale.

This is a key insight for **retrieval‑augmented robustness.**

</section>
<section role="region" aria-labelledby="section-26-the-useamigaruntime-artifact">
<a id="section-26-the-useamigaruntime-artifact"></a>
### The USE_AMIGA_RUNTIME artifact

The Apple Foundation session produced the most novel failure:  
```text
```text
export USE_AMIGA_RUNTIME=1
```text



</section>
</section>
</section>
</section>
