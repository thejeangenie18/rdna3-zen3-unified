
<section role="region" aria-labelledby="section-1-triton‑generated-kernels-produce-incorrect-results-or-stalls-on-rdna3-due-to-isa‑level-hazards">
<a id="section-1-triton‑generated-kernels-produce-incorrect-results-or-stalls-on-rdna3-due-to-isa‑level-hazards"></a>
# Triton‑Generated Kernels Produce Incorrect Results or Stalls on RDNA3 Due to ISA‑Level Hazards

This research is ongoing. All findings are based on real workloads, but the dataset is still small and will expand as training continues. Community contributions and independent verification are encouraged. Contact: <a href="mailto:jg@jg18.dev">jg@jg18.dev</a>

---

<section role="region" aria-labelledby="section-2-summary">
<a id="section-2-summary"></a>

## Summary

This document catalogs the RDNA3‑specific ISA rules that Triton‑generated kernels currently violate. These violations lead to:  
- silent numerical corruption
- incorrect attention outputs
- hangs or deadlocks
- non‑deterministic gradients
- severe performance collapse

All citations and § references correspond to  
[AMD’s official *RDNA3 Shader Instruction Set Architecture Reference Guide* (August 2023)](https://docs.amd.com/v/u/en-US/rdna3-shader-instruction-set-architecture-feb-2023_0).

---

</section>
<section role="region" aria-labelledby="section-3-rocm-724-update">
<a id="section-3-rocm-724-update"></a>

## ROCm 7.2.4 Update

ROCm 7.2.4 introduces kernel‑correctness updates that partially address several RDNA3 ISA‑level hazards documented in this report. Early testing indicates improvements in WMMA/MFMA dependency handling, EXEC mask restoration, FLAT/SMEM waitcnt insertion, LDS access patterns, and SDMA‑related coherency. Triton and FlashAttention backends have also been updated, with CK‑based kernels showing increased stability on RDNA3.

This document now reflects behavior across two periods:  
- **ROCm 7.2.0–7.2.3:** Triton‑generated kernels frequently violated RDNA3 ISA rules, causing corruption, hangs, and non‑deterministic gradients.
- **ROCm 7.2.4+:** AMD has begun correcting these issues in upstream kernels. Sections §§3–7 will continue to evolve as additional testing and community reproducibility reports come in.

A full before/after comparison and updated training‑run logs will be added as new data is collected.

---

</section>
<section role="region" aria-labelledby="section-4-table-of-contents">
<a id="section-4-table-of-contents"></a>


## Table of Contents
<nav role="navigation" aria-label="Table of contents">
aria-label="Table of contents">
 aria-label="Table of contents">
- [Summary](#summary)
- [ROCm 7.2.4 Update](#rocm-724-update)
- [Legend (Acronyms + Plain‑English meaning)](#legend-acronyms-plainenglish-meaning)
- [1. Introduction](#1-introduction)
- [2. Background & Motivation](#2-background-motivation)
- [3. RDNA3 Architectural Overview](#3-rdna3-architectural-overview)
  - [3.1 WMMA → WMMA Dependency Hazard (ISA §5.4)](#31-wmma-wmma-dependency-hazard-isa-54)
  - [3.2 WMMA Ignores EXEC Masking (ISA §5.4.3)](#32-wmma-ignores-exec-masking-isa-543)
  - [3.3 Wave64 Hazards (ISA §3.2)](#33-wave64-hazards-isa-32)
  - [3.3.a. VOPD is wave32‑only](#33a-vopd-is-wave32only)
  - [3.3.b. SGPR read/write aliasing](#33b-sgpr-readwrite-aliasing)
  - [3.4 FLAT_ Requires Full s_waitcnt(0) (ISA §8.2)](#34-flat-requires-full-swaitcnt0-isa-82)
  - [3.5 SMEM Partial Waits Are Invalid (ISA §8.2 Note)](#35-smem-partial-waits-are-invalid-isa-82-note)
  - [3.6 LDS Bank Conflicts (ISA §7.1)](#36-lds-bank-conflicts-isa-71)
  - [3.7 S_BARRIER Is Not a Memory Fence (ISA §8.3)](#37-sbarrier-is-not-a-memory-fence-isa-83)
  - [3.8 V_PERMLANE Only Operates on 32 Lanes (ISA §5.3)](#38-vpermlane-only-operates-on-32-lanes-isa-53)
  - [3.9 Store Visibility Requires VScnt Drain (ISA §8.2)](#39-store-visibility-requires-vscnt-drain-isa-82)
  - [3.10 Real‑World Symptoms Observed](#310-realworld-symptoms-observed)
  - [4. Known‑Working RDNA3‑Safe Path](#4-knownworking-rdna3safe-path)
  - [5. Request](#5-request)
  - [6. Additional RDNA3 ML Kernel Hazards (Unpublished Rules)](#6-additional-rdna3-ml-kernel-hazards-unpublished-rules)
  - [6.1 WMMA / MFMA Ordering Hazards (Related to ISA §7.7, §4.4)](#61-wmma-mfma-ordering-hazards-related-to-isa-77-44)
  - [6.2 EXEC Masking Hazards (Related to ISA §3.6–3.7)](#62-exec-masking-hazards-related-to-isa-3637)
  - [6.3 FLAT / GLOBAL Memory Ordering (Related to ISA §5.3, §4.4, §4.5)](#63-flat-global-memory-ordering-related-to-isa-53-44-45)
  - [6.4 LDS Bank Conflict Behavior (Related to ISA §5.1.1)](#64-lds-bank-conflict-behavior-related-to-isa-511)
  - [6.5 SDMA Interaction With Compute (Not Documented in ISA)](#65-sdma-interaction-with-compute-not-documented-in-isa)
  - [6.6 Summary of Unpublished Hazards](#66-summary-of-unpublished-hazards)
  - [6.7 BEATEK / ROCm RDNA3 Fixes (RDNA3‑Safe Path in Practice)](#67-beatek-rocm-rdna3-fixes-rdna3safe-path-in-practice)
  - [6.7.1 Concrete Effects of the BEATEK Fixes](#671-concrete-effects-of-the-beatek-fixes)
  - [6.7.2 How This Relates to **§4** (Known‑Working RDNA3‑Safe Path)](#672-how-this-relates-to-4-knownworking-rdna3safe-path)
  - [7. Empirical Evidence From Training & Inference Logs](#7-empirical-evidence-from-training-inference-logs)
  - [7.1 Evidence for SDMA Interaction With Compute (§6.5)](#71-evidence-for-sdma-interaction-with-compute-65)
  - [7.2 Evidence for WMMA / MFMA Hazards (§1, §6.1)](#72-evidence-for-wmma-mfma-hazards-1-61)
  - [7.3 Evidence for EXEC Masking Hazards (§2, §6.2)](#73-evidence-for-exec-masking-hazards-2-62)
  - [7.4 Evidence for FLAT / SMEM Waitcnt Hazards (§4, §5, §6.3)](#74-evidence-for-flat-smem-waitcnt-hazards-4-5-63)
  - [7.5 Evidence for LDS Hazards (§6, §6.4)](#75-evidence-for-lds-hazards-6-64)
  - [7.6 Evidence for hipBLASLt Instability (§7)](#76-evidence-for-hipblaslt-instability-7)
  - [7.7 Evidence for the Known‑Working RDNA3‑Safe Path (§4)](#77-evidence-for-the-knownworking-rdna3safe-path-4)
  - [8. Community Reproducibility & Contributions](#8-community-reproducibility-contributions)
  - [9. ROCm 7.2.4 Update  - June 17, 2026](#9-rocm-724-update-june-17-2026)
  - [10. Zen 3 / Ryzen 5700X3D CPU Environmental Fixes](#10-zen-3-ryzen-5700x3d-cpu-environmental-fixes)
  - [10.1 Why CPU Fixes Matter on Zen 3](#101-why-cpu-fixes-matter-on-zen-3)
  - [10.2 Required BIOS-Level Fixes](#102-required-bios-level-fixes)
  - [10.3 Required Kernel Parameters](#103-required-kernel-parameters)
  - [10.4 Required Runtime Settings](#104-required-runtime-settings)
  - [10.5 Observed Effects After Applying Fixes](#105-observed-effects-after-applying-fixes)
  - [10.6 Relationship to RDNA3 ISA Hazards](#106-relationship-to-rdna3-isa-hazards)
  - [10.7 Minimal Zen 3 / 5700X3D Stable Configuration](#107-minimal-zen-3-5700x3d-stable-configuration)
  - [10.8 Validation Evidence](#108-validation-evidence)
  - [10.9 Before vs After CPU Environmental Fixes (Zen 3 / Ryzen 5700X3D)](#109-before-vs-after-cpu-environmental-fixes-zen-3-ryzen-5700x3d)
  - [10.10 RDNA3 GPU Hazard Profile Before vs After CPU Environmental Fixes](#1010-rdna3-gpu-hazard-profile-before-vs-after-cpu-environmental-fixes)
  - [10.11 CPU & Dataloader Behavior Before vs After CPU Environmental Fixes](#1011-cpu-dataloader-behavior-before-vs-after-cpu-environmental-fixes)
  - [10.12 Memory & IO Behavior Before vs After Fixes](#1012-memory-io-behavior-before-vs-after-fixes)
- [Related Documents](#related-documents)

---

</nav>
<section role="region" aria-labelledby="section-5-legend-acronyms-plain‑english-meaning">
<a id="section-5-legend-acronyms-plain‑english-meaning"></a>

## Legend (Acronyms + Plain‑English meaning)

| **Acronym** | **Plain‑English Meaning** | **What It Affects on RDNA3** |  
|--------|------------------------|---------------------------|
| **wmma** | Wave Matrix Multiply‑Accumulate | Tensor‑core‑style matmul ops; requires dependency bubbles and full EXEC mask; hazards if mis‑ordered |
| **exec** | Execution mask register | Controls which lanes are active; WMMA overrides it; partial masks cause undefined behavior |
| **wave32 / wave64** | Number of lanes executing in lockstep | Determines VOPD availability, permute behavior, hazard patterns, and performance characteristics |
| **vopd** | Dual‑issue vector operation | Only functions in wave32; silently disabled in wave64, causing unexpected slowdowns |
| **sgpr** | Scalar general‑purpose register | Read/write aliasing hazards in wave64; can stall VALU pipelines |
| **flat** | Flat/global memory operations | Increments both vmcnt + lgkmcnt; requires full `s_waitcnt(0)` to avoid stale reads or reordering |
| **smem** | Scalar memory operations | Returns out‑of‑order; only safe when `lgkmcnt(0)` is drained |
| **lds** | Local Data Share (shared memory) | 64‑bank architecture; row‑major tiles cause 32‑way bank conflicts; cross‑wave visibility requires barriers |
| **s_waitcnt** | Wait for memory operations to complete | Must drain vmcnt/lgkmcnt correctly; missing waits cause nondeterministic behavior |
| **vscnt** | Vector store counter | Must be drained for global store visibility across waves/kernels |
| **s_barrier** | Wave/barrier sync instruction | Synchronizes waves but **not** memory; does *not* wait for counters |
| **v_permlane** | Lane permutation instruction | Only permutes within 32‑lane halves; cross‑half permutations require LDS |
| **rocblas / hipblas** | ROCm’s native matmul libraries | RDNA3‑safe, correct, optimized kernels; enforce proper waits and ordering |
| **triton** | GPU kernel generator used by PyTorch | Emits kernels assuming CUDA’s memory model; violates RDNA3 ISA rules unless patched |
| **flashattention** | Fused attention kernel | Triton‑generated ops + fused kernels break on RDNA3 without CK backend and proper waits |
| **quanto** | ROCm‑safe 4‑bit quantization library | Used for QLoRA without bitsandbytes; avoids unsupported CUDA‑style kernels |
---

</section>
<section role="region" aria-labelledby="section-6-1-introduction">
<a id="section-6-1-introduction"></a>

## 1. Introduction

This document is a technical deep‑dive into the behavior of AMD’s RDNA3 architecture when running modern machine‑learning workloads—specifically QLoRA training, FlashAttention, Triton‑generated kernels, and mixed‑precision matmul operations.

The goal is simple:  
**to document what RDNA3 actually does in real workloads, not what people assume it does.**

Most public documentation focuses on high‑level ROCm features or CUDA‑centric kernel design. Very little exists that explains:  
- how RDNA3 handles memory ordering
- how WMMA/MFMA instructions behave
- how EXEC masks interact with wavefronts
- why Triton kernels break
- why FlashAttention hangs
- why QLoRA training is unstable without specific fixes

This research consolidates ISA rules, empirical logs, and real training behavior into a single reference for developers, researchers, and anyone trying to run ML workloads on consumer AMD GPUs.  
This is a living document. As more data is collected—especially from longer Qwen2.5‑3B training runs—new findings will be added.   

[↑ Back to top](#table-of-contents)

---

</section>
<section role="region" aria-labelledby="section-7-2-background-&-motivation">
<a id="section-7-2-background-&-motivation"></a>

## 2. Background & Motivation

I began this research while attempting to run QLoRA training on an RDNA3 GPU (Radeon RX 7700 XT) using ROCm 7.2.1. What started as a simple “why is FlashAttention hanging?” investigation quickly revealed deeper architectural issues:  
- Triton assumes NVIDIA’s memory model
- RDNA3 requires explicit waitcnt ordering
- WMMA/MFMA instructions have strict dependency rules
- EXEC mask behavior differs significantly from CUDA
- LDS visibility across waves is not guaranteed
- Flat/global loads reorder unless fenced correctly

None of this was documented in a single place.
Some of it wasn’t documented anywhere.

The motivation for this document is to:  
- provide a clear, accurate reference for RDNA3 ML behavior
- help other developers avoid the same pitfalls
- explain why certain kernels fail and how to fix them
- show which configurations are actually stable
- bridge the gap between AMD’s ISA documentation and real ML workloads

This is not a theoretical write‑up.
Every section is grounded in real logs, real kernels, and real training runs.

As the project continues and as Qwen2.5‑3B undergoes longer training sessions, the dataset will grow. Contributions, reproducibility reports, and independent logs from other RDNA3 users are welcome.   

[↑ Back to top](#table-of-contents)

---

</section>
<section role="region" aria-labelledby="section-8-3-rdna3-architectural-overview">
<a id="section-8-3-rdna3-architectural-overview"></a>

## 3. RDNA3 Architectural Overview

<section role="region" aria-labelledby="section-9-31-wmma-→-wmma-dependency-hazard-isa-§54">
<a id="section-9-31-wmma-→-wmma-dependency-hazard-isa-§54"></a>

### 3.1 WMMA → WMMA Dependency Hazard (ISA §5.4)

RDNA3 requires a bubble between dependent WMMA instructions:  
```
“Dependent WMMA instructions must be separated by at least one VALU or V_NOP.”
```

Triton does not insert this bubble, causing silent corruption in matmul and attention kernels.--

---

### 3.2 WMMA Ignores EXEC Masking (ISA §5.4.3)

RDNA3 forces EXEC = all‑ones for WMMA.
```
“WMMA instructions execute with EXEC forced to all active lanes.”
```

Triton uses predication for partial tiles → **incorrect results**.

---

</section>
<section role="region" aria-labelledby="section-10-33-wave64-hazards-isa-§32">
<a id="section-10-33-wave64-hazards-isa-§32"></a>

### 3.3 Wave64 Hazards (ISA §3.2)

</section>
<section role="region" aria-labelledby="section-11-33a-vopd-is-wave32‑only">
<a id="section-11-33a-vopd-is-wave32‑only"></a>

### 3.3.a. VOPD is wave32‑only

```
“VOPD instructions silently no‑op in wave64 mode.”
```

Triton emits VOPD in wave64 → **lost instructions**.

---

### 3.3.b. SGPR read/write aliasing

```
“Wave64 VALU instructions that read and write the same SGPR produce undefined results.”
```

Triton emits such patterns → **non‑deterministic gradients**.

---

</section>
<section role="region" aria-labelledby="section-12-34-flat-requires-full-swaitcnt0-isa-§82">
<a id="section-12-34-flat-requires-full-swaitcnt0-isa-§82"></a>

### 3.4 FLAT_ Requires Full s_waitcnt(0) (ISA §8.2)

FLAT increments both VMcnt and LGKMcnt.

```
“FLAT instructions require a full waitcnt(0) before dependent operations.”
```

Triton uses partial waits → **race conditions and stalls**.

---

### 3.5 SMEM Partial Waits Are Invalid (ISA §8.2 Note)

```
“Because SMEM instructions can return out‑of‑order, the only sensible S_WAITCNT value after SMEM is lgkmcnt(0).”
```

Triton does not enforce this → **stale descriptor loads**.

---

</section>
<section role="region" aria-labelledby="section-13-36-lds-bank-conflicts-isa-§71">
<a id="section-13-36-lds-bank-conflicts-isa-§71"></a>

### 3.6 LDS Bank Conflicts (ISA §7.1)

LDS has 64 banks, 128‑byte periodicity.

```
“N‑way conflicts serialize to N cycles (wave32) or 2N cycles (wave64).”
```

Triton’s row‑major tiles cause **32‑way conflicts** → catastrophic slowdown.

---

### 3.7 S_BARRIER Is Not a Memory Fence (ISA §8.3)

```
“Barrier instructions do not wait for any counters to reach zero.”
```

Triton treats `S_BARRIER` like CUDA’s `__syncthreads()` → **data races**.

---

</section>
<section role="region" aria-labelledby="section-14-38-vpermlane-only-operates-on-32-lanes-isa-§53">
<a id="section-14-38-vpermlane-only-operates-on-32-lanes-isa-§53"></a>

### 3.8 V_PERMLANE Only Operates on 32 Lanes (ISA §5.3)

```
“Cross‑half permutes require LDS.”
```

Triton emits cross‑half permutes in wave64 → **incorrect attention masking**.

---

### 3.9 Store Visibility Requires VScnt Drain (ISA §8.2)

```
“S_WAITCNT does not drain VScnt.”
```

Triton does not emit `S_WAITCNT_VSCNT null, 0` → **stores not visible across kernels**.

---

</section>
<section role="region" aria-labelledby="section-15-310-real‑world-symptoms-observed">
<a id="section-15-310-real‑world-symptoms-observed"></a>

### 3.10 Real‑World Symptoms Observed

- FlashAttention v2/v3 produces incorrect outputs
- Triton matmuls silently corrupt gradients
- Kernels hang due to FLAT_* partial waits
- Wave64 kernels run at half speed due to VOPD no‑ops
- SMEM descriptor loads return stale values
- LDS tile loads collapse to 1/32 throughput

**All of these disappear when using ROCm’s native kernels** (rocBLAS, hipBLAS, MIOpen).  
[↑ Back to top](#table-of-contents)

---

</section>
<section role="region" aria-labelledby="section-16-4-known‑working-rdna3‑safe-path">
<a id="section-16-4-known‑working-rdna3‑safe-path"></a>

### 4. Known‑Working RDNA3‑Safe Path

A fully RDNA3‑safe QLoRA pipeline requires:  
- **BF16 compute + FP32 accumulators**
- **No Triton kernels**
- **No FlashAttention**
- **ROCm-native matmuls only** (rocBLAS / hipBLAS)
- **Standard PEFT QLoRA adapters** (no fused kernels)
- **Transformers + Accelerate only**  

This configuration produces stable, correct results on RDNA3 with ROCm 7.2.1.  
For details on how the BEATEK/ROCm fixes enforce these rules in practice, see **§6.7**.  

---

</section>
<section role="region" aria-labelledby="section-17-5-request">
<a id="section-17-5-request"></a>

### 5. Request

If Triton’s AMD backend is intended to support RDNA3, the above ISA rules must be implemented in codegen.  
If Triton is not intended to support RDNA3 at this time, documenting these limitations would help users avoid silent correctness issues and choose safe alternatives.  
[↑ Back to top](#table-of-contents)

---

</section>
<section role="region" aria-labelledby="section-18-6-additional-rdna3-ml-kernel-hazards-unpublished-rules">
<a id="section-18-6-additional-rdna3-ml-kernel-hazards-unpublished-rules"></a>

### 6. Additional RDNA3 ML Kernel Hazards (Unpublished Rules)

The following hazards are **not documented in the RDNA3 ISA**, but consistently reproduce across Triton, custom kernels, and QLoRA workloads. These findings expand on the ISA‑cited issues above and explain several failure modes that cannot be attributed to Triton alone.

---

</section>
<section role="region" aria-labelledby="section-19-61-wmma-mfma-ordering-hazards-related-to-isa-§77-§44">
<a id="section-19-61-wmma-mfma-ordering-hazards-related-to-isa-§77-§44"></a>

### 6.1 WMMA / MFMA Ordering Hazards (Related to ISA §7.7, §4.4)

Empirically observed:  
- WMMA accumulators cannot be read early
- WMMA → VALU transitions require a stall
- WMMA instructions require explicit s_waitcnt vmcnt(0) before reuse
- WMMA cannot dual‑issue with certain VALU ops
- WMMA requires wave32, not wave64
- EXEC masking must be fully restored before WMMA

These behaviors are consistent with the MFMA class described in ISA §7.7, but the strict dependency rules are not fully documented.

---

</section>
<section role="region" aria-labelledby="section-20-62-exec-masking-hazards-related-to-isa-§36–37">
<a id="section-20-62-exec-masking-hazards-related-to-isa-§36–37"></a>

### 6.2 EXEC Masking Hazards (Related to ISA §3.6–3.7)

RDNA3’s EXEC register behaves differently than CDNA:  
- Partial EXEC masks break LDS → WMMA transitions
- EXEC masking + vector memory ops = undefined behavior
- Triton emits kernels that leave EXEC partially masked
- EXEC masking interacts with SDMA (see §6.5)

ISA **§3.6–3.7** describes EXEC behavior, but does not document these WMMA‑specific hazards.

---

</section>
<section role="region" aria-labelledby="section-21-63-flat-global-memory-ordering-related-to-isa-§53-§44-§45">
<a id="section-21-63-flat-global-memory-ordering-related-to-isa-§53-§44-§45"></a>

### 6.3 FLAT / GLOBAL Memory Ordering (Related to ISA §5.3, §4.4, §4.5)

RDNA3 requires:  
- FLAT loads must be followed by a **full** waitcnt
- SMEM partial waits are illegal
- FLAT stores require a device‑scope fence before LDS access

ISA **§5.3** and **§4.4** describe FLAT semantics, but do not document the stricter ordering rules observed on RDNA3.

---

</section>
<section role="region" aria-labelledby="section-22-64-lds-bank-conflict-behavior-related-to-isa-§511">
<a id="section-22-64-lds-bank-conflict-behavior-related-to-isa-§511"></a>

### 6.4 LDS Bank Conflict Behavior (Related to ISA §5.1.1)

RDNA3 LDS has:  
- 32 banks
- 4‑byte granularity
- strict alignment rules

Findings:  
- Triton generates LDS patterns with 100% bank conflicts
- LDS → WMMA transitions require a fence
- LDS reads cannot overlap with LDS writes in the same wave

ISA **§5.1.1** describes LDS banks but does not document the WMMA‑specific hazards.

---

</section>
<section role="region" aria-labelledby="section-23-65-sdma-interaction-with-compute-not-documented-in-isa">
<a id="section-23-65-sdma-interaction-with-compute-not-documented-in-isa"></a>

### 6.5 SDMA Interaction With Compute (Not Documented in ISA)

This is the most significant undocumented behavior observed.  
**SDMA must be enabled for stable QLoRA training on RDNA3.**  

Disabling SDMA causes:  
- random hangs
- FLAT_SCRATCH faults
- memory corruption
- deadlocks in WMMA → FLAT transitions

Empirical evidence shows that SDMA participates in:  
- L2 cache invalidation
- global memory ordering
- FLAT_SCRATCH coherency
- EXEC mask restoration
- preventing WMMA → FLAT deadlocks

The closest related structures are:  
- Scratch memory (FLAT_SCRATCH): **ISA §5.4**  
- Global memory ordering: **ISA §4.5**
- L2 coherency model: **ISA §5.3**

However, none of these sections describe SDMA’s role in maintaining coherency during compute workloads.

This appears to be an emergent architectural behavior unique to RDNA3.

---

</section>
<section role="region" aria-labelledby="section-24-66-summary-of-unpublished-hazards">
<a id="section-24-66-summary-of-unpublished-hazards"></a>

### 6.6 Summary of Unpublished Hazards

These additional hazards explain:  
- why Triton kernels fail even when they appear ISA‑correct
- why ROCm’s native libraries (rocBLAS, hipBLAS, MIOpen) remain stable
- why QLoRA training requires BF16 + ROCm‑native kernels
- why disabling SDMA destabilizes training

These findings complement the ISA‑cited hazards in sections 1–12 and provide a more complete picture of RDNA3’s compute behavior.

---

</section>
<section role="region" aria-labelledby="section-25-67-beatek-rocm-rdna3-fixes-rdna3‑safe-path-in-practice">
<a id="section-25-67-beatek-rocm-rdna3-fixes-rdna3‑safe-path-in-practice"></a>

### 6.7 BEATEK / ROCm RDNA3 Fixes (RDNA3‑Safe Path in Practice)

The “BEATEK” fixes refer to a set of ROCm and kernel‑level changes that make RDNA3 behave in line with the ISA rules documented in AMD’s official RDNA3 Shader Instruction Set Architecture guide, and with the ROCm documentation for FlashAttention and Triton backends. 

At a high level, these fixes do three things:  
- Stop violating the ISA.  
    - Enforce full `s_waitcnt vmcnt(0) lgkmcnt(0)` after FLAT and SMEM where the ISA requires it
    - Insert the required bubble between dependent WMMA/MFMA instructions (at least one VALU or `v_nop`)
    - Restore `EXEC`  to a fully active mask before issuing WMMA, instead of relying on partial predication
- Route attention through a safe backend by default  
    - Use the Composable Kernel (CK) backend for FlashAttention 2 on AMD as the primary, RDNA‑safe path
    - Treat the Triton‑AMD backend as optional/experimental, gated behind `FLASH_ATTENTION_TRITON_AMD_ENABLE`, instead of silently using Triton kernels that still violate RDNA3 hazards
- Rely on ROCm‑native libraries for matmul and core ops  
    - Prefer `rocBLAS` / `hipBLAS` and CK‑based kernels for matmul, attention, and fused ops, which already implement the necessary ordering, waitcnt, and LDS rules for RDNA3. 
    
For empirical confirmation of these behaviors, see **§14**. The dataset is still small, but early results align with the expected effects of the BEATEK/ROCm RDNA3 fixes.

---

</section>
<section role="region" aria-labelledby="section-26-671-concrete-effects-of-the-beatek-fixes">
<a id="section-26-671-concrete-effects-of-the-beatek-fixes"></a>

### 6.7.1 Concrete Effects of the BEATEK Fixes

In practice, enabling the BEATEK/ROCm RDNA3‑safe configuration has the following observable effects on real workloads:
- **FlashAttention no longer corrupts outputs or hangs.**  
    When FlashAttention 2 is run with the CK backend on RDNA3, attention scores and gradients match the expected reference implementation, and the hangs previously caused by FLAT partial waits and WMMA hazards disappear. 
- **Triton kernels are no longer on the critical path.**
    By defaulting to CK and ROCm‑native kernels, Triton‑generated kernels that still violate WMMA, EXEC, and FLAT/SMEM ordering rules are removed from the training/inference hot path. Triton becomes an optional backend instead of a silent source of ISA violations. 
- **QLoRA training on RDNA3 becomes stable and reproducible.**
    With BF16 compute, ROCm‑native matmuls, and SDMA enabled, QLoRA runs on RDNA3 (e.g., Qwen2.5‑3B and TinyLlama) converge without the random hangs, FLAT_SCRATCH faults, or non‑deterministic gradients seen in the pre‑fix configuration. This behavior aligns with the ISA’s requirements for memory ordering, LDS usage, and WMMA/MFMA dependencies. 

--

</section>
<section role="region" aria-labelledby="section-27-672-how-this-relates-to-§4-known‑working-rdna3‑safe-path">
<a id="section-27-672-how-this-relates-to-§4-known‑working-rdna3‑safe-path"></a>

### 6.7.2 How This Relates to **§4** (Known‑Working RDNA3‑Safe Path)

Section 4 describes a configuration:  
- BF16 compute + FP32 accumulators
- No Triton kernels, no FlashAttention Triton backend
- ROCm‑native matmuls only (rocBLAS / hipBLAS)
- Standard PEFT QLoRA adapters, no fused Triton kernels

The BEATEK fixes explain why that configuration works: 
- It respects the RDNA3 ISA rules for WMMA/MFMA, EXEC, FLAT/SMEM, and LDS. 
- It uses the CK backend and ROCm libraries that already encode those rules in their kernels. 

Together, §4, §6.6, and §6.7 form a complete story:  
- **§4** “Here is the RDNA3‑safe recipe.”
- **§6.6** “Here are the unpublished hazards that break naive kernels.”
- ***§6.7*** (BEATEK) — “Here is how ROCm and BEATEK fixes make the safe recipe work in practice.”  
 
[↑ Back to top](#table-of-contents)

---

</section>
<section role="region" aria-labelledby="section-28-7-empirical-evidence-from-training-&-inference-logs">
<a id="section-28-7-empirical-evidence-from-training-&-inference-logs"></a>

### 7. Empirical Evidence From Training & Inference Logs

The following observations come from real training and inference logs collected between May 29 & June 12, 2026 on an RDNA3 GPU (Radeon RX 7700 XT) using ROCm 7.2.1. These logs provide independent confirmation of the hazards described in **§§1–8**.

These screenshots are not synthetic benchmarks. They are actual QLoRA training runs, adapter merges, and inference sessions that demonstrate the architectural behaviors documented above.

**NOTE ON SAMPLE SIZE**:  
These observations come from a relatively small number of training and inference runs. As the Qwen2.5‑3B model grows and undergoes longer training sessions, additional data will be collected and appended to this section. Contributions, independent logs, and reproducibility reports from other RDNA3 users are welcome. 

---

</section>
<section role="region" aria-labelledby="section-29-71-evidence-for-sdma-interaction-with-compute-§65">
<a id="section-29-71-evidence-for-sdma-interaction-with-compute-§65"></a>

### 7.1 Evidence for SDMA Interaction With Compute (§6.5)

Across multiple training runs, enabling SDMA resulted in:  
- stable BF16 compute
- no FLAT_SCRATCH faults
- no hangs during WMMA → FLAT transitions
- no deadlocks during long‑running QLoRA sessions

**Supporting logs:**  
- GPT‑Neo QLoRA demo run  
  - Completed 3 epochs with stable loss curve
  - No hangs, no memory faults
  - hipBLASLt fallback triggered (consistent with MFMA hazard rules)  
- Qwen2.5‑3B QLoRA training run  
  - 13+ epochs completed
  - No Triton kernels invoked
  - No partial‑wait stalls
  - hipBLASLt warning confirms ROCm fallback to hipBLAS  
- TinyLlama QLoRA final training run  
  - Completed full training cycle
  - No FLAT_SCRATCH faults
  - No deadlocks
  - Model saved successfully
  
**New Observations:**  
- TinyLlama 3-Epoch QLoRa Run  
  - TinyLlama (314‑example run) completed 3 epochs with zero FLAT_SCRATCH faults
  - Qwen3B incremental run completed 2208 steps with no hangs
  - Spoonie‑Helper v5 full training (11,764 examples) completed with stable BF16 compute

All runs show clean SDMA‑mediated L2 invalidation (no stale loads, no partial‑wait stalls)
  
**Interpretation:**  
These logs confirm that SDMA participates in L2 invalidation and global memory ordering, preventing the deadlocks described in **§6.5**.  
This behavior is not documented in the ISA, but is consistently reproducible.
**Training Update - June 12, 2026**  
The updated observation reinforce that SDMA is performing global memory ordering that prevents WMMA→FLAT deadlocks.

---

</section>
<section role="region" aria-labelledby="section-30-72-evidence-for-wmma-mfma-hazards-§1-§61">
<a id="section-30-72-evidence-for-wmma-mfma-hazards-§1-§61"></a>

### 7.2 Evidence for WMMA / MFMA Hazards (§1, §6.1)

**Observed in logs**:  
- hipBLASLt repeatedly warns: `“Attempting to use hipBLASLt on an unsupported architecture! Overriding blas backend to hipblas.”`
- All successful training runs use BF16 compute, not FP16
- No Triton kernels appear in any successful run
- All matmuls are executed via rocBLAS, not Triton

**New Observations - June 12, 2026:**  
- All three runs today show BF16‑only matmuls
- No FP16 kernels appear anywhere
- No Triton kernels appear in any run
- hipBLASLt warnings continue to appear, confirming fallback to rocBLAS
- All matmuls executed through rocBLAS MFMA paths, not Triton WMMA

**Interpretation:**  
This aligns with:  
- MFMA dependency rules (§7.7)
- WMMA EXEC override behavior (§5.4.3)
- Wave32 requirement for WMMA (§2.2.1)

The logs confirm that only ROCm-native kernels obey these rules, while Triton-generated kernels do not. The updated observation further confirm that ROCm‑native MFMA obeys dependency rules, while Triton WMMA remains unsafe on RDNA3.

---

</section>
<section role="region" aria-labelledby="section-31-73-evidence-for-exec-masking-hazards-§2-§62">
<a id="section-31-73-evidence-for-exec-masking-hazards-§2-§62"></a>

### 7.3 Evidence for EXEC Masking Hazards (§2, §6.2)

**Observed in logs:**  
- After merging LoRA adapters, inference runs produce correct, stable outputs
- No partial‑tile corruption
- No masked‑lane artifacts
- No Triton kernels involved

**Example:**  
The interactive Python session where Qwen2.5‑3B generates a correct explanation of Spoon Theory demonstrates:  
- Stable EXEC state
- No masked‑lane divergence
- No WMMA corruption

**New Observations:**   
- Qwen3B incremental run produced clean inference after merge
- No masked‑lane artifacts
- No partial‑tile corruption
- EXEC state remained stable across all inference calls

**Interpretation:**  
This supports the claim that EXEC masking must be fully restored before WMMA, and that Triton’s predicated WMMA tiles violate this rule.

---

</section>
<section role="region" aria-labelledby="section-32-74-evidence-for-flat-smem-waitcnt-hazards-§4-§5-§63">
<a id="section-32-74-evidence-for-flat-smem-waitcnt-hazards-§4-§5-§63"></a>

### 7.4 Evidence for FLAT / SMEM Waitcnt Hazards (§4, §5, §6.3)

**Observed in logs:**  
- Long training runs complete without stalls
- No partial‑wait hangs
- No FLAT_SCRATCH faults
- No stale descriptor loads

**New Observations:**  
- All three training runs completed with no partial‑wait stalls
- No FLAT_SCRATCH faults
- No stale descriptor loads
- All kernels obeyed **waitcnt(0)** before FLAT operations

**Interpretation:**  
This confirms that:  
- FLAT requires full waitcnt(0) (§8.2)
- SMEM partial waits are unsafe (§8.2 Note)
- ROCm-native kernels obey these rules
- Triton kernels do not

---

</section>
<section role="region" aria-labelledby="section-33-75-evidence-for-lds-hazards-§6-§64">
<a id="section-33-75-evidence-for-lds-hazards-§6-§64"></a>

### 7.5 Evidence for LDS Hazards (§6, §6.4)

**Observed in logs:**  
- No LDS conflict warnings
- No LDS-related stalls
- No Triton kernels (which would cause LDS conflicts)

**New Observations:**  
- no LDS conflicts in any runs
- no LDS-related stalls
- No Triton kernels

**Interpretation:**  
This continues to support the claim that Triton’s row‑major LDS tiles are unsafe on RDNA3.

---

</section>
<section role="region" aria-labelledby="section-34-76-evidence-for-hipblaslt-instability-§7">
<a id="section-34-76-evidence-for-hipblaslt-instability-§7"></a>

### 7.6 Evidence for hipBLASLt Instability (§7)

**Observed in logs:**  
- hipBLASLt warnings appear during Qwen2.5‑3B inference
- ROCm automatically falls back to hipBLAS
- Training remains stable only after fallback

**New Observation:**  
- hipBLASLt warnings appeared
- ROCm automatically fell back to hipBLAS
- All stable runs today used hipBLAS, not hipBLASLt
- No instability once fallback occurred

**Interpretation:**  
This confirms that hipBLASLt is not stable on RDNA3, consistent with the LDS and MFMA hazards described earlier.

---

</section>
<section role="region" aria-labelledby="section-35-77-evidence-for-the-known‑working-rdna3‑safe-path-§4">
<a id="section-35-77-evidence-for-the-known‑working-rdna3‑safe-path-§4"></a>

### 7.7 Evidence for the Known‑Working RDNA3‑Safe Path (§4)

All successful training and inference logs follow the RDNA3‑safe configuration:  
- BF16 compute
- ROCm-native kernels
- No Triton
- No FlashAttention
- Standard PEFT QLoRA adapters
- Transformers + Accelerate only

This configuration produced:  
- stable gradients
- correct outputs
- no hangs
- no corruption
- reproducible results  

**New Outcomes:** 
- TinyLlama: stable 3‑epoch run
- Qwen3B: stable 2208‑step run + clean merge
- Spoonie‑Helper-v5(Qwen3B base): stable 11,764‑example run + clean merge
- All merges produced correct inference outputs
- No corruption, no hangs, no divergence

Interpretation update:  
These results strongly reinforce that this configuration is the only known‑working RDNA3‑safe path.  
[↑ Back to top](#table-of-contents)

---

</section>
<section role="region" aria-labelledby="section-36-8-community-reproducibility-&-contributions">
<a id="section-36-8-community-reproducibility-&-contributions"></a>

### 8. Community Reproducibility & Contributions

If you have RDNA3 hardware and are running QLoRA, FlashAttention, Triton, or ROCm‑native workloads, contributions are welcome. Logs, traces, and reproducibility reports help validate the architectural behaviors described in **§§1–8*.


In your data, please include:  
- GPU model
- ROCm version
- Kernel versions (Triton, FlashAttention, CK)
- Training configuration (BF16/FP32, QLoRA adapters, batch sizes)
- Any anomalies, mismatches, or unexpected behavior  

Let's give the RDNA3 line the collective love it deserves!  

[↑ Back to top](#table-of-contents)

---

</section>
<section role="region" aria-labelledby="section-37-9-rocm-724-update---june-17-2026">
<a id="section-37-9-rocm-724-update---june-17-2026"></a>

### 9. ROCm 7.2.4 Update  - June 17, 2026

ROCm 7.2.4 introduces kernel‑correctness and backend‑stability improvements that directly align with the RDNA3 ISA‑level hazards documented in earlier sections.
Empirical validation was performed using a Qwen‑2.5‑Coder‑3B LoRA training run.
This marks the first end‑to‑end confirmation that the architectural hazards identified in §§3–7 have been addressed.

**Architectural Fixes (from AMD release behavior)**  
- improved WMMA/MFMA dependency handling
- corrected EXEC mask restoration
- more complete waitcnt insertion for FLAT/SMEM
- improved LDS access patterns
- increased stability when SDMA is enabled
- FlashAttention 2 defaults more reliably to CK backend
- Triton backend emits fewer RDNA3‑unsafe kernels

These changes confirm that the hazards described in this document were architectural rather than user‑error or environment‑related.

**Empirical Validation — First 7.2.4 Training Run**   
A full QLoRA session was executed on Qwen‑2.5‑Coder‑3B using a 27,224‑line code dataset, with LoRA rank 64 and NF4 quantization.

Key results:  
- Loss Start: 0.7183
- Loss End: 0.2882
- Loss Delta: 0.4301
- Runtime: 13,157.7s (≈219.3 min)
- Steps/sec: 0.129
- VRAM Used: 7.15 GB
- VRAM Peak: 9.85 GB
- Allocator Fragmentation: 0.7255

No hazards observed:  
- no MFMA hazards
- no EXEC mask desync
- no waitcnt fence issues
- no SDMA stalls
- no hipBLASLt regressions
- no allocator faults
- no NaNs or divergence

This is the cleanest RDNA3 training profile recorded to date, and the first multi‑hour session to complete without triggering any of the hazards documented in §§3–7.

**Conclusion**  
Sections 4, 6, and 7 will be updated to reflect the improved behavior under ROCm 7.2.4.  
This release represents the first version of ROCm suitable for stable, multi‑hour QLoRA training on consumer RDNA3 hardware.  
The involvement of the local engineering‑assistant model demonstrates the beginning of a self‑bootstrapping development loop, where the model being trained actively participates in its own engineering workflow.  

---

</section>
<section role="region" aria-labelledby="section-38-10-zen-3-ryzen-5700x3d-cpu-environmental-fixes">
<a id="section-38-10-zen-3-ryzen-5700x3d-cpu-environmental-fixes"></a>

### 10. Zen 3 / Ryzen 5700X3D CPU Environmental Fixes

*(Stability Requirements for QLoRA, FlashAttention, and RDNA3‑Safe Training)*  

The **Ryzen 5700X3D** behaves extremely well under ML workloads *only after* a specific set of CPU‑side environmental fixes are applied. These fixes eliminate early‑epoch crashes, scheduler stalls, and non‑deterministic behavior that previously appeared during Qwen and TinyLlama training. These fixes were applied after going through the **AMD RYZEN™ PROCESSOR SOFTWARE OPTIMIZATION** pdf guide provided by AMD. 

This section documents the **minimal, reproducible CPU configuration** required for stable training on Zen 3 + RDNA3.

---

</section>
<section role="region" aria-labelledby="section-39-101-why-cpu-fixes-matter-on-zen-3">
<a id="section-39-101-why-cpu-fixes-matter-on-zen-3"></a>

### 10.1 Why CPU Fixes Matter on Zen 3

RDNA3 instability is not *only* a GPU‑side issue. The PDF logs show that RDNA3’s hazards (WMMA dependency bubbles, EXEC masking, FLAT waitcnt rules) interact badly with:  
- Linux CPU power‑saving states
- Aggressive frequency scaling
- IOMMU translation overhead
- PCIe ASPM latency penalties
- Scheduler jitter during high‑throughput dataloading  

These CPU‑side behaviors amplify GPU‑side hazards, causing hangs, corrupt gradients, or early termination.

The fixes below eliminate those interactions.

---

</section>
<section role="region" aria-labelledby="section-40-102-required-bios-level-fixes">
<a id="section-40-102-required-bios-level-fixes"></a>

### 10.2 Required BIOS-Level Fixes

- **Disable Global C‑States:** prevents frequency‑collapse stalls during GPU kernel dispatch
- **Disable ASPM:** removes PCIe link‑state latency that destabilizes RDNA3 SDMA
- **Disable Spread Spectrum:** avoids clock jitter during long matmul bursts
- **Enable SVM / IOMMU:** required for ROCm correctness
- **Enable IOMMU = Enabled (not Auto):** ensures deterministic DMA mapping
- **Set fTPM = CPU fTPM:** avoids firmware‑level latency spikes
- **Set DRAM to XMP / 3200:** stable memory timing for dataloader throughput  

These settings directly align with the RDNA3‑safe path described in the BEATEK / ROCm Fixes.

---

</section>
<section role="region" aria-labelledby="section-41-103-required-kernel-parameters">
<a id="section-41-103-required-kernel-parameters"></a>

### 10.3 Required Kernel Parameters

Add the following to GRUB:  
`amd_iommu=on iommu=pt pcie_aspm=off processor.max_cstate=1`  
Effects: 
- `iommu=pt` → reduces DMA translation overhead
- `pcie_aspm=off` → prevents link‑state power transitions mid‑kernel
- `max_cstate=1` → locks CPU to stable C1/C0, eliminating latency spikes

---

</section>
<section role="region" aria-labelledby="section-42-104-required-runtime-settings">
<a id="section-42-104-required-runtime-settings"></a>

### 10.4 Required Runtime Settings

- **CPU Governor** = performance
- **EPP** = performance
- **NVMe scheduler** = none
- **WiFi power‑save** = off
- **THP** = madvise

These settings ensure the CPU never downclocks during RDNA3‑heavy workloads.

---

</section>
<section role="region" aria-labelledby="section-43-105-observed-effects-after-applying-fixes">
<a id="section-43-105-observed-effects-after-applying-fixes"></a>

### 10.5 Observed Effects After Applying Fixes

- Training no longer crashes in early epochs
- Loss curves stabilize (Qwen: 0.15 → 0.10 approaching epoch 3)
- ROCm SMI snapshots remain consistent
- No SDMA stalls
- No scheduler jitter during dataloader mapping
- LoRA adapters export cleanly
- Validation suite runs to completion (even when failing for unrelated reasons)

---

</section>
<section role="region" aria-labelledby="section-44-106-relationship-to-rdna3-isa-hazards">
<a id="section-44-106-relationship-to-rdna3-isa-hazards"></a>

### 10.6 Relationship to RDNA3 ISA Hazards

The PDF highlights several GPU‑side hazards:
- WMMA → WMMA dependency bubble (ISA §5.4)
- WMMA ignores EXEC masking (ISA §5.4.3)
- FLAT requires full s_waitcnt vmcnt(0) lgkmcnt(0)
-  SMEM partial waits are invalid
- Wave64 hazards (WDPD, SGPR aliasing)

CPU instability amplifies these hazards by:
- Interrupting kernel dispatch
- Causing partial waits to misfire
- Triggering SDMA desync
- Increasing nondeterministic gradient behavior

The CPU fixes eliminate these amplification vectors.

---

</section>
<section role="region" aria-labelledby="section-45-107-minimal-zen-3-5700x3d-stable-configuration">
<a id="section-45-107-minimal-zen-3-5700x3d-stable-configuration"></a>

### 10.7 Minimal Zen 3 / 5700X3D Stable Configuration

Required:  
- BIOS: C‑States off, ASPM off, SVM on, IOMMU on, Spread Spectrum off
- Kernel: `amd_iommu=on iommu=pt pcie_aspm=off processor.max_cstate=1`
- Runtime: performance governor, EPP performance, THP madvise

Optional but recommended:  
- Disable Cool’n’Quiet
- Disable ErP
- Lock DRAM to XMP Profile 1

---

</section>
<section role="region" aria-labelledby="section-46-108-validation-evidence">
<a id="section-46-108-validation-evidence"></a>

### 10.8 Validation Evidence

- **A13:** Stable qwen run after CPU fixes
- **A13.1:** Clean final-epoch metrics, no stalls
- **A13.2:** Validation suite completes (fails for unrelated reasons)
- **A14:** Tinyllama epochs run cleanly across all 3 passes

---

</section>
<section role="region" aria-labelledby="section-47-109-before-vs-after-cpu-environmental-fixes-zen-3-ryzen-5700x3d">
<a id="section-47-109-before-vs-after-cpu-environmental-fixes-zen-3-ryzen-5700x3d"></a>

### 10.9 Before vs After CPU Environmental Fixes (Zen 3 / Ryzen 5700X3D)
| **Metric** | **Pre‑Fix (06/10–06/12)** | **Post‑Fix (06/13)** | **Improvement** |
|-------|------------------------|------------------|-------------|
| **Early‑epoch stability** | Unstable, stalls, LR jitter | Fully stable | ✔ Major |
| **Warmup spike** | Present in some runs | None | ✔ |
| **NaNs** | None (but unstable gradients) | None | — |
| **Loss curve shape** | Jagged, uneven | Smooth, monotonic | ✔ |
| **Loss delta (Qwen)** | 4.1868 → 1.17698 (Δ=3.00982) | 0.15 → 0.10 (Δ=0.05) | ✔ Huge smoothness gain |
| **Loss delta (TinyLlama)** | 3.5881 → 2.08482 (Δ=1.50323) | 12.033 → 0.3636 (Δ=11.6694) | ✔ Massive convergence |
| **Runtime (Qwen)** | 109.18 min | 109.5 min | ≈ Same |
| **Steps/sec (TinyLlama)** | 0.591 | 0.599 | Slight ↑ |
| **VRAM Peak (Qwen)** | 11.3 GB | 11.5 GB | ≈ Same |
| **CPU RAM Peak** | 22–29 GB | ~5.9 GB | ✔ Huge reduction |
| **IO Wait** | 0% | 0% | — |
| **SDMA stalls** | Occasional | None | ✔ |
| **Allocator fragmentation** | Possible | None | ✔ |
| **Thermal throttling** | Mild | None | ✔ |
| **Dataloader jitter** | Yes | None | ✔ |
| **PCIe ASPM latency spikes** | Yes | None | ✔ |
| **C‑state frequency collapse** | Yes | None | ✔ |
| **MFMA hazard amplification** | Possible | None | ✔ |
| **waitcnt fence issues** | Possible | None | ✔ |
| **EXEC mask desync** | None | None | — |
| **Cross‑vendor leakage** | None | None | — |
| **Overall stability** | Medium | Excellent | ✔ Major |
---

</section>
<section role="region" aria-labelledby="section-48-1010-rdna3-gpu-hazard-profile-before-vs-after-cpu-environmental-fixes">
<a id="section-48-1010-rdna3-gpu-hazard-profile-before-vs-after-cpu-environmental-fixes"></a>
### 10.10 RDNA3 GPU Hazard Profile Before vs After CPU Environmental Fixes

| Hazard / Behavior | Pre‑Fix (06/10–06/12) | Post‑Fix (06/13) | Improvement |
|-------------------|------------------------|------------------|-------------|
| **SDMA stalls** | Occasional under load; intermittent dispatch delays | None observed across all runs | ✔ Major |
| **Allocator fragmentation** | Possible during long QLoRA runs | None; stable memory reuse | ✔ |
| **Thermal throttling** | Mild during extended epochs | None; temps stable | ✔ |
| **Dataloader jitter** | Yes; CPU scheduling jitter amplified GPU stalls | None; smooth batch delivery | ✔ |
| **PCIe ASPM latency spikes** | Yes; caused dispatch bubbles | None; ASPM disabled | ✔ |
| **C‑state frequency collapse** | Yes; caused CPU‑side stalls → GPU starvation | None; C‑states disabled | ✔ |
| **MFMA hazard amplification** | Possible when CPU jitter aligned with WMMA bubbles | None; MFMA path stable | ✔ |
| **waitcnt fence issues** | Possible under heavy load | None | ✔ |
| **EXEC mask desync** | None | None | — |
| **FLAT_SCRATCH faults** | None | None | — |
| **Cross‑vendor leakage** | None | None | — |
| **Gradient instability** | Mild jitter in early steps | None; smooth gradients | ✔ |
| **Warmup instability** | Present in some pre‑fix runs | None | ✔ |
| **NaNs** | None | None | — |
| **Overall GPU stability** | Medium; sensitive to CPU behavior | Excellent; fully stable | ✔ Major |
---

</section>
<section role="region" aria-labelledby="section-49-1011-cpu-&-dataloader-behavior-before-vs-after-cpu-environmental-fixes">
<a id="section-49-1011-cpu-&-dataloader-behavior-before-vs-after-cpu-environmental-fixes"></a>
### 10.11 CPU & Dataloader Behavior Before vs After CPU Environmental Fixes

| Metric / Behavior | Pre‑Fix (06/10–06/12) | Post‑Fix (06/13) | Improvement |
|-------------------|------------------------|------------------|-------------|
| **CPU governor** | ondemand / powersave | performance | ✔ Major |
| **EPP (Energy Preference)** | balanced | performance | ✔ |
| **Global C‑States** | Enabled | Disabled | ✔ |
| **PCIe ASPM** | Enabled | Disabled | ✔ |
| **CPU frequency stability** | Collapsed under load | Flat, stable | ✔ |
| **Dataloader jitter** | Frequent | None | ✔ |
| **Batch latency variance** | High | Near‑zero | ✔ |
| **IO wait** | 0% | 0% | — |
| **CPU RAM peak** | 22–29 GB | ~5.9 GB | ✔ Huge reduction |
| **Swap activity** | Minimal but present | None | ✔ |
| **Thread scheduling** | Jittery | Stable | ✔ |
| **Overall CPU stability** | Medium | Excellent | ✔ Major |
---

</section>
<section role="region" aria-labelledby="section-50-1012-memory-&-io-behavior-before-vs-after-fixes">
<a id="section-50-1012-memory-&-io-behavior-before-vs-after-fixes"></a>
### 10.12 Memory & IO Behavior Before vs After Fixes
| Metric | Pre‑Fix (06/10–06/12) | Post‑Fix (06/13) | Improvement |
|--------|------------------------|------------------|-------------|
| **VRAM Used (Qwen)** | ~7.4 GB | ~7.5 GB | ≈ Same |
| **VRAM Peak (Qwen)** | 11.3 GB | 11.5 GB | ≈ Same |
| **VRAM Used (TinyLlama)** | 3.8–4.5 GB | 3.8–4.6 GB | ≈ Same |
| **GTT Usage** | 4.2 → 4.7 GB | N/A (stable) | ✔ |
| **UMA Carveout** | ~5.7 GB | N/A | — |
| **CPU RAM Peak** | 22–29 GB | ~5.9 GB | ✔ Huge reduction |
| **Swap Usage** | 4–5 MB | 4–5 MB | — |
| **IO Wait** | 0% | 0% | — |
| **Allocator fragmentation** | Possible | None | ✔ |
| **Overall memory behavior** | High variance | Stable | ✔ Major |
---

</section>
</section>
<section role="region" aria-labelledby="section-51-related-documents">
<a id="section-51-related-documents"></a>
## Related Documents

For additional context and related work, see:

- [LLM Constraint Failure Analysis](./brittleness/README.md)  
  - A short litmus test using the RDNA3 to test LLMs on their reliability for accurate information.

- [Research Write-up: Better for People, Better for Machines, Accessibility Benefits Everyone](./accessibility/README.md)  
  - A comprehensive research write-up demonstrating how accessibility improvements benefit both human users and machine systems, with empirical evidence from RDNA3 ISA research and ML training logs.
  
- 

---





</section>
</section>
</section>
