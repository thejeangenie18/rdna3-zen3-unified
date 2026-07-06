
<section role="region" aria-labelledby="section-1-1-rdna3-architecture-overview">
<a id="section-1-1-rdna3-architecture-overview"></a>
# 1. RDNA3 Architecture Overview

<section role="region" aria-labelledby="section-2-11-gpu-family-and-target-identifiers">
<a id="section-2-11-gpu-family-and-target-identifiers"></a>
## 1.1 GPU Family and Target Identifiers

RDNA3 (GFX11) is AMD's third-generation RDNA architecture, used across the Radeon RX 7000-series discrete GPUs and select Ryzen 7000-series APUs. RDNA3 introduces a dual-issue front end, improved scalar/vector scheduling, and a dedicated WMMA pipeline for ML workloads.

**GFX Target****Die****Products****VGPR Pool****MALL**gfx1100Navi31RX 7900 XTX, RX 7900 XT1536/SIMD3296 MBgfx1101Navi32RX 7800 XT, RX 7700 XT1536/SIMD3248-64 MBgfx1102Navi33RX 7600, RX 7600 XT1024/SIMD3232 MBgfx1103PhoenixRyzen 7000 iGPU1024/SIMD32N/A
*Table 1.1 - RDNA3 GFX target identifiers and hardware specifications*

</section>
<section role="region" aria-labelledby="section-3-12-compute-hierarchy">
<a id="section-3-12-compute-hierarchy"></a>
## 1.2 Compute Hierarchy

**Shader Array (SA):**
Contains multiple WGPs and a shared L1 cache (GL1, ~128 kB per SA).

**Work-Group Processor (WGP):**
Two Compute Units sharing 128 kB LDS, instruction cache, and scheduling resources. The WGP is the fundamental unit for dispatching compute work-groups.

**Compute Unit (CU):**
Contains 2x SIMD32 units, a scalar unit, an L0 cache (~16 kB, read-only), and branch/message hardware.

**SIMD32:**
A 32-lane SIMD execution unit. RDNA3 is optimized for Wave32 execution, issuing one Wave32 per cycle per SIMD32.

</section>
<section role="region" aria-labelledby="section-4-13-memory-hierarchy">
<a id="section-4-13-memory-hierarchy"></a>
## 1.3 Memory Hierarchy

**Level****Alias****Scope****Size (RX 7700 XT)****Access**L0GL0Per-SIMD32~16 kBRead-only for loadsL1GL1Per-Shader Array~128 kBRead/writeL2GL2Device-wide~4 MBCoherent at device boundaryMALLInfinity CacheDevice-wide48 MBLast-level cacheVRAMGDDR6Device12 GBMain GPU memoryLDSLocal Data SharePer-WGP128 kBOn-chip scratchpad shared within a work-group
*Table 1.2 - GFX11 memory hierarchy (RX 7700 XT / gfx1101)*

</section>
<section role="region" aria-labelledby="section-5-14-key-architectural-distinctions">
<a id="section-5-14-key-architectural-distinctions"></a>
## 1.4 Key Architectural Distinctions

**Native Wave32 Execution:**
RDNA3 is architected around Wave32. Wave64 is supported for compatibility but executes as two Wave32 passes and is not recommended for performance-critical compute workloads.

**WMMA Pipeline (Not MFMA):**
RDNA3 introduces Wave Matrix Multiply-Accumulate (WMMA) instructions for ML workloads. MFMA instructions are part of AMD's CDNA/Instinct architecture and are not present on RDNA3.

**Independent VScnt Counter:**
RDNA3 tracks vector store operations using a dedicated VScnt counter. It is not implicitly drained by S_WAITCNT and must be synchronized explicitly before program termination.

**S_BARRIER Behavior:**
`S_BARRIER` synchronizes wavefronts within a work-group but does not act as a memory fence. LDS writes still require appropriate `waitcnt` synchronization before consumption.

**FLAT Memory Instructions:**
FLAT operations access the unified global address space and increment both VMcnt and LGKMcnt. They require full counter synchronization before dependent operations, which affects software pipelining and prefetch scheduling.


</section>
</section>
