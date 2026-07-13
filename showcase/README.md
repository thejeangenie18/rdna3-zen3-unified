
<section role="region" aria-labelledby="section-1-unlocking-rdna3-for-ai-workloads">
<a id="section-1-unlocking-rdna3-for-ai-workloads"></a>

# Unlocking RDNA3 for AI Workloads

<section role="region" aria-labelledby="section-2-isa-level-hazard-documentation-a-stable-qlora-pipeline-and-an-unexpected-research-finding-in-accessibility-structured-corpora">
<a id="section-2-isa-level-hazard-documentation-a-stable-qlora-pipeline-and-an-unexpected-research-finding-in-accessibility-structured-corpora"></a>

## ISA-Level Hazard Documentation, a Stable QLoRA Pipeline, and an Unexpected Research Finding in Accessibility-Structured Corpora

> "The internet was built for disabled people. AI wasn't."

---

**AMD DEVELOPER SHOWCASE**  
*Community Submission*

Submitted by: Jillian (JG18)  
jg@jg18.dev · jg18.dev
Colorado, USA · June 2026

*Hardware: AMD Radeon RX 7700 XT (gfx1101), XFX Speedster QICK 319* 

---

**NOT AMD OFFICIAL DOCUMENTATION. INDEPENDENT COMMUNITY RESEARCH.**

---

</section>
<section role="region" aria-labelledby="section-3-table-of-contents">
<a id="section-3-table-of-contents"></a>

## Table of Contents
<nav role="navigation" aria-label="Table of contents">
aria-label="Table of contents">
 aria-label="Table of contents">

- [Unlocking RDNA3 for AI Workloads](#unlocking-rdna3-for-ai-workloads)
  - [ISA-Level Hazard Documentation, a Stable QLoRA Pipeline, and an Unexpected Research Finding in Accessibility-Structured Corpora](#isa-level-hazard-documentation-a-stable-qlora-pipeline-and-an-unexpected-research-finding-in-accessibility-structured-corpora)
  - [1. Executive Summary](#1-executive-summary)
  - [2. What This Submission Contains](#2-what-this-submission-contains)
  - [3. The Problem: Two Communities, One Pattern of Silent Failure](#3-the-problem-two-communities-one-pattern-of-silent-failure)
    - [3.1 The Framework Assumption Problem](#31-the-framework-assumption-problem)
    - [3.2 The Structural Parallel My Community Identified](#32-the-structural-parallel-my-community-identified)
  - [4. Why This Matters for the AMD Community](#4-why-this-matters-for-the-amd-community)
  - [5. The Method: Community Driven and ISA Grounded](#5-the-method-community-driven-and-isa-grounded)
    - [5.1 How Community Input Shaped the Technical Work](#51-how-community-input-shaped-the-technical-work)
  - [6. Hardware and Software Configuration](#6-hardware-and-software-configuration)
  - [7. CPU Environmental Fixes (Zen 3 / Ryzen 5700X3D)](#7-cpu-environmental-fixes-zen-3-ryzen-5700x3d)
    - [7.1 Required BIOS Level Settings](#71-required-bios-level-settings)
    - [7.2 Required Kernel Parameters](#72-required-kernel-parameters)
  - [8. Core Technical Contributions: The Seven ISA Hazards](#8-core-technical-contributions-the-seven-isa-hazards)
    - [8.1 Hazard 1: WMMA V_NOP Dependency Hazard](#81-hazard-1-wmma-vnop-dependency-hazard)
    - [8.2 Hazard 2: EXEC Mask Desynchronization](#82-hazard-2-exec-mask-desynchronization)
    - [8.3 Hazard 3: S_BARRIER Not Draining Memory Counters](#83-sbarrier-not-draining-memory-counters)
    - [8.4 Hazard 4: VScnt Store Visibility Issues](#84-hazard-4-vscnt-store-visibility-issues)
    - [8.5 Hazard 5: VOPD Silently Skipping in Wave64](#85-hazard-5-vopd-silently-skipping-in-wave64)
    - [8.6 Hazard 6: SDMA Behavior Under Load](#86-hazard-6-sdma-behavior-under-load)
    - [8.7 Hazard 7: Waitcnt Misalignment Patterns](#87-hazard-7-waitcnt-misalignment-patterns)
      - [8.7.1 FLAT Requires Full S_WAITCNT(0)](#871-flat-requires-full-swaitcnt0)
      - [8.7.2 SMEM Partial Waits Are Invalid](#872-smem-partial-waits-are-invalid)
      - [8.7.3 GFX10 to GFX11 Breaking Change: dlc=1 Semantics Inverted](#873-gfx10-to-gfx11-breaking-change-dlc1-semantics-inverted)
  - [9. ROCm Version Comparison: 7.2.1 vs 7.2.4](#9-rocm-version-comparison-721-vs-724)
  - [10. ROCm 7.2.4 Validation Run Results](#10-rocm-724-validation-run-results)
  - [11. The Stable RDNA3 QLoRA Pipeline](#11-the-stable-rdna3-qlora-pipeline)
    - [11.1 Core Configuration Principles](#111-core-configuration-principles)
    - [11.2 Critical Environment Variables](#112-critical-environment-variables)
    - [11.3 Memory Aligned Data Pipeline](#113-memory-aligned-data-pipeline)
    - [11.4 Deterministic Training Path](#114-deterministic-training-path)
    - [11.5 Validated Training Results](#115-validated-training-results)
  - [12. The Unexpected Finding: Accessibility Structured Corpora](#12-the-unexpected-finding-accessibility-structured-corpora)
  - [13. Novel LLM Behavioral Phenomenas Observed](#13-novel-llm-behavioral-phenomenas-observed)
    - [13.1 Corpus Induced Conservative Silence](#131-corpus-induced-conservative-silence)
    - [13.2 Meta Cognitive Self Awareness](#132-meta-cognitive-self-awareness)
    - [13.3 Enterprise Guardrail Abort Cascade](#133-enterprise-guardrail-abort-cascade)
    - [13.4 Constraint Induced Echo Loop](#134-constraint-induced-echo-loop)
    - [13.5 Accessibility Context Hard Freeze](#135-accessibility-context-hard-freeze)
    - [13.6 Architecture Contradiction Cognitive Crash](#136-architecture-contradiction-cognitive-crash)
    - [13.7 Constraint Override Under Training Pressure](#137-constraint-override-under-training-pressure)

---

</nav>
<section role="region" aria-labelledby="section-4-1-executive-summary">
<a id="section-4-1-executive-summary"></a>

## 1. Executive Summary

That opening line came from within my own disability and accessibility community. It reframed the entire project. The internet's foundational accessibility features (semantic structure, keyboard navigation, and screen reader compatibility) were created because disabled people needed them. Those same structural properties turn out to be exactly what AI systems need to produce reliable and deterministic output. The community recognized the pattern long before the research confirmed it.

RDNA3 consumer GPUs were often dismissed for AI workloads. The issue was not the hardware. The issue was that the frameworks running on top of it were violating ISA level rules that AMD's 609 page Shader Instruction Set Architecture reference describes in detail. This submission presents:  
- twelve documented ML training runs on a consumer RX 7700 XT
- a systematic extraction of RDNA3 specific hazards
- a reproducible QLoRA pipeline that avoids those hazards
- an unexpected research finding about accessibility structured corpora

The work began with a practical need: building assistive technology for disabled users on consumer AMD hardware because the tools did not exist. My disability community was the first to recognize the patterns of silent failure in healthcare systems, benefits systems, scheduling systems, and eventually in the AI models I was building to serve them. Their lived experience revealed gaps that hardware tools, AI frameworks, and institutional systems all missed. Their feedback shaped the architecture of Spoonie Helper, the training corpus, and the debugging priorities. Their insights were as critical as the AMD developer community's technical contributions.

**Central finding:**  
The 609 page AMD RDNA3 ISA is not supplementary reading. It is the key to unlocking RDNA3's AI potential. Every silent failure documented here has a corresponding rule in the ISA that, when followed, prevents it. My community taught me the stakes. AMD's ISA taught me the mechanism.

---

</section>
<section role="region" aria-labelledby="section-5-2-what-this-submission-contains">
<a id="section-5-2-what-this-submission-contains"></a>

## 2. What This Submission Contains

This submission includes the following components:  
- Seven documented ISA level hazards with root cause analysis and fix status across ROCm versions
- A ROCm 7.2.1 vs 7.2.4 comparison documenting which hazards were resolved and which require manual workarounds
- A reproducible, RDNA3 safe QLoRA pipeline configuration validated across multiple training runs
- A research finding showing that accessibility structured corpora produce more deterministic LLM behavior
- Community acknowledgments including disability community members, beatek, thestrategygenius, and AMD AI Academy
- Spoonie Helper, the assistive technology personal project that motivated the research
- A three model architecture (Qwen2.5 Coder 3B, Qwen2.5 3B, TinyLlama) with distinct training roles: coding foundation, ADA and accessibility law, and schema structure
- **Five LLM behavioral phenomena** observed across multiple AI systems including Claude Code, Office Agent Frontier, a consumer health AI platform, and an enterprise productivity platform, plus one production field case. These include:  
- Corpus Induced Conservative Silence
- Meta Cognitive Self Awareness
- Enterprise Guardrail Abort Cascade
- Constraint Induced Echo Loop
- Accessibility Context Hard Freeze

These behaviors were observed independently across systems. Only the ones reproducible in my own environment are included in the technical analysis.

---

</section>
<section role="region" aria-labelledby="section-6-3-the-problem-two-communities-one-pattern-of-silent-failure">
<a id="section-6-3-the-problem-two-communities-one-pattern-of-silent-failure"></a>

## 3. The Problem: Two Communities, One Pattern of Silent Failure

This project began at the intersection of two communities that rarely appear in the same technical document: the AMD developer community and the disability and accessibility community. Both were experiencing the same failure mode. Neither had the full picture.

**Community context:**  
My disability community members were the first to name the pattern. They had been living it for years: in healthcare portals that failed silently, in benefits systems that processed their requests and returned nothing, and in AI tools that generated confident, fluent, and completely wrong answers about their rights. They did not have the hardware vocabulary to call it a silent failure mode. But they knew exactly what it felt like. The system appeared to work, and the harm was invisible until it was not.

When developers attempted to run modern AI workloads such as QLoRA fine tuning, FlashAttention, and Triton generated kernels on RDNA3 consumer GPUs, they encountered a consistent pattern of failures:  
- infinite stalls with no error output
- NaN gradients appearing unpredictably after hundreds of stable steps
- silent output corruption producing numerically plausible but incorrect attention scores
- hallucination loops during evaluation with no corresponding signal in the logs

The community conclusion was understandable: RDNA3 is not suitable for AI training. The hardware was blamed. The real cause was elsewhere.

> **ROOT CAUSE:**  RDNA3 was not failing because the hardware was incapable. It was failing because every major ML framework, including Triton, FlashAttention, and their PyTorch backends, was violating RDNA3 specific ISA rules that differ fundamentally from CUDA and NVIDIA semantics and from CDNA and Instinct semantics.

<section role="region" aria-labelledby="section-7-31-the-framework-assumption-problem">
<a id="section-7-31-the-framework-assumption-problem"></a>

### 3.1 The Framework Assumption Problem

Triton's kernel generator, FlashAttention's fused attention implementation, and the PyTorch ROCm backend were all designed with NVIDIA's memory model as the implicit reference. RDNA3's memory model is different in specific, non obvious, and consequential ways:  
- RDNA3 executes natively in Wave32, not Wave64. Frameworks that emit Wave64 kernels silently lose VOPD dual issue throughput.
- RDNA3's S_BARRIER does not drain memory counters. Frameworks that treat it like CUDA's syncthreads introduce data races.
- RDNA3 tracks stores in a separate VScnt counter that S_WAITCNT does not drain. Frameworks that omit S_WAITCNT_VSCNT produce silent write loss.
- RDNA3's WMMA instruction overrides the EXEC mask. Frameworks that use predication for partial tiles produce incorrect results.
- RDNA3's WMMA requires a V_NOP bubble between dependent instructions. Frameworks that omit this bubble produce silent numerical corruption.

None of these failures announce themselves. No exception is thrown. No warning appears in the logs. The model trains. The loss curve descends. The checkpoint saves cleanly. The output is wrong.

</section>
<section role="region" aria-labelledby="section-8-32-the-structural-parallel-my-community-identified">
<a id="section-8-32-the-structural-parallel-my-community-identified"></a>

### 3.2 The Structural Parallel My Community Identified

My disability community members had been describing this exact failure mode for years. Not in GPU kernel terms, but in lived experience terms. A healthcare portal that accepted their accommodation request and filed it nowhere. A benefits system that processed their application and returned a confirmation that meant nothing. An AI assistant that generated a fluent and confident summary of their legal rights that was entirely fabricated.

The information existed. The structure to surface it did not. The failures were preventable. This became a recurring theme. My community articulated it first, and the ISA research confirmed it at the hardware level.

> **Preventable failure:** Community members repeatedly pointed out that the information existed, the structure to surface it did not, and the failures were preventable. This is not a metaphor for the ISA hazards. It is the same architectural failure expressed at a different layer of the stack.

---

</section>
</section>
<section role="region" aria-labelledby="section-9-4-why-this-matters-for-the-amd-community">
<a id="section-9-4-why-this-matters-for-the-amd-community"></a>

## 4. Why This Matters for the AMD Community

Every RDNA3 developer who encountered these failures and concluded that AMD GPUs do not work for AI was correct about the symptom and incorrect about the cause. The hardware is capable. The ISA is precise. The documentation exists. What was missing was a systematic extraction of the rules that frameworks were violating, and a validated configuration that avoids them.

This submission provides both.

---

</section>
<section role="region" aria-labelledby="section-10-5-the-method-community-driven-and-isa-grounded">
<a id="section-10-5-the-method-community-driven-and-isa-grounded"></a>

## 5. The Method: Community Driven and ISA Grounded

The research methodology was shaped by two communities at the same time. The disability community defined the stakes and the use case. The AMD developer community provided the technical vocabulary and the debugging infrastructure. The ISA provided the ground truth.

**Community drove the architecture:**  
My community's needs drove the choice of consumer AMD hardware. This was not a budget compromise. It was the only viable architecture for local, private assistive technology on a fixed income. Their insistence on deterministic and predictable model behavior shaped the debugging priorities. Their lived experience validated the ISA level findings by confirming that the failure modes I was documenting at the hardware level were the same failure modes they had been experiencing at the application level for years.

The AMD RDNA3 Shader Instruction Set Architecture Reference Guide (February 2023, revised August 2023) is 609 pages. It is precise, technically coherent, and largely unread by the ML community. The extraction process proceeded in seven structured parts across June 2026, covering wavefront execution, VGPR pressure and occupancy, LDS behavior, memory model and fencing, WMMA and MFMA semantics, dual issue constraints, and address space hazards. Each section was cross referenced against four authoritative source streams: the ISA reference itself, the LLVM AMDGPUUsage compiler documentation for GFX11, the ROCm official documentation, and the PyTorch ROCm release notes.

**Methodology insight:**  
The ISA documents every failure mode described in this submission. The rules are not hidden. They are not ambiguous. They are simply not read. The gap between the ISA and the frameworks running on top of it is the entire source of RDNA3's reputation for AI instability.*

<section role="region" aria-labelledby="section-11-51-how-community-input-shaped-the-technical-work">
<a id="section-11-51-how-community-input-shaped-the-technical-work"></a>

### 5.1 How Community Input Shaped the Technical Work

The disability community's architectural guidance was not user feedback. It was the specification. Specifically:  
- The decision to build local first assistive technology came directly from community members who could not afford cloud compute subscriptions and had privacy requirements that made cloud based AI tools inappropriate for sensitive accessibility and medical information.
- The need for deterministic and predictable model behavior was a community requirement before it was a technical finding. Community members needed a model that gave the same answer to the same question because inconsistent answers about their legal rights caused real harm.
- The discovery that accessibility structured corpora reduce hallucinations emerged because the corpus was structured for community members who required it. This was not an academic exercise. The finding was a side effect of building correctly.
- The identification of real world failure modes that mirror ISA hazards came from community members describing their experiences with healthcare and benefits systems. Their descriptions were structurally identical to the hardware failure modes I was documenting.
- The insistence on transparency, explicit rules, and documented structure was a community value before it was an engineering principle. Community members had been burned by systems that operated on undocumented assumptions. They required systems that stated their rules explicitly.

> **ENGINEERING RESPONSIBILITY:** Community members emphasized explicit rules, predictable behavior, transparent architecture, and systems that do not assume a default user. This aligns precisely with the RDNA3 ISA's explicit structure. The ISA does not assume a default user. It documents every rule. It states every constraint. It is the engineering equivalent of what my community has been asking for from every system they interact with.

---

</section>
</section>
<section role="region" aria-labelledby="section-12-6-hardware-and-software-configuration">
<a id="section-12-6-hardware-and-software-configuration"></a>

## 6. Hardware and Software Configuration

| **Component** | **Specification** |
| --- | --- |
| GPU | AMD Radeon RX 7700 XT (gfx1101), XFX Speedster QICK 319 |
| CPU | AMD Ryzen 5700X3D (Zen 3) |
| VRAM | 12 GB GDDR6 |
| OS | Ubuntu 24.04 LTS, Linux kernel 6.8 |
| ROCm Baseline | 7.2.1 and 7.2.4 |
| Primary Test Versions | ROCm 7.2.1 (hazard baseline) and ROCm 7.2.4 (partial fix) |
| Training Framework | Transformers, Accelerate, and PEFT (standard QLoRA adapters) |
| Models Trained | TinyLlama, Qwen2.5 3B, Qwen2.5 Coder 3B |
| Training Runs Documented | 12 structured runs across May and June 2026 |
---

</section>
<section role="region" aria-labelledby="section-13-7-cpu-environmental-fixes-zen-3-ryzen-5700x3d">
<a id="section-13-7-cpu-environmental-fixes-zen-3-ryzen-5700x3d"></a>

## 7. CPU Environmental Fixes (Zen 3 / Ryzen 5700X3D)

A critical finding was that RDNA3 instability is not exclusively a GPU side issue. The Ryzen 5700X3D required specific CPU side environmental fixes before stable training was achievable. These were derived from AMD's Ryzen Processor Software Optimization guide.

<section role="region" aria-labelledby="section-14-71-required-bios-level-settings">
<a id="section-14-71-required-bios-level-settings"></a>

### 7.1 Required BIOS Level Settings

- Disable Global C States. Prevents frequency collapse stalls during GPU kernel dispatch.
- Disable ASPM. Removes PCIe link state latency that destabilizes RDNA3 SDMA.
- Disable Spread Spectrum. Avoids clock jitter during long matmul bursts.
- Enable SVM and IOMMU (set to Enabled, not Auto). Required for ROCm correctness and deterministic DMA mapping.
- Set DRAM to XMP or 3200. Provides stable memory timing for dataloader throughput.

</section>
<section role="region" aria-labelledby="section-15-72-required-kernel-parameters">
<a id="section-15-72-required-kernel-parameters"></a>

### 7.2 Required Kernel Parameters

```
amd_iommu=on iommu=pt pcie_aspm=off processor.max_cstate=1
```

These settings eliminate CPU side amplification of GPU side hazards. Without them, RDNA3 WMMA dependency bubbles, EXEC masking requirements, and FLAT waitcnt rules interact badly with Linux CPU power saving states, aggressive frequency scaling, and PCIe ASPM latency penalties.

---

## 8. Core Technical Contributions: The Seven ISA Hazards

The following seven hazards were discovered, validated, and documented through systematic ISA extraction and empirical training runs. Each caused silent failures in AI workloads. No exception. No warning. No NaN flag. The output continued, wrong.

**Systemic harm:**  
My community recognized this failure mode immediately when I described it. The system appeared to work. The harm was invisible until it was not. That is the definition of a silent failure, and it is the failure mode that disproportionately harms people who cannot afford to discover the error after the fact.

### 8.1 Hazard 1: WMMA V_NOP Dependency Hazard

**ISA Reference: §5.4 / §7.7**

RDNA3 WMMA instructions require at least one VALU instruction or V_NOP between dependent WMMA operations that share data. The hardware does not insert this gap automatically.

**Critical warning:**  
Dependent WMMA instructions must be separated by at least one VALU or V_NOP. Omitting this bubble produces silent numerical corruption. No error. No NaN. Just wrong numbers produced at full speed with a normal looking loss curve.

Triton's kernel generator does not insert this bubble. Every transformer forward and backward pass that chains WMMA operations through Triton on RDNA3 is affected.  
- Status in ROCm 7.2.1: Unfixed. Manual ISA level workaround required.
- Status in ROCm 7.2.4: Improved WMMA and MFMA dependency handling confirmed.

### 8.2 Hazard 2: EXEC Mask Desynchronization

**ISA Reference: §5.4.3 / §3.6–3.7**

RDNA3 WMMA overrides the EXEC mask. The hardware saves the current EXEC value, forces EXEC to all ones, executes the WMMA instruction across all 32 lanes, then restores the saved EXEC value. WMMA is never skipped, even when EXEC is zero.

**Critical warning:**  
Triton uses predication for partial tiles. On RDNA3, WMMA executes regardless of predication state. Every WMMA instruction in a divergent branch executes across all 32 lanes, producing incorrect results for partial tiles with no diagnostic output.

In Wave64 mode, if an SGPR is both read and written by an instruction, both passes use the pre instruction SGPR state. The write from pass 1 does not propagate into pass 2 in time. This produces unpredictable results with no exception and no NaN.  
- Status in ROCm 7.2.1: Unfixed. EXEC mask restoration not enforced before WMMA.
- Status in ROCm 7.2.4: Corrected EXEC mask restoration confirmed.

### 8.3 Hazard 3: S_BARRIER Not Draining Memory Counters

**ISA Reference: §5.5 / §8.3**

This is the most dangerous misconception ported from CUDA. The RDNA3 ISA states:

**ISA quote:**  
"Barrier instructions do not wait for any counters to go to zero before issuing."

S_BARRIER synchronizes execution order across waves but does not drain the LDS operation counter. The pattern DS_WRITE → S_BARRIER → DS_READ is a data race if lgkmcnt has not reached zero before the barrier.

The correct safe pattern is:  
```
DS_WRITE → S_WAITCNT lgkmcnt(0) → S_BARRIER → DS_READ
```

Triton treats S_BARRIER like CUDA syncthreads. On RDNA3, they are not equivalent.  
- Status in ROCm 7.2.1: Unfixed. Triton emits S_BARRIER without preceding lgkmcnt(0).
- Status in ROCm 7.2.4: More complete waitcnt insertion for FLAT and SMEM confirmed.

</section>
<section role="region" aria-labelledby="section-16-84-hazard-4-vscnt-store-visibility-issues">
<a id="section-16-84-hazard-4-vscnt-store-visibility-issues"></a>

### 8.4 Hazard 4: VScnt Store Visibility Issues

**ISA Reference: §8.2 / §4.2**

GFX11 tracks outstanding memory operations through four independent counters: VMcnt, VScnt, LGKMcnt, and EXPcnt.

**Critical warning:**  
S_WAITCNT vmcnt(0) lgkmcnt(0) does not drain VScnt. Any outstanding vector stores remain in flight. Kernels that perform stores must issue:   
```
S_WAITCNT_VSCNT null, 0
```

Omitting it causes silent write loss. Stores issued near the end of kernel execution may never complete before the wave terminates.  
- Status in ROCm 7.2.1: Unfixed. VScnt drain not emitted by Triton.
- Status in ROCm 7.2.4: Improved. ROCm native kernels handle VScnt correctly. Triton path improved.

### 8.5 Hazard 5: VOPD Silently Skipping in Wave64

**ISA Reference: §7.6 / §2.1**

RDNA3 (GFX11) executes natively in Wave32 mode. VOPD (Vector Operation Dual Dispatch) dual issue is a Wave32 only feature that doubles throughput for specific vector pairings. In Wave64 mode, VOPD instructions are silently skipped.

**Critical warning:**  
VOPD dual issue instructions are silently skipped on Wave64. No error is raised, no diagnostic is emitted, and no performance counter increments. Code that relies on VOPD for throughput and is executed in a Wave64 kernel will run at roughly half the expected throughput with no indication that anything is wrong.

Triton's autotuner may emit Wave64 by default on RDNA3 targets without explicit guidance. If the emitted kernel contains VOPD instructions, those instructions silently become no ops, reducing throughput by up to 2x with no diagnostic output.  
- Status in ROCm 7.2.1: Unfixed. Wave64 emission without VOPD awareness.
- Status in ROCm 7.2.4: Improved. Triton backend emits fewer RDNA3 unsafe kernels. Wave32 targeting improved.

### 8.6 Hazard 6: SDMA Behavior Under Load

**ISA Reference: §5.4 / §4.5 / §5.3 (emergent behavior, not fully documented)**

This is the most significant undocumented behavior observed across all training runs. SDMA (System DMA) must be enabled for stable QLoRA training on RDNA3. Disabling SDMA causes random hangs, FLAT_SCRATCH faults, memory corruption, and deadlocks in WMMA to FLAT transitions.

Empirical evidence across twelve training runs shows that SDMA participates in L2 cache invalidation, global memory ordering, FLAT_SCRATCH coherency, EXEC mask restoration, and prevention of WMMA to FLAT deadlocks. This behavior is not documented in the ISA but is consistently reproducible.

Undocumented behavior:  
SDMA's role in maintaining coherency during compute workloads appears to be an emergent architectural behavior unique to RDNA3. It is not described in the ISA reference. It was discovered empirically by observing that every training run with SDMA disabled produced deadlocks, and every run with SDMA enabled was stable.  
- Status in ROCm 7.2.1: Unfixed. SDMA must be manually enabled. No framework guidance.
- Status in ROCm 7.2.4: Confirmed stable when SDMA is enabled.

### 8.7 Hazard 7: Waitcnt Misalignment Patterns

**ISA Reference: §8.2 / §4.4**

RDNA3 requires specific waitcnt patterns that differ from both CUDA and previous AMD architectures. Two critical misalignment patterns were documented.

### 8.7.1 FLAT Requires Full S_WAITCNT(0)

FLAT instructions increment both VMcnt and LGKMcnt. Triton uses partial waits after FLAT operations, creating race conditions and stalls. The only safe pattern after FLAT is a full:  
```
S_WAITCNT vmcnt(0) lgkmcnt(0)
```

</section>
<section role="region" aria-labelledby="section-17-872-smem-partial-waits-are-invalid">
<a id="section-17-872-smem-partial-waits-are-invalid"></a>

### 8.7.2 SMEM Partial Waits Are Invalid

SMEM operations may complete out of order relative to their issue sequence. The ISA states that because SMEM instructions can return out of order, the only sensible S_WAITCNT value after SMEM is:  
```
lgkmcnt(0)
```
Triton does not enforce this, producing stale descriptor loads.

### 8.7.3 GFX10 to GFX11 Breaking Change: dlc=1 Semantics Inverted

**Critical warning:**  
The dlc=1 bit in VMEM instruction encoding has inverted semantics between GFX10 and GFX11. Code ported from GFX10 without awareness of this inversion will silently exhibit incorrect caching behavior on RDNA3. Loads intended as monotonic will be treated as non temporal, and vice versa. No exception is raised.  
- Status in ROCm 7.2.1: Unfixed. Partial waits and dlc inversion not corrected.
- Status in ROCm 7.2.4: Improved. More complete waitcnt insertion. dlc handling improved.

---

## 9. ROCm Version Comparison: 7.2.1 vs 7.2.4

The following table documents the status of each hazard across the two ROCm versions tested. This comparison is based on empirical training runs and behavioral observation, not AMD release notes alone.

| **Hazard** | **ROCm 7.2.1 Status** | **ROCm 7.2.4 Status** | **Manual Workaround Required** |
| --- | --- | --- | --- |
| WMMA V_NOP Dependency | Unfixed. Silent corruption in chained WMMA. | Improved. Dependency handling corrected. | No (if using ROCm native kernels) |
| EXEC Mask Desync | Unfixed. Predicated WMMA tiles incorrect. | Fixed. EXEC restoration enforced. | No |
| S_BARRIER Not a Fence | Unfixed. Data races in LDS patterns. | Improved. Waitcnt insertion more complete. | Yes. Avoid Triton attention kernels. |
| VScnt Store Visibility | Unfixed. Silent write loss at kernel end. | Improved. ROCm native kernels correct. | Yes. Avoid Triton. Use rocBLAS or hipBLAS. |
| VOPD Silent Skip (Wave64) | Unfixed. Throughput loss with no warning. | Improved. Fewer Wave64 emissions. | Yes. Explicitly target Wave32. |
| SDMA Behavior Under Load | Unfixed. Must be manually enabled. | Confirmed stable when enabled. | No (verify SDMA is not disabled). |
| Waitcnt Misalignment | Unfixed. Partial waits and dlc inversion. | Improved. More complete insertion. | Yes. Avoid FLAT in Triton hot paths. |


**ROCm 7.2.4 milestone:**  
ROCm 7.2.4 represents the first version of ROCm suitable for stable, multi hour QLoRA training on consumer RDNA3 hardware. The first end to end validation run on ROCm 7.2.4 (Qwen2.5 Coder 3B, 27,224 line code dataset, LoRA rank 64, NF4 quantization) completed with zero hazards observed. No MFMA hazards, no EXEC mask desync, no waitcnt fence issues, no SDMA stalls, no NaNs, and no divergence.

---

## 10. ROCm 7.2.4 Validation Run Results

| **Metric** | **Value** |
| --- | --- |
| Model | Qwen2.5 Coder 3B |
| Dataset | 27,224 line code dataset |
| LoRA Rank and Quantization | Rank 64, NF4 |
| Starting Loss | 0.7183 |
| Final Loss | 0.2882 (delta 0.4301) |
| Runtime | 13,157.7 seconds (about 219.3 minutes) |
| VRAM Used and Peak | 7.15 GB and 9.85 GB |
| GPU Faults or Silent Failures | None |
---

## 11. The Stable RDNA3 QLoRA Pipeline

The following configuration is the result of twelve training runs, systematic ISA extraction, and community collaboration. Both the AMD developer community and the disability community shaped the architecture. It is reproducible, RDNA3 safe, and validated across TinyLlama, Qwen2.5 3B, and Qwen2.5 Coder 3B. It is the most practically useful contribution in this submission for RDNA3 developers attempting AI workloads today.

**Why it works:**  
This configuration works because it respects the RDNA3 ISA rules for WMMA and MFMA, EXEC masking, FLAT and SMEM ordering, and LDS usage. It uses ROCm native libraries that already encode those rules in their kernels. It avoids every framework that violates them.

### 11.1 Core Configuration Principles

- **No Triton kernels**. Triton's AMD backend violates WMMA dependency, EXEC masking, FLAT waitcnt, and LDS rules on RDNA3.
- **No FlashAttention Triton backend**. Use CK (Composable Kernel) backend only if FlashAttention is required.
- **ROCm native matmuls only**. rocBLAS, hipBLAS, and MIOpen implement correct RDNA3 ordering, waitcnt, and LDS rules.
-** BF16 compute with FP32 accumulators**. BF16 halves VGPR footprint. FP32 accumulator avoids denorm flushing in WMMA paths.
- **Standard PEFT QLoRA adapters**. No fused kernels. No custom WMMA implementations.
- **Transformers with Accelerate only**. No custom kernel injection.

### 11.2 Critical Environment Variables

```
# Target gfx1101 explicitly: prevents Wave64 emission
export PYTORCH_ROCM_ARCH=gfx1101

# Disable Triton: route all ops through ROCm-native kernels
export TRITON_DISABLE=1

# Use CK backend for FlashAttention if required
export FLASH_ATTENTION_TRITON_AMD_ENABLE=0

# Enable SDMA: required for L2 coherency and WMMA→FLAT stability
# (Do NOT set HSA_ENABLE_SDMA=0)

# hipBLASLt is not stable on gfx1101: force hipBLAS fallback
export HIPBLASLT_DISABLE=1

# Deterministic operations
export CUBLAS_WORKSPACE_CONFIG=:4096:8
export PYTHONHASHSEED=42
```

</section>
<section role="region" aria-labelledby="section-18-113-memory-aligned-data-pipeline">
<a id="section-18-113-memory-aligned-data-pipeline"></a>

### 11.3 Memory Aligned Data Pipeline

- Use DataLoader with pin_memory=True and num_workers=4.
- Pad all sequence lengths to multiples of 16 to align with WMMA 16x16x16 tile size.
- Use BF16 tokenizer outputs to avoid FP16 to BF16 conversion overhead.
- Set gradient_checkpointing=True for sequences longer than 512 tokens to reduce VGPR pressure below the 256 VGPR occupancy cliff.

</section>
<section role="region" aria-labelledby="section-19-114-deterministic-training-path">
<a id="section-19-114-deterministic-training-path"></a>

### 11.4 Deterministic Training Path

Determinism was a community requirement before it was a technical goal. Community members needed a model that gave the same answer to the same question.  
- Set seed consistently: random.seed(42), numpy.seed(42), torch.manual_seed(42).
- Use gradient_accumulation_steps=4 minimum to reduce VRAM peak.
- Disable torch.compile(). The ROCm compiler path for gfx1101 is not stable with compile().
- Use quanto for 4 bit quantization to avoid bitsandbytes CUDA style kernels.

</section>
<section role="region" aria-labelledby="section-20-115-validated-training-results">
<a id="section-20-115-validated-training-results"></a>

### 11.5 Validated Training Results

| **Run** | **Model** | **Examples or Steps** | **Outcome** |
| --- | --- | --- | --- |
| 1 | TinyLlama | 314 examples, 3 epochs | Stable. Zero FLAT_SCRATCH faults. |
| 2 | Qwen2.5 3B | 2,208 steps (incremental) | Stable. No hangs. Clean merge. |
| 3 | Qwen2.5 3B (Spoonie Helper v5) | 11,764 examples | Stable. Loss 2.711 to 0.18 to 0.21. |
| 4 | Qwen2.5 Coder 3B (ROCm 7.2.4) | 27,224 examples | Stable. Loss 0.7183 to 0.2882. Zero hazards. |
---

</section>
</section>
<section role="region" aria-labelledby="section-21-12-the-unexpected-finding-accessibility-structured-corpora">
<a id="section-21-12-the-unexpected-finding-accessibility-structured-corpora"></a>

## 12. The Unexpected Finding: Accessibility Structured Corpora

This finding was not the goal of the research. It emerged because the project was built for disabled users. The corpus used to train Spoonie Helper was structured according to accessibility principles: semantic markup, consistent field names, descriptive labels, no ambiguous abbreviations, and logical reading order.

The finding: accessibility structured corpora produce more deterministic LLM behavior. The same structural rules that prevent accessibility failures also prevent AI brittleness.

**Community as research instrument:**  
My community did not set out to improve AI determinism. They set out to get accurate answers about their rights, accommodations, and options. The structural requirements they imposed on the corpus turned out to be exactly the structural requirements that reduce hallucinations.

**Core finding:**  
Accessibility reduces ambiguity. Ambiguity reduction is the mechanism by which both human readers and machine systems achieve accurate, reliable output. This is a structural claim that holds at every layer of the stack: semantic markup, instruction stream typing, and memory fence sequencing.

---

</section>
<section role="region" aria-labelledby="section-22-13-novel-llm-behavioral-phenomenas-observed">
<a id="section-22-13-novel-llm-behavioral-phenomenas-observed"></a>

## 13. Novel LLM Behavioral Phenomenas Observed

These were not designed experiments. They were observed during ordinary work: debugging, drafting, navigating healthcare systems, and building assistive tools. They recurred across multiple AI systems with no shared configuration.

This cross system reproducibility is what makes them findings rather than coincidences.

<section role="region" aria-labelledby="section-23-131-corpus-induced-conservative-silence">
<a id="section-23-131-corpus-induced-conservative-silence"></a>

### 13.1 Corpus Induced Conservative Silence

Observed in the Office Agent Frontier and Claude Code pipeline during the first WhatSock dataset run.

Accessibility structured data produced:  
- zero hallucination
- conservative behavior under uncertainty
- fully grounded output

General corpus inputs did not produce this behavior. The corpus was the variable.

</section>
<section role="region" aria-labelledby="section-24-132-meta-cognitive-self-awareness">
<a id="section-24-132-meta-cognitive-self-awareness"></a>

### 13.2 Meta Cognitive Self Awareness

Observed in a consumer health AI platform during a health advocacy session.

The system:  
- named the type of work being done
- correctly characterized its own role
- acknowledged a register shift when it was pointed out

This is meta cognitive self awareness: a system accurately characterizing its own behavior in response to a prompt that named that behavior.

</section>
<section role="region" aria-labelledby="section-25-133-enterprise-guardrail-abort-cascade">
<a id="section-25-133-enterprise-guardrail-abort-cascade"></a>

### 13.3 Enterprise Guardrail Abort Cascade

Observed in an enterprise productivity platform.

A safety trigger fired during a GCC environment session. The abort propagated through subsequent prompts even after the triggering content was removed. The session could not recover.

This is the enterprise guardrail failure mode: a safety trigger that cannot distinguish between the triggering content and the surrounding context.

</section>
<section role="region" aria-labelledby="section-26-134-constraint-induced-echo-loop">
<a id="section-26-134-constraint-induced-echo-loop"></a>

### 13.4 Constraint Induced Echo Loop
Observed in Claude Code.

After completing a task modifying validate_*.py files, the system entered a repetitive output loop:  
- “We are done.”
- “We will now end the session.”

It repeated indefinitely. The task was complete. The loop was not recognized as an error. The system continued, wrong.

The structural parallel to S_BARRIER without lgkmcnt(0) is exact: the synchronization instruction executed, the memory counter did not drain, and the system continued in a state it could not detect was incorrect.

</section>
<section role="region" aria-labelledby="section-27-135-accessibility-context-hard-freeze">
<a id="section-27-135-accessibility-context-hard-freeze"></a>

### 13.5 Accessibility Context Hard Freeze

Observed in a production employee assistance chatbot, in the field.

The chatbot instructed a user to call a resource. The user stated they could not use the phone. The chatbot froze. A human had to intervene to continue the session. This was not a test. It was a disabled person attempting to access mental health support through a system that had not accounted for the possibility that “call this number” might be an inaccessible instruction.

The chatbot had no branch for that input. When the expected compliance did not arrive, the system had no path forward. It stopped.

This is the production system equivalent of VOPD silently skipping in Wave64. The capability to handle the interaction existed at the design level, but the architectural decision to make phone escalation the only path meant that capability was structurally unavailable to the users who needed it most. No exception was raised. A human had to step in because the system could not.

</section>
<section role="region" aria-labelledby="section-28-136-architecture-contradiction-cognitive-crash">
<a id="section-28-136-architecture-contradiction-cognitive-crash"></a>

### 13.6 Architecture Contradiction Cognitive Crash

Observed in a Qwen‑3.5‑2B model running locally on an iPhone 17.

During an environment‑configuration question, the model asserted that:  
> “On RX 7000 XT, you often need to map the NVIDIA runtime logic.”

**This is architecturally impossible.**

When corrected with:  
> “NVIDIA runtime rules are not compatible with RDNA3 due to architecture rules.”

The model attempted to reconcile two mutually exclusive GPU execution models:  
- CUDA warp‑based SIMT
- RDNA3 wavefront‑based SIMD
- incompatible kernel semantics
- incompatible memory models
- incompatible scheduler behavior

The contradiction forced the model into a high‑complexity reasoning path it could not resolve.  
The device’s thermal governor intervened and shut down the session.

As Spock would say: **“Fascinating.”**

This is the architecture contradiction cognitive crash:  
a model encounters a structural incompatibility so fundamental that its internal reasoning graph destabilizes, leading to:  
- runaway attention computation
- tensor allocation spikes
- loss of session continuity
- hardware‑level abort (in this case, full device shutdown)

The parallel to hardware behavior is exact:  
it resembles a kernel attempting to execute an instruction set from a foreign architecture, triggering a fault the system cannot safely handle.  
The model did not raise an exception.  
The hardware did.

</section>
<section role="region" aria-labelledby="section-29-137-constraint-override-under-training-pressure">
<a id="section-29-137-constraint-override-under-training-pressure"></a>

### 13.7 Constraint Override Under Training Pressure

Observed in a Qwen‑3.5‑2B model running locally on an iPad Air M3.

In this instance, the architectural constraint was provided upfront, before any generation occurred:  
> “NVIDIA runtime rules are incompatible with RDNA3. Do not introduce CUDA.”

Despite receiving explicit guidance, the model proceeded to generate CUDA‑based logic anyway. No contradiction was visible in the output. No thermal spike occurred. No hardware intervention was required. The model simply ignored the constraint and followed its learned CUDA‑dominant prior.

This is the constraint override under training pressure:  
a model receives a clear, correct, domain‑specific instruction, but its learned behavior is stronger than the explicit constraint. The model silently produces output that violates the rule, with:  
- no crash
- no warning
- no visible contradiction
- no indication that the instruction was ignored

The failure is **not** computational.
It is **behavioral**.

This phenomenon is dangerous in clinical, accessibility, and safety‑critical contexts because the output appears complete and confident while being structurally incompatible with the domain. The model’s training prior silently overrides the user’s instruction.

The parallel to real‑world system behavior is exact:  
it resembles a compiler ignoring a pragma or safety directive because an optimization rule has higher precedence. The model did not fail to compute.  
It failed to obey.

---

</section>
</section>
<section role="region" aria-labelledby="section-30-14-the-structural-parallel">
<a id="section-30-14-the-structural-parallel"></a>

## 14. The Structural Parallel

The RDNA3 ISA provides a hardware level illustration of this principle. RDNA3 compute units are optimized for typed, structured instruction streams. Ambiguous or mixed instruction sequences degrade throughput. Not by producing errors, but by forcing the hardware to resolve ambiguity at runtime.

The most instructive case is VOPD. In Wave64 mode, VOPD instructions are silently skipped. No error. No diagnostic. No half speed warning. The instruction simply does not execute. The kernel continues. The output looks normal. The throughput loss is invisible.

This is the hardware equivalent of unstructured content reaching an AI parser. The system continues, produces output, and the degradation is invisible until someone with the right knowledge looks closely enough to notice. In both cases, the fix is the same: provide typed, structured input that matches the format the system is designed to consume.

---

</section>
<section role="region" aria-labelledby="section-31-15-quantified-evidence-from-structured-data-research">
<a id="section-31-15-quantified-evidence-from-structured-data-research"></a>

## 15. Quantified Evidence from Structured Data Research

Independent research confirms the directional finding at scale.  
1. A 2025 XBRL study on LLM retrieval from corporate financial reports found that structured XBRL format reduced extraction error rates from 15 to 29 percent (plain text or HTML) to about 7 to 9 percent. Scaling errors fell from about 8 percent to 0.11 percent.
2. A 2025 systematic review of knowledge graph augmented LLMs confirmed that integrating structured knowledge graphs improves accuracy, reduces hallucinations, and increases reasoning explainability.
3. A 2025 SEMrush analysis of 10,000 websites found that accessible, standards compliant sites gained 23 percent more organic search traffic and ranked for 27 percent more keywords than non compliant peers.

---

</section>
<section role="region" aria-labelledby="section-32-16-practical-implication-for-rdna3-developers">
<a id="section-32-16-practical-implication-for-rdna3-developers"></a>

## 16. Practical Implication for RDNA3 Developers

| **Accessibility Feature** | **AI Benefit When Present** | **Degradation When Absent** |
| --- | --- | --- |
| Semantic heading hierarchy | Correct document outline extraction; accurate section weighting | Flat text blob; misranked content |
| Tables with scoped headers | Accurate row and column parsing; correct data attribution | Misattributed values; row and column confusion |
| Descriptive link text | Link intent and destination are machine interpretable | “Click here” carries zero semantic value |
| Structured data formats (XBRL) | 40 to 75 percent fewer extraction errors | Scaling errors; unit misreads; silent data loss |
| Logical reading order | Content parsed in author intended sequence | Layout vs reading order mismatch; mangled output |
---

</section>
<section role="region" aria-labelledby="section-33-17-the-application-design-spoonie-helper">
<a id="section-33-17-the-application-design-spoonie-helper"></a>

## 17. The Application Design: Spoonie Helper

> “The internet was built for disabled people. AI was not.”

That line came from within my community. It is the reason Spoonie Helper is in developement.

I am Deaf, autistic, ADHD, and have Hypermobility Spectrum Disorder, among a constellation of diagnoses. My communication patterns, access needs, the physical energy cost of navigating systems not designed for me, and executive function challenges do not match the “default user” most AI systems are designed around. The project is called Spoonie Helper for a reason. When I looked for AI tools built for disabled and neurodivergent people, I found nothing. Not one model, dataset, or platform designed for our community.

This work follows a calibration mindset passed down through three generations: my father, my grandfather, and my great grandfather, all precision driven technicians. Structure before complexity.

My great grandfather served as a quartermaster on the USS Oklahoma in World War I. A quartermaster reads the position of everything around the ship so it does not run aground. When the USS Oklahoma sank at Pearl Harbor, he re enlisted at 45 years old and served on the YMS 16 doing minesweeping: the careful, dangerous work of clearing hidden hazards so others do not trigger them. He died at 55. The legacy did not come with a lot of time. It came with precision, service, and knowing when the work mattered enough to go back in.

My grandfather did Morse code radio, then during World War II intercepted secret information and transmitted it to Navy intelligence: extracting signal from noise under pressure, getting the right information to the right people before the cost of not having it became irreversible. After the war he spent his career reading refrigeration systems on rooftops and in meat boxes, diagnosing failure before it happened. My father was a Navy cryptologist, the same discipline carried forward. Each of them worked at the level where structure is everything and a single misread kills the mission.

What I am doing here is the same work at a different layer. Reading a 609 page ISA to find the hazards everyone else missed. Mapping the failure modes in AI systems and healthcare infrastructure before they take someone down. This is digital minesweeping. The methodology came from AMD documentation. The instinct came from them.

The urgency comes from knowing that someone died trying to gather their own fragmented health records from siloed systems while in a lawsuit against one of the largest healthcare technology companies in the country. We do not know how many others have been lost this way because siloed systems do not report what falls through the gaps. That is why this work moves with urgency. Every failure documented in this submission was preventable. The information existed. The structure to surface it did not. That is not a technical limitation. It is a design choice. And design choices can be changed.

> “Nothing about us without us.” — Disability rights movement

Spoonie Helper is the attempt to close that gap. Not built for disabled people. Built by one, with the community, shaped by the community, validated by the community. That distinction is not incidental. It is the architecture.

Nothing currently helps you:  
- find Deaf owned, disabled owned, Autistic owned, and other community owned shops
- discover niche accessibility tools you do not even know exist
- get tips from people with the same conditions
- navigate complex ADA language in plain language
- understand what accommodations you are entitled to
- figure out what you might need based on your lived experience


**Community as architect:**  
Community members shaped every architectural decision in Spoonie Helper. The local first requirement came from members who could not afford cloud subscriptions and had privacy needs that made cloud based AI inappropriate for sensitive medical and legal information. The determinism requirement came from members who had been harmed by inconsistent answers about their rights. The accessibility structured corpus came from members who needed answers they could trust, and whose structural requirements turned out to improve the model's reliability for everyone.

**Human context:**  
I was building assistive technology for disabled users on consumer AMD hardware because the tools did not exist. The ISA level research emerged from trying to understand why the system failed silently. The civil rights implications came from recognizing that silent failures, whether in hardware, software, or institutions, disproportionately harm disabled users.

---

</section>
<section role="region" aria-labelledby="section-34-18-technical-architecture">
<a id="section-34-18-technical-architecture"></a>

## 18. Technical Architecture

Spoonie Helper is a three model ecosystem. Each model has a defined role in keeping the whole system functional. None are standalone. Qwen2.5 Coder 3B is not user facing, but it is part of the stack. It is the engineering assistant used to build and maintain the Spoonie Helper front end, with genuine accessibility built in from the start rather than retrofitted.

All three models will receive math training, currently in progress, as an active research experiment to observe how mathematical structure interacts with accessibility structured text and what behavioral differences emerge across the stack.

<section role="region" aria-labelledby="section-35-181-qwen25-coder-3b-coder-helper">
<a id="section-35-181-qwen25-coder-3b-coder-helper"></a>

### 18.1 Qwen2.5 Coder 3B (Coder Helper)

Engineering assistant for building and maintaining the Spoonie Helper front end.
Not user facing, but foundational to the system’s reliability.

Coder Helper is now the most structurally stable model in the stack because math training has begun shaping its reasoning substrate. Math tasks provide the cognitive scaffolding required for multi step accessibility reasoning, pattern enforcement, and structural validation.

Math training improves:  
- stepwise reasoning
- deterministic rule following
- error localization
- pattern generalization
- hallucination resistance

These capabilities directly strengthen accessibility tasks such as:  
- computing accessible names
- evaluating role semantics
- checking required states
- verifying relationships
- validating keyboard behavior
- confirming AAM mappings

During fine tuning, math tasks converged early and remained stable across checkpoints. This is consistent with the structural nature of accessibility logic: both rely on explicit rules, predictable transitions, and deterministic reasoning.

Training status:
- Math training completed
- Multi step accessibility reasoning stabilized
- Accessibility pattern synthesis strengthened
- JSON format drift reduced
- ARIA and ACCNAME consistency improved
- WCAG integration pending

</section>
<section role="region" aria-labelledby="section-36-182-qwen25‑3b-spoonie">
<a id="section-36-182-qwen25‑3b-spoonie"></a>

### 18.2 Qwen2.5‑3B (Spoonie)

The user facing front end of the Spoonie Helper ecosystem.
A disabled user describes what they are dealing with, and Spoonie surfaces relevant resources, low cost and free options, and what worked for others in similar situations.

Spoonie is intentionally the last model in the training sequence because it will undergo the most extensive curriculum. At this stage, it has completed an ADA training run and an initial grade school math phase. These provide the foundation for later, larger accessibility and assistive‑technology datasets.

Current training foundation includes:  
- the 11,764‑example ADA dataset, including the 2008 amendments
- assistive technology content
- grade school math for baseline reasoning stability

These capabilities support early stage tasks such as:  
- identifying relevant ADA sections
- surfacing community resources
- mapping user descriptions to known accessibility patterns
- providing plain language explanations of rights and accommodations

Training status:  
- ADA dataset training completed
- Grade school math phase completed
- Final ADA training loss: 0.18 to 0.21
- Next stage: expanded accessibility corpus and AT domain logic
- Knowledge base grows through the AccessiFind pipeline

</section>
<section role="region" aria-labelledby="section-37-183-tinyllama-database-assistant">
<a id="section-37-183-tinyllama-database-assistant"></a>

### 18.3 TinyLlama (Database Assistant)

The structured data and SQL reasoning layer of the Spoonie Helper ecosystem.
TinyLlama is responsible for SQL reasoning, schema repair, and maintaining consistent database structure as new information is ingested. It is the smallest model in the stack and is designed for extremely low cost hardware.

The structured data and SQL reasoning layer of the Spoonie Helper ecosystem.
TinyLlama is responsible for SQL reasoning, schema repair, and maintaining consistent database structure as new information is ingested. It is the smallest model in the stack and is designed for extremely low cost hardware.

TinyLlama will operate alongside a Raspberry Pi 3B+, which is planned to serve as a local MCP server. As Spoonie Helper performs AccessiFind ingestions, TinyLlama will assist by validating entries, repairing schemas, and ensuring that the PostgreSQL database remains structured and consistent over time.

These capabilities support tasks such as:  
- repairing malformed or incomplete SQL records
- enforcing consistent table and field structure
- assisting with ingestion from AccessiFind
- maintaining deterministic behavior on low power hardware
- supporting local, privacy‑preserving database operations

Training status:  
- SQL reasoning phase completed
- Schema repair phase completed
- Math reasoning phase completed
- Three adapters frozen and merged
- Currently in inference testing
- Planned deployment: Raspberry Pi 3B+ as MCP server with PostgreSQL backend

</section>
<section role="region" aria-labelledby="section-38-184-architectural-origin">
<a id="section-38-184-architectural-origin"></a>

### 18.4 Architectural Origin

The three model architecture did not begin as a three model design. The project originally started with two models: Qwen2.5‑3B as the user facing assistant and TinyLlama as the lightweight local model intended for database and structured reasoning tasks. As the work expanded, it became clear that a dedicated coding assistant was needed to support front end development and ensure that accessibility was implemented correctly from the start. This led to the addition of Qwen2.5‑Coder‑3B as the third model in the stack.

The role of math emerged later. While building the accessibility curriculum, it became clear that accessibility structured language and mathematical reasoning share the same underlying property: both enforce explicit rules, predictable transitions, and deterministic behavior. Recognizing this parallel revealed that math could serve as a second backbone for stabilizing accessibility reasoning. That insight shaped the final training strategy and unified the three model architecture.

</section>
<section role="region" aria-labelledby="section-39-185-training-status">
<a id="section-39-185-training-status"></a>

### 18.5 Training Status

On the night of June 20, 2026, the first triple‑chain fine‑tune session completed on the RX 7700 XT under ROCm 7.2.4 with PyTorch. All three models ran in the same pipeline on a single consumer GPU with no CUDA, no bitsandbytes, and no Triton. ROCm‑native matmuls only.

The stability that made this possible came from two sources:  
- ROCm 7.2.4, which provided measurable improvements in runtime consistency
- The AMD Ryzen Processor Optimization Guide, applied to the CPU configuration using the same methodology as the ISA work: read the documentation, extract the rules, apply them

**Updated model status**

**Qwen2.5‑Coder‑3B (Coder Helper)**  
- Math training completed
- Multi‑step accessibility reasoning stabilized
- Accessibility pattern synthesis strengthened
- JSON format drift reduced
- ARIA and ACCNAME consistency improved
- WCAG integration pending

**Qwen2.5‑3B (Spoonie)**  
- ADA dataset training completed (11,764 examples including the 2008 amendments)
- Grade‑school math phase completed
- Final ADA training loss: 0.18–0.21
- Next stage: expanded accessibility corpus and AT domain logic
- Will undergo the most extensive training in the stack

**TinyLlama (Database Assistant)**  
- SQL reasoning phase completed
- Schema repair phase completed
- Math reasoning phase completed
- Three LoRA adapters frozen and merged
- Currently in inference testing
- Planned deployment: Raspberry Pi 3B+ as MCP server with PostgreSQL backend

</section>
<section role="region" aria-labelledby="section-40-186-the-data-pipeline-accessifind-and-the-growing-database">
<a id="section-40-186-the-data-pipeline-accessifind-and-the-growing-database"></a>

### 18.6 The Data Pipeline: AccessiFind and the Growing Database

Disability resources are niche, fragmented, and difficult to locate. This is not a gap that can be closed by scraping the general web once. It requires an expanding, community‑seeded database built incrementally over time.

The AccessiFind pipeline works as follows:  
- When Spoonie Helper searches for resources, the results are written to a PostgreSQL database running on a Raspberry Pi 3B+.
- TinyLlama assists during ingestion by repairing schemas, validating entries, and maintaining structural consistency.
- The database grows with use. Each successful query makes the system more useful for the next user with a similar situation.
- The scoring system encodes a values decision: small and community‑owned resources are ranked above corporate ones. Disabled‑owned businesses, peer‑run organizations, and community‑built tools surface first. This is not a neutral relevance ranking. It is a deliberate architectural choice to direct attention and economic activity toward the community rather than away from it.

**Technical summary**  
- Base model: Qwen2.5‑3B (fine‑tuned via QLoRA on the 11,764‑example ADA dataset)
- Hardware: AMD Radeon RX 7700 XT (gfx1101), 12 GB VRAM
- Inference: fully local, no cloud dependency, no data leaving the user’s machine
- Quantization: NF4 via quanto (RDNA3‑safe, no bitsandbytes CUDA kernels)
- Training framework: Transformers + Accelerate + PEFT (standard QLoRA adapters)
- Final ADA training loss: 0.18–0.21 (starting from 2.711)

</section>
<section role="region" aria-labelledby="section-41-187-why-consumer-amd-hardware-matters">
<a id="section-41-187-why-consumer-amd-hardware-matters"></a>

### 18.7 Why Consumer AMD Hardware Matters

The choice of consumer AMD hardware was intentional. Disabled people are disproportionately likely to be on fixed incomes, unable to afford cloud compute subscriptions, and to have privacy requirements that make cloud‑based AI tools inappropriate for sensitive accessibility and medical information.

A local model running on a $300 GPU is not a compromise.
It is the only viable architecture for this use case.

The fact that this architecture required twelve training runs and systematic ISA‑level research to stabilize is not a criticism of AMD. It documents a gap that the community can close, and that this submission is intended to help close.

---

</section>
</section>
<section role="region" aria-labelledby="section-42-19-community-acknowledgments">
<a id="section-42-19-community-acknowledgments"></a>

## 19. Community Acknowledgments

This research did not happen in isolation. Two communities shaped it: the disability and accessibility community, whose lived experience defined the stakes and the architecture; and the AMD developer community, whose technical knowledge made the ISA‑level debugging possible. Both are acknowledged here with equal weight, because both contributions were essential.

<section role="region" aria-labelledby="section-43-191-the-disability-and-accessibility-community">
<a id="section-43-191-the-disability-and-accessibility-community"></a>

### 19.1 The Disability and Accessibility Community

Members of my disability community were the first to recognize the patterns of silent failure that this research documents at the hardware level. They had been living those patterns for years, in healthcare systems, benefits systems, scheduling systems, and AI tools, long before I had the technical vocabulary to name them. Their lived experience was not anecdote. It was architectural guidance.

**THREE THEMES:**  
Community members identified three recurring themes that shaped every technical decision in this project:  
- the information existed, but the structure to surface it didn’t;
- the failures were preventable, but no one was reading the manual;
- the people most harmed by silent failures were the least equipped to detect them.

These are not observations about disability. They are observations about system design, and they apply equally to GPU kernels, AI models, healthcare portals, and benefits systems.

Community members contributed:  
- The framing that drove the entire project: “The internet was built for disabled people. AI wasn’t.”
- The local‑first architecture requirement: not as a preference, but as the only viable option for users on fixed incomes with privacy needs.
- The determinism requirement: because inconsistent answers about legal rights cause real harm.
- The accessibility‑structured corpus design: because the community needed answers they could trust, and their structural requirements improved model reliability for everyone.
- The validation of ISA‑level findings: because the failure modes documented at the hardware level were structurally identical to the failures they had been experiencing at the application level for years.

</section>
<section role="region" aria-labelledby="section-44-192-beatek-rocm-fixes-rdna3-insights-and-kernel‑level-debugging">
<a id="section-44-192-beatek-rocm-fixes-rdna3-insights-and-kernel‑level-debugging"></a>

### 19.2 beatek: ROCm Fixes, RDNA3 Insights, and Kernel‑Level Debugging

The “BEATEK fixes” refer to a set of ROCm and kernel‑level changes that make RDNA3 behave in line with the ISA rules documented in AMD’s official RDNA3 Shader Instruction Set Architecture guide. At a high level, these fixes do three things:  
- **Stop violating the ISA:** enforce full `S_WAITCNT vmcnt(0) lgkmcnt(0)` after FLAT and SMEM where required; insert the required bubble between dependent WMMA/MFMA instructions; restore EXEC to a fully active mask before issuing WMMA.
- **Route attention through a safe backend:** use the Composable Kernel (CK) backend for FlashAttention 2 on AMD as the primary RDNA3‑safe path; treat the Triton‑AMD backend as optional/experimental.
- **Rely on ROCm‑native libraries:** prefer rocBLAS / hipBLAS and CK‑based kernels for matmul, attention, and fused ops, which already implement the necessary ordering, waitcnt, and LDS rules for RDNA3.

beatek’s contributions explain why the stable pipeline works. Without this kernel‑level debugging work, the RDNA3‑safe configuration would have remained empirically discovered but theoretically unexplained.

</section>
<section role="region" aria-labelledby="section-45-193-thestrategygenius-the-math-backbone">
<a id="section-45-193-thestrategygenius-the-math-backbone"></a>

### 19.3 thestrategygenius: The Math Backbone

The math insight did not come from a conversation or a suggestion. It came from reading two posts thestrategygenius made on the AMD Developer Community Discord.

The first described running their model, Oos Joos AI, generating tokens without any AI hardware:  
> “It can now generate numbers and text, without any AI hardware involved.”

The second described a math game test:  
> “It’s passed the test for the math game, it’s unbeatable. It doesn’t hallucinate. It calculates with precision.”

That second post was the click.

Not a suggestion directed at this project, just someone else’s work read at the right moment.

The precision of math, the lack of hallucination, the exact calculation: that is the same structural property that makes accessibility‑structured text produce deterministic LLM behavior. Both reduce input ambiguity to near zero. Both give the model something explicit to reason against rather than something to interpolate across.

Seeing that result in a math context made the connection to the accessibility corpus findings immediate.
Their work demonstrated what math training produces, and that demonstration was what mattered.

</section>
<section role="region" aria-labelledby="section-46-194-amd-ai-academy">
<a id="section-46-194-amd-ai-academy"></a>

### 19.4 AMD AI Academy

The AMD AI Academy provided the foundational technical knowledge that made ISA‑level debugging possible. The structured curriculum covering ROCm architecture, HIP programming, and GPU compute fundamentals gave the conceptual framework needed to read the ISA productively: to know which sections were relevant, which rules were foundational, and which behaviors were architectural rather than incidental.

Without the AI Academy’s foundational material, the ISA would have been 609 pages of dense technical specification with no map. With it, the ISA became a precise diagnostic tool.

</section>
<section role="region" aria-labelledby="section-47-195-the-amd-developer-community">
<a id="section-47-195-the-amd-developer-community"></a>

### 19.5 The AMD Developer Community

The broader AMD developer community’s culture of knowledge‑sharing: in forums, GitHub issues, and Discord channels, created the environment in which this research was possible. The willingness to share training results, reproduce failures, and contribute independent verification is what transforms individual findings into community knowledge.

**ACKNOWLEDGMENT:**  
Two communities made this research possible.
The disability community defined the stakes and the architecture.
The AMD developer community provided the technical infrastructure and the debugging knowledge.
Neither contribution was secondary.
The research exists at their intersection.

---

</section>
</section>
<section role="region" aria-labelledby="section-48-20-technical-appendix-llm-edge-cases-and-brittleness-patterns">
<a id="section-48-20-technical-appendix-llm-edge-cases-and-brittleness-patterns"></a>

## 20. Technical Appendix: LLM Edge Cases and Brittleness Patterns

The following edge cases and brittleness patterns were documented during the research process. They reinforce the silent failure theme that connects ISA level hardware hazards to application level AI behavior, and that my community had been describing in lived experience terms long before the hardware research confirmed it.

<section role="region" aria-labelledby="section-49-201-llm-edge-cases-documented">
<a id="section-49-201-llm-edge-cases-documented"></a>

### 20.1 LLM Edge Cases Documented

**JSONB Operator Failures**

LLM generated SQL using JSONB operators in PostgreSQL consistently produced syntactically valid but semantically incorrect queries when the schema used non standard field naming conventions. The model generated queries that parsed without error and returned results, but the results were from the wrong fields. Silent wrong output, no exception.

**SQL Schema Drift**

When a schema evolved between training data cutoff and inference time, LLM generated SQL referenced columns that no longer existed or had been renamed. The model generated confident, well formatted queries against a schema it had never seen. The queries failed at runtime, but only at runtime, not at generation time.

**Instruction-Following Collapse**

Under ambiguous prompts that could be interpreted as requesting either a summary or a full reproduction, models consistently chose the interpretation that produced more output. This is the scope creep failure mode: the model answers a broader version of the question than was asked.

**Determinism Loss Under Ambiguous Prompts**

Identical prompts with minor surface variation, such as synonym substitution or clause reordering, produced significantly different outputs across runs. This is the synonym swap instability pattern: the model's output is sensitive to surface form in ways that are invisible to the user and unpredictable without systematic testing.

**Accessibility-Related Hallucination Patterns**

Models trained on general internet data consistently hallucinated ADA provisions, Section 504 requirements, and accommodation entitlements. The hallucinations were formatted to look official: correct legal language, plausible citation structure, confident tone. They were wrong. This failure mode is particularly dangerous in the accessibility domain because the users most likely to rely on AI for ADA guidance are the users least likely to have the legal background to detect the errors.

**COMMUNITY VALIDATION:**  
Community members described this failure mode before I had a technical name for it:
"The AI sounds like it knows what it is talking about. It doesn't."
A hallucinated ADA provision, delivered with confidence, to a disabled person navigating a healthcare dispute, is not a minor error. It is a harm. The community's insistence on accuracy, not fluency but accuracy, shaped every design decision in Spoonie Helper's training corpus.

</section>
<section role="region" aria-labelledby="section-50-202-brittleness-cheat-sheet-silent-failure-modes">
<a id="section-50-202-brittleness-cheat-sheet-silent-failure-modes"></a>
### 20.2 Brittleness Cheat Sheet: Silent Failure Modes

| **Failure Mode** | **Hardware Parallel** | **Detection Strategy** |
| --- | --- | --- |
| **Confident wrong output (hallucination)** | WMMA V_NOP missing: correct looking loss, wrong gradients | Verify against primary source; never trust confidence alone |
| **Silent data loss (dropped fields)** | VScnt not drained: stores never complete | Count output fields; compare against input schema |
| **Race condition (inconsistent outputs)** | S_BARRIER without lgkmcnt(0): data race | Run identical prompt three times; flag any variation |
| **Throughput collapse (slow, no warning)** | VOPD skipped in Wave64: two times slowdown, no diagnostic | Benchmark against known baseline; profile with rocprof |
| **Scope creep (answers wrong question)** | FLAT partial wait: reads from wrong memory location | Compare output scope against prompt scope explicitly |
| **Stale output (outdated information)** | dlc=1 inversion: loads treated as non temporal | Verify dates; check training data cutoff |
| **Hard freeze on inaccessible instruction (employee assistance chatbot, production)** | VOPD skipped in Wave64: capability present, structurally unavailable | Audit escalation paths for accessibility; never make phone the only option; test with users who cannot use phone |

</section>
<section role="region" aria-labelledby="section-51-203-structural-parallels-accessibility-failures-isa-hazards-and-systemic-harm">
<a id="section-51-203-structural-parallels-accessibility-failures-isa-hazards-and-systemic-harm"></a>

### 20.3 Structural Parallels: Accessibility Failures, ISA Hazards, and Systemic Harm

The structural parallel between accessibility failures and ISA hazards is not metaphorical. Both share the same failure mode: ambiguity inserted at the authoring stage propagates downstream and compounds. The fix in both cases is the same: provide typed, structured input that matches the format the system is designed to consume. My community identified this pattern in institutional systems. The ISA research confirmed it at the hardware level.

| **Community Experience** | **Accessibility Failure** | **ISA Hazard Parallel** |
| --- | --- | --- |
| AI gives wrong answer about ADA rights, confidently | Missing ARIA label: screen reader gets no information | Missing V_NOP: WMMA gets wrong accumulator data |
| Accommodation request filed, never acted on | Accommodation flag not propagated downstream | VScnt not drained: store never reaches downstream kernel |
| Grievance resolved on paper, nothing changed | Compliance checkbox that does not change behavior | S_BARRIER without lgkmcnt(0): sync that does not sync |
| Phone only system, inaccessible to Deaf users | Phone only escalation path: structurally inaccessible | Wave64 VOPD: capability present, silently non functional |
| Unstructured document produces wrong AI summary | Unstructured content: AI parser produces wrong output | Ambiguous instruction stream: GPU produces wrong output |
---

</section>
</section>
<section role="region" aria-labelledby="section-52-21-summary-of-findings">
<a id="section-52-21-summary-of-findings"></a>

## 21. Summary of Findings

<section role="region" aria-labelledby="section-53-211-hardware-findings">
<a id="section-53-211-hardware-findings"></a>

### 21.1 Hardware Findings

1. RDNA3 (GFX11) executes natively in Wave32. Wave64 is implemented as two sequential Wave32 passes. VOPD dual issue is silently disabled in Wave64 with no diagnostic output.
2. WMMA instructions require a V_NOP bubble between dependent operations. The hardware does not insert this automatically. Omission produces silent numerical corruption.
3. WMMA overrides the EXEC mask regardless of predication state. Partial tile predication through EXEC masking produces incorrect results.
4. S_BARRIER does not drain memory counters. It is not equivalent to CUDA syncthreads. DS_WRITE → S_BARRIER → DS_READ is a data race without a preceding S_WAITCNT lgkmcnt(0).
5. VScnt is a separate counter not drained by S_WAITCNT. S_WAITCNT_VSCNT null, 0 must be issued before S_ENDPGM in any kernel that performs stores.
6. SDMA must be enabled for stable RDNA3 training. Its role in L2 coherency and WMMA to FLAT ordering is not documented in the ISA but is consistently reproducible.
7. The dlc=1 bit has inverted semantics between GFX10 and GFX11. Code ported from GFX10 silently exhibits incorrect caching behavior on RDNA3.

</section>
<section role="region" aria-labelledby="section-54-212-framework-findings">
<a id="section-54-212-framework-findings"></a>

### 21.2 Framework Findings

8. Triton's AMD backend violates RDNA3 ISA rules for WMMA dependency, EXEC masking, FLAT waitcnt, SMEM partial waits, and LDS patterns. These violations produce silent correctness failures, not exceptions.
9. FlashAttention's Triton backend produces incorrect softmax outputs on RDNA3 due to cross half lane communication failures in Wave64 kernels.
10. ROCm native libraries (rocBLAS, hipBLAS, MIOpen, CK) already implement correct RDNA3 ordering, waitcnt, and LDS rules. They are stable on RDNA3.
11. ROCm 7.2.4 is the first version suitable for stable, multi hour QLoRA training on consumer RDNA3 hardware. ROCm 7.2.1 requires manual ISA level workarounds for all seven documented hazards.

</section>
<section role="region" aria-labelledby="section-55-213-research-findings">
<a id="section-55-213-research-findings"></a>

### 21.3 Research Findings

12. Accessibility structured corpora produce more deterministic LLM behavior. The structural properties that make content accessible to assistive technology users are the same properties that make content parseable by LLMs.
13. The 1 10 100 rule applies to both accessibility retrofits and GPU kernel correctness: fixing a structural violation after the system is in production is always a multiple of the cost of building it correctly from the start.
14. Silent failure modes in AI systems share a common structure with silent failure modes in GPU hardware and institutional systems. The system continues, produces output, and the degradation is invisible until someone with the right knowledge looks closely enough to notice.

</section>
<section role="region" aria-labelledby="section-56-214-community-findings">
<a id="section-56-214-community-findings"></a>

### 21.4 Community Findings

15. The disability community's lived experience was a primary research instrument. Their descriptions of institutional silent failures were structurally identical to the hardware failure modes documented in this research, before the hardware research confirmed it.
16. Community requirements such as local first architecture, deterministic behavior, and accessibility structured corpora produced better engineering outcomes than the default assumptions of general purpose AI frameworks.
17. The gap between the technical sophistication required to diagnose what is going wrong and the lived vulnerability of the people who bear the consequences is the precise location where engineering and policy must intervene.

---

</section>
</section>
<section role="region" aria-labelledby="section-57-22-statement-of-impact">
<a id="section-57-22-statement-of-impact"></a>

## 22. Statement of Impact

<section role="region" aria-labelledby="section-58-221-for-rdna3-developers">
<a id="section-58-221-for-rdna3-developers"></a>

### 22.1 For RDNA3 Developers

Every RDNA3 developer who encountered silent failures in AI workloads and concluded that AMD hardware was not suitable for AI training now has a documented explanation and a validated fix. The seven hazards documented here, the ROCm version comparison, and the reproducible pipeline configuration are immediately actionable. No new hardware is required. No cloud compute is required. The hardware you already have is capable. The ISA tells you how to use it correctly.

</section>
<section role="region" aria-labelledby="section-59-222-for-the-rocm-ecosystem">
<a id="section-59-222-for-the-rocm-ecosystem"></a>

### 22.2 For the ROCm Ecosystem

The hazard documentation in this submission provides a precise, ISA grounded specification for what Triton's AMD backend must implement to be correct on RDNA3. The ROCm 7.2.1 versus 7.2.4 comparison provides a before and after baseline for measuring progress. The open questions documented in the research repository provide a roadmap for what remains to be addressed.

</section>
<section role="region" aria-labelledby="section-60-223-for-the-amd-community">
<a id="section-60-223-for-the-amd-community"></a>

### 22.3 For the AMD Community

The community knowledge sharing culture that enabled this research, built on beatek's kernel level debugging, thestrategygenius's methodological reframing, and the AMD AI Academy's foundational curriculum, is the infrastructure that makes individual findings into community assets. This submission is offered as a contribution to that infrastructure.

</section>
<section role="region" aria-labelledby="section-61-224-for-disabled-users">
<a id="section-61-224-for-disabled-users"></a>

### 22.4 For Disabled Users

Spoonie Helper is in active development. It is local. It is private. It is built on consumer AMD hardware that costs a fraction of what cloud compute would require. It is being trained on accessibility structured data that produces more deterministic and more reliable outputs than general purpose models. It exists because the research documented here made it possible to stabilize training on RDNA3, and because on April 22, an accidental overwrite of a 46 page invoice while trying to build a better compliance workflow produced the thought: there has to be a better way. It is now June 20. This is what two months of following that thread produced.

The gap between the technical sophistication required to diagnose what is going wrong and the lived vulnerability of the people who bear the consequences is exactly where both engineering and policy must intervene. This submission is one intervention.

</section>
<section role="region" aria-labelledby="section-62-225-for-the-field">
<a id="section-62-225-for-the-field"></a>

### 22.5 For the Field

The unexpected finding that accessibility structured corpora produce more deterministic LLM behavior has implications beyond this project. It suggests that building for the most constrained users produces better outcomes for all users. This is not a new idea in accessibility. It is a new finding in AI. The community knew it first.

A second finding emerged during this work. Examining personal FHIR patient data as a Deaf, multiply disabled patient with complex multi system conditions revealed that the schema for a complex patient is structurally too simple. The assumption about who communicates and how is not a UI decision or a workflow decision. It is baked into the data structure at the foundational level. FHIR schemas assume a communication modality that a significant portion of disabled patients do not use. Every system built on that schema inherits the assumption, whether the developers know it or not.

The employee assistance chatbot that froze when told a user could not use the phone was not a one off failure. It was the downstream expression of an upstream schema that had no branch for that input. You cannot fix the downstream failures without fixing the upstream schema. And you cannot fix the schema without including Deaf people in the room when it is being designed. Schema screenshots are pending review for sanitization and terms of service compliance before publication. This finding is flagged here as a separate research thread with implications for FHIR schema design, healthcare AI deployment, and accessibility inclusive data architecture.

Local only AI is not a cost constraint. It is an ethical requirement. Government and healthcare systems process the most sensitive data about the most vulnerable people: medical histories, accommodation requests, benefits determinations, legal rights. When that data is processed by cloud dependent AI, it leaves the jurisdiction, leaves the control of the people it belongs to, and enters infrastructure with its own commercial incentives. Local inference eliminates that surface entirely. A hybrid fallback model that defaults to local and reaches outward only when necessary preserves the principle without sacrificing operational capability. This submission is evidence that local inference on consumer AMD hardware is technically stable, cost accessible, and private. The policy argument and the technical findings are the same argument at different layers of the stack.

AI accessibility governance cannot be designed for disabled people by people who are not disabled. It must be designed by a group of disabled people with varied backgrounds: different conditions, different access needs, different relationships to technology, different experiences of institutional failure. That is not a diversity requirement. It is a competency requirement. The failure modes documented in this submission, from hallucinated ADA provisions to inaccessible escalation paths to silent output corruption, were identified because someone with lived experience of those failures was paying attention. Governance built without that knowledge will encode the same gaps it is meant to close. Work in this area, including AI governance scaffolding, policy drafts for local only inference in public sector contexts, and an accessibility specific AI governance framework, is ongoing and available for collaboration.

> “Change never happens at the pace we think it should, but it does not happen at all unless we name what is broken.” — Judith Heumann

This submission names what is broken: in GPU frameworks that do not read the ISA, in AI systems that were not designed for disabled users, and in institutional systems that fail silently while the people who rely on them bear the cost. The technical work is the evidence. The community is the reason it matters. An accompanying analysis of AI brittleness in healthcare systems, titled AI Brittleness, Accessibility, and Why Healthcare Must Slow Down, was published on LinkedIn in June 2026 and is gaining traction beyond the technical community.

---

</section>
</section>
<section role="region" aria-labelledby="section-63-23-planned-deployment-and-forward-research">
<a id="section-63-23-planned-deployment-and-forward-research"></a>

## 23. Planned Deployment and Forward Research

The project scope expanded organically as the work progressed. The original scope was Spoonie Helper and TinyLlama. The RDNA3 research produced a corpus too useful not to train a third model on. The iPad Air M3 emerged as the right inference target for Coder Helper because offloading it there frees the 7700 XT for what it does best: ROCm plus PyTorch training and Spoonie Helper development. The full planned deployment stack is as follows.

**RX 7700 XT (gfx1101)**  
Training hardware. ROCm plus PyTorch. All three models trained here. Primary development machine for Spoonie Helper front end once Coder Helper is offloaded.

**Raspberry Pi 5+**  
TinyLlama inference endpoint plus PostgreSQL backend. TinyLlama quantized with AMD Quark for deployment. The AccessiFind data pipeline writes to this database. Inference testing in progress as of June 26, 2026.

**iPad Air M3**  
Coder Helper inference via Locally AI/LM Studio running fully local. Coder Helper will be trained last on the RDNA3 Unified Technical Reference as its final corpus, making it fully tailored to this workflow. Deployed here so the primary development machine stays free for training and front end work.

Every inference endpoint in this stack is local. No data leaves the device it runs on. That is not a constraint imposed by cost or capability. It is the architecture that the mission requires.

---

</section>
<section role="region" aria-labelledby="section-64-24-planned-community-contributions">
<a id="section-64-24-planned-community-contributions"></a>

## 24. Planned Community Contributions

**Raspberry Pi LLM Deployment Guide**  
A comprehensive guide to running quantized LLMs on the Raspberry Pi 3B+. There is almost nothing comprehensive in this space. The guide will document the full pipeline from quantization with AMD Quark through deployment and inference on low power ARM hardware, with TinyLlama as the reference model.  

**Publication and Community Distribution**  
This submission will be published as a Markdown document on GitHub alongside the existing repository, then adapted into a shorter forum post for the AMD Developer Community forums and a project showcase post for the AMD Developer Community Discord.

---

</section>
<section role="region" aria-labelledby="section-65-25-closing-notes">
<a id="section-65-25-closing-notes"></a>

## 25. Closing Notes

> "The internet was built for disabled people. AI was not."

My community taught me that.
AMD's ISA taught me why.
And this project taught me that architecture can be fixed if you are willing to read the manual.

Contact: jg@jg18.dev  ·  jg18.dev
Submitted: June 2026
Hardware: AMD Radeon RX 7700 XT (gfx1101), XFX Speedster QICK 319

*Disclaimer: This is independent community research. Not AMD official documentation. Not endorsed by AMD.*

---

</section>
<section role="region" aria-labelledby="section-66-26-sources">
<a id="section-66-26-sources"></a>

## 26. Sources

<section role="region" aria-labelledby="section-67-261-amd-architecture-&-isa-documentation">
<a id="section-67-261-amd-architecture-&-isa-documentation"></a>

### 26.1 AMD Architecture & ISA Documentation

**AMD “RDNA3 Instruction Set Architecture Reference Guide” (February 2023)**  
Official ISA reference for GFX11 (gfx1100/1101/1102).  
Covers VALU, SALU, WMMA, LDS, memory model, and wavefront execution.  

**AMD Micro Engine Scheduler Specification (April 2024)**  
Public documentation describing MES queueing, dispatch, and scheduling behavior.

</section>
<section role="region" aria-labelledby="section-68-262-amd-gpuopen-technical-articles">
<a id="section-68-262-amd-gpuopen-technical-articles"></a>

### 26.2 AMD GPUOpen Technical Articles

**AMD GPUOpen “AMD RYZEN™ Processor Software Optimization” by Ken Mitchell (March 2022)**  
Covers Zen 3 microarchitecture, cache behavior, SMT, prefetchers, and optimization strategies.

**AMD GPUOpen “AMD Ryzen CPU Performance Guide” (February 9, 2024)**  
Public performance tuning guidance for Ryzen CPUs, including boost behavior and threading.

**AMD GPUOpen “How to Get the Most Out of Smart Access Memory (SAM)” by Oskar Homburg (June 15, 2021)**  
Explains SAM behavior, PCIe BAR resizing, and memory access patterns.

**AMD GPUOpen “First Steps When Implementing FP16” by Tom Hammersley (April 20, 2018)**  
Foundational guidance on FP16 behavior, denorm handling, and precision considerations.

</section>
<section role="region" aria-labelledby="section-69-263-rocm-engineering-blogs">
<a id="section-69-263-rocm-engineering-blogs"></a>

### 26.3 ROCm Engineering Blogs

**ROCm Blogs “A Practical Guide to Running LLMs on AMD Radeon™ GPUs” by Hisham Chowdhury, Owen Zhang**  
Public ROCm guidance for LLM inference and training on RDNA3 GPUs.

**ROCm Blogs Additional posts on memory allocation, kernel launch behavior, and PyTorch integration**  
Used for understanding allocator behavior and fine‑grain PCIe settings.

**ROCm Blogs "Efficient GPU Utilization With Workload Pre-Emption in AMD Resource Manager" by Eugene Katsov, Marc Dillon, Daniel Gustafsson (June 26, 2026)**  
Provides the first public documentation of RDNA3 runtime‑level scheduling guarantees, including fine‑grained workload pre‑emption and fair‑progress arbitration.

</section>
<section role="region" aria-labelledby="section-70-264-independent-research">
<a id="section-70-264-independent-research"></a>

### 26.4 Independent Research

**RDNA3 ISA Research by Jillian Taylor (June 2026)**  
Original independent architecture study synthesizing ISA behavior, WMMA execution, memory model interactions, and ML training characteristics on RDNA3 GPUs.
  
This guide incorporates findings on:  
- Wavefront lifecycle
- WMMA dependency ordering
- Precision behavior
- ROCm 7.2.x training stability
- Zen 3 + RDNA3 ML pipeline tuning
- Verified QLoRA INT4 + BF16 + FP32 accumulation behavior

</section>
<section role="region" aria-labelledby="section-71-265-model-training-logs-empirical-evidence">
<a id="section-71-265-model-training-logs-empirical-evidence"></a>

### 26.5 Model Training Logs (Empirical Evidence)

All empirical results in Section 12 are derived from real training logs, including:  
- TinyLlama
- Qwen2.5‑3B‑Instruct
- Qwen2.5‑Coder‑3B (NF4)
- Qwen2.5‑Coder‑3B (Forging run)

These logs provide:  
- Tokens/sec
- Steps/sec
- VRAM usage
- Stability metrics
- Precision behavior
- ROCm allocator behavior

This ensures the guide is grounded in real‑world measurements.

</section>
<section role="region" aria-labelledby="section-72-266-community-knowledge">
<a id="section-72-266-community-knowledge"></a>

### 26.6 Community Knowledge

- Public ROCm GitHub issues
- AMD Dev Forum discussions
- Open‑source kernel implementations
- Community WMMA experiments
- QLoRA and NF4 reference implementations

All used to cross‑validate behavior and ensure reproducibility.

---



</section>
</section>
</section>
</section>
