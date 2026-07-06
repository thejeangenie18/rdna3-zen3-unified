
<section role="region" aria-labelledby="section-1-7-instruction-scheduling-dependencies-and-latency-management">
<a id="section-1-7-instruction-scheduling-dependencies-and-latency-management"></a>
# 7. Instruction Scheduling, Dependencies, and Latency Management

<section role="region" aria-labelledby="section-2-71-overview">
<a id="section-2-71-overview"></a>
## 7.1 Overview

RDNA3's shader core uses a combination of hardware scheduling, dependency tracking, and explicit synchronization to manage instruction flow. While the compiler handles most scheduling automatically, understanding the underlying rules helps when analyzing disassembly, tuning kernels, or writing hand-optimized code.

RDNA3's execution model is built around:
- Wave32 SIMD execution
- Dual-issue VALU (VOPD)
- WMMA pipelines
- Multi-stage memory pipelines (LDS, FLAT, SMEM)
- Clause-based memory scheduling

</section>
<section role="region" aria-labelledby="section-3-72-dependency-types">
<a id="section-3-72-dependency-types"></a>
## 7.2 Dependency Types

**VALU Dependencies:**
- Occur when an instruction reads a VGPR written by a previous VALU instruction
- Typically resolved automatically by the scheduler
- Long dependency chains can reduce instruction-level parallelism (ILP)

**Memory Dependencies:**
- LDS -> VALU/WMMA requires draining `lgkmcnt`
- FLAT -> VALU/WMMA requires draining `vmcnt`
- SMEM -> SALU requires draining `lgkmcnt`

**WMMA Dependencies:**
- Back-to-back dependent WMMA instructions require a VALU bubble (e.g., V_NOP)
- WMMA results must be visible before consumption by VALU or another WMMA

</section>
<section role="region" aria-labelledby="section-4-73-latency-sources">
<a id="section-4-73-latency-sources"></a>
## 7.3 Latency Sources

**Memory Latency:**
- Global memory (FLAT)
- LDS bank conflicts
- Cache misses (GL1/GL2/MALL)

**Pipeline Latency:**
- WMMA tile operations
- VALU dependency chains
- SMEM operations

**Control-Flow Latency:**
- Divergence and reconvergence
- EXEC mask transitions

RDNA3 hides latency through wavefront interleaving and dual-issue scheduling.

</section>
<section role="region" aria-labelledby="section-5-74-dual-issue-scheduling-vopd">
<a id="section-5-74-dual-issue-scheduling-vopd"></a>
## 7.4 Dual-Issue Scheduling (VOPD)

VOPD allows two VALU instructions to issue in a single cycle.

To qualify:
- Both instructions must be VOPD-eligible
- They must not write the same VGPR
- The Y-slot cannot read a VGPR written by the X-slot
- No SGPR operands or literal constants

</section>
<section role="region" aria-labelledby="section-6-75-clause-scheduling-and-memory-bursts">
<a id="section-6-75-clause-scheduling-and-memory-bursts"></a>
## 7.5 Clause Scheduling and Memory Bursts

`S_CLAUSE` groups memory instructions into a burst that executes without wave switching.

Inside a clause:
- Memory instructions issue back-to-back
- No SALU, branch, or synchronization instructions may appear
- FLAT instructions terminate the clause

Clauses are ideal for:
- Prefetch sequences
- LDS block loads
- Cooperative matrix tile staging

</section>
<section role="region" aria-labelledby="section-7-76-waitcnt-and-memory-ordering">
<a id="section-7-76-waitcnt-and-memory-ordering"></a>
## 7.6 waitcnt and Memory Ordering

<!-- AMBIGUITY: The source document contains two apparent typographic errors in this section: "vmcn" (missing trailing 't') and "lgkmcnt`K" (spurious 'K' character). Both are preserved exactly as in source. -->

RDNA3 uses counters to track outstanding memory operations:
- `vmcn`: vector memory operations
- `lgkmcnt`K LDS and scalar memory operations
- `vscnt`: vector stores

Before consuming data:
- Drain `lgkmcnt` for LDS
- Drain `vmcnt` for global memory
- Drain `vscnt` before program termination

</section>
<section role="region" aria-labelledby="section-8-77-scheduling-best-practices">
<a id="section-8-77-scheduling-best-practices"></a>
## 7.7 Scheduling Best Practices

**For Compute Kernels:**
- Keep VGPR usage balanced to maintain occupancy
- Use VOPD where possible to increase throughput
- Use LDS for cooperative loads to reduce global memory pressure

**For WMMA Kernels:**
- Insert a `V_NOP` between dependent WMMA instructions
- Ensure EXEC mask is all-ones before issuing WMMA
- Use FP32 accumulators for training workloads

**For Memory-Bound Kernels:**
- Use clauses for predictable memory sequences
- Prefetch data into LDS when possible
- Avoid unnecessary divergence around memory operations


</section>
</section>
