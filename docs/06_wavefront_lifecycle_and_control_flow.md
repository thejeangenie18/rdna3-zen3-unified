
<section role="region" aria-labelledby="section-1-6-wavefront-lifecycle-divergence-and-control-flow">
<a id="section-1-6-wavefront-lifecycle-divergence-and-control-flow"></a>
# 6. Wavefront Lifecycle, Divergence, and Control Flow

<section role="region" aria-labelledby="section-2-61-wavefront-lifecycle-overview">
<a id="section-2-61-wavefront-lifecycle-overview"></a>
## 6.1 Wavefront Lifecycle Overview

A wavefront on RDNA3 progresses through a well-defined lifecycle:
- **Dispatch:** The wave is launched when VGPR/SGPR/LDS resources are available.
- **Execution:** Instructions are issued to SIMD32 units, WMMA pipelines, or memory pipelines.
- **Divergence Handling:** EXEC mask controls which lanes participate in each instruction.
- **Synchronization:** Barriers, waitcnt, and clause boundaries coordinate memory and control flow.
- **Completion:** The wave retires when all instructions and outstanding memory operations complete.

RDNA3's front end is optimized for Wave32; all performance-critical features (VOPD, WMMA, dual-issue) assume Wave32 execution.

</section>
<section role="region" aria-labelledby="section-3-62-exec-mask-and-lane-participation">
<a id="section-3-62-exec-mask-and-lane-participation"></a>
## 6.2 EXEC Mask and Lane Participation

The EXEC mask determines which lanes are active for a given instruction.

Key rules:
- VALU, SALU, and memory instructions obey the EXEC mask.
- WMMA instructions require all lanes active and ignore partial EXEC masks.
- Divergence is handled by manipulating EXEC, not by spawning new waves.

**Best practices:**
- Restore EXEC to all-ones before issuing WMMA.
- Avoid deep divergence in performance-critical kernels.
- Use structured control flow to minimize EXEC transitions.

</section>
<section role="region" aria-labelledby="section-4-63-branching-and-divergence">
<a id="section-4-63-branching-and-divergence"></a>
## 6.3 Branching and Divergence

RDNA3 uses a single-wavefront reconvergence model:
- Divergent branches manipulate EXEC to mask off inactive lanes.
- Reconvergence occurs when control flow merges.
- The hardware maintains a small reconvergence stack to track branch targets.

**Patterns that minimize divergence cost:**
- Uniform branches (all lanes take the same path)
- Loop unrolling when iteration counts are uniform
- Predication instead of branching for short conditional sequences

</section>
<section role="region" aria-labelledby="section-5-64-wavefront-barriers-and-synchronization">
<a id="section-5-64-wavefront-barriers-and-synchronization"></a>
## 6.4 Wavefront Barriers and Synchronization

**S_BARRIER**

Synchronizes all waves in a work-group. Ensures:
- All waves reach the barrier before any proceed
- Control-flow convergence at the work-group level

`S_BARRIER` does not guarantee memory visibility; use `waitcnt` for memory ordering.

**waitcnt**

Controls memory ordering:
- `vmcnt`: vector memory operations
- `lgkmcnt`: LDS and scalar memory operations

Before consuming data:
- Drain `lgkmcnt` for LDS
- Drain `vmcnt` for global memory

**S_WAITCNT_VSCNT**

RDNA3 introduces a dedicated counter for vector stores. It must be drained before program termination to ensure all stores are visible.

</section>
<section role="region" aria-labelledby="section-6-65-wavefront-scheduling-and-interleaving">
<a id="section-6-65-wavefront-scheduling-and-interleaving"></a>
## 6.5 Wavefront Scheduling and Interleaving

RDNA3's scheduler interleaves waves to hide latency:
- Memory latency
- WMMA pipeline latency
- VALU dependency chains
- LDS bank conflicts

**Factors that improve latency hiding:**
- Moderate occupancy (not necessarily maximum)
- Balanced VGPR usage
- Using LDS for cooperative loads
- Using clauses for predictable memory sequences

</section>
<section role="region" aria-labelledby="section-7-66-wavefront-termination">
<a id="section-7-66-wavefront-termination"></a>
## 6.6 Wavefront Termination

A wavefront retires when:
- All instructions have executed
- All memory operations have completed
- All counters (vmcnt, lgkmcnt, vscnt) are drained
- No pending barriers or reconvergence points remain

Wave retirement frees VGPRs, SGPRs, and LDS allocations, allowing new waves to launch.



</section>
</section>
