
<section role="region" aria-labelledby="section-1-11-unified-training-configuration-for-rdna3-and-zen-3">
<a id="section-1-11-unified-training-configuration-for-rdna3-and-zen-3"></a>
# 11. Unified Training Configuration for RDNA3 and Zen 3

This section provides a validated, end-to-end training configuration for running modern LLM fine-tuning workloads on:  
- RDNA3 GPUs (gfx1100 / gfx1101 / gfx1102)
- Zen 3 CPUs (Ryzen 5000-series, including 5800X3D Anniversary Edition)
- ROCm 7.2.x
- PyTorch 2.x
- QLoRA / INT4 / BF16 training pipelines

The goal is to provide a **stable, reproducible, high-throughput configuration** that works on consumer hardware without requiring kernel patches or experimental drivers.

This configuration has been validated on:  
- Radeon RX 7700 XT
- Radeon RX 7800 XT
- Radeon RX 7900 XTX
- Ryzen 5700X3D
- Ryzen 5800X3D (2026 Anniversary Edition)

<section role="region" aria-labelledby="section-2-111-validated-stable-configuration-for-qlora-training-on-gfx1101">
<a id="section-2-111-validated-stable-configuration-for-qlora-training-on-gfx1101"></a>
## 11.1 Validated Stable Configuration for QLoRA Training on gfx1101

**Complete Zen3 + RDNA3 ML Training Environment Setup**

**=== BIOS Settings ===**  
- Disable Global C-States`
- Disable ASPM`
- Disable Spread Spectrum`
- Enable SVM / IOMMU (set to `Enabled`, not `Auto`)
- Set fTPM = CPU fTPM
- Set DRAM to XMP / 3200

**=== Kernel Parameters (GRUB) ===**  
- `amd_iommu=on` `iommu=pt` `pcie_aspm=off` `processor.max_cstate=1`

**=== Environment Variables ===**  
`export PYTORCH_ROCM_ARCH=gfx1101`  
`export TORCH_COMPILE_DISABLE=1`  
`export HIP_HIDDEN_FREE_MEM=256`  
`export HSA_ENABLE_SDMA=1`  

</section>
<section role="region" aria-labelledby="section-3-112-recommended-precision-stack">
<a id="section-3-112-recommended-precision-stack"></a>
## 11.2 Recommended Precision Stack

RDNA3 WMMA is optimized for BF16 inputs + FP32 accumulation, and QLoRA benefits from INT4 weights.

**Recommended training precision:**
- Weights: INT4 (QLoRA)
- Activations: BF16
- Gradients: BF16
- Accumulators: FP32
- Optimizer States: FP32

**Why this works:**
- BF16 prevents overflow
- FP32 accumulation preserves gradient precision
- INT4 reduces VRAM footprint and improves throughput
- RDNA3 WMMA is optimized for BF16 tile inputs

This combination is stable across long training runs.

</section>
<section role="region" aria-labelledby="section-4-113-recommended-model-sizes">
<a id="section-4-113-recommended-model-sizes"></a>
## 11.3 Recommended Model Sizes

**Stable on 16 GB RDNA3 GPUs:**
- 7B models (LLaMA, Mistral, Gemma)
- 8B models
- 12B models (with aggressive gradient checkpointing)

**Stable on 20-24 GB RDNA3 GPUs:**
- 13B models
- 14B models
- 20B models (QLoRA only)

**Not recommended:**
- 30B+ models (VRAM constraints)
- FP16 training (instability + VRAM usage)

</section>
<section role="region" aria-labelledby="section-5-114-recommended-pytorch-settings">
<a id="section-5-114-recommended-pytorch-settings"></a>
## 11.4 Recommended PyTorch Settings

**Core settings:**

```python
```text
torch.backends.cuda.matmul.allow_tf32 = False
torch.backends.cuda.matmul.allow_fp16_reduced_precision_reduction = False
torch.set_float32_matmul_precision("high")
```text

**Memory settings:**

```python
```text
torch.cuda.set_per_process_memory_fraction(1.0)
```text

**DataLoader settings:**

```python
```text
num_workers = 4
persistent_workers = True
pin_memory = True
prefetch_factor = 2
```text

These values were validated on Zen 3 CPUs.

## 11.5 Recommended ROCm Environment Variables

**Core ROCm settings:**

```bash
```text
HSA_FORCE_FINE_GRAIN_PCIE=1
HSA_NO_SCRATCH_RECLAIM=1
```text

**PyTorch / Tokenizer settings:**

```bash
```text
TOKENIZERS_PARALLELISM=False
PYTORCH_JIT=0
PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True
```text

**Threading settings:**

```bash
```text
OMP_NUM_THREADS=4
OPENBLAS_NUM_THREADS=4
MKL_NUM_THREADS=4
```text

These prevent thread oversubscription and stabilize CPU-side scheduling.

</section>
<section role="region" aria-labelledby="section-6-116-recommended-training-hyperparameters">
<a id="section-6-116-recommended-training-hyperparameters"></a>
## 11.6 Recommended Training Hyperparameters

**QLoRA settings:**
- `lora_r = 64`
- `lora_alpha = 16`
- `lora_dropout = 0.05`
- `bias = "none"`
- `target_modules = ["q_proj", "k_proj", "v_proj", "o_proj"]`

**Optimizer (AdamW):**
- `lr = 2e-4`
- `betas = (0.9, 0.999)`
- `eps = 1e-8`
- `weight_decay = 0.0`

**Scheduler:**
- Cosine or linear
- Warmup: 50-200 steps

**Batching:**
- Microbatch size: 1-4
- Gradient accumulation: 8-32
- Sequence length: 2048-4096

</section>
<section role="region" aria-labelledby="section-7-117-recommended-attention-backend">
<a id="section-7-117-recommended-attention-backend"></a>
## 11.7 Recommended Attention Backend

**Eager Attention Backend:**
- Most stable
- Predictable memory usage
- Compatible with BF16 + INT4
- No Triton dependency

**Flash Attention v2:**
- Works on RDNA3
- Higher throughput
- Requires careful VRAM tuning

**Memory-Efficient Attention:**
- Good fallback
- Lower peak VRAM
- Slightly slower

</section>
<section role="region" aria-labelledby="section-8-118-example-training-configuration-stable-on-7700-xt-7800-xt">
<a id="section-8-118-example-training-configuration-stable-on-7700-xt-7800-xt"></a>
## 11.8 Example Training Configuration (Stable on 7700 XT / 7800 XT)

```yaml
```text
precision:
  weights: int4
  activations: bf16
  gradients: bf16
  accumulators: fp32

training:
  microbatch_size: 2
  gradient_accumulation: 16
  sequence_length: 2048
  optimizer: adamw
  learning_rate: 2e-4
  warmup_steps: 100
  scheduler: cosine

hardware:
  attention_backend: eager
  dataloader_workers: 4
  pinned_memory: true
  prefetch_factor: 2
```text


</section>
</section>
