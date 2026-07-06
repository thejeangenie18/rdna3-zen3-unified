
<section role="region" aria-labelledby="section-1-3-micro-engine-scheduler-and-wavefront-behavior">
<a id="section-1-3-micro-engine-scheduler-and-wavefront-behavior"></a>
# 3. Micro-Engine Scheduler and Wavefront Behavior

RDNA3 GPUs use the Micro-Engine Scheduler (MES) to coordinate work submission, queue mapping, and hardware scheduling across graphics, compute, and DMA engines. MES provides a unified scheduling model for both graphics and compute workloads, enabling predictable queue behavior and fine-grained prioritization.

<section role="region" aria-labelledby="section-2-31-priority-levels">
<a id="section-2-31-priority-levels"></a>
## 3.1 Priority Levels

MES supports multiple priority classes that determine how queues are mapped and how quickly they receive execution time.

**Level****Scheduling Expectation****Typical Usage**Real-timeLowest launch latency; preempts lower levels when neededVR compositors, low-latency interactive workloadsFocusReceives majority of GPU time when no real-time work is pendingDesktop compositor, video processing, foreground appsNormalDefault priority for general workloadsStandard application compute and graphicsLowBackground work with no strict deadlinesBatch compute, background processing
*Table 3.1 - MES scheduler priority levels*

These priority levels influence queue mapping and quantum assignment but do not change shader ISA behavior.

</section>
<section role="region" aria-labelledby="section-3-32-hardware-architecture-overview">
<a id="section-3-32-hardware-architecture-overview"></a>
## 3.2 Hardware Architecture Overview

The GPU front-end includes several firmware-controlled micro-engines responsible for queue management and scheduling:

- **Scheduling Firmware:** Determines how user queues map onto hardware queues across graphics, compute, and DMA engines.
- **Compute and Graphics Firmware:** Manages dispatch, preemption, and synchronization for compute and graphics pipelines.
- **Queue Managers:** Each hardware pipe (graphics, compute, DMA) contains a queue manager that selects a ready queue and issues work to the shader complex.

Key concepts:
- A mapped queue is initialized into a hardware queue.
- A connected queue is mapped and actively scheduled on a shader engine.
- Each pipe provides an independent path for dispatching work into the GPU's execution units.

RDNA3 shares ALU resources between graphics and compute workloads; MES determines how these resources are time-sliced.

</section>
<section role="region" aria-labelledby="section-4-33-queue-state-transitions">
<a id="section-4-33-queue-state-transitions"></a>
## 3.3 Queue State Transitions

MES manages queues through three well-defined states:

- **Unmapped:** Queue exists in memory but is not associated with any hardware queue.
- **Mapped (Disconnected):** Queue is initialized into a hardware queue but not currently connected to the shader subsystem.
- **Mapped and Connected:** Queue is active, connected to the shader subsystem, and eligible to issue work.

Only queues with pending work may enter the connected state.

</section>
<section role="region" aria-labelledby="section-5-34-round-robin-scheduling">
<a id="section-5-34-round-robin-scheduling"></a>
## 3.4 Round-Robin Scheduling

MES maintains multiple queue lists based on queue type (graphics, compute, DMA) and priority level. When a queue is mapped, MES assigns it a quantum defining how long it may run before yielding.

- **Non-oversubscribed:** If the number of user queues is less than or equal to the number of hardware queues, all queues remain mapped with equal quantum.
- **Oversubscribed:** If user queues exceed hardware queues, MES rotates queues through mapping/unmapping based on quantum expiration.
- **Aggregated Doorbells:** When software submits work to an unmapped queue, a doorbell notifies MES to map the queue and assign it to the appropriate priority list.

</section>
<section role="region" aria-labelledby="section-6-35-queue-prioritization-mechanisms">
<a id="section-6-35-queue-prioritization-mechanisms"></a>
## 3.5 Queue Prioritization Mechanisms

**Mechanism****Description**Mid-command-buffer preemptionAllows preemption at submission, dispatch, or thread-group boundariesWave limitingRestricts the number of waves issued from other queuesPipe priorityConnected queues assert a priority level to the shader hardwareDispatch tunnelingTemporarily prioritizes a high-priority dispatchQueue quantumControls how long a queue remains connected before yieldingQueue connection priorityDetermines which mapped queue becomes connected nextCompute unit reservationAllows reserving CUs for specific queues
*Table 3.2 - Hardware prioritization mechanisms available to the MES scheduler*

</section>
<section role="region" aria-labelledby="section-7-36-workload-pre-emption-and-runtime-arbitration">
<a id="section-7-36-workload-pre-emption-and-runtime-arbitration"></a>
## 3.6 Workload Pre-Emption and Runtime Arbitration

AMD's June 2026 technical article on **Workload Pre-Emption** provides the first public documentation of the runtime-level arbitration rules governing long-running kernels, async compute, and multi-queue fairness on RDNA3. These guarantees align with the empirical behavior observed in the training runs documented in Section 12.

<section role="region" aria-labelledby="section-8-361-fine-grained-kernel-pre-emption">
<a id="section-8-361-fine-grained-kernel-pre-emption"></a>
### 3.6.1 Fine-Grained Kernel Pre-Emption

The ROCm runtime exposes explicit guarantees that long-running kernels can be pre-empted at safe scheduling points to ensure forward progress for concurrent workloads. This prevents starvation in mixed compute environments, particularly when WMMA kernels occupy VALU pipelines for extended durations.

</section>
<section role="region" aria-labelledby="section-9-362-fair-scheduling-across-queues">
<a id="section-9-362-fair-scheduling-across-queues"></a>
### 3.6.2 Fair Scheduling Across Queues

The runtime enforces fairness across:
- graphics queues
- compute queues
- async compute engines (ACE)
- SDMA copy engines

This explains why multi-tenant ML workloads on RDNA3 maintain stable step-time even under high load: the scheduler guarantees bounded latency for all active queues.

</section>
<section role="region" aria-labelledby="section-10-363-latency-bounded-dispatch">
<a id="section-10-363-latency-bounded-dispatch"></a>
### 3.6.3 Latency-Bounded Dispatch

Dispatch latency is explicitly bounded under load. This matches the observed behavior in Section 12.4, where step-time variance remained low even during long-context training runs. The runtime ensures that no queue can monopolize dispatch resources.

</section>
<section role="region" aria-labelledby="section-11-364-sdma-and-ace-arbitration">
<a id="section-11-364-sdma-and-ace-arbitration"></a>
### 3.6.4 SDMA and ACE Arbitration

The article clarifies arbitration rules between SDMA engines and ACE queues, confirming:
- SDMA transfers cannot starve compute
- ACE queues maintain forward progress
- Memory-bound operations do not block VALU-bound kernels

This matches the stable VRAM behavior documented in Section 12.3.

</section>
<section role="region" aria-labelledby="section-12-365-implications-for-ml-training-stability">
<a id="section-12-365-implications-for-ml-training-stability"></a>
### 3.6.5 Implications for ML Training Stability

These runtime guarantees explain several empirical findings:
- WMMA kernels did not starve other workloads
- Async compute maintained consistent throughput
- VRAM allocation remained stable across epochs
- No deadlocks or starvation events occurred
- Long-context training runs remained stable for 155k+ tokens

The runtime-level documentation completes the architectural chain from ISA to compiler to scheduler to runtime, and validates the finding that RDNA3 is stable under ML workloads when fed typed, structured, and correctly scheduled kernels.




</section>
</section>
</section>
