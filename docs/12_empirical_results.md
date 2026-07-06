
<section role="region" aria-labelledby="section-1-12-empirical-results-and-benchmark-summary">
<a id="section-1-12-empirical-results-and-benchmark-summary"></a>
# 12. Empirical Results and Benchmark Summary

<section role="region" aria-labelledby="section-2-121-overview">
<a id="section-2-121-overview"></a>
## 12.1 Overview

This section summarizes measured performance, training stability, and observed behavior across RDNA3 GPUs and Zen 3 CPUs using the validated configuration described in Section 11.

All results were obtained using:
- RX 7700 XT
- Ryzen 5700X3D
- ROCm 7.2.4
- PyTorch 2.x
- QLoRA INT4 / NF4
- Sequence lengths 768-2048

</section>
<section role="region" aria-labelledby="section-3-122-training-throughput-tokenssec">
<a id="section-3-122-training-throughput-tokenssec"></a>
## 12.2 Training Throughput (Tokens/sec)

**TinyLlama (QLoRA-NF4, seq=2048):**
- Tokens/sec: 14,256
- Steps/sec: 0.216
- VRAM peak: ~4.0 GB

**Qwen2.5-3B-Instruct (QLoRA INT4, seq=2048):**
- Tokens/sec: 4,872
- Steps/sec: 0.149
- VRAM peak: ~7.8 GB

**Qwen2.5-Coder-3B (NF4, seq=2048):**
- Steps/sec: 0.129
- VRAM peak: 9.85 GB
- Tokens/sec: Not logged directly, but comparable to Qwen2.5-3B-Instruct

**Qwen2.5-Coder-3B (Forging run, seq=768):**
- Tokens/sec: 1,242
- Steps/sec: 0.051
- VRAM peak: ~4.06 GB

</section>
<section role="region" aria-labelledby="section-4-123-vram-usage-summary">
<a id="section-4-123-vram-usage-summary"></a>
## 12.3 VRAM Usage Summary

**Model****VRAM Peak****Sequence Length**TinyLlama-math-pg~4.0 GB2048Qwen2.5-3B-Instruct~7.8 GB2048Qwen2.5-Coder-3B (NF4)9.85 GB2048Qwen2.5-Coder-3B (Forging)~4.06 GB768
*All values from the author's training logs*

</section>
<section role="region" aria-labelledby="section-5-124-step-time-stability-zen-3-and-rdna3">
<a id="section-5-124-step-time-stability-zen-3-and-rdna3"></a>
## 12.4 Step-Time Stability (Zen 3 and RDNA3)

Across all runs:
- No NaNs
- No hazards
- No ROCm desync
- No kernel launch failures
- No divergence issues

Zen 3 tuning (Section 10) kept step-time variance low.

</section>
<section role="region" aria-labelledby="section-6-125-observed-behavior-across-models">
<a id="section-6-125-observed-behavior-across-models"></a>
## 12.5 Observed Behavior Across Models

**TinyLlama:**
- Extremely fast (14k tokens/sec)
- Minimal VRAM footprint
- Ideal for rapid prototyping

**Qwen2.5-3B-Instruct:**
- Stable INT4 QLoRA
- Good throughput for a 3B model
- VRAM usage well within 7700 XT limits

**Qwen2.5-Coder-3B:**
- NF4 variant uses more VRAM
- Forging run shows expected slowdown at seq=768
- No numerical instability

</section>
<section role="region" aria-labelledby="section-7-126-summary-of-empirical-findings">
<a id="section-7-126-summary-of-empirical-findings"></a>
## 12.6 Summary of Empirical Findings

- Models in the 1.1B-3B range train significantly faster than 7B models.
- TinyLlama achieves extremely high throughput.
- Qwen2.5-3B-Instruct is the most stable and efficient 3B model in the tests.
- Qwen2.5-Coder-3B behaves predictably across NF4 and INT4 runs.
- ROCm 7.2.4 is stable for multi-day training.
- Zen 3 tuning (Section 10) eliminates CPU stalls and jitter.


</section>
</section>
