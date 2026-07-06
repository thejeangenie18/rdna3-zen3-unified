
<section role="region" aria-labelledby="section-1-13-known-limitations-stability-notes-and-best-practice-workarounds">
<a id="section-1-13-known-limitations-stability-notes-and-best-practice-workarounds"></a>
# 13. Known Limitations, Stability Notes, and Best-Practice Workarounds

<section role="region" aria-labelledby="section-2-131-overview">
<a id="section-2-131-overview"></a>
## 13.1 Overview

This section summarizes observed limitations, expected architectural behaviors, and recommended workarounds when training LLMs on RDNA3 GPUs with Zen 3 CPUs.

All notes are based on:
- Public AMD documentation
- ROCm 7.2.x behavior
- Empirical results
- Community-validated patterns

This section does not imply hardware defects; it documents normal architectural constraints and best practices for ML workloads.

</section>
<section role="region" aria-labelledby="section-3-132-precision-related-limitations">
<a id="section-3-132-precision-related-limitations"></a>
## 13.2 Precision-Related Limitations

**BF16 Denorm Handling:**
- WMMA always flushes BF16 denorms to zero
- This is expected behavior
- No impact on training stability when using FP32 accumulators

**FP16 Training:**
- FP16 has a limited exponent range
- Overflow/underflow is common in training workloads
- Recommended workaround: use BF16

**INT4 / NF4:**
- Requires dequantization to BF16 before WMMA
- Slight overhead in dequantization kernels
- Stable across long runs

</section>
<section role="region" aria-labelledby="section-4-133-wmma-related-limitations">
<a id="section-4-133-wmma-related-limitations"></a>
## 13.3 WMMA-Related Limitations

**EXEC Mask Requirements:**
- WMMA requires full Wave32 participation
- Partial EXEC masks are ignored
- Workaround: restore EXEC to all-ones before issuing WMMA

**Dependent WMMA Instructions:**
- Back-to-back dependent WMMA ops require a VALU bubble
- Insert V_NOP or a lightweight VALU op
- Ensures correct operand visibility

**Tile Shape:**
- RDNA3 WMMA supports only 16x16x16 tiles
- Larger GEMMs must be tiled manually
- This is expected behavior

</section>
<section role="region" aria-labelledby="section-5-134-memory-model-limitations">
<a id="section-5-134-memory-model-limitations"></a>
## 13.4 Memory Model Limitations

**VRAM Fragmentation:**
- Occurs when many small allocations accumulate
- Workaround: enable `expandable_segments`, use larger batch sizes when possible, avoid frequent model reloads

**Pinned Memory:**
- Required for stable host-to-GPU transfers
- Without it, CPU stalls may occur
- Always enable `pin_memory=True`

**LDS Bank Conflicts:**
- Can reduce WMMA throughput
- Use aligned LDS tile layouts
- Avoid irregular access patterns

</section>
<section role="region" aria-labelledby="section-6-135-rocm-related-limitations">
<a id="section-6-135-rocm-related-limitations"></a>
## 13.5 ROCm-Related Limitations

**Scratch Reclaim:**
Can introduce latency spikes. Workaround:

```bash
```text
HSA_NO_SCRATCH_RECLAIM=1
```text

**Fine-Grain PCIe:**
Required for stable synchronization. Workaround:

```bash
```text
```text

**Allocator Fragmentation:**
Mitigated by:

```bash
```text
PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```text

## 13.6 CPU-Side Limitations (Zen 3)

**Thread Oversubscription:**
Too many OMP threads cause jitter. Recommended:

```bash
```text
```text

**Tokenizer Parallelism:**
Can spawn excessive threads. Workaround:

```bash
```text
TOKENIZERS_PARALLELISM=False
```text


</section>
</section>
