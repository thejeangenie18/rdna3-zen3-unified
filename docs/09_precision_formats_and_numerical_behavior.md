
<section role="region" aria-labelledby="section-1-9-precision-formats-and-numerical-behavior-on-rdna3">
<a id="section-1-9-precision-formats-and-numerical-behavior-on-rdna3"></a>
# 9. Precision Formats and Numerical Behavior on RDNA3

<section role="region" aria-labelledby="section-2-91-overview">
<a id="section-2-91-overview"></a>
## 9.1 Overview

RDNA3 supports multiple numerical formats across its VALU, WMMA, and memory pipelines. Choosing the correct precision format is critical for:
- Training stability
- Throughput
- Memory footprint
- Compatibility with WMMA tile operations

This section summarizes the behavior of FP16, BF16, FP32, INT8, and INT4 on GFX11 GPUs, with a focus on ML workloads.

</section>
<section role="region" aria-labelledby="section-3-92-fp16-ieee-half-precision">
<a id="section-3-92-fp16-ieee-half-precision"></a>
## 9.2 FP16 (IEEE Half Precision)

FP16 is supported across VALU arithmetic, WMMA inputs, global memory, and LDS.

**Characteristics:**
- 5-bit exponent
- 10-bit mantissa
- Configurable denormal handling via mode registers

**Recommended use:** Inference, lightweight compute kernels, non-critical intermediate activations.

**Limitations:**
- Narrow exponent range
- Susceptible to overflow/underflow in training
- Requires loss scaling for gradient stability

FP16 is viable for inference but not recommended for training on RDNA3.

</section>
<section role="region" aria-labelledby="section-4-93-bf16-brain-floating-point">
<a id="section-4-93-bf16-brain-floating-point"></a>
## 9.3 BF16 (Brain Floating Point)

BF16 is supported across WMMA inputs, VALU arithmetic (via FP32 upcast), global memory, and LDS.

**Characteristics:**
- 8-bit exponent (same as FP32)
- 7-bit mantissa
- Denormals always flush to zero in WMMA
- Stable for training workloads

**Recommended use:** Primary training datatype, attention kernels, LayerNorm, RMSNorm, QLoRA dequantization staging.

**Why BF16 is preferred:**
- FP32-range exponent prevents overflow
- WMMA + FP32 accumulation yields stable gradients
- No need for loss scaling

BF16 is the recommended training format on RDNA3.

</section>
<section role="region" aria-labelledby="section-5-94-fp32-single-precision">
<a id="section-5-94-fp32-single-precision"></a>
## 9.4 FP32 (Single Precision)

FP32 is supported across VALU arithmetic, WMMA accumulators, global memory, and LDS.

**Characteristics:**
- Full precision
- Highest numerical stability
- Higher register and memory footprint

**Recommended use:** Accumulators for WMMA, optimizer states, LayerNorm statistics, critical reductions.

FP32 accumulation is essential for stable training.

</section>
<section role="region" aria-labelledby="section-6-95-fp8-e4m3-e5m2">
<a id="section-6-95-fp8-e4m3-e5m2"></a>
## 9.5 FP8 (E4M3 / E5M2)

RDNA3 does not support FP8 as a native WMMA input type.

**Implications:**
- FP8 must be emulated or upcast
- FP8 inference is possible via software kernels
- FP8 training is not recommended

FP8 is not part of RDNA3's hardware WMMA pipeline.

</section>
<section role="region" aria-labelledby="section-7-96-int8">
<a id="section-7-96-int8"></a>
## 9.6 INT8

INT8 is supported via `V_WMMA_I32_16X16X16_IU8` with INT32 accumulators.

**Characteristics:**
- High throughput
- Good for quantized inference
- Requires calibration or quantization-aware training

**Recommended use:** Inference, low-precision GEMM, KV-cache compression.

INT8 is not typically used for training.

</section>
<section role="region" aria-labelledby="section-8-97-int4-4-bit-quantization">
<a id="section-8-97-int4-4-bit-quantization"></a>
## 9.7 INT4 (4-bit Quantization)

INT4 is supported via `V_WMMA_I32_16X16X16_IU4` with INT32 accumulators.

**Characteristics:**
- Extremely low memory footprint
- High throughput
- Requires dequantization to BF16/FP16 for most operations

**Recommended use:** QLoRA training, 4-bit inference, large model fine-tuning on consumer GPUs.

INT4 + BF16 + FP32 accumulation is the validated path for QLoRA on RDNA3.

</section>
<section role="region" aria-labelledby="section-9-98-denormal-handling-summary">
<a id="section-9-98-denormal-handling-summary"></a>
## 9.8 Denormal Handling Summary

**Format****WMMA Behavior****VALU Behavior****Notes**FP16ConfigurableConfigurableGood for inferenceBF16Always flushFP32 upcastBest for trainingFP32Full supportFull supportStable accumulatorsINT8N/AN/AInteger GEMMINT4N/AN/AInteger GEMM

</section>
<section role="region" aria-labelledby="section-10-99-recommended-precision-strategy-for-rdna3-ml-training">
<a id="section-10-99-recommended-precision-strategy-for-rdna3-ml-training"></a>
## 9.9 Recommended Precision Strategy for RDNA3 ML Training

**Training:**
- BF16 inputs
- FP32 accumulators
- INT4 weights (QLoRA)
- BF16 activations
- FP32 optimizer states

**Inference:**
- FP16 or BF16 activations
- INT8 or INT4 weights
- FP32 accumulators for critical layers

**Why this works:**
- BF16 prevents overflow
- FP32 accumulation preserves gradient precision
- INT4 reduces memory footprint and improves throughput
- RDNA3 WMMA is optimized for BF16 + FP32 accumulation

This combination is validated across multiple RDNA3 GPUs (7700 XT, 7800 XT, 7900 XTX).


</section>
</section>
