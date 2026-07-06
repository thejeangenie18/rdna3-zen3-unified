
<section role="region" aria-labelledby="section-1-2-shader-isa-gfx1100gfx1101gfx1102">
<a id="section-1-2-shader-isa-gfx1100gfx1101gfx1102"></a>
# 2. Shader ISA (gfx1100/gfx1101/gfx1102)

<section role="region" aria-labelledby="section-2-21-wavefront-execution-wave32-vs-wave64">
<a id="section-2-21-wavefront-execution-wave32-vs-wave64"></a>
## 2.1 Wavefront Execution: Wave32 vs. Wave64

RDNA3 executes natively in **Wave32**. This is the recommended mode for all compute and ML workloads. Wave64 is supported for compatibility and can be enabled via `-mwavefrontsize64` in HIP/LLVM, but it is implemented as **two sequential Wave32 passes**, not as a true 64-lane SIMD.

**Wave64 Behavioral Differences**

**Behavior****Description****Impact**VOPD not issuedDual-issue VALU instructions (VOPD) are only supported in Wave32Reduced VALU throughputSGPR read/write orderingSGPRs are read before writeback across both Wave32 passesMay produce unexpected results if code assumes single-pass semanticsV_PERMLANE granularityLane permutes operate on 32-lane groupsCross-half permutations require LDS-based staging
*Table 2.1 - Wave64 silent hazards on GFX11*

> **Note:** These behaviors are architectural characteristics of Wave64 emulation on RDNA3. Wave32 is strongly recommended for performance-critical workloads.

</section>
<section role="region" aria-labelledby="section-3-22-register-files">
<a id="section-3-22-register-files"></a>
## 2.2 Register Files

<section role="region" aria-labelledby="section-4-vgprs">
<a id="section-4-vgprs"></a>
### VGPRs

- gfx1100/gfx1101: 1536 VGPRs per SIMD32
- gfx1102/gfx1103: 1024 VGPRs per SIMD32
- VGPR allocation occurs in blocks depending on wave mode and device.

**Device****Wave Mode****VGPR Allocation Block**gfx1100/1101Wave3224 VGPRsgfx1100/1101Wave6412 VGPRsgfx1102/1103Wave3216 VGPRsgfx1102/1103Wave648 VGPRs
*Table 2.2 - VGPR allocation block sizes by device and wave mode*

> **Note:** Some VGPR indices are reserved for internal use. Accessing an invalid VGPR index results in a defined fallback behavior (e.g., reading VGPR0), not a trap.

</section>
<section role="region" aria-labelledby="section-5-sgprs">
<a id="section-5-sgprs"></a>
### SGPRs

- 106 general-purpose SGPRs per wave, plus VCC
- Hardware allocates **128 SGPRs** regardless of usage
- SGPR count does **not** affect occupancy
- 64-bit SGPR operands must be **even-aligned**
- SMEM instructions requiring more than 64-bit operands must be **quad-aligned**

Misalignment does not generate traps; developers should ensure correct alignment for predictable behavior.

</section>
</section>
<section role="region" aria-labelledby="section-6-23-wmma-wave-matrix-multiply-accumulate">
<a id="section-6-23-wmma-wave-matrix-multiply-accumulate"></a>
## 2.3 WMMA: Wave Matrix Multiply-Accumulate

RDNA3 introduces **WMMA** instructions for matrix multiplication. These are distinct from MFMA (CDNA/Instinct) and are the primary path for ML workloads on GFX11.

RDNA3 supports a **single tile shape**: 16 x 16 x 16.

**WMMA Instruction Variants**

**Instruction****A/B Input****Accumulator****Notes**V_WMMA_F32_16X16X16_F16FP16FP32Mixed precisionV_WMMA_F32_16X16X16_BF16BF16FP32Recommended for trainingV_WMMA_F16_16X16X16_F16FP16FP16Suitable for inferenceV_WMMA_BF16_16X16X16_BF16BF16BF16BF16 denorms flush to zeroV_WMMA_I32_16X16X16_IU8INT8INT32Integer GEMMV_WMMA_I32_16X16X16_IU4INT4INT324-bit integer GEMM
**WMMA Execution Rules**

EXEC mask: WMMA instructions operate on all lanes of the wavefront. The EXEC mask must be fully enabled before issuing WMMA.

Dependency ordering: Back-to-back WMMA instructions that share operands require a VALU bubble (e.g., V_NOP) to ensure correct read-after-write ordering.

Denormal handling:
- FP16 denorms: configurable
- BF16 denorms: always flushed in WMMA
- FP32 accumulators: preserve full precision

</section>
<section role="region" aria-labelledby="section-7-24-vopd-dual-issue-valu-wave32-only">
<a id="section-7-24-vopd-dual-issue-valu-wave32-only"></a>
## 2.4 VOPD: Dual-Issue VALU (Wave32 Only)

VOPD allows two VALU instructions to be issued in a single cycle. This feature is **Wave32-only**.

**Constraints:**
- Both instructions must be VOPD-eligible
- X-slot and Y-slot cannot write the same VGPR
- Y-slot cannot read a VGPR written by X-slot
- SGPR operands and literal constants are not permitted in VOPD pairs

VOPD is a key throughput feature for RDNA3 compute kernels.

</section>
<section role="region" aria-labelledby="section-8-25-cache-control-bits-and-gfx10-to-gfx11-breaking-change">
<a id="section-8-25-cache-control-bits-and-gfx10-to-gfx11-breaking-change"></a>
## 2.5 Cache Control Bits and GFX10 to GFX11 Breaking Change

RDNA3 introduces updated cache control semantics.

> **Important:** The meaning of the `dlc` (data locality control) bit differs between GFX10 and GFX11. Developers porting low-level kernels should verify cache behavior when migrating code.

This is a documented architectural change and must be accounted for when tuning memory-bound kernels.

</section>
<section role="region" aria-labelledby="section-9-26-pipeline-hazards-and-sdelayalu">
<a id="section-9-26-pipeline-hazards-and-sdelayalu"></a>
## 2.6 Pipeline Hazards and S_DELAY_ALU

<!-- AMBIGUITY: The source document labels this table "Table 2.4" inside section 2.6. The label is inconsistent with the section number. Preserved exactly as in source. -->

**Sequence****Required Action**WMMA -> WMMA (dependent)Insert `V_NOP`WMMA -> VALU (consuming result)Use `S_DELAY_ALU`VALU -> VMEM (complex addressing)Use `S_DELAY_ALU`SMEM -> SALUDrain `lgkmcnt` before use
*Table 2.4 - Pipeline hazards requiring explicit S_DELAY_ALU or V_NOP*

</section>
<section role="region" aria-labelledby="section-10-27-instruction-clauses-sclause">
<a id="section-10-27-instruction-clauses-sclause"></a>
## 2.7 Instruction Clauses (S_CLAUSE)

`S_CLAUSE` groups memory instructions to improve bandwidth utilization by preventing wavefront switching during the clause.

The following instructions terminate an active clause:
- SALU instructions
- Branch instructions
- `S_WAITCNT`
- `S_BARRIER`
- FLAT memory instructions
- Export instructions
- Message instructions (S_SENDMSG)



</section>
</section>
