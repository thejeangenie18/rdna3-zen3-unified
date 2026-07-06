
<section role="region" aria-labelledby="section-1-14-sources-and-references">
<a id="section-1-14-sources-and-references"></a>
# 14. Sources and References

This guide synthesizes information from publicly available AMD documentation, GPUOpen technical articles, ROCm engineering blogs, and independent research. All sources listed below are publicly accessible.

<section role="region" aria-labelledby="section-2-141-amd-architecture-and-isa-documentation">
<a id="section-2-141-amd-architecture-and-isa-documentation"></a>
## 14.1 AMD Architecture and ISA Documentation

**AMD "RDNA3 Instruction Set Architecture Reference Guide" (February 2023)**
Official ISA reference for GFX11 (gfx1100/1101/1102). Covers VALU, SALU, WMMA, LDS, memory model, and wavefront execution.

**AMD Micro Engine Scheduler Specification (April 2024)**
Public documentation describing MES queueing, dispatch, and scheduling behavior.

</section>
<section role="region" aria-labelledby="section-3-142-amd-gpuopen-technical-articles">
<a id="section-3-142-amd-gpuopen-technical-articles"></a>
## 14.2 AMD GPUOpen Technical Articles

**"AMD RYZEN Processor Software Optimization" by Ken Mitchell (March 2022)**
Covers Zen 3 microarchitecture, cache behavior, SMT, prefetchers, and optimization strategies.

**"AMD Ryzen CPU Performance Guide" (February 9, 2024)**
Public performance tuning guidance for Ryzen CPUs, including boost behavior and threading.

**"How to Get the Most Out of Smart Access Memory (SAM)" by Oskar Homburg (June 15, 2021)**
Explains SAM behavior, PCIe BAR resizing, and memory access patterns.

**"First Steps When Implementing FP16" by Tom Hammersley (April 20, 2018)**
Foundational guidance on FP16 behavior, denorm handling, and precision considerations.

</section>
<section role="region" aria-labelledby="section-4-143-rocm-engineering-blogs">
<a id="section-4-143-rocm-engineering-blogs"></a>
## 14.3 ROCm Engineering Blogs

**"A Practical Guide to Running LLMs on AMD Radeon GPUs" by Hisham Chowdhury, Owen Zhang**
Public ROCm guidance for LLM inference and training on RDNA3 GPUs.

**Additional posts on memory allocation, kernel launch behavior, and PyTorch integration**
Used for understanding allocator behavior and fine-grain PCIe settings.

**"Efficient GPU Utilization With Workload Pre-Emption in AMD Resource Manager" by Eugene Katsov, Marc Dillon, Daniel Gustafsson (June 26, 2026)**
Provides the first public documentation of RDNA3 runtime-level scheduling guarantees, including fine-grained workload pre-emption and fair-progress arbitration.

**"Accelerating LLM Inference on AMD GPUs with Low-Latency GEMMs" by Yutao Xu, Xiaobing Zhang, Hattie Wu, Felix Li, Lingpeng Jin, Carlus Huang, Peng Sun, Barsoum Emad (June 29, 2026)**
Introduces AMD-GPU low-latency GEMM kernels designed specifically for small-batch transformer inference. Used to explain tile-level latency behavior, LDS double-buffering, and inference-specific GEMM scheduling referenced in Section 8.8.

</section>
<section role="region" aria-labelledby="section-5-144-independent-research">
<a id="section-5-144-independent-research"></a>
## 14.4 Independent Research

**RDNA3 ISA Research by Jillian Taylor (June 2026)**
Original independent architecture study synthesizing ISA behavior, WMMA execution, memory model interactions, and ML training characteristics on RDNA3 GPUs.

This guide incorporates findings on:
- Wavefront lifecycle
- WMMA dependency ordering
- Precision behavior
- ROCm 7.2.x training stability
- Zen 3 and RDNA3 ML pipeline tuning
- Verified QLoRA INT4 + BF16 + FP32 accumulation behavior

</section>
<section role="region" aria-labelledby="section-6-145-model-training-logs-empirical-evidence">
<a id="section-6-145-model-training-logs-empirical-evidence"></a>
## 14.5 Model Training Logs (Empirical Evidence)

All empirical results in Section 12 are derived from real training logs, including:
- TinyLlama
- Qwen2.5-3B-Instruct
- Qwen2.5-Coder-3B (NF4)
- Qwen2.5-Coder-3B (Forging run)

These logs provide tokens/sec, steps/sec, VRAM usage, stability metrics, precision behavior, and ROCm allocator behavior, ensuring the guide is grounded in real-world measurements.

</section>
<section role="region" aria-labelledby="section-7-146-community-knowledge">
<a id="section-7-146-community-knowledge"></a>
## 14.6 Community Knowledge

- Public ROCm GitHub issues
- AMD Dev Forum discussions
- Open-source kernel implementations
- Community WMMA experiments
- QLoRA and NF4 reference implementations

All used to cross-validate behavior and ensure reproducibility.


</section>
</section>
