
<section role="region" aria-labelledby="section-1-5-wave-dispatch-occupancy-and-clause-scheduling">
<a id="section-1-5-wave-dispatch-occupancy-and-clause-scheduling"></a>
# 5. Wave Dispatch, Occupancy, and Clause Scheduling

RDNA3's shader core is built around a Wave32 execution model, a dual-issue front end, and a clause-based instruction scheduler. Understanding how waves are launched, how occupancy is determined, and how clauses interact with memory pipelines is essential for writing predictable, high-performance compute and ML kernels.

<section role="region" aria-labelledby="section-2-51-wave-dispatch-model">
<a id="section-2-51-wave-dispatch-model"></a>
## 5.1 Wave Dispatch Model

RDNA3 dispatches work at the granularity of waves (Wave32 by default). A wave is issued when:
- Sufficient VGPRs and SGPRs are available
- LDS allocation for the work-group is satisfied
- The WGP has available slots for additional active waves

Each WGP can host multiple active waves; the hardware scheduler interleaves them to hide memory latency and maximize ALU utilization.

**Wave Launch Constraints**

Wave dispatch is constrained by:
- VGPR usage (largest contributor to occupancy)
- SGPR usage
- LDS allocation per work-group
- Work-group size
- Hardware limits per SIMD32

RDNA3's occupancy calculator (built into the compiler) determines how many waves can run concurrently based on these constraints.

</section>
<section role="region" aria-labelledby="section-3-52-occupancy-and-resource-pressure">
<a id="section-3-52-occupancy-and-resource-pressure"></a>
## 5.2 Occupancy and Resource Pressure

Occupancy refers to the number of active waves resident on a WGP. Higher occupancy improves latency hiding, but maximum occupancy is not always optimal.

**Factors that reduce occupancy:**
- High VGPR usage
- Large LDS allocations
- Large work-group sizes
- Wave64 mode (doubles register pressure)

**When lower occupancy is acceptable:**
- WMMA-heavy kernels (compute-bound)
- Kernels with predictable memory access patterns
- QLoRA/INT4 dequantization kernels where arithmetic dominates latency

RDNA3's dual-issue front end and WMMA pipeline allow high throughput even at moderate occupancy.

</section>
<section role="region" aria-labelledby="section-4-53-clause-scheduling-sclause">
<a id="section-4-53-clause-scheduling-sclause"></a>
## 5.3 Clause Scheduling (S_CLAUSE)

`S_CLAUSE` groups a sequence of memory instructions into a clause, preventing wave switching during the clause and enabling peak memory bandwidth.

**Clause Behavior:**
- The scheduler locks execution to the current wave for the duration of the clause
- Memory instructions inside the clause are issued back-to-back
- No SALU or control-flow instructions may appear inside the clause

Clauses are commonly used for:
- Global memory prefetch sequences
- LDS block loads
- Cooperative matrix tile loads

**Instructions that terminate a clause:**
- SALU instructions
- Branch instructions
- `S_WAITCNT`
- `S_BARRIER`
- FLAT memory instructions
- Export instructions
- Message instructions (`S_SENDMSG`)

</section>
<section role="region" aria-labelledby="section-5-54-interaction-with-wmma-and-memory-pipelines">
<a id="section-5-54-interaction-with-wmma-and-memory-pipelines"></a>
## 5.4 Interaction with WMMA and Memory Pipelines

WMMA kernels often rely on clause scheduling to stage matrix tiles efficiently.

**Recommended pattern:**
1. FLAT or LDS loads grouped in a clause
2. `S_WAITCNT` to ensure data visibility
3. WMMA tile operations
4. Optional LDS store or reduction
5. Synchronization before reuse

This pattern ensures deterministic tile loading, correct operand visibility, and high WMMA throughput.

</section>
<section role="region" aria-labelledby="section-6-55-wavefront-interleaving-and-latency-hiding">
<a id="section-6-55-wavefront-interleaving-and-latency-hiding"></a>
## 5.5 Wavefront Interleaving and Latency Hiding

RDNA3's scheduler interleaves waves to hide:
- Global memory latency
- LDS bank conflicts
- WMMA pipeline latency
- VALU dependency chains

**Best practices:**
- Keep VGPR usage balanced to allow multiple waves per SIMD32
- Use LDS for cooperative loads to reduce global memory pressure
- Use clauses for predictable memory sequences
- Use Wave32 for all performance-critical kernels


</section>
</section>
