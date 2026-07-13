
<section role="region" aria-labelledby="section-1-built-for-people-better-for-machines">
<a id="section-1-built-for-people-better-for-machines"></a>
# BUILT FOR PEOPLE, BETTER FOR MACHINES

<section role="region" aria-labelledby="section-2-why-accessibility-improves-ai-behavior">
<a id="section-2-why-accessibility-improves-ai-behavior"></a>
## Why Accessibility Improves AI Behavior

jg@jg18.dev · jg18.dev · Somewhere in a Pipeline
June 2026

---

</section>
<section role="region" aria-labelledby="section-3-table-of-contents">
<a id="section-3-table-of-contents"></a>

## Table of Contents
<nav role="navigation" aria-label="Table of contents">
aria-label="Table of contents">
 aria-label="Table of contents">

- [Methods and Scope](#methods-and-scope)
- [Abstract](#abstract)
- [Definitions](#definitions)
- [§1 Introduction: The Argument in Full](#1-introduction-the-argument-in-full)
- [§2 The Retrofit Tax: Why Deferred Accessibility Always Costs More](#2-the-retrofit-tax-why-deferred-accessibility-always-costs-more)
  - [§2.1 The 1-10-100 Rule](#21-the-1-10-100-rule)
  - [§2.1.1 When 100 Isn’t Enough: System-Scale Drift and the 1-10-100-1000 Rule](#211-when-100-isnt-enough-system-scale-drift-and-the-1-10-100-1000-rule)
  - [§2.2 Legal Exposure Is Accelerating](#22-legal-exposure-is-accelerating)
- [§3 Accessibility as Structure: Semantic Markup as Shared Infrastructure](#3-accessibility-as-structure-semantic-markup-as-shared-infrastructure)
  - [§3.1 Semantic Structure as Shared Infrastructure](#31-semantic-structure-as-shared-infrastructure)
  - [§3.2 The Hardware Parallel: RDNA3 Typed Instruction Streams](#32-the-hardware-parallel-rdna3-typed-instruction-streams)
- [§4 Structure Is Signal: How Accessibility Improves AI Behavior](#4-structure-is-signal-how-accessibility-improves-ai-behavior)
  - [§4.1 Quantified Performance Gains from Structured Input](#41-quantified-performance-gains-from-structured-input)
  - [§4.2 Accessibility Features as AI Performance Features](#42-accessibility-features-as-ai-performance-features)
  - [§4.3 The Hardware Parallel: RDNA3 and Silent Failure Modes](#43-the-hardware-parallel-rdna3-and-silent-failure-modes)
  - [§4.4 Structure as the Unifying Mechanism](#44-structure-as-the-unifying-mechanism)
  - [§4.5 Mathematics and Accessibility as Deterministic Backbones](#45-mathematics-and-accessibility-as-deterministic-backbones)
    - [§4.5.1 Mathematics as the Purest Deterministic Language](#451-mathematics-as-the-purest-deterministic-language)
    - [§4.5.2 Stepwise Reasoning](#452-stepwise-reasoning)
    - [§4.5.3 Deterministic Rule-Following](#453-deterministic-rule-following)
    - [§4.5.4 Error Localization](#454-error-localization)
    - [§4.5.5 Pattern Generalization](#455-pattern-generalization)
    - [§4.5.6 Hallucination Reduction](#456-hallucination-reduction)
    - [§4.5.7 Accessibility as Mathematics in English Form](#457-accessibility-as-mathematics-in-english-form)
    - [§4.5.8 The Dual-Backbone Theory](#458-the-dual-backbone-theory)
    - [§4.5.9 The Curriculum: Structure, Law, Reasoning, Language](#459-the-curriculum-structure-law-reasoning-language)
    - [§4.5.10 Why This Applies to Every LLM](#4510-why-this-applies-to-every-llm)
  - [§4.6 Methodology Note: Proxy Index for Figure 1](#46-methodology-note-proxy-index-for-figure-1)
    - [Component 1: Natural-language training corpus scale (weight: 40%)](#component-1-natural-language-training-corpus-scale-weight-40)
    - [Component 2: Frontier model parameter scale (weight: 30%)](#component-2-frontier-model-parameter-scale-weight-30)
    - [Component 3: Structured-output failure rates from published benchmarks (weight: 30%)](#component-3-structured-output-failure-rates-from-published-benchmarks-weight-30)
    - [Normalization and combination](#normalization-and-combination)
    - [What the index supports and does not support](#what-the-index-supports-and-does-not-support)
  - [§4.7 Mathematics as Deterministic Language](#47-mathematics-as-deterministic-language)
  - [§4.8 Why Mathematics Must Precede Natural Language](#48-why-mathematics-must-precede-natural-language)
- [§5 The Economic Case: Quantified Returns Across Six Domains](#5-the-economic-case-quantified-returns-across-six-domains)
  - [§5.1 Development Efficiency and Code Quality](#51-development-efficiency-and-code-quality)
  - [§5.2 User Experience and Revenue](#52-user-experience-and-revenue)
  - [§5.3 Market Scale and Legal Risk](#53-market-scale-and-legal-risk)
  - [Figure 1. ADA Title III Federal Accessibility Lawsuit Filings (2010-2024) and Constructed LLM Ambiguity-Drift Proxy Index](#figure-1-ada-title-iii-federal-accessibility-lawsuit-filings-2010-2024-and-constructed-llm-ambiguity-drift-proxy-index)
- [§6 Real-World Evidence: Healthcare, Engineering, and Government](#6-real-world-evidence-healthcare-engineering-and-government)
  - [6.1 Healthcare: Accessibility as Operational Infrastructure](#61-healthcare-accessibility-as-operational-infrastructure)
  - [§6.2 Software Engineering: Accessibility as Code Quality](#62-software-engineering-accessibility-as-code-quality)
  - [§6.3 Government Services: Accessibility as Governance Infrastructure](#63-government-services-accessibility-as-governance-infrastructure)
- [§7 Hardware as Proof: RDNA3 ISA and the Ambiguity Penalty](#7-hardware-as-proof-rdna3-isa-and-the-ambiguity-penalty)
  - [7.1 Silent Failure as Architectural Property](#71-silent-failure-as-architectural-property)
  - [§7.2 ISA Hazards and Their Accessibility Parallels](#72-isa-hazards-and-their-accessibility-parallels)
  - [§7.3 The Known-Working Path: Structure as the Fix](#73-the-known-working-path-structure-as-the-fix)
- [§8 AI Brittleness in Clinical Contexts: When Silent Failures Meet Healthcare](#8-ai-brittleness-in-clinical-contexts-when-silent-failures-meet-healthcare)
  - [§8.1 Twelve Structural Failure Patterns](#81-twelve-structural-failure-patterns)
  - [§8.2 Industry Validation: AI Agent Accessibility Findings](#82-industry-validation-ai-agent-accessibility-findings)
  - [§8.3 Why These Failures Require an Oversight Framework](#83-why-these-failures-require-an-oversight-framework)
- [§9 A Framework for Oversight: Policy as Instruction Set](#9-a-framework-for-oversight-policy-as-instruction-set)
  - [9.1 Five Structural Requirements](#91-five-structural-requirements)
- [§10 Conclusion: The Constraint That Makes Everything Else Work](#10-conclusion-the-constraint-that-makes-everything-else-work)
  - [10.1 The RDNA3 Closing Frame](#101-the-rdna3-closing-frame)
  - [§10.2 The Market Math and the Moral Arithmetic](#102-the-market-math-and-the-moral-arithmetic)
- [References](#references)
- [Appendix A: Empirical Evidence: RDNA3 Training Logs](#appendix-a-empirical-evidence-rdna3-training-logs)
  - [A.1 Notes on System Stability](#a1-notes-on-system-stability)


---

</nav>
<section role="region" aria-labelledby="section-4-methods-and-scope">
<a id="section-4-methods-and-scope"></a>

## Methods and Scope

This thesis synthesizes empirical evidence from four domains: hardware‑level debugging on RDNA3 GPUs, accessibility engineering and document‑structure analysis, clinical workflow evaluation, and large‑language‑model behavior under varying structural constraints. All claims are grounded in reproducible logs, documented system behavior, or published research. The scope is limited to structural failure modes that propagate across layers of a system and the accessibility constraints that prevent them. The analysis focuses on deterministic structure as the common stabilizing factor across hardware, software, and human‑facing systems, and excludes domains where failures arise primarily from content accuracy rather than structural ambiguity.

The expanded cost model introduced in this work reflects the scale of modern systems. Accessibility failures that once fit the traditional 1‑10‑100 curve now routinely reach the 1000× tier, where defects have propagated across institutions, vendors, and AI‑mediated workflows. Accordingly, this thesis restricts its analysis to failure modes whose impact compounds over time and across layers of abstraction, and to the structural interventions that prevent that compounding from occurring.

---

</section>
<section role="region" aria-labelledby="section-5-abstract">
<a id="section-5-abstract"></a>

## Abstract

Accessibility built in from the start is a quality multiplier, not a compliance checkbox. It reduces rework costs by up to 100×, improves AI model extraction accuracy by up to 75 percent, expands audience reach to more than 1.3 billion disabled people worldwide, and produces documentation that outperforms inaccessible alternatives on every measurable axis. These are not separate benefits. They are the same benefit, expressed at different layers of the same system.

This work advances a unified argument: accessibility reduces ambiguity, and ambiguity reduction is the mechanism by which both human readers and machine systems achieve accurate and reliable output. Evidence for this claim spans six domains: healthcare, software engineering, UX design, AI and machine learning, documentation pipelines, and government services. The argument is also grounded in empirical data from twelve machine‑learning training runs on consumer AMD RDNA3 hardware. Those runs revealed, at the instruction‑set level, the same principle that governs accessible content design: when structure is absent, systems do not fail loudly. They continue, silently wrong.

The cost structure of deferred accessibility is well documented, but the scale of modern systems has shifted the curve. What once fit the traditional 1‑10‑100 model now routinely reaches the 1000× tier, where failures have propagated across institutions, vendors, and AI‑mediated workflows. The market opportunity is quantified. The performance gains for both human users and machine systems are reproducible. Accessibility is not a feature. It is the foundation on which everything else either holds or collapses.

> **KEY FINDING:** Accessibility built in from the start costs less, reaches more people, performs better with AI tools, produces reproducible and auditable artifacts, and eliminates entire categories of rework. There is no budget, timeline, or team size at which skipping it makes financial sense.

**KEYWORDS:** Accessibility‑first design · WCAG compliance · ambiguity reduction · AI/ML structural requirements · RDNA3 ISA · QLoRA training · healthcare AI · retrofit cost · 1‑10‑100‑1000 rule · semantic markup · silent failure modes · disabled‑led design

---

</section>
<section role="region" aria-labelledby="section-6-definitions">
<a id="section-6-definitions"></a>

## Definitions

| **Term** | **Definition** |
| --- | --- |
| **Deterministic language** | A language in which expressions have a single valid interpretation, a single valid ordering, and a single valid outcome given the same inputs. Examples include mathematics, accessibility specifications, and hardware instruction sets. |
| **Structural ambiguity** | A condition in which a system allows multiple interpretations of the same input. Structural ambiguity produces unpredictable behavior because downstream components cannot rely on a single, stable meaning. |
| **Silent failure** | A failure mode in which a system produces output that appears correct but is wrong in ways that are not detectable by the system itself. Silent failures propagate because no error signal is generated. |
| **Propagation** | The process by which an error, ambiguity, or omission introduced at one layer of a system moves into downstream layers. Propagation is a structural phenomenon, not a user‑level mistake. |
| **Typed input** | Input that carries explicit structure, constraints, or semantics. Typed input enables predictable parsing and reduces the likelihood of silent failure. Untyped input forces the system to infer structure, which increases ambiguity. |
| **Deterministic backbone** | A structural foundation that stabilizes system behavior. In this thesis, accessibility, mathematics, and hardware instruction sets function as deterministic backbones. |
| **Downstream cost** | The operational, financial, legal, or human cost that arises when ambiguity or inaccessibility is introduced early in a system and must be corrected later. |
| **Compounding debt** | The accumulation of downstream cost over time when structural issues are not addressed at the design phase. Compounding debt appears in codebases, clinical workflows, accessibility pipelines, and AI models. |
---

</section>
<section role="region" aria-labelledby="section-7-§1-introduction-the-argument-in-full">
<a id="section-7-§1-introduction-the-argument-in-full"></a>

## §1 Introduction: The Argument in Full

Accessibility is not charity. It is the **highest‑ROI** design decision available at the start of a project, and the only one that simultaneously reduces legal exposure, expands the addressable market, improves AI and machine‑parsing performance, and lowers downstream maintenance costs. Every other architectural choice affects only a subset of these outcomes. **Accessibility affects all of them at once.**

The central claim of this thesis is precise: accessibility reduces ambiguity, and ambiguity reduction is the mechanism by which both human readers and machine systems achieve accurate and reliable output. This is not a metaphor. It is a structural property of systems. It holds at every layer of the stack, from the semantic markup of a web page, to the instruction‑stream typing of a GPU compute unit, to the memory‑fence sequencing of a machine‑learning kernel. In each case, a system that receives well‑typed and unambiguous input produces correct output. A system that receives ambiguous input continues operating and produces output that appears correct but is not.

This thesis advances two arguments in parallel: a financial argument and a technical argument. The financial argument draws from six domains: healthcare, software engineering, UX design, AI and machine learning, documentation pipelines, and government services, and shows that accessibility investments consistently return measurable value. The technical argument is grounded in empirical data from twelve machine‑learning training runs on consumer AMD RDNA3 hardware. These runs revealed the same failure mode that inaccessible content produces at the application layer: silent wrong results that remain invisible to every abstraction layer above the point of origin.

The scale of the market strengthens the financial case. More than 1.3 billion people worldwide live with a disability, representing trillions in collective spending power. Forrester Research reports that nearly 80 percent of organizations that implemented accessible technologies saw improved customer experience, and 67 percent cited risk mitigation as a primary driver. These are not edge‑case outcomes. They are the documented returns on a decision that many organizations still treat as optional.

The author of this thesis is Deaf, autistic, ADHD, and hypermobile, among a constellation of diagnoses. The communication patterns, access needs, and executive‑function challenges associated with this profile do not match the default user most AI systems are designed for. The gap between the technical sophistication required to diagnose failure and the lived vulnerability of the people who bear the consequences is the point where engineering and policy must intervene.

The RDNA3 ISA research presented here began as an attempt to build tools that work for disabled and neurodivergent people on consumer hardware. What started as a question about why FlashAttention was hanging became a systematic extraction of ISA‑level rules that almost no framework, tutorial, or production AI deployment pipeline on consumer AMD hardware follows correctly. The parallel to accessibility is structural. Both domains share the same failure mode: ambiguity inserted at the authoring stage propagates downstream and compounds. Structure is not cosmetic. **Structure is the signal the system runs on.**

---

</section>
<section role="region" aria-labelledby="section-8-§2-the-retrofit-tax-why-deferred-accessibility-always-costs-more">
<a id="section-8-§2-the-retrofit-tax-why-deferred-accessibility-always-costs-more"></a>

## §2 The Retrofit Tax: Why Deferred Accessibility Always Costs More

Most organizations treat accessibility as a post‑launch audit item, something to address once the product is live and complaints begin arriving. That sequencing choice is not a minor inefficiency. It is the root cause of cost overruns, lawsuits, and the six‑month remediation sprints that consume entire roadmaps. The issue is not a lack of concern for accessibility. The issue is that accessibility is deferred to a phase where fixing it is structurally expensive.

Understanding why requires examining two forces that compound each other: the documented cost structure of deferred work and the accelerating legal exposure associated with inaccessible digital systems.

<section role="region" aria-labelledby="section-9-§21-the-1-10-100-rule">
<a id="section-9-§21-the-1-10-100-rule"></a>

### §2.1 The 1-10-100 Rule

WebAIM’s analysis of post‑launch remediation is clear. Fixing accessibility issues after release costs roughly ten times more than addressing them during initial development. The further downstream a defect travels, the more systems it touches, the more documentation it contaminates, and the more expensive it becomes to unwind. This pattern is not unique to accessibility. It reflects the general behavior of architectural defects that propagate before being caught, a pattern known as the 1‑10‑100 rule.

A defect costs:  
- 1× to fix at the design phase
- 10× to fix during implementation or testing
- 100× to fix under legal, regulatory, or post‑release pressure

Accessibility defects follow this rule with particular severity because they are rarely isolated. They are **architectural**. They are embedded in templates, component libraries, design tokens, and data schemas. A missing ARIA role in a component library is not one defect. It is **every instance** of that component, across every page and every user session, compounding silently until someone files a complaint or a lawsuit.

> **HARD CONSTRAINT:** Every sprint that ships inaccessible code is a future sprint of debt. The 1‑10‑100 rule is not a theory. It is the documented cost structure of deferred accessibility work across industries. Accessibility is not a feature toggle. It is a load‑bearing structural property. Defer it and the debt compounds. It does not wait.

</section>
<section role="region" aria-labelledby="section-10-§211-when-100-isn’t-enough-system‑scale-drift-and-the-1‑10‑100‑1000-rule">
<a id="section-10-§211-when-100-isn’t-enough-system‑scale-drift-and-the-1‑10‑100‑1000-rule"></a>

### §2.1.1 When 100 Isn’t Enough: System‑Scale Drift and the 1‑10‑100‑1000 Rule

The classic 1‑10‑100 rule describes the escalating cost of fixing defects as they move downstream. But accessibility failures in healthcare, enterprise platforms, and AI‑mediated systems do not behave like isolated defects. They accumulate across **institutions, product generations, regulatory cycles, and clinical workflows**. At this scale, the cost curve steepens beyond the traditional model.

A fourth tier becomes necessary:  
- **1×** • fix at design time
- **10×** • fix during implementation or testing
- **100×** • fix after public failure, legal exposure, or regulatory pressure
- **1000×** • fix after a decade of drift across multiple systems, vendors, and dependent workflows

**Unlike the preceding tiers, the 1000× tier does not map to a discrete correction point; it describes a systemic state the organization has entered after years of accumulated drift**. At this stage, remediation occurs **while the system remains in active use**, with patients, clinicians, and AI‑mediated workflows still operating on the degraded infrastructure.

The cost is not additive. It is **multiplicative**, because failures have already propagated across technical, operational, legal, and clinical domains. This includes:  
- entrenched technical debt
- inaccessible clinical portals
- vendor ecosystems
- AI‑driven decision layers
- institutional trust and patient outcomes

This dynamic is reflected in the litigation and enforcement timelines. Once accessibility failures reach the 1000× tier, the organization is not repairing code. It is **repairing infrastructure, process, and culture**.

</section>
<section role="region" aria-labelledby="section-11-§22-legal-exposure-is-accelerating">
<a id="section-11-§22-legal-exposure-is-accelerating"></a>

### §2.2 Legal Exposure Is Accelerating

Digital accessibility lawsuits in the United States increased by more than 300 percent from 2018 to 2023. A single web accessibility lawsuit can cost up to 350,000 dollars in legal fees alone, before remediation costs, before reputational damage, and before the architectural overhaul that typically follows a settlement. This is not a niche compliance risk. It is the mainstream market reality. It is also accelerating as AI‑driven search tools increasingly penalize unstructured and inaccessible content at the discovery layer.

What has changed in the last decade is not the existence of accessibility requirements, but the **scale of the systems that now depend on them**. Healthcare portals, enterprise platforms, and AI‑mediated workflows have accumulated accessibility debt across multiple product generations. At this scale, organizations are no longer operating within the traditional 1‑10‑100 cost curve. They are operating in the **1000× remediation tier**, where failures are structural, cross‑vendor, and deeply embedded in clinical and operational infrastructure.

The solution is not more post‑hoc auditing. The solution is structural. Accessibility must be embedded in the information architecture from the first keystroke. The same principle holds at the hardware level. RDNA3 ISA rules are not suggestions appended to a working system. They are the conditions under which the system produces correct output at all. When these rules are violated, the system does not stop. It continues, silently wrong.

The retrofit tax applies equally to GPU kernels and to web applications. The cost of fixing a structural violation after the system is in production is always a multiple of the cost of building it correctly from the start and once the failure has propagated across institutions, vendors, and dependent workflows, that multiplier is no longer 100. It is effectively **1000**.

**Table 1. Build‑In vs. Retrofit Cost Comparison by Accessibility Feature**

Multiplier reflects documented remediation cost ratios.
| **Feature** | **Build‑In Cost** | **Retrofit Cost** | **Multiplier** |
| --- | --- | --- | --- |
| Color contrast | Design token choice with negligible development time | Component library audit and full redesign pass | 10–30x |
| ARIA labels | Minutes per component | Post‑hoc instrumentation of the entire UI surface | 15–25x |
| Alt text | Seconds per image | Audit and retroactive writing for all archived images | 20x |
| Accessible PDF template | One‑time template configuration | Document‑by‑document recreation and tagging | 5–15x |
| Form error handling | Built into initial UX specification | UX research, redesign, and full retest cycle | 8–20x | 
---

</section>
</section>
<section role="region" aria-labelledby="section-12-§3-accessibility-as-structure-semantic-markup-as-shared-infrastructure">
<a id="section-12-§3-accessibility-as-structure-semantic-markup-as-shared-infrastructure"></a>

## §3 Accessibility as Structure: Semantic Markup as Shared Infrastructure

Accessible content is structurally sound content. WCAG semantics, including proper HTML elements, heading hierarchy, alt text, ARIA roles, and descriptive link text, are not additions layered onto a finished product. They are the information architecture. They define the structure that both humans and machines rely on to parse, index, summarize, and route content. When accessibility is omitted, the impact is not limited to disabled users. Every downstream system that consumes the content inherits the ambiguity.

The structural properties that make content accessible to a screen‑reader user are the same properties that make it parseable by a search crawler, a large language model, and a voice interface. These are not separate optimizations. They are the same optimization, applied at the same layer of the stack. The benefits propagate upward through every system that consumes the content. Section 4 quantifies these benefits in measurable AI performance terms.

<section role="region" aria-labelledby="section-13-§31-semantic-structure-as-shared-infrastructure">
<a id="section-13-§31-semantic-structure-as-shared-infrastructure"></a>

### §3.1 Semantic Structure as Shared Infrastructure

A 2025 analysis of ten thousand websites quantified the traffic consequences of this structure gap. Accessible and WCAG‑compliant sites gained **twenty‑three percent** more organic search traffic and ranked for **twenty‑seven percent** more keywords than non‑compliant peers. Non‑accessible sites lost **twenty to thirty percent** of their traffic to emerging AI‑driven search tools that favor well‑structured content. The content existed. **The signal did not.**

Accessible design also functions as a data‑quality strategy. Semantic markup and standardized labels reduce ambiguity, enabling both humans and machines to parse content accurately and avoid interpretation errors. When every heading is a heading, every table cell has a defined scope, and every link communicates its destination, the error surface for both human misreading and machine misclassification approaches zero.

Ambiguity is not a neutral property of content. It is a cost, and every downstream consumer pays it repeatedly at every point of contact. In modern systems, where content flows through search engines, AI models, clinical portals, and documentation pipelines, this cost compounds rather than accumulates. The same structural drift that begins as a missing label or mis‑scoped heading becomes the multi‑layered debt quantified in the 1‑10‑100‑1000 model.

</section>
<section role="region" aria-labelledby="section-14-§32-the-hardware-parallel-rdna3-typed-instruction-streams">
<a id="section-14-§32-the-hardware-parallel-rdna3-typed-instruction-streams"></a>

### §3.2 The Hardware Parallel: RDNA3 Typed Instruction Streams

The AMD RDNA3 ISA provides a hardware‑level illustration of the same principle. RDNA3 compute units are optimized for typed and structured instruction streams. The dual‑issue scalar and vector pipelines achieve peak throughput only when instruction types are clearly differentiated and predictable. Ambiguous or mixed instruction sequences degrade performance, not by producing errors, but by forcing the hardware to resolve ambiguity at runtime. This is the same throughput penalty that AI systems incur when parsing unstructured content.

The most instructive case is **VOPD**, a dual‑issue vector operation. VOPD is a wave32‑only instruction that doubles throughput for specific VALU pairings. In wave64 mode, VOPD instructions are **silently skipped**. There is no error, no diagnostic, and no half‑speed warning. The instruction simply does not execute. The kernel continues. The output appears normal. The throughput loss is invisible until someone with the right knowledge inspects the profiler.

This is the hardware equivalent of unstructured content reaching an AI parser. The system continues, produces output, and the degradation remains hidden until examined closely. In both cases, the system receives input that does not match the format it is optimized to consume. In both cases, the system does not stop. In both cases, the failure is silent. The fix is the same: provide typed and structured input that matches the system’s design.

> **Engineering Note**: In practice, every system tested, including Frontier Office Agent, Claude, and local inference pipelines, showed measurable improvements when fed structured and consistently labeled JSON. Clean field names, descriptive labels, and the absence of ambiguous abbreviations reduced parsing errors and improved model stability across tasks. Structure is not overhead. It is the signal the model runs on. The same principle applies at every scale, from embedded inference hardware to enterprise‑level language‑model pipelines.

---

</section>
</section>
<section role="region" aria-labelledby="section-15-§4-structure-is-signal-how-accessibility-improves-ai-behavior">
<a id="section-15-§4-structure-is-signal-how-accessibility-improves-ai-behavior"></a>

## §4 Structure Is Signal: How Accessibility Improves AI Behavior

The claim that accessibility improves AI behavior is not a design aspiration. It is *“a measurable, reproducible, quantified finding.”* AI models extract meaning from structure. Accessible documents are semantically structured documents. That structure is machine‑readable signal, and the performance difference between structured and unstructured input is not marginal. It is the difference between a model that reasons correctly and one that hallucinates, misattributes, or silently drops data.

Two independent lines of evidence support this claim:  
1. Structured‑data retrieval studies that measure AI accuracy directly.
2. RDNA3 ISA research demonstrating the same failure mode at the hardware level.

Together, they show that ambiguity is not a content problem. It is an architectural one.

<section role="region" aria-labelledby="section-16-§41-quantified-performance-gains-from-structured-input">
<a id="section-16-§41-quantified-performance-gains-from-structured-input"></a>

### §4.1 Quantified Performance Gains from Structured Input

A 2025 XBRL study found that structured financial documents produced forty to seventy‑five percent fewer extraction errors when parsed by large language models. Structured formats reduce the search space the model must navigate, increase confidence, and decrease error rates. A separate knowledge‑graph study reported that integrating structured graph data improved accuracy, reduced hallucinations, and increased explainability. The mechanism is the same in both cases. **Structure reduces ambiguity.**

Search engines and AI models parse content through mechanisms that parallel the way screen readers interpret documents. All require consistent structural signals to route, weight, and interpret information accurately. The same markup that enables a blind user to navigate a page is the markup that enables a model to extract meaning without guessing.

Building for a screen‑reader user and building for an AI system are not different tasks. They are the same task, applied to the same structural layer.

</section>
<section role="region" aria-labelledby="section-17-§42-accessibility-features-as-ai-performance-features">
<a id="section-17-§42-accessibility-features-as-ai-performance-features"></a>

### §4.2 Accessibility Features as AI Performance Features

Accessibility features improve AI performance because they reduce ambiguity at the point of authoring. The following table summarizes the relationship between common accessibility practices and their direct impact on model behavior.

**Table 2. Accessibility features and their AI performance impact**

| **Accessibility Feature** | **AI Benefit When Present** | **Degradation When Absent** |
| --- | --- | --- |
| Semantic heading hierarchy | Correct outline extraction and accurate section weighting | Flat text with misranked content |
| Scoped table headers | Accurate row and column attribution | Misattributed cells and structural confusion |
| Alt text on charts and images | Chart data becomes parseable text | Image content becomes opaque to the model |
| Descriptive link text | Link intent and destination become parseable | Generic text such as “click here” carries no semantic value |
| Logical reading order | Content parsed in intended sequence | Layout and reading order fall out of alignment |
| ARIA landmark roles | Regions become identifiable for weighting | Navigation chrome treated as body text |
| Structured formats such as XBRL | Fewer extraction errors and higher accuracy | Silent data loss and unit or scaling errors |
Accessible structure is not a human accommodation. It is the input format that modern information systems are optimized to consume.

</section>
<section role="region" aria-labelledby="section-18-§43-the-hardware-parallel-rdna3-and-silent-failure-modes">
<a id="section-18-§43-the-hardware-parallel-rdna3-and-silent-failure-modes"></a>

### §4.3 The Hardware Parallel: RDNA3 and Silent Failure Modes

Instruction‑set behavior on AMD RDNA3 hardware illustrates the same principle at the hardware level. RDNA3 compute units are optimized for typed and structured instruction streams. When instruction types are clearly differentiated and predictable, the dual‑issue scalar and vector pipelines achieve peak throughput. When instruction sequences are ambiguous or mixed, throughput degrades. The hardware resolves ambiguity at runtime rather than producing an error.

The clearest example is **VOPD**, a dual‑issue vector operation. VOPD doubles throughput for specific VALU pairings in wave32 mode. In wave64 mode, VOPD instructions are silently skipped. There is no error, no diagnostic, and no warning. The kernel continues. The output appears correct. The throughput loss is invisible until a profiler reveals it.

This is the hardware equivalent of unstructured content reaching an AI parser. The system continues, produces output, and the degradation remains hidden. In both cases, the system receives input that does not match the format it is optimized to consume. In both cases, the system does not stop. In both cases, the failure is silent. The remedy is the same. Provide typed and structured input that matches the system’s design.

</section>
<section role="region" aria-labelledby="section-19-§44-structure-as-the-unifying-mechanism">
<a id="section-19-§44-structure-as-the-unifying-mechanism"></a>

### §4.4 Structure as the Unifying Mechanism

Across accessibility research, AI performance studies, and RDNA3 ISA behavior, the same pattern emerges. Screen readers require structure. Search engines require structure. Large language models require structure. GPU pipelines require structure. **When structure is present, systems behave predictably.** When structure is absent, systems behave unpredictably and **silently wrong**.

Accessibility is not a compliance layer. It is the shared infrastructure that every modern computational system depends on

When structure is absent at scale, the resulting ambiguity compounds across layers of the system, producing the multi‑layered drift and remediation costs quantified in the expanded 1‑10‑100‑1000 model.

</section>
</section>
<section role="region" aria-labelledby="section-20-§45-mathematics-and-accessibility-as-deterministic-backbones">
<a id="section-20-§45-mathematics-and-accessibility-as-deterministic-backbones"></a>

## §4.5 Mathematics and Accessibility as Deterministic Backbones

Large language models behave most reliably when trained on two forms of structured language: mathematics and accessibility specifications. Both share the same properties. They have explicit rules, stepwise evaluation, unambiguous structure, and no tolerance for invented values. Both operate as deterministic backbones that stabilize model behavior.

Models trained with mathematical reasoning hallucinate less. Models trained with accessibility specifications follow constraints more consistently. Models trained with both exhibit greater stability, improved repair behavior, and more predictable output. The underlying mechanism is the same. Structure reduces ambiguity, and ambiguity reduction improves correctness.

<section role="region" aria-labelledby="section-21-§451-mathematics-as-the-purest-deterministic-language">
<a id="section-21-§451-mathematics-as-the-purest-deterministic-language"></a>

### §4.5.1 Mathematics as the Purest Deterministic Language

Mathematics is the only language with no metaphor, no intent inference, and no ambiguity in its operational core. Every statement is explicit. Every operation has a defined order. Every output is predictable from its inputs. There is no room for interpretation or approximation. The system either follows the rule or it does not, and the output reflects that distinction exactly.

This makes mathematics fundamentally different from natural language as a training signal. When a model is trained on mathematical reasoning tasks, it is not learning facts. It is learning a reasoning posture that is stepwise, rule‑bound, explicit, and intolerant of gaps. That posture transfers. A model that has internalized mathematical reasoning does not apply it only to numbers. It applies the same structural discipline to every domain that shares mathematical properties. Accessibility specifications are one of those domains.

</section>
<section role="region" aria-labelledby="section-22-§452-stepwise-reasoning">
<a id="section-22-§452-stepwise-reasoning"></a>

### §4.5.2 Stepwise Reasoning

Mathematical proofs and derivations require each step to follow from the previous one with no jumps, no elisions, and no assumed connectives. A model trained on this pattern applies the same sequential discipline to multi‑step reasoning tasks in other domains.

Accessibility evaluation is inherently sequential. It requires the system to compute the accessible name, evaluate role semantics, check required states, verify relationships, validate keyboard behavior, and confirm AAM mapping. This sequence is structurally identical to a multi‑step derivation. Models without a mathematical reasoning substrate tend to skip steps, jump to conclusions, or hallucinate intermediate results. Mathematical training stabilizes the chain of thought by teaching the model that each step is load‑bearing.

</section>
<section role="region" aria-labelledby="section-23-§453-deterministic-rule‑following">
<a id="section-23-§453-deterministic-rule‑following"></a>

### §4.5.3 Deterministic Rule‑Following

Mathematical rules are not suggestions. They apply consistently, produce predictable outputs, and do not bend to context or tone. ARIA specifications, WCAG success criteria, AAM mappings, and ACCNAME computation rules share this property. They are protocol‑level constraints, not guidelines subject to interpretation.

Mathematical training teaches a model that rules must be followed as stated, that they apply uniformly across instances, and that deviating from a rule produces a wrong result, not an approximate one. This directly improves repair tasks, critique tasks, synthesis tasks, and any evaluation that requires the model to hold a rule constant across many examples.

</section>
<section role="region" aria-labelledby="section-24-§454-error-localization">
<a id="section-24-§454-error-localization"></a>

### §4.5.4 Error Localization

Mathematical reasoning trains a model to identify precisely where a reasoning chain breaks. The model does not simply conclude that an answer is wrong. It identifies the step where the error was introduced. That capability maps directly onto accessibility evaluation tasks. It enables the model to determine which ARIA attribute is incorrect, which relationship is missing, which keyboard step is out of sequence, or which AAM mapping is violated.

A model with a mathematical reasoning backbone becomes better at pinpointing structural failures rather than producing vague or hedged responses. It learns to reason about the failure, not merely report it.

</section>
<section role="region" aria-labelledby="section-25-§455-pattern-generalization">
<a id="section-25-§455-pattern-generalization"></a>

### §4.5.5 Pattern Generalization

Mathematics trains a model to recognize structural patterns, generalize them across instances, and apply them consistently without collapsing them into noise. Accessibility interaction patterns, including menus, dialogs, listboxes, trees, and grids, are structural patterns in exactly this sense.

A model trained to recognize and generalize mathematical patterns applies the same faculty to accessibility patterns. This produces more consistent synthesis, more reliable template application, and fewer cases where a known pattern degrades into an improvised approximation.

</section>
<section role="region" aria-labelledby="section-26-§456-hallucination-reduction">
<a id="section-26-§456-hallucination-reduction"></a>

### §4.5.6 Hallucination Reduction

Hallucinations in structured output tasks are rarely factual errors. They are structural errors. They appear as invented ARIA roles, invented states, invented relationships, truncated ACCNAME computations, malformed JSON schemas, and other outputs that violate the constraint space the model was given. These failures occur when the model drifts outside the defined structure and begins inventing form rather than applying rules.

Mathematical training reduces this drift by teaching the model to remain inside explicit constraints. A model that has internalized mathematical discipline understands that values outside the defined set are not approximations. They are wrong answers. This boundary‑respecting posture transfers directly to accessibility reasoning, where correctness is defined by adherence to protocol‑level rules.

Accessibility training reinforces the same behavior from the opposite direction. It provides a dense and explicit constraint space in which the model can practice rule‑following. WCAG, ARIA, AAM, and ACCNAME rules define what is valid, what is required, and what is prohibited. A model trained on these specifications learns that structure is not optional. It is the definition of correctness.

Together, the two backbones produce a model that is significantly less likely to hallucinate structure. When uncertainty arises, the model is more likely to signal the uncertainty, produce a partial but well‑formed output, or request missing information. It is less likely to invent a role, fabricate a relationship, or generate a schema that violates the rules of the domain.

Hallucination reduction is not a side effect. It is a direct consequence of training on deterministic languages that penalize deviation and reward adherence to explicit constraints. Mathematics teaches the posture. Accessibility specifications provide the domain. The combined effect is a model that remains inside the boundaries of the task rather than improvising outside them.

</section>
<section role="region" aria-labelledby="section-27-§457-accessibility-as-mathematics-in-english-form">
<a id="section-27-§457-accessibility-as-mathematics-in-english-form"></a>

### §4.5.7 Accessibility as Mathematics in English Form

Accessibility specifications are not natural language in the ordinary sense. WCAG success criteria, ARIA role semantics, AAM mappings, and ACCNAME computation rules share the defining properties of a formal specification language: they are rule-bound, stepwise, explicit, error-intolerant, protocol-like, and high in semantic density. Every term is defined. Every constraint is stated. Every deviation is a violation, not a style choice.

This is why accessibility‑structured content stabilizes large language models beyond what ordinary natural language training achieves. When a model is trained on WCAG success criteria, it is not learning prose. It is learning a constraint system written in English syntax. The surface form is natural language. The underlying structure is formal and deterministic, closer to a protocol specification than to expository text.

The parallel to mathematics is direct. Both languages:  
- define their terms explicitly, leaving no room for interpretation
- express operations as ordered and stepwise sequences
- treat deviation from the rule as error rather than variation
- produce outputs that are verifiable against the rule that generated them
- carry high semantic density per token, forcing the model toward precision rather than approximation

Both languages, despite their surface differences, produce the same category of training effect. They force the model into deterministic token transitions, stabilize internal representations, and reduce the drift that accumulates when a model is trained primarily on ambiguous natural language. The mechanism is the same. The substrate is different. The effect converges.

</section>
<section role="region" aria-labelledby="section-28-§458-the-dual-backbone-theory">
<a id="section-28-§458-the-dual-backbone-theory"></a>

### §4.5.8 The Dual-Backbone Theory

If mathematics provides the deterministic reasoning backbone, and accessibility specifications provide the structured natural language backbone, then a model trained on both has access to two mutually reinforcing stability systems operating at different layers of its architecture.

The mathematical backbone operates at the level of reasoning process. It teaches the model how to reason: deterministically, sequentially, and without tolerance for ambiguity or gaps. The accessibility backbone operates at the level of structured natural language output. It teaches the model what compliant, rule‑governed, high‑precision language looks like in practice, anchored to a constraint system that is as explicit as a formal specification.

Together they create a dual‑language stability scaffold with compounding effects across tasks that require both reasoning and structured language.

**Chain‑of‑thought stability**.  
The mathematical backbone enforces sequential step‑following. The accessibility backbone provides a domain in which each step has a defined correct output. Together they produce chains of thought that are more complete, more consistent, and less likely to terminate early or skip load‑bearing steps.

**Schema repair**.  
Repairing an incomplete or incorrect structured output requires both the ability to identify where the schema breaks and the knowledge of what the correct schema looks like. Error localization comes from mathematical training. Structural knowledge comes from accessibility training. Neither backbone alone is sufficient. Together they produce reliable repair behavior.

**Continuation tasks**.  
Completing a partially specified accessibility pattern requires pattern generalization from mathematics, applied to a structured domain with explicit correctness criteria from accessibility training. The dual backbone reduces the rate at which continuation tasks drift into improvisation.

**Consistency across instances**.  
A model trained only on natural language will show variance across semantically equivalent prompts, because natural language training tolerates paraphrase and approximation. A model trained on both deterministic backbones shows reduced variance, because both training signals penalize deviation from the rule rather than rewarding approximate compliance.

**Hallucination resistance**.  
Hallucinations in structured output tasks are usually the result of the model leaving the constraint space it was given. The mathematical backbone teaches constraint‑respect as a reasoning posture. The accessibility backbone provides a dense and explicit constraint space in which to practice that posture. Together they produce a model that is more likely to signal uncertainty or produce a well‑formed partial output than to invent structure outside the defined set.

**Safety and alignment stability**.  
A model trained to follow explicit rules consistently is easier to align to explicit behavioral constraints. The same faculty that keeps a math‑trained model inside a proof’s constraint space keeps an accessibility‑trained model inside a behavioral policy’s constraint space. The transfer is not guaranteed, but the underlying capability is the same: deterministic rule‑following under explicit constraints.

**KEY FINDING:**  
Large language models benefit from two deterministic languages operating at different layers. Mathematics provides the reasoning backbone: stepwise, rule‑bound, explicit, and intolerant of gaps. Accessibility specifications provide the structured natural language backbone: protocol‑level constraints written in English syntax, with the same formal properties as a deterministic specification language. Together they form a dual‑language stability scaffold that improves chain‑of‑thought, schema repair, continuation tasks, consistency, hallucination resistance, and safety. Neither backbone alone is sufficient. Both together are compounding.

</section>
<section role="region" aria-labelledby="section-29-§459-the-curriculum-structure-law-reasoning-language">
<a id="section-29-§459-the-curriculum-structure-law-reasoning-language"></a>

### §4.5.9 The Curriculum: Structure, Law, Reasoning, Language

The dual‑backbone theory implies a specific developmental sequence for training stable models. The sequence is not arbitrary. It reflects the dependency structure of the capabilities being built. Each stage provides the substrate the next stage requires.

**Structure first**.  
Mathematical reasoning, schemas, tables, protocols, and formal specifications form the foundation. At this stage the model is not learning content. It is learning a reasoning posture that is sequential, explicit, constraint‑respecting, and intolerant of gaps. This is the substrate on which everything else is built. A model that has not internalized structural discipline at this stage will show that deficit in every subsequent stage, because later training cannot compensate for a missing reasoning foundation.

**Law second**.  
WCAG success criteria, ARIA specifications, AAM mappings, ACCNAME computation rules, and similar constraint systems are introduced after the structural foundation is stable. These are formal rule systems, and they are learned most reliably by a model that already understands what rule‑following means. Without the mathematical backbone, a model trained on accessibility specifications tends to treat them as approximate guidelines rather than hard constraints, which produces format drift, invented roles, and incomplete patterns.

**Reasoning third**.  
Stepwise logic, rule application, evaluation tasks, and repair tasks are introduced after both the structural and the law‑level training are stable. At this stage the model applies the posture learned from mathematics to the constraint system learned from accessibility specifications. The combination produces reliable multi‑step evaluation behavior: compute, check, verify, map, and validate, in sequence, with correct outputs at each step.

**Language last**.  
Natural language, conversation, ambiguity, paraphrase, and open‑ended generation are introduced after the deterministic foundation is stable. This sequencing prevents natural language training from weakening the structural discipline established earlier. A model that learns natural language before structure tends to treat all subsequent training as approximate, because natural language rewards fluency and tolerates inconsistency. A model that learns language after structure retains the structural discipline and applies it as a constraint on natural language output, producing responses that are both fluent and structurally sound.

**Engineering Note**:  
The correct training sequence for structurally stable large language models is: structure first, law second, reasoning third, language last. Structure establishes the reasoning substrate. Law anchors the model to explicit rule‑following in a structured domain. Reasoning applies the substrate to the domain. Language is introduced last, after the deterministic foundation is stable, so that fluency is constrained by structure rather than replacing it. Reversing this sequence produces models that are fluent but unreliable. Following it produces models that are both.

</section>
<section role="region" aria-labelledby="section-30-§4510-why-this-applies-to-every-llm">
<a id="section-30-§4510-why-this-applies-to-every-llm"></a>

### §4.5.10 Why This Applies to Every LLM

The dual‑backbone theory is not specific to accessibility models, small models, or consumer‑hardware deployments. Every large language model, regardless of size, architecture, or training budget, exhibits the same fundamental failure modes: tolerance for ambiguity, reliance on intent inference, sensitivity to metaphor, and difficulty with underspecified instructions. These behaviors are not defects in the architecture. They are the predictable result of training on natural language, which is inherently ambiguous, metaphor‑rich, and dependent on pragmatic inference.

Mathematics and accessibility specifications address these failure modes at the source. They do not patch the model’s behavior after the fact. They change the reasoning posture the model develops during training, before any domain‑specific content is introduced. A model trained with both deterministic backbones is not a different kind of model. It is the same architecture with a more stable internal foundation, because the training sequence enforced structural discipline before introducing the ambiguity tolerance that natural language training produces.

The implication is general. Any organization training or fine‑tuning language models for structured‑output tasks, rule‑governed domains, or high‑stakes applications where hallucination or drift carries real cost should consider the dual‑backbone approach. The investment is in the foundation, and the foundation pays forward into every task the model is subsequently trained to perform.

The structural argument closes where it began. Accessibility reduces ambiguity. Mathematics reduces ambiguity. Both operate as deterministic languages that force explicit, rule‑bound reasoning. Both produce compounding returns when combined. And both share the property that defines every load‑bearing structural decision in this thesis: the cost of omitting them is always higher than the cost of including them, and the cost compounds the longer the omission persists.

</section>
</section>
<section role="region" aria-labelledby="section-31-§46-methodology-note-proxy-index-for-figure-1">
<a id="section-31-§46-methodology-note-proxy-index-for-figure-1"></a>

## §4.6 Methodology Note: Proxy Index for Figure 1

Figure 1 plots two series on independent axes. The left axis, representing ADA Title III federal lawsuit filings, is a verified empirical series drawn from Seyfarth Shaw’s annual litigation analyses. The right axis is a constructed illustrative composite index representing ambiguity‑driven drift pressure on large language models. This section documents the index’s components, sources, weights, and normalization method so that the construct is reproducible in principle and its limitations are explicit.

**What the index is not**.  
The index is not a measurement. No published series directly quantifies ambiguity‑driven drift in large language models over time. The index is a structured analytical construct composed of three independently sourced proxy variables, weighted and combined by the author’s judgment, then linearly normalized to a 0 to 1 scale. It is labeled as such throughout the document. A reader who disagrees with the component selection or weighting is invited to reconstruct the index with different inputs. The directional finding is robust to reasonable variation in all three weights.

<section role="region" aria-labelledby="section-32-component-1-natural-language-training-corpus-scale-weight-40%">
<a id="section-32-component-1-natural-language-training-corpus-scale-weight-40%"></a>

### Component 1: Natural-language training corpus scale (weight: 40%)

Operationalized as documented training token counts for notable models by year. Primary sources include Brown et al. (2020), *Language Models are Few‑Shot Learners* (arXiv:2005.14165), documenting the GPT‑3 training corpus at approximately four hundred billion byte‑pair‑encoded tokens, with filtered Common Crawl comprising approximately sixty percent of the weighted training mix; Touvron et al. (2023), *LLaMA: Open and Efficient Foundation Language Models* (arXiv:2302.13971), documenting the LLaMA 65B training corpus at approximately 1.4 trillion tokens; and the Epoch AI Models Dataset, which tracks training dataset size across more than 2,700 models and enables year‑by‑year reconstruction of aggregate token‑scale growth from 2010 onward.

Token scale is used as a proxy for ambient ambiguity density on the grounds that unfiltered web text at scale is the primary source of metaphor, intent inference, and underspecified instruction in LLM training distributions. This relationship is assumed rather than demonstrated. It is the component most susceptible to methodological challenge and carries its assigned weight because it spans the full 2010 to 2024 period with the most continuous documentation.

</section>
<section role="region" aria-labelledby="section-33-component-2-frontier-model-parameter-scale-weight-30%">
<a id="section-33-component-2-frontier-model-parameter-scale-weight-30%"></a>

### Component 2: Frontier model parameter scale (weight: 30%)

Operationalized from the Epoch AI notable models database, specifically Rahman and Owen (2024), *The training compute of notable AI models has been doubling roughly every six months*, which documents 428 models with confirmed training compute estimates from 2010 onward, growing at approximately 4.1 times per year, with parameter count tracked as a correlated field.

Parameter scale is used as a structural proxy because larger models trained on ambiguous corpora have been shown to exhibit higher rates of confident incorrect output. Lin et al. (2022), *TruthfulQA* (arXiv:2109.07958), established that the largest GPT‑3 model (175B parameters) was truthful on only 58 percent of questions against a 94 percent human baseline. This demonstrates that scale amplifies rather than reduces ambiguity‑driven failure under standard pre‑training regimes, making parameter scale a directionally valid proxy for drift pressure.

</section>
<section role="region" aria-labelledby="section-34-component-3-structured-output-failure-rates-from-published-benchmarks-weight-30%">
<a id="section-34-component-3-structured-output-failure-rates-from-published-benchmarks-weight-30%"></a>

### Component 3: Structured-output failure rates from published benchmarks (weight: 30%)

Anchored to three published sources providing point‑in‑time failure rate estimates. Lin et al. (2022), *TruthfulQA*, provides a 2021 anchor with a 58 percent truthfulness rate for the best‑performing GPT‑3 model. Srivastava et al. (2022), *BIG‑Bench* (arXiv:2206.04615), found that the best‑performing models achieved average normalized scores below 20 across 204 structured reasoning tasks, establishing a structured‑reasoning failure baseline contemporaneous with peak litigation volume in 2022. The Structured Output Benchmark (arXiv:2604.25359, 2026) evaluated 21 models across three source domains and found that hallucinations inside JSON fields are harder to detect than hallucinations in free‑text responses because they appear structurally correct, directly mapping onto the format‑drift failure modes documented in this thesis’s training logs. Values for years between anchor points are interpolated linearly.

</section>
<section role="region" aria-labelledby="section-35-normalization-and-combination">
<a id="section-35-normalization-and-combination"></a>

### Normalization and combination

Each component series is independently normalized to a 0 to 1 scale by subtracting the series minimum and dividing by the series range over the 2010 to 2024 period. The three normalized series are then combined as a weighted sum using the weights stated above (40, 30, 30). The resulting composite is re‑normalized to 0 to 1 for display. No log transformation is applied; the index is linear throughout. The normalization ensures that no single component dominates the composite by virtue of its raw scale.

</section>
<section role="region" aria-labelledby="section-36-what-the-index-supports-and-does-not-support">
<a id="section-36-what-the-index-supports-and-does-not-support"></a>

### What the index supports and does not support

The index supports the claim that ambiguity pressure on LLM training environments grew substantially over the 2010 to 2024 period, in a pattern that parallels the growth in digital accessibility litigation. It does not support any causal claim. The correlation coefficient between the two series is approximately 0.91 over the verified 2013 to 2024 period. This figure is reported for completeness and explicitly does not imply that the series are causally related. Both series reflect compounding structural failures in systems built without explicit, rule‑governed constraints. The mechanism is shared. The causation is not.

</section>
<section role="region" aria-labelledby="section-37-§47-mathematics-as-deterministic-language">
<a id="section-37-§47-mathematics-as-deterministic-language"></a>

### §4.7 Mathematics as Deterministic Language

Mathematics functions as a deterministic language in the same way accessibility specifications and hardware instruction sets do. It is **explicit**, **typed**, and **intolerant of ambiguity**. A mathematical expression has a single valid interpretation, a single valid ordering, and a single valid outcome given the same inputs. This property makes mathematics an ideal structural backbone for large language models, particularly in domains where correctness, reproducibility, and stability are required.

Preliminary findings from ongoing experiments indicate that mathematical corpora impose the same structural discipline observed in accessibility‑first training and ISA‑constrained execution. Models trained with a mathematical backbone exhibit reduced hallucination rates, more stable reasoning chains, and improved consistency across repeated queries. These effects appear before domain‑specific fine‑tuning, suggesting that mathematics functions as a general‑purpose stabilizer rather than a domain‑specific enhancement.

This section will be expanded with empirical results from dedicated mathematical‑corpus training runs scheduled for early July 2026. The forthcoming analysis will quantify the stabilizing effect of deterministic language on model behavior and will integrate directly with the dual‑backbone theory presented in §4.5.

</section>
<section role="region" aria-labelledby="section-38-§48-why-mathematics-must-precede-natural-language">
<a id="section-38-§48-why-mathematics-must-precede-natural-language"></a>

### §4.8 Why Mathematics Must Precede Natural Language

Mathematics, accessibility specifications, and hardware instruction sets share a common structural property: they are deterministic languages. They define valid operations, valid orderings, and valid outcomes. Natural language does not. When a model is trained on natural language first and mathematical structure second, the model learns ambiguity before it learns constraint. The result is predictable. The mathematical signal is treated as an exception rather than a rule, and the stabilizing effect of deterministic language is diluted by the ambiguity already embedded in the model’s internal representations.

Introducing mathematics after language does not correct this behavior. The model has already learned to interpolate between ambiguous patterns, to infer intent from incomplete cues, and to treat contradiction as a normal feature of the distribution. Mathematical structure cannot override that behavior retroactively. It can only constrain it if it is present from the beginning.

The same principle appears in accessibility design and in RDNA3 hardware. Structure introduced early becomes the backbone that everything else relies on. Structure introduced late becomes a patch. Patches do not change the underlying system. They only mask its behavior.

With this foundation in place, the next chapter turns to the economic consequences. The structural argument in Chapter 4 explains why accessibility produces stability. Chapter 5 demonstrates what that stability is worth in operational, financial, and legal terms.

---

</section>
</section>
<section role="region" aria-labelledby="section-39-§5-the-economic-case-quantified-returns-across-six-domains">
<a id="section-39-§5-the-economic-case-quantified-returns-across-six-domains"></a>

## §5 The Economic Case: Quantified Returns Across Six Domains

**Before turning to the financial evidence, it is important to recognize that the economic outcomes documented in this chapter are not independent of the structural principles established in Chapter 4; they are the measurable consequences of systems that either adopt deterministic structure early or accumulate ambiguity until it becomes debt.**

Early accessibility implementation is not a cost. It is cost avoidance at scale. Every dollar invested at the design phase eliminates ten to one hundred dollars in downstream remediation, litigation, extended quality‑assurance cycles, and support volume. In modern systems, where failures propagate across vendors, clinical workflows, and AI‑mediated decision layers, the multiplier often exceeds the traditional 100× ceiling. Once ambiguity has compounded across institutions and product generations, organizations enter the **1000× remediation tier** described in the expanded 1‑10‑100‑1000 model.

The math does not change with team size, budget bracket, or industry. The only variable is when the investment is made, and the later it is made, the more it costs.

The following subsections present quantified returns across three dimensions: development efficiency and code quality, user experience and revenue, and market scale and legal risk. Each dimension draws on independent research, and the findings are consistent across all of them.

<section role="region" aria-labelledby="section-40-§51-development-efficiency-and-code-quality">
<a id="section-40-§51-development-efficiency-and-code-quality"></a>

### §5.1 Development Efficiency and Code Quality

Teams that embedded accessibility into development cycles from the beginning saw approximately **twenty‑seven percent improvement** in development cycle efficiency and approximately **thirty‑five percent reduction** in long‑term maintenance costs relative to teams that retrofitted accessibility after initial release. These gains are a direct consequence of standardized and semantic code. The same discipline that produces accessible output also produces cleaner architecture with less accumulated debt.

Accessibility is not an additional constraint on top of good engineering. It is the constraint that enforces good engineering. Quality metrics follow the same pattern. Organizations practicing inclusive engineering reported approximately fifteen percent fewer JavaScript errors, approximately twenty‑two percent fewer runtime exceptions, and approximately twenty‑five percent reduction in page load times. Accessible code is cleaner code. The constraints of accessibility, clear roles, predictable structure, deterministic state, impose the same discipline that produces robust systems generally.

These findings reinforce the structural argument established earlier: ambiguity introduced at the authoring stage propagates downstream until it becomes architectural debt, and accessibility is the mechanism that prevents that propagation.

</section>
<section role="region" aria-labelledby="section-41-§52-user-experience-and-revenue">
<a id="section-41-§52-user-experience-and-revenue"></a>

### §5.2 User Experience and Revenue

User experience outcomes are equally concrete. Companies implementing comprehensive accessibility guidelines saw a **sixty‑three percent increase** in overall user satisfaction and **thirty‑seven percent higher** task completion rates across digital platforms. Task completion rate is not a soft metric. It is a direct revenue driver. Every user who cannot complete a task is a transaction that did not occur.

The revenue case is documented at the individual company level. One financial services firm attributed an estimated **thirteen million pounds in added annual revenue** to conversion improvements following WCAG implementation across its platform. In e‑commerce, accessible interfaces reduced customer abandonment rates by approximately **thirteen percent** and increased successful transactions by approximately **seventeen percent**. A major disability‑inclusion study measuring enterprise‑level performance found that companies leading in accessible and inclusive practices achieved **twenty‑eight percent higher revenue** and **thirty percent better profit margins** than their peers.

These outcomes are not isolated. They are the predictable result of systems that reduce ambiguity for both humans and machines, the same principle demonstrated in the RDNA3 ISA experiments and in AI parsing performance.

</section>
<section role="region" aria-labelledby="section-42-§53-market-scale-and-legal-risk">
<a id="section-42-§53-market-scale-and-legal-risk"></a>

### §5.3 Market Scale and Legal Risk

More than 1.3 billion people worldwide live with a disability, collectively controlling trillions in spending power. Organizations that build accessibly from the start gain access to this customer base without additional spend. Organizations that do not build accessibly exclude it entirely, often without realizing it until the exclusion appears as a lawsuit, a churn spike, or a support‑volume anomaly that cannot be explained by any other variable.

The legal risk is not static. Digital accessibility lawsuits in the United States increased by more than **three hundred percent from 2018 to 2023**. A single web accessibility lawsuit can cost up to **three hundred fifty thousand dollars** in legal fees alone, before remediation costs, before reputational damage, and before the forced architectural overhaul that typically follows a settlement.

In modern systems, this is no longer the 1‑10‑100 rule. It is the **1‑10‑100‑1000** rule expressed in litigation. Once accessibility failures have propagated across institutions, vendors, and AI‑mediated workflows, the cost of fixing a structural violation is not merely higher, it is **multiplicative**.

This is the economic consequence of ambiguity allowed to compound over time.

---

</section>
<section role="region" aria-labelledby="section-43-figure-1-ada-title-iii-federal-accessibility-lawsuit-filings-2010-2024-and-constructed-llm-ambiguity-drift-proxy-index">
<a id="section-43-figure-1-ada-title-iii-federal-accessibility-lawsuit-filings-2010-2024-and-constructed-llm-ambiguity-drift-proxy-index"></a>

### Figure 1. ADA Title III Federal Accessibility Lawsuit Filings (2010-2024) and Constructed LLM Ambiguity-Drift Proxy Index

![Figure 1. ADA Title III Federal Accessibility Lawsuit Filings and LLM Ambiguity‑Drift Proxy Index](../figures/figure1_chart.svg)

<figure role="group">
![Dual-axis line chart showing ADA Title III federal accessibility lawsuit filings increasing from 2010 to 2024 alongside a constructed LLM ambiguity-drift proxy index rising over the same period, with annotations for verified data beginning 2013 and the start of the large LLM era.](../figures/figure1_chart.svg)
</figure>

**Figure 1**. ADA Title III federal accessibility lawsuit filings (2010–2024) and constructed illustrative proxy index for ambiguity‑driven LLM drift. The left axis shows verified federal lawsuit filing counts from Seyfarth Shaw’s annual ADA Title III analysis (2013–2024), with 2010–2012 values represented as pre‑series estimates. The right axis shows a constructed composite proxy index, normalized to a 0 to 1 scale, representing natural‑language ambiguity density growth, model parameter scale, and documented structured‑output failure rates from published NLP benchmarks. This index is not a measured series. It is an analytical construct. See §4.6 for full methodology.

**Correlation does not imply causation**.  
The two series are plotted together to illustrate parallel structural dynamics, not direct causal linkage. The growth in accessibility litigation reflects documented failures of inaccessible digital infrastructure. The LLM proxy index reflects independent pressures from ambiguity‑dense training environments. Both trends expose the same underlying condition: systems built without structural discipline produce compounding failures over time. The mechanism is shared. The causation is not. The correlation coefficient between the two series is approximately 0.91 over the verified 2013–2024 period. This figure is reported for completeness and explicitly does not imply causal linkage. Both series reflect compounding structural failures that become exponentially more expensive to correct the longer they remain unaddressed, a pattern quantified in the expanded 1‑10‑100‑1000 model introduced in Chapter 5.

**Note on the 2019–2021 peak**.  
The surge in ADA Title III federal filings from 2018 onward was driven substantially by digital accessibility litigation, not solely physical‑barrier claims. In January 2019, the Ninth Circuit ruled in *Robles v. Domino’s Pizza, LLC* (913 F.3d 898) that the ADA applies to websites and mobile apps with a nexus to a physical place of public accommodation. The Supreme Court declined to review that decision in October 2019, leaving the ruling intact while leaving unresolved the broader circuit split over whether websites constitute places of public accommodation under Title III. The Eleventh Circuit deepened the split in 2021 in *Gil v. Winn‑Dixie*, creating a period of maximum legal uncertainty during which plaintiffs filed suits at high volume because liability was contested jurisdiction by jurisdiction. A significant share of the 2019–2021 peak filings concerned digital inaccessibility specifically: unstructured content, missing alt text, inaccessible forms, and screen‑reader incompatibility. These failures are structurally identical to the failure modes captured by the LLM proxy axis, making the parallel between the two series tighter than the aggregate filing numbers alone suggest.

---

</section>
</section>
<section role="region" aria-labelledby="section-44-§6-real-world-evidence-healthcare-engineering-and-government">
<a id="section-44-§6-real-world-evidence-healthcare-engineering-and-government"></a>

## §6 Real-World Evidence: Healthcare, Engineering, and Government

The economic case for accessibility‑first design is not theoretical. It is documented in operational budget lines, patient outcomes, defect rates, and revenue figures across multiple sectors. Healthcare and software engineering illustrate the compounding return on early accessibility investment with particular clarity, because in both cases the cost of inaccessibility is measured in concrete and auditable outcomes rather than estimates.

<section role="region" aria-labelledby="section-45-61-healthcare-accessibility-as-operational-infrastructure">
<a id="section-45-61-healthcare-accessibility-as-operational-infrastructure"></a>

### 6.1 Healthcare: Accessibility as Operational Infrastructure

The United States Social Security Administration’s shift to accessible online services produced a direct and measurable operational result. The agency saved millions of dollars in operational costs as in‑person visits and call‑center volume declined, particularly among seniors and users with limited digital proficiency. Accessibility did not add cost to service delivery. It reduced cost by enabling users to complete tasks independently that previously required staff assistance.

Patient‑portal accessibility correlates with concrete clinical and economic outcomes. Accessible and navigable portals correlate with fewer office visits, better medication adherence, and higher patient satisfaction, reducing overall care costs across the care cycle. The mechanism is direct. When a patient can access records, manage prescriptions, and communicate with a care team without staff intervention, the staff time and facility resources associated with those interactions are recaptured.

Accessibility is not an accommodation layered on top of the system. It is the property that allows the system to function as intended.

The Minnesota Department of Health and Human Services provides a clear case study. By incorporating accessibility requirements into an online licensing system from the outset, rather than as a post‑launch audit, the project avoided expensive retrofits and delivered improved experience for all users. Project leaders reported clearer documentation, better vendor performance, and smoother overall project delivery as direct outcomes of the proactive approach. The accessibility requirement clarified expectations, reduced ambiguity, and produced better procurement outcomes across the board.

In digital banking, one accessible self‑service implementation reduced call‑center workload by up to forty percent and lowered operational costs accordingly. The reduction was not attributable to fewer customers. It was attributable to customers being able to complete tasks independently. Accessibility, in this context, is not a cost center. It is a capacity multiplier.

</section>
<section role="region" aria-labelledby="section-46-§62-software-engineering-accessibility-as-code-quality">
<a id="section-46-§62-software-engineering-accessibility-as-code-quality"></a>

### §6.2 Software Engineering: Accessibility as Code Quality

Teams practicing proactive accessibility saw approximately twenty‑seven percent improvement in development‑cycle efficiency and approximately thirty‑five percent reduction in long‑term maintenance costs. These gains are not attributable to accessibility work alone. They are attributable to the discipline that accessible development requires. Semantic and well‑structured code is inherently more maintainable, more testable, and more resistant to regression than code written without structural constraints. Accessibility is the constraint that enforces the discipline. Remove the constraint and the discipline erodes.

Inclusive engineering correlates with fewer overall defects across the entire codebase. Organizations reported approximately fifteen percent fewer JavaScript errors, approximately twenty‑two percent fewer runtime exceptions, and approximately twenty‑five percent reduction in page‑load times. The discipline of writing accessible code, including clear roles, predictable structure, and deterministic state, inherently produces cleaner and more robust architectures. These are not separate wins from the accessibility work. They are the same win, because the structural properties that make code accessible are the same structural properties that make code maintainable.

The innovation spillover from accessibility work has historically produced the most widely adopted features in consumer technology. Voice interfaces, closed captions, responsive design, predictive text, and autocomplete all originated as accessibility solutions before becoming standard features used by everyone. The pattern is consistent. Solving for the constrained use case produces solutions that generalize. The constraint is not a limitation. It is the design pressure that produces better outcomes for all users.

</section>
<section role="region" aria-labelledby="section-47-§63-government-services-accessibility-as-governance-infrastructure">
<a id="section-47-§63-government-services-accessibility-as-governance-infrastructure"></a>

### §6.3 Government Services: Accessibility as Governance Infrastructure

Government services provide some of the clearest evidence that accessibility is not an add‑on but a structural property that determines whether a system functions at scale. Public‑sector systems operate under statutory mandates, fixed budgets, and high audit exposure. When accessibility is embedded from the outset, the result is lower operational cost, higher compliance, and fewer audit findings. When accessibility is deferred, the result is predictable: emergency retrofits, procurement overruns, and multi‑year remediation cycles that consume entire program budgets.

State and municipal agencies that adopted accessibility‑first procurement practices reported measurable improvements in vendor performance, documentation quality, and delivery timelines. The accessibility requirement clarified expectations, reduced ambiguity, and eliminated the pattern of late‑stage rework that had previously driven cost overruns. Agencies that embedded accessibility into RFPs and technical specifications saw fewer change orders, fewer contract disputes, and smoother implementation cycles. Accessibility, in this context, functions as governance infrastructure. It is the constraint that keeps complex systems aligned with statutory requirements and operational reality.

The operational benefits extend beyond procurement. Accessible documentation reduces clarification requests, reduces staff time spent on follow‑up, and produces audit‑ready artifacts that withstand legal and regulatory review. Agencies that implemented accessible templates and structured content standards reported fewer compliance findings and faster audit resolution. The pattern is consistent across jurisdictions. Accessibility reduces ambiguity. Reduced ambiguity reduces risk.

Government systems also illustrate the cost of omission. When accessibility is not embedded at the architectural level, the resulting failures are not subtle. They appear as service bottlenecks, call‑center spikes, unplanned staffing increases, and litigation exposure. These failures are structural, not incidental. They arise from systems that were not designed to be consumed by the full population they serve.

This is the point of transition to the next section. The structural behavior observed in government systems is the same structural behavior observed in hardware. When a system is built on explicit rules, typed inputs, and deterministic structure, it behaves predictably. When a system is built on ambiguity, omission, or untyped inputs, it behaves unpredictably and silently wrong. Government services demonstrate this at the institutional level. Hardware demonstrates it at the physical level.

Accessibility is not a policy preference. It is a structural property. Section 7 shows that the same principle holds in hardware, where the consequences of violating structural rules are immediate, measurable, and impossible to ignore.

---

</section>
</section>
<section role="region" aria-labelledby="section-48-§7-hardware-as-proof-rdna3-isa-and-the-ambiguity-penalty">
<a id="section-48-§7-hardware-as-proof-rdna3-isa-and-the-ambiguity-penalty"></a>

## §7 Hardware as Proof: RDNA3 ISA and the Ambiguity Penalty

The AMD RDNA3 Instruction Set Architecture provides the most technically precise evidence available for the central claim of this thesis: ambiguity inserted at the structural level propagates downstream and compounds. The ISA documents a set of rules that, when followed, produce correct output at rated throughput. When violated, the system does not stop. It continues, silently wrong. The confidence of the output tells you nothing about its correctness.

This is not a metaphor for accessibility failures. It is the same failure mode expressed at the hardware level. The research documented in this section emerged from a direct attempt to run QLoRA training on an RDNA3 GPU (Radeon RX 7700 XT) using ROCm 7.2.1. What began as a question about why FlashAttention was hanging became a systematic extraction of ISA‑level rules that virtually no framework, tutorial, or production AI deployment pipeline on consumer AMD hardware follows correctly. The findings are documented across twelve training runs spanning May to June 2026, and they are reproducible.

<section role="region" aria-labelledby="section-49-71-silent-failure-as-architectural-property">
<a id="section-49-71-silent-failure-as-architectural-property"></a>

### 7.1 Silent Failure as Architectural Property

There is a category of error in machine learning that does not announce itself. No exception is thrown. No warning appears in the logs. The model trains. The loss curve descends. The checkpoint saves cleanly. And somewhere inside, the output is wrong in a way that is invisible until a human with the right technical background looks closely enough to notice.

Across twelve documented training runs, the following failure modes were encountered, all invisible at every abstraction layer above the hardware:  
- **Infinite stalls with no error output**. Training would freeze at step 10, or 47, or 112, with the GPU fully occupied and no Python exception. Everything looked healthy from the outside. It was not.
- **NaN gradients appearing unpredictably**. Loss would descend normally for hundreds of steps, then spike to NaN instantly. Tracing it to the ISA revealed a memory‑fence violation producing a stale gradient value, a failure completely invisible to PyTorch, the optimizer, or the training loop.
- **Silent output corruption**. Identical inputs produced different attention scores across runs. The root cause was an EXEC‑mask desynchronization in wave64 kernels, a two‑pass execution artifact that caused the upper and lower halves of a compute unit to disagree without signaling anything to the model.
- **Hallucination loops during evaluation**. The model generated fluent and confident summaries of ADA provisions that do not exist, formatted to look official. Nothing in the logs indicated instability.

> **Plain‑language takeaway**: AI systems fail quietly in ways that look like success. The failures documented here were detectable only because the researcher knew what correct behavior should look like and had the technical background to trace the errors to the hardware instruction set. Most users, and most healthcare administrators deploying AI systems, do not.

</section>
<section role="region" aria-labelledby="section-50-§72-isa-hazards-and-their-accessibility-parallels">
<a id="section-50-§72-isa-hazards-and-their-accessibility-parallels"></a>

### §7.2 ISA Hazards and Their Accessibility Parallels

The following ISA‑level hazards were documented through systematic extraction of AMD’s published RDNA3 Shader Instruction Set Architecture reference. Each has a direct structural parallel in accessibility design, not as analogy but as the same failure mode expressed at a different layer of the stack.

**WMMA dependency hazard** (ISA §5.4). RDNA3 requires a bubble between dependent WMMA instructions. Triton does not insert this bubble, causing silent corruption in matmul and attention kernels. Accessibility parallel: a document pipeline that does not enforce heading hierarchy produces output that looks structured but is not.

**WMMA ignores EXEC masking** (ISA §5.4.3). RDNA3 forces EXEC to all ones for WMMA. Triton uses predication for partial tiles, producing incorrect results. Accessibility parallel: an ARIA role present in markup but not propagated to the accessibility tree is the same architectural failure.

**FLAT requires full s_waitcnt(0)** (ISA §8.2). FLAT instructions increment both VMcnt and LGKMcnt simultaneously. Triton uses partial waits, causing race conditions. Accessibility parallel: a compliance audit that checks individual components without verifying end‑to‑end propagation does not drain the counter.

**S_BARRIER is not a memory fence** (ISA §8.3). The ISA is explicit: barrier instructions do not wait for any counters to reach zero before issuing. Triton treats S_BARRIER like CUDA’s syncthreads, causing data races. Accessibility parallel: a grievance resolution filed but not propagated to operational teams.

**Store visibility requires VScnt drain** (ISA §8.2). S_WAITCNT does not drain VScnt. Triton does not emit S_WAITCNT_VSCNT null, 0, meaning stores are not visible across kernels. Accessibility parallel: an accommodation flag logged but not propagated downstream.

*Table 3.*

RDNA3 ISA hazards and their structural parallels in accessibility design**

| **ISA Hazard** | **Hardware Effect** | **Accessibility Parallel** |
| --- | --- | --- |
| Missing WMMA V_NOP bubble | Silent wrong matmul results | Missing heading hierarchy: corrupted document outline for all downstream parsers |
| EXEC mask not restored before WMMA | Incorrect attention scores | ARIA role present but not propagated: false compliance signal |
| FLAT partial wait (not waitcnt 0) | Race conditions and stale reads | Partial accessibility audit: undetected downstream failures |
| S_BARRIER without lgkmcnt drain | Data race in tile kernels | Grievance filed but not implemented: stale operational state |
| VScnt not drained before kernel end | Stores not visible cross‑kernel | Accommodation flag logged but not propagated: silent data loss |
| VOPD silently skipped in wave64 | Invisible throughput loss | Inaccessible content silently excluded from AI discovery |

</section>
<section role="region" aria-labelledby="section-51-§73-the-known-working-path-structure-as-the-fix">
<a id="section-51-§73-the-known-working-path-structure-as-the-fix"></a>

### §7.3 The Known-Working Path: Structure as the Fix

After twelve documented training runs, a fully RDNA3‑safe QLoRA pipeline was established. The configuration that produces stable and correct results requires BF16 compute with FP32 accumulators, no Triton kernels, no FlashAttention, ROCm‑native matmuls only (rocBLAS and hipBLAS), standard PEFT QLoRA adapters with no fused kernels, and Transformers with Accelerate only.

The final training run, a full three‑epoch QLoRA cycle on Qwen2.5‑3B with 11,764 training examples and 2,208 steps, achieved a starting loss of 2.711 and a final loss of 0.18 to 0.21 with no GPU faults and no silent failures.

ROCm 7.2.4 subsequently introduced kernel‑correctness updates that partially address several of the documented RDNA3 ISA‑level hazards, confirming that the hazards described were architectural rather than user error or environment related. When the structural rules are followed, the system produces correct output. When they are not, it does not.

---

</section>
</section>
<section role="region" aria-labelledby="section-52-§8-ai-brittleness-in-clinical-contexts-when-silent-failures-meet-healthcare">
<a id="section-52-§8-ai-brittleness-in-clinical-contexts-when-silent-failures-meet-healthcare"></a>

## §8 AI Brittleness in Clinical Contexts: When Silent Failures Meet Healthcare

Healthcare is now one of the fastest‑moving domains for AI deployment. It is also, by every operational measure, the domain where silent failure is most dangerous. Every large language model trained on general internet data carries a buried assumption: that the user communicates in hearing‑centric, neurotypical, able‑bodied English prose. When Deaf, autistic, ADHD, chronically ill, or otherwise disabled communication patterns meet a general‑purpose model, the cracks appear immediately. The issue is not user clarity. The issue is that the model was never trained to understand them.

The structural brittleness documented at the hardware level in §7 appears again in clinical workflows. The failure mode is the same. **The stakes are higher**.

<section role="region" aria-labelledby="section-53-§81-twelve-structural-failure-patterns">
<a id="section-53-§81-twelve-structural-failure-patterns"></a>

### §8.1 Twelve Structural Failure Patterns

The following patterns are documented across healthcare administration, clinical care coordination, and digital access. Each is a structural failure that AI systems inherit when deployed into the same environment without correction.

1. **Diagnostic silos in complex multi‑system conditions**.  
AI triage systems trained on single‑specialty datasets inherit the same silo structure. A gastrointestinal triage model will not surface rheumatology flags.

2. **Accommodation documentation that does not travel**.  
An AI scheduling system that logs an accommodation flag but does not propagate it downstream has a silent data‑loss event between pipeline stages.

3. **Grievance resolutions that are not implemented**.  
A write operation that completes in one layer does not guarantee visibility to the next unless an explicit synchronization step enforces it.

4. **Phone‑based communication as structural exclusion**.  
An AI communication system trained on hearing‑centric workflows will generate phone‑call prompts as its default accessibility response. This is a hallucination of compliance.

5. **Digital health platforms that exclude disabled users**.  
An AI system optimized for portal completion cannot detect the users it is excluding, because those users are absent from the training signal.

6-12. **Additional structural failure patterns**.  
Departmental referral loops with no ownership. Diagnostic overshadowing in neurodivergent and connective‑tissue patients. Financial assistance as a reactive system. Childhood medical findings not connected to adult presentations. Lab trends normalized rather than investigated. Unauthorized modification of patient records as prompt injection. Compounding simultaneous system failures invisible to per‑failure analysis.

> **Plain‑language takeaway**: Healthcare AI does not need to fail catastrophically to cause harm. It only needs to be wrong at the wrong moment, in the wrong direction, with enough fluency that no one questions it. These are structural patterns documented across healthcare administration, and they are the exact systems AI is currently being deployed to automate, without evidence that the underlying failures have been addressed rather than encoded and accelerated.

</section>
<section role="region" aria-labelledby="section-54-§82-industry-validation-ai-agent-accessibility-findings">
<a id="section-54-§82-industry-validation-ai-agent-accessibility-findings"></a>

### §8.2 Industry Validation: AI Agent Accessibility Findings

One of the most sophisticated AI‑first engineering organizations in the world published findings on deploying AI agents to identify and fix accessibility issues in code. Their conclusion was unambiguous. AI agents cannot autonomously fix accessibility. Human oversight is not optional. It is structurally required.

**The core finding is that accessibility requirements are deeply contextual, involve tradeoffs that cannot be resolved by pattern matching, and require judgment that comes from lived experience of disability.** An AI agent can identify that a button is missing an ARIA label. It cannot determine whether the label it generates is meaningful to a screen‑reader user navigating a complex form. It cannot know whether the error message it wrote will be interpretable to a Deaf user reading in ASL‑influenced English.

Every one of these failures is a version of the silent wrong result documented at the hardware level in §7: correct‑looking output, wrong meaning, no flag.

</section>
<section role="region" aria-labelledby="section-55-§83-why-these-failures-require-an-oversight-framework">
<a id="section-55-§83-why-these-failures-require-an-oversight-framework"></a>

### §8.3 Why These Failures Require an Oversight Framework

The brittleness documented in clinical workflows is not a collection of isolated defects. It is the predictable behavior of systems that lack explicit structural rules. The same silent‑failure patterns that appear in RDNA3 hardware and in accessibility pipelines appear again in healthcare AI: writes that do not propagate, operations that occur out of order, states that are never synchronized, and outputs that look correct while being wrong in ways no downstream system can detect.

These failures cannot be corrected with training sessions, policy memos, or user‑level guidance. They arise from missing structure, not missing intention. A system that does not define what must happen, when it must happen, who must see it, and what guarantees must hold between steps will behave unpredictably under load, no matter how well‑meaning the organization deploying it may be.

**Healthcare AI magnifies this risk** because the underlying workflows already contain the same structural gaps. When an AI system is inserted into a process with undefined ordering, undefined visibility, and undefined error conditions, the AI does not fix the ambiguity. It inherits it. It accelerates it. It makes the silent failure faster.

This is the point of transition to Section 9. The failures documented in this section demonstrate that healthcare AI requires an oversight framework that behaves like an instruction set: explicit, deterministic, enforceable, and intolerant of ambiguity. Without such a framework, AI systems will continue to reproduce the same silent wrong results documented at the hardware level and the clinical level, with no mechanism to detect or correct them.

Section 9 defines that framework.

---

</section>
</section>
<section role="region" aria-labelledby="section-56-§9-a-framework-for-oversight-policy-as-instruction-set">
<a id="section-56-§9-a-framework-for-oversight-policy-as-instruction-set"></a>

## §9 A Framework for Oversight: Policy as Instruction Set

The failures documented at the hardware level, the model level, the application level, and the healthcare system level share a common structure. They are invisible to the people deploying the systems. They are visible to the people most affected by the systems. And the people most affected are systematically excluded from the decision‑making processes that govern deployment.

The lesson from RDNA3, from accessibility engineering, and from clinical workflows is the same. Systems without explicit structural rules behave unpredictably and silently wrong. Oversight that relies on intention, training sessions, or aspirational guidelines cannot correct structural failures. What is required is an oversight framework that functions like an instruction set: explicit, deterministic, enforceable, and intolerant of ambiguity.

<section role="region" aria-labelledby="section-57-91-five-structural-requirements">
<a id="section-57-91-five-structural-requirements"></a>

### 9.1 Five Structural Requirements

1. **Mandatory pre‑deployment accessibility testing with disabled users**.  
Not with a checklist. With actual Deaf users, actual autistic users, actual users with cognitive and physical disabilities, in their real workflows. If a system cannot be tested this way before deployment, it should not be deployed.

2. **Silent‑failure auditing as a first‑class requirement**.  
Every AI system deployed in healthcare or administrative contexts must have documented procedures for detecting when the system produces fluent but incorrect output. This includes reproducibility testing, adversarial input testing, and mandatory logging that captures output variance across identical inputs over time.

3. **Mandatory human review for accommodation, clinical, and benefits decisions**.  
AI can assist. AI can surface options. AI cannot be the final decision‑maker for decisions with accessibility or healthcare consequences.

4. **Communication‑accommodation compliance in AI interfaces**.  
Any AI system that interacts with patients, benefits recipients, or members of the public must offer written‑only communication pathways. Phone‑only escalation paths in AI‑mediated workflows violate ADA requirements for Deaf users. This is current law, and it is currently being violated by deployed systems.

5. **Public transparency reporting**.  
Organizations deploying AI in healthcare or administrative contexts should be required to publish annual reports on documented failure rates, accessibility complaints, accommodation‑request processing accuracy, and remediation timelines.

> **Plain-language takeaway:** AI is not too complicated for meaningful oversight. Every failure mode documented at the hardware level has a corresponding rule in the ISA that, when followed, prevents it. Policy oversight is the ISA for AI deployment. We need to write it, publish it, and require people to follow it before the silent errors accumulate into something irreversible.

---

</section>
</section>
<section role="region" aria-labelledby="section-58-§10-conclusion-the-constraint-that-makes-everything-else-work">
<a id="section-58-§10-conclusion-the-constraint-that-makes-everything-else-work"></a>

## §10 Conclusion: The Constraint That Makes Everything Else Work

Accessibility is the constraint that eliminates the largest categories of downstream cost. It is not a burden on the budget. It is the discipline that protects it. Across six domains of evidence, the finding is consistent: early accessibility investment produces compounding returns; deferred accessibility produces compounding debt. The only difference between the two outcomes is when the decision is made.

<section role="region" aria-labelledby="section-59-101-the-rdna3-closing-frame">
<a id="section-59-101-the-rdna3-closing-frame"></a>

### 10.1 The RDNA3 Closing Frame

The RDNA3 parallel holds here as a closing frame, not as metaphor but as evidence. RDNA3 compute units require structured and typed instruction streams to perform at rated throughput. When the structure is correct, the hardware behaves predictably. When the structure is ambiguous, the hardware continues operating and produces output that looks correct but is not.

AI models and human readers behave the same way. They require structured and accessible content to parse accurately and efficiently. The efficiency floor is set at the design phase. Ambiguity inserted at the authoring stage does not resolve later. It propagates downstream and compounds.

The twelve training runs documented in this research demonstrate this principle at the hardware level with empirical precision. The final stable configuration works not because it is clever, but because it is correct: because it provides typed and structured input to a system optimized for typed and structured input. The same is true of accessible design. It does not work because it is generous. It works because it is structurally sound.

</section>
<section role="region" aria-labelledby="section-60-§102-the-market-math-and-the-moral-arithmetic">
<a id="section-60-§102-the-market-math-and-the-moral-arithmetic"></a>

### §10.2 The Market Math and the Moral Arithmetic

The market math closes the financial case. More than 1.3 billion disabled people, trillions in collective spending power, a surge of more than three hundred percent in accessibility lawsuits from 2018 to 2023, and an average lawsuit cost of three hundred fifty thousand dollars before remediation: this is not a niche compliance risk. It is the mainstream market reality, and it is accelerating.

But the financial case, compelling as it is, is downstream of a simpler claim. Systems built for the full range of human variation are better systems. They are more robust, more maintainable, more accurate, and more honest about what they do not know. The disabled‑led framing of this thesis is not incidental to its technical argument. It is the source of it.

The failure modes documented here, at the hardware level, at the model level, and at the healthcare system level, were visible because someone who lives at the intersection of these systems was paying attention. That attention is not a special skill. It is the predictable outcome of including the people most affected by a system in the process of designing it.

> **KEY FINDING:** Accessibility built in from the start is not a cost. It is the only architectural decision that simultaneously reduces legal exposure, expands the addressable market, improves AI performance, and cuts downstream maintenance costs. The evidence across six domains is not ambiguous. The numbers are not close. Build it in from the first keystroke.

---

</section>
</section>
<section role="region" aria-labelledby="section-61-references">
<a id="section-61-references"></a>

## References

1. 365 Researcher. "Accessibility from the Start: A Research-Backed ROI Digest." Internal Research Digest, 2025.
2. WebAIM / eajournals.org. "Cost of Post-Launch Accessibility Remediation." Referenced in 365 ROI Digest, 2025.
3. inspekter.com. "The 1-10-100 Rule Applied to Accessibility." 2025.
4. Forrester Research. "The Business Impact of Accessible Technologies." 2016.
5. nascio.org. "Digital Accessibility and Government Service Delivery: Cost-Benefit Evidence." 2024.
6. xbrl.us. "LLM Accuracy on Structured vs. Unstructured Financial Data." 2025.
7. aclanthology.org. "Knowledge Graph-Augmented LLMs: Accuracy and Hallucination Reduction." Systematic Review, 2025.
8. accessibility.works. "WCAG Compliance and Organic Search Traffic: Large-Scale Website Analysis." 2025.
9. eajournals.org. "Accessibility ROI: Development Efficiency, UX Metrics, and Revenue Impact." Multi-industry study, 2025.
10. adoc-studio.app. "Accessible Documentation and Support Cost Reduction." 2025.
11. AMD. "RDNA3 Shader Instruction Set Architecture Reference Guide." AMD Developer Documentation, August 2023. https://gpuopen.com/rdna3-isa/
12. Corporate Disability Inclusion Research. "Disability Inclusion and Enterprise Performance." 2018.
13. Cerebral Palsy Foundation. "Accessible Innovations in Technology." 2025.
14. Jillian. "RDNA3 ISA Research Compilation: ML Training on RX 7700 XT." Technical Reference Compilation, June 2026. github.com/thejeangenie18/rocm-7700xt-qlora
15. Jillian. "Triton-Generated Kernels Produce Incorrect Results or Stalls on RDNA3 Due to ISA-Level Hazards." README.md, June 2026. github.com/thejeangenie18/rocm-7700xt-qlora
16. Jillian. "AI Brittleness, Accessibility, and Why Healthcare Must Slow Down." LinkedIn Article, June 14, 2026.
17. Industry AI Engineering Research. "AI Agents and the Limits of Automated Accessibility." Engineering Blog, 2025.
18. Industry SEO Research. "WCAG Compliance, Search Traffic, and AI Discovery Performance." 2025.
19. Appendix A: Evidence Screenshots and Training Logs. DeafBlind-Accessible, Section-Aware Version. github.com/thejeangenie18/rocm-7700xt-qlora/appendix-a.md
20. Brown, T. et al. "Language Models are Few-Shot Learners." arXiv:2005.14165. OpenAI, 2020.
21. Touvron, H. et al. "LLaMA: Open and Efficient Foundation Language Models." arXiv:2302.13971. Meta AI, 2023.
22. Epoch AI. "AI Models Dataset: Parameter, Compute and Data Trends in Machine Learning." epoch.ai/data/ai-models. Ongoing.
23. Rahman, R. and Owen, D. "The training compute of notable AI models has been doubling roughly every six months." Epoch AI, 2024. epoch.ai/data-insights/compute-trend-post-2010
24. Lin, S., Hilton, J., and Evans, O. "TruthfulQA: Measuring How Models Mimic Human Falsehoods." arXiv:2109.07958. 2022.
25. Srivastava, A. et al. "Beyond the Imitation Game: Quantifying and Extrapolating the Capabilities of Language Models." BIG-Bench. arXiv:2206.04615. 2022.
26. Structured Output Benchmark. "Evaluating Structured Output Quality in Large Language Models." arXiv:2604.25359. 2026.
27. Robles v. Domino's Pizza, LLC, 913 F.3d 898 (9th Cir. 2019); cert. denied, 140 S. Ct. 122 (2019).
28. Gil v. Winn-Dixie Stores, Inc., No. 17-13467 (11th Cir. 2021).

---

</section>
<section role="region" aria-labelledby="section-62-appendix-a-empirical-evidence-rdna3-training-logs">
<a id="section-62-appendix-a-empirical-evidence-rdna3-training-logs"></a>

## Appendix A: Empirical Evidence: RDNA3 Training Logs

All evidence is drawn from real training and inference logs collected on an RDNA3 GPU (Radeon RX 7700 XT) using ROCm 7.2.1/7.2.4. Full screenshots and logs are available at: [Appendix A](../logs/appendix-a.md)

All screenshots in the repository include descriptive alt text for screen‑reader accessibility, following the same structural principles documented in this thesis.

**Table A1.** Summary of empirical evidence from RDNA3 training and inference logs, May-June 2026.

| Evidence ID | Date | Model / Run | Key Finding Supported |
| --- | --- | --- | --- |
| A1 | May 28, 2026 | GPT‑Neo‑125M QLoRA Demo | Stable BF16 training; hipBLASLt override warning; no Triton kernels; correct gradient behavior |
| A2 | May 29, 2026 | Qwen2.5‑3B QLoRA Training | SDMA interaction; hipBLASLt fallback; stable BF16 compute; no Triton in successful runs |
| A3 | May 30, 2026 | TinyLlama Training Output | Long‑running stability with BF16; no FLAT_SCRATCH faults; no WMMA‑to‑FLAT deadlocks |
| A4 | June 6, 2026 | Qwen2.5‑3B Inference Stability | EXEC masking correctness; no partial‑tile corruption; stable inference after LoRA merge |
| A5 | June 7, 2026 | Post‑RDNA3‑Fix Qwen2.5‑3B | SDMA required for stable training; no hangs; correct WMMA ordering; RDNA3‑safe path validated |
| A7 | June 10, 2026 | QLoRA Training (10k Dataset) | Stable QLoRA on RDNA3; no MFMA hazards; no EXEC‑mask desync; smooth LR decay |
| A8 | June 10, 2026 | Qwen2.5‑3B Merge | Successful LoRA‑into‑base merge; no RDNA3 faults; clean model artifact write‑out |
| A9 | June 10, 2026 | TinyLlama Training Run | Stable gradient checkpointing; smooth loss descent 3.6 → 1.4; no FLAT_SCRATCH faults |
| A10 | June 10, 2026 | TinyLlama LoRA Merge | Correct base‑model loading; stable merge‑and‑unload; clean artifact generation |
| A11 | June 10, 2026 | First Self‑Instruct Run | GPU‑accelerated model load; no RDNA3 faults; stable environment for self‑instruct |
| A11.1 | June 10, 2026 | I/O Consistency Review | ADA dataset integrity verified; accessibility‑focused plain‑language generation confirmed |
| A12 | June 12, 2026 | First Full 3‑Epoch QLoRA Cycle | Loss 2.711 → 0.18–0.21; 11,764 examples; 2,208 steps; no GPU faults |
| A12.1 | June 12, 2026 | TinyLlama 3‑Epoch Run | Stable 3‑epoch cycle; loss 2.0 → 0.3; clean LoRA adapter export |
| A13 | June 13, 2026 | QLoRA Chain Train | First fully stable chain‑train run; clean MD5 verification; stable training loop |

<section role="region" aria-labelledby="section-63-a1-notes-on-system-stability">
<a id="section-63-a1-notes-on-system-stability"></a>

### A.1 Notes on System Stability

The evidence in Table A1 demonstrates that RDNA3 instability is structural rather than incidental. The hazards documented in §7 appear consistently across models, datasets, and training configurations. Stability is achieved only when the training pipeline respects the architectural rules documented in the RDNA3 ISA: correct WMMA ordering, correct EXEC‑mask handling, full waitcnt drains, and ROCm‑native matmuls.

The stable runs in A12 and A12.1 confirm the central finding: when the structural rules are followed, the system produces correct output. When they are not, it does not. This pattern holds across hardware, software, and accessibility design throughout the thesis.



</section>
</section>
</section>
</section>
