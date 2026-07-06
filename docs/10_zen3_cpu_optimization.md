
<section role="region" aria-labelledby="section-1-10-zen-3-cpu-optimization-for-ml-training">
<a id="section-1-10-zen-3-cpu-optimization-for-ml-training"></a>
# 10. Zen 3 CPU Optimization for ML Training

While RDNA3 handles the bulk of matrix compute, the **CPU still determines overall training stability**, especially for:
- Data loading
- Tokenization
- Host-side scheduling
- Memory pinning
- Kernel launch overhead
- Synchronization with the GPU

Zen 3 (Ryzen 5000-series) provides strong single-thread performance and predictable latency, but ML workloads benefit from specific tuning of power/boost behavior, NUMA locality, threading libraries, prefetchers, environment variables, and memory allocation strategies.

This section summarizes the validated configuration for stable QLoRA/INT4 training on Zen 3 CPUs.

<section role="region" aria-labelledby="section-2-101-cpu-gpu-interaction-during-ml-training">
<a id="section-2-101-cpu-gpu-interaction-during-ml-training"></a>
## 10.1 CPU-GPU Interaction During ML Training

**CPU‑Side Behavior****GPU‑Side Effect**Linux CPU power‑saving states (C‑states)Frequency‑collapse stalls during GPU kernel dispatchAggressive frequency scalingTiming instability in WMMA dependency chainsIOMMU translation overheadDMA mapping delays amplify FLAT_SCRATCH faultsPCIe ASPM latencyDestabilizes RDNA3 SDMA operationsScheduler jitter during dataloadingInterrupts GPU kernel execution, triggers preemption
*Table 10.1 - CPU-side behaviors that amplify GPU-side hazards on RDNA3*

</section>
<section role="region" aria-labelledby="section-3-102-cpu-architecture-characteristics-zen-3">
<a id="section-3-102-cpu-architecture-characteristics-zen-3"></a>
## 10.2 CPU Architecture Characteristics (Zen 3)

Zen 3 provides:
- 8-core CCX layout (unified L3 per CCD)
- High single-thread IPC
- Predictable SMT behavior
- Strong memory latency characteristics
- Stable boost behavior under sustained load

For ML workloads, the most relevant features are:
- Unified 32 MB L3 per CCD
- Low inter-core latency
- Consistent boost clocks under moderate load
- Efficient branch prediction for Python-heavy workloads

These characteristics make Zen 3 well-suited for hosting RDNA3 training pipelines.

</section>
<section role="region" aria-labelledby="section-4-103-smt-simultaneous-multithreading">
<a id="section-4-103-smt-simultaneous-multithreading"></a>
## 10.3 SMT (Simultaneous Multithreading)

**Recommended Setting: SMT ON**

For ML workloads, data loaders, tokenizers, the Python runtime, and host-side scheduling all benefit from SMT.

**When to consider SMT OFF:**
- Extremely latency-sensitive inference
- Custom C++ kernels with heavy branch divergence
- Real-time workloads

For training, SMT should remain enabled.

</section>
<section role="region" aria-labelledby="section-5-104-power-boost-and-thermal-behavior">
<a id="section-5-104-power-boost-and-thermal-behavior"></a>
## 10.4 Power, Boost, and Thermal Behavior

**Recommended BIOS/UEFI Settings:**
- Precision Boost: Enabled
- PBO: Enabled (Motherboard Limits)
- Curve Optimizer: 0 or mild negative offset
- CPPC: Enabled
- Global C-states: Enabled

**Why this matters:**
- Python workloads are bursty; boost helps
- GPU-bound workloads leave CPU headroom; boost stays active
- Data loading benefits from higher single-thread clocks

Stable boost behavior reduces CPU-side stalls during training.

</section>
<section role="region" aria-labelledby="section-6-105-numa-and-memory-locality">
<a id="section-6-105-numa-and-memory-locality"></a>
## 10.5 NUMA and Memory Locality

Zen 3 desktop CPUs are single-NUMA-node, so no explicit NUMA pinning is required. However, memory locality still matters.

**Recommended settings:**
- Use `numactl --interleave=all` for large datasets
- Use pinned memory (`pin_memory=True` in PyTorch)
- Avoid oversubscribing system RAM

Pinned memory reduces GPU transfer latency and improves ROCm stability.

</section>
<section role="region" aria-labelledby="section-7-106-prefetchers-and-microarchitectural-settings">
<a id="section-7-106-prefetchers-and-microarchitectural-settings"></a>
## 10.6 Prefetchers and Microarchitectural Settings

Zen 3's hardware prefetchers are generally beneficial. **Leave all prefetchers ON.**

Disabling prefetchers reduces throughput, increases Python overhead, and causes irregular batch times.

</section>
<section role="region" aria-labelledby="section-8-107-threading-libraries-openmp-blas-mkl-openblas">
<a id="section-8-107-threading-libraries-openmp-blas-mkl-openblas"></a>
## 10.7 Threading Libraries (OpenMP, BLAS, MKL, OpenBLAS)

**Recommended environment variables:**

```bash
```text
OMP_NUM_THREADS=4
OMP_WAIT_POLICY=PASSIVE
OPENBLAS_NUM_THREADS=4
MKL_NUM_THREADS=4
NUMEXPR_NUM_THREADS=4
```text

These settings prevent thread oversubscription, keep CPU utilization predictable, and reduce jitter in GPU kernel launch timing. For Ryzen 5700X3D specifically, 4-6 threads is the validated range.

## 10.8 Python, PyTorch, and ROCm Environment Variables

**PyTorch / Tokenizer settings:**

```bash
```text
PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
PYTORCH_JIT=0
```text

**ROCm-specific settings:**

```bash
```text
HSA_FORCE_FINE_GRAIN_PCIE=1
HSA_NO_SCRATCH_RECLAIM=1
ROCR_VISIBLE_DEVICES=0
```text


</section>
</section>
