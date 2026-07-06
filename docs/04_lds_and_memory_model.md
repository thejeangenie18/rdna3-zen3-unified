
<section role="region" aria-labelledby="section-1-4-local-data-share-lds-and-memory-model">
<a id="section-1-4-local-data-share-lds-and-memory-model"></a>
# 4. Local Data Share (LDS) and Memory Model

RDNA3's memory subsystem is designed around a unified global memory model (FLAT), a multi-level cache hierarchy, and a high-bandwidth on-chip scratchpad called LDS. Correct use of LDS and synchronization primitives is essential for predictable performance in compute and ML workloads.

<section role="region" aria-labelledby="section-2-41-lds-architecture">
<a id="section-2-41-lds-architecture"></a>
## 4.1 LDS Architecture

LDS is a **128 kB on-chip shared memory** allocated per Work-Group Processor (WGP).

Properties:
- Low-latency, high-bandwidth access
- Deterministic behavior compared to global memory
- Shared visibility across all waves in a work-group
- **Banked:** access patterns determine whether operations are conflict-free or serialized
- **Not cached:** all accesses hit the physical SRAM
- **Synchronous** at the work-group level but requires explicit synchronization for correctness

LDS is the preferred staging area for:
- WMMA tile fragments
- Shared reductions
- Block-level prefix operations
- Cooperative matrix loads

</section>
<section role="region" aria-labelledby="section-3-42-lds-banking-and-access-patterns">
<a id="section-3-42-lds-banking-and-access-patterns"></a>
## 4.2 LDS Banking and Access Patterns

RDNA3 LDS is organized into **32 banks**, each servicing one dword per cycle. Bank conflicts occur when multiple lanes access the same bank in the same cycle.

**Conflict-free patterns:**
- Unit-stride loads/stores
- 32-lane aligned patterns
- WMMA-aligned tile loads (16x16 fragments)

**Conflict-prone patterns:**
- Strided accesses with power-of-two strides
- Cross-wavefront scatter/gather
- Non-uniform indexing across lanes

Bank conflicts do not generate traps; they serialize accesses and reduce throughput.

</section>
<section role="region" aria-labelledby="section-4-43-synchronization-sbarrier-and-waitcnt">
<a id="section-4-43-synchronization-sbarrier-and-waitcnt"></a>
## 4.3 Synchronization: S_BARRIER and waitcnt

**S_BARRIER**

`S_BARRIER` synchronizes all waves in a work-group. It ensures:
- All waves reach the barrier before any proceed
- Control-flow convergence at the work-group level

`S_BARRIER` does **not** guarantee memory visibility. LDS writes must still be synchronized using `waitcnt` before consumption.

**waitcnt**

RDNA3 uses two primary counters:
- `vmcnt`: vector memory operations
- `lgkmcnt`: LDS and scalar memory operations

Before reading data written by LDS or global memory:
- Drain `lgkmcnt` for LDS
- Drain `vmcnt` for global memory

</section>
<section role="region" aria-labelledby="section-5-44-flat-memory-model">
<a id="section-5-44-flat-memory-model"></a>
## 4.4 FLAT Memory Model

FLAT instructions operate on the unified global address space and provide a consistent model for:
- Global memory
- Scratch memory
- Global atomics

Characteristics:
- FLAT loads/stores increment both `vmcnt` and `lgkmcnt`
- FLAT operations require full counter synchronization before dependent use
- FLAT atomics enforce ordering guarantees at the global scope

FLAT is flexible but higher-latency than LDS; use LDS for cooperative algorithms whenever possible.

</section>
<section role="region" aria-labelledby="section-6-45-lds-and-wmma-interaction">
<a id="section-6-45-lds-and-wmma-interaction"></a>
## 4.5 LDS and WMMA Interaction

WMMA tile loads often use LDS as a staging buffer. Correct behavior requires:
- LDS writes -> `lgkmcnt` drain -> WMMA load
- WMMA output -> optional LDS store -> `lgkmcnt` drain -> consumer VALU/WMMA

WMMA instructions assume:
- Fully active Wave32
- Correctly aligned LDS tile layout
- Proper synchronization before tile consumption

</section>
<section role="region" aria-labelledby="section-7-46-recommended-usage-patterns">
<a id="section-7-46-recommended-usage-patterns"></a>
## 4.6 Recommended Usage Patterns

Use LDS for:
- Cooperative matrix loads
- Shared reductions
- Block-level softmax
- Attention score staging
- INT4/INT8 dequantization staging

Use FLAT for:
- Global parameter loads
- Model weight streaming
- KV-cache reads/writes
- Large tensor operations not requiring inter-wave cooperation

Use waitcnt for:
- Any LDS -> VALU/WMMA dependency
- Any FLAT -> VALU/WMMA dependency
- Any SMEM -> SALU dependency

**When lower occupancy is acceptable:**
- WMMA-heavy kernels (compute-bound)
- Kernels with predictable memory access patterns
- QLoRA/INT4 dequantization kernels where arithmetic dominates latency

RDNA3's dual-issue front end and WMMA pipeline allow high throughput even at moderate occupancy.


</section>
</section>
