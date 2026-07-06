
<section role="region" aria-labelledby="section-1-8-wmma-execution-model-and-tile-operations">
<a id="section-1-8-wmma-execution-model-and-tile-operations"></a>
# 8. WMMA Execution Model and Tile Operations

<section role="region" aria-labelledby="section-2-81-overview">
<a id="section-2-81-overview"></a>
## 8.1 Overview

RDNA3 introduces a dedicated **Wave Matrix Multiply-Accumulate (WMMA)** pipeline for high-throughput matrix operations. WMMA is the primary mechanism for accelerating ML workloads on GFX11 GPUs, replacing the MFMA instructions used on CDNA/Instinct architectures.

WMMA operates at the wavefront level, not per-lane, and requires full Wave32 participation. All WMMA instructions operate on a **fixed 16x16x16 tile shape**, with multiple precision formats supported for inputs and accumulators.

</section>
<section role="region" aria-labelledby="section-3-82-wmma-tile-geometry">
<a id="section-3-82-wmma-tile-geometry"></a>
## 8.2 WMMA Tile Geometry

All RDNA3 WMMA instructions use the same tile dimensions:
- A matrix: 16 x 16
- B matrix: 16 x 16
- K dimension: 16
- Output tile: 16 x 16

A single WMMA instruction performs:

```text
```text
D = A x B + C
```text

Where:
- A/B are FP16, BF16, INT8, or INT4
- C/D are FP16, BF16, FP32, or INT32 depending on the variant

This tile shape is fixed; larger GEMMs are constructed by issuing multiple WMMA tiles.

## 8.3 Supported WMMA Variants

**Instruction****A/B Input****Accumulator****Use Case**V_WMMA_F32_16X16X16_F16FP16FP32Mixed-precision GEMMV_WMMA_F32_16X16X16_BF16BF16FP32Recommended for trainingV_WMMA_F16_16X16X16_F16FP16FP16Inference workloadsV_WMMA_BF16_16X16X16_BF16BF16BF16BF16 accumulators; denorms flushV_WMMA_I32_16X16X16_IU8INT8INT32Quantized inferenceV_WMMA_I32_16X16X16_IU4INT4INT32QLoRA / 4-bit quantization
*Table 8.1 - WMMA instruction variants on GFX11*

## 8.4 Lane Mapping and Operand Layout

WMMA instructions operate at the wavefront level, not per-lane. Each lane contributes a specific subset of the tile:
- Lanes are grouped into 16-lane sub-tiles
- Each lane loads and processes a fixed fragment of A and B
- The mapping is deterministic and consistent across all WMMA variants

**Key rules:**
- All 32 lanes must be active (EXEC = all-ones)
- Operand VGPRs must be correctly aligned
- LDS tile layouts must match WMMA's expected fragment mapping

Incorrect lane participation or misaligned LDS layouts result in incorrect tile results.

## 8.5 WMMA and EXEC Mask Behavior

WMMA instructions ignore the EXEC mask. This is an architectural rule:
- All 32 lanes participate
- Partial EXEC masks do not disable lanes
- Divergence must be resolved before issuing WMMA

**Best practice:** Before issuing WMMA:

```asm
```text
```text

</section>
<section role="region" aria-labelledby="section-4-86-wmma-dependency-ordering">
<a id="section-4-86-wmma-dependency-ordering"></a>
## 8.6 WMMA Dependency Ordering

**Dependent WMMA -> WMMA:**
If WMMA N writes a VGPR that WMMA N+1 reads, insert **one VALU bubble** (e.g., `V_NOP`) to ensure correct read-after-write ordering.

**WMMA -> VALU:**
If VALU consumes WMMA output, use `S_DELAY_ALU` with the appropriate INSTID.

**WMMA -> Memory:**
If WMMA output is stored to LDS or global memory, drain `lgkmcnt` or `vmcnt` before reuse.

</section>
<section role="region" aria-labelledby="section-5-87-wmma-and-lds-tile-staging">
<a id="section-5-87-wmma-and-lds-tile-staging"></a>
## 8.7 WMMA and LDS Tile Staging

LDS is commonly used to stage A/B tiles before WMMA execution.

**Recommended pattern:**
1. Load A/B fragments into LDS
2. `S_WAITCNT lgkmcnt(0)`
3. Load fragments from LDS into VGPRs
4. Issue WMMA tile
5. Optionally store results back to LDS
6. Synchronize before reuse

</section>
<section role="region" aria-labelledby="section-6-88-gemm-latency-optimizations">
<a id="section-6-88-gemm-latency-optimizations"></a>
## 8.8 GEMM Latency Optimizations

Recent AMD work (June 2026) introduces a new class of **low-latency GEMM kernels** specifically optimized for **LLM inference** on AMD GPUs. These kernels target the dominant bottleneck in decoder-style transformer workloads: small-batch, latency-sensitive matrix multiplies inside attention and MLP blocks. Unlike training workloads, which maximize throughput via large batched GEMMs, LLM inference is constrained by per-token latency, making kernel launch overhead, LDS pressure, and tile scheduling far more important than raw FLOPs.

<section role="region" aria-labelledby="section-7-881-motivation-why-llm-inference-needs-different-gemms">
<a id="section-7-881-motivation-why-llm-inference-needs-different-gemms"></a>
### 8.8.1 Motivation: Why LLM Inference Needs Different GEMMs

LLM inference on RDNA3 is dominated by:
- Small-batch GEMMs (batch size 1-4)
- Short-lived kernels inside each transformer block
- High frequency of matmul dispatches per token
- Strict dependency chains (attention -> MLP -> residual -> next layer)

Inference performance is governed by:
- Kernel launch latency
- LDS tile staging latency
- Register blocking efficiency
- Wavefront scheduling overhead
- Dependency stalls (vmcnt, lgkmcnt)

The new AMD kernels explicitly target these latency sources.

</section>
<section role="region" aria-labelledby="section-8-882-kernel-design-latency-optimized-tile-strategy">
<a id="section-8-882-kernel-design-latency-optimized-tile-strategy"></a>
### 8.8.2 Kernel Design: Latency-Optimized Tile Strategy

AMD's low-latency GEMMs use a modified tiling strategy compared to standard rocBLAS kernels:
- Smaller tiles to reduce LDS footprint
- Reduced register pressure to increase wave occupancy
- Double-buffered LDS loads to hide memory latency
- Shorter dependency chains between WMMA tiles
- Optimized clause grouping to minimize memory bursts
- Wave32-aligned scheduling for WMMA throughput

These kernels are tuned for the RDNA3 WMMA pipeline described in Sections 8.1-8.7.

</section>
<section role="region" aria-labelledby="section-9-883-lds-double-buffering-for-inference">
<a id="section-9-883-lds-double-buffering-for-inference"></a>
### 8.8.3 LDS Double-Buffering for Inference

To minimize stalls between WMMA tiles, the new kernels use two LDS tile buffers (current tile and next tile), allowing:
- WMMA to compute tile N
- while LDS loads tile N+1

This reduces `lgkmcnt` stalls and improves per-tile latency.

</section>
<section role="region" aria-labelledby="section-10-884-register-blocking-and-wavefront-scheduling">
<a id="section-10-884-register-blocking-and-wavefront-scheduling"></a>
### 8.8.4 Register Blocking and Wavefront Scheduling

Inference kernels prioritize:
- Lower VGPR usage -> higher occupancy
- Shorter wavefront lifetimes -> fewer scheduler stalls
- Predictable WMMA -> VALU -> WMMA transitions

This aligns with RDNA3's Wave32 WMMA pipeline, VOPD dual-issue behavior, and strict WMMA dependency rules (Section 8.6).

</section>
<section role="region" aria-labelledby="section-11-885-impact-on-transformer-inference">
<a id="section-11-885-impact-on-transformer-inference"></a>
### 8.8.5 Impact on Transformer Inference

These kernels reduce latency in:
- QKV projection GEMMs
- Attention score matmuls
- Value aggregation matmuls
- MLP expansion and contraction GEMMs

The result is lower per-token latency, smoother dependency chains, reduced kernel launch overhead, and improved small-batch throughput.

</section>
<section role="region" aria-labelledby="section-12-886-practical-implications-for-rdna3-users">
<a id="section-12-886-practical-implications-for-rdna3-users"></a>
### 8.8.6 Practical Implications for RDNA3 Users

For RDNA3 inference workloads:
- Prefer BF16 or FP16 WMMA for maximum kernel compatibility
- Use Wave32 exclusively
- Ensure EXEC mask = all-ones before WMMA
- Avoid divergence around GEMM regions
- Keep batch size small (1-4) to benefit from low-latency kernels
- Use ROCm versions >= 7.2.4 for full kernel availability

</section>
<section role="region" aria-labelledby="section-13-887-summary">
<a id="section-13-887-summary"></a>
### 8.8.7 Summary

AMD's low-latency GEMM kernels represent the first inference-specific optimization pass for RDNA3. They align directly with the architectural behavior described in Sections 8.1-8.7 and improve transformer inference by reducing tile-level latency, dependency stalls, and LDS pressure.

</section>
</section>
<section role="region" aria-labelledby="section-14-89-precision-behavior">
<a id="section-14-89-precision-behavior"></a>
## 8.9 Precision Behavior

**FP16:**
- Configurable denorm handling
- Limited exponent range
- Suitable for inference

**BF16:**
- FP32-range exponent
- Denorms always flush in WMMA
- Preferred for training

**FP32 Accumulators:**
- Preserve full precision
- Recommended for all training workloads

**INT8 / INT4:**
- Use INT32 accumulators
- Ideal for quantized inference and QLoRA

</section>
<section role="region" aria-labelledby="section-15-810-wmma-best-practices">
<a id="section-15-810-wmma-best-practices"></a>
## 8.10 WMMA Best Practices

- Use Wave32 for all WMMA kernels
- Ensure EXEC = all-ones before issuing WMMA
- Insert a V_NOP between dependent WMMA instructions
- Use FP32 accumulators for training
- Use LDS for cooperative tile loads
- Avoid divergence around WMMA regions
- Use clauses for predictable memory sequences


</section>
</section>
