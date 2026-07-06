
<section role="region" aria-labelledby="section-1-training-runs-—-qlora-on-rdna3-7700-xt">
<a id="section-1-training-runs-—-qlora-on-rdna3-7700-xt"></a>
# Training Runs — QLoRA on RDNA3 (7700 XT)

This document tracks all reproducible training runs performed on the ROCm‑enabled AMD Radeon 7700 XT system.  
Each run includes:  
- Model  
- Dataset  
- TrainingArguments  
- Loss metrics  
- Hardware telemetry (ROCm SMI + system stats)  
- Notes on stability, hazards, and performance  

See **Appendix A** for the list of models currently deployed in production.

---

</section>
<section role="region" aria-labelledby="section-2-run-1-—-spoonie-helper-v5-qwen25‑3b-expandedmasterjsonl-10k">
<a id="section-2-run-1-—-spoonie-helper-v5-qwen25‑3b-expandedmasterjsonl-10k"></a>
# Run 1 — Spoonie Helper v5 (Qwen2.5‑3B, expanded_MASTER.jsonl, 10k)

<section role="region" aria-labelledby="section-3-run-summary">
<a id="section-3-run-summary"></a>
## **Run Summary**
FieldValueDate2026‑06‑10ModelSpoonieHelper‑v5Base ModelQwen2.5‑3B‑InstructDatasetexpanded_MASTER.jsonlDataset Size10,000Epochs1Total Steps669Loss Start4.1868Loss End1.176978161873126Loss Delta3.0098Runtime42.78 minSteps/sec0.261Tokens/sec~8540VRAM Peak~9.7 GB (76%)ROCm Version7.2.1NotesStable run, no hazards, smooth LR decay

<section role="region" aria-labelledby="section-4-trainingarguments">
<a id="section-4-trainingarguments"></a>
### **TrainingArguments**
```text
```text
num_train_epochs=1
per_device_train_batch_size=1
gradient_accumulation_steps=16
learning_rate=1.5e-4
bf16=True
logging_steps=10
save_steps=250
optim="adamw_torch"
gradient_checkpointing=True
remove_unused_columns=False
```text

### **Hardware Telemetry**
**Pre‑run ROCm SMI**
- Temp: 39°C  
- Power: 24W  
- VRAM: 6%  

**Post‑run ROCm SMI**
- Temp: 63°C  
- Power: 118W  
- VRAM: 76%  

**System Stats**
- RAM: 2.6 GiB → 4.4 GiB  
- Swap: unchanged  
- IO Wait: 0%  

---

# Run 2 — TinyLlama‑AT‑v4 (1.1B, tinyllama-big.jsonl, 1480)

### **Run Summary**
FieldValueDate2026‑06‑10ModelTinyLlama‑AT‑v4Base ModelTinyLlama‑1.1B‑ChatDatasettinyllama-big.jsonlDataset Size1480Epochs2Total Steps92Loss Start3.5881Loss End2.0848Loss Delta1.5033Runtime7.23 minSteps/sec0.212Tokens/sec~4340VRAM Peak~4.5 GB (35%)ROCm Version7.2.1NotesVery stable, low VRAM footprint, ideal for Pi deployment
### **TrainingArguments**
```text
```text
num_train_epochs=2
per_device_train_batch_size=1
gradient_accumulation_steps=16
learning_rate=2e-4
bf16=True
logging_steps=10
save_steps=200
optim="adamw_torch"
gradient_checkpointing=True
```text

</section>
<section role="region" aria-labelledby="section-5-hardware-telemetry">
<a id="section-5-hardware-telemetry"></a>
### **Hardware Telemetry**
**Pre‑run ROCm SMI**
- Temp: 31°C  
- Power: 6W  
- VRAM: 28%  

**Post‑run ROCm SMI**
- Temp: 51°C  
- Power: 96W  
- VRAM: 35%  

**System Stats**
- RAM: 4.2 GiB → 4.7 GiB  
- Swap: unchanged  
- IO Wait: 0%  

---

</section>
</section>
</section>
<section role="region" aria-labelledby="section-6-run-3-—-spoonie-helper-v4-qwen25‑3b-masterjsonl-2679">
<a id="section-6-run-3-—-spoonie-helper-v4-qwen25‑3b-masterjsonl-2679"></a>
# Run 3 — Spoonie Helper v4 (Qwen2.5‑3B, MASTER.jsonl, 2,679)

<section role="region" aria-labelledby="section-7-run-summary">
<a id="section-7-run-summary"></a>
## **Run Summary**
FieldValueBase ModelQwen2.5‑3B‑InstructDatasetMASTER.jsonlDataset Size2,679Epochs1.2Total Steps167Loss Start4.2309Loss End2.0678Loss Delta–2.1631Runtime10.31 minSteps/sec0.27GTT Used0.41 GBROCm Version7.2.1NotesStable run, no hazards, smooth curve, no warmup spike

<section role="region" aria-labelledby="section-8-trainingarguments">
<a id="section-8-trainingarguments"></a>
### **TrainingArguments**
```text
```text
num_train_epochs=1.2
per_device_train_batch_size=1
gradient_accumulation_steps=32
learning_rate=1e-4
bf16=True
logging_steps=10
save_steps=250
optim="adamw_torch"
gradient_checkpointing=True
remove_unused_columns=False
```text

### **Hardware Telemetry**
*(VRAM, UMA, CPU RAM, IO Wait not recorded for this run)*

# Run 4 - TinyLlama‑AT‑v5 (1.1B, tinyllama‑ada.jsonl, 314 examples)

### Run Summary
FieldValueDate2026‑06‑12ModelTinyLlama‑AT‑v5Base ModelTinyLlama‑1.1B‑ChatDatasettinyllama‑314.jsonlDataset Size314Epochs3Total Steps18Loss Start2.005Loss End0.3635Loss Delta–1.6415Runtime101.6 secSteps/sec0.591Samples/sec9.275VRAM Peak~4.3 GBROCm Version7.2.1NotesExtremely stable; ideal for rapid iteration and adapter prototyping
**TrainingArguments** 
```text
```text
num_train_epochs=3
per_device_train_batch_size=1
gradient_accumulation_steps=16
learning_rate=1.75e-4
bf16=True
logging_steps=10
save_steps=200
optim="adamw_torch"
gradient_checkpointing=True
```text

**Hardware Telemetry**
Pre-run: 
- Temp: 33°C
- Power: 7W
- VRAM: 28%

Post‑run:  
- Temp: 49°C
- Power: 92W
- VRAM: 34%  

System RAM
- 4.1 GiB → 4.5 GiB

</section>
</section>
</section>
<section role="region" aria-labelledby="section-9-run-5---qwen25-3b-incremental-adajsonl-11764-examples-3-epochs">
<a id="section-9-run-5---qwen25-3b-incremental-adajsonl-11764-examples-3-epochs"></a>
# Run 5 - Qwen2.5-3B Incremental (ada.jsonl, 11,764 examples, 3 epochs)

<section role="region" aria-labelledby="section-10-run-summary">
<a id="section-10-run-summary"></a>
## Run Summary
FieldValueDate2026‑06‑12ModelQwen3B‑IncrementalBase ModelQwen2.5‑3B‑InstructDatasetada.jsonlDataset Size11,764Epochs3Total Steps2,208Loss Start~3.2Loss End~0.19Loss Delta–3.0Runtime1 hr 49 minSteps/sec0.337Samples/sec5.388VRAM Peak~9.8 GBROCm Version7.2.1NotesLong‑run stability confirmed; no hangs, no FLAT faults, no Triton kernels
**TrainingArguments**  
```text
```text
num_train_epochs=3
per_device_train_batch_size=1
gradient_accumulation_steps=8
learning_rate=2e-4
bf16=True
logging_steps=10
save_steps=500
optim="adamw_torch"
gradient_checkpointing=True
remove_unused_columns=False
max_seq_length=2048
```text


</section>
</section>
