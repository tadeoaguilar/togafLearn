# 11. Enterprise Continuum

## What It Is

The **Enterprise Continuum** is a conceptual model/tool for classifying architecture and solution assets
(both inside and outside the organization) along a spectrum from generic, reusable foundations to
specific, organization-tailored solutions. It helps an architect answer: "Does something like this already
exist that I can reuse, rather than building from scratch?" — directly supporting the reuse guidance given
in Phase D (Unit 4).

## The Four Classifications (memorize the order — general → specific)

```mermaid
flowchart LR
    F[Foundation Architectures] --> CS[Common Systems Architectures]
    CS --> IA[Industry Architectures]
    IA --> OA[Organization-Specific Architectures]
```

1. **Foundation Architectures** — the most generic, reusable building blocks and models, applicable across
   virtually any organization (e.g., generic TOGAF-provided reference models like the Technical Reference
   Model).
2. **Common Systems Architectures** — architectures for capabilities common across many organizations,
   regardless of industry (e.g., a generic "integration platform" or "identity management" architecture).
3. **Industry Architectures** — architectures reflecting the specific needs/standards of a particular
   industry (e.g., heavy-equipment-dealer-specific service/parts data standards, or Caterpillar's own OEM
   dealer architecture guidance).
4. **Organization-Specific Architectures** — the most specific, tailored to one organization's exact
   context (e.g., Cornerstone CAT's own "Connected Predictive Service" target architecture).

This same spectrum applies to **solutions** too (the Enterprise Continuum has a parallel Solutions
Continuum, mirroring the architecture spectrum from generic reusable solution building blocks to
organization-specific deployed solutions).

## Why It Matters

The Enterprise Continuum encourages architects to look **left** (toward more generic, already-existing
architectures) before designing something from scratch on the **right** (fully custom). This is the
conceptual backbone behind the Phase D guidance ("check the Architecture Repository for reusable Common
Systems Architectures before designing bespoke technology").

## Cornerstone CAT Walkthrough

- **Foundation Architecture used**: a generic reference model for "API Gateway pattern" — not specific to
  dealerships or even to Caterpillar, just a widely reusable architectural pattern the team adopts rather
  than inventing their own gateway design.
- **Common Systems Architecture used**: the chosen iPaaS vendor's generic "field service integration"
  reference architecture — common across many industries that dispatch field technicians, not unique to
  heavy equipment.
- **Industry Architecture referenced**: Caterpillar's own published architecture guidance for dealer
  systems integrating with VisionLink/SIS2 — specific to the heavy-equipment-dealer industry (and in this
  case, literally mandated by the OEM relationship), positioned between generic Common Systems Architectures
  and Cornerstone CAT's own fully custom design.
- **Organization-Specific Architecture produced**: the final "Connected Predictive Service" target
  architecture — Cornerstone CAT's own tailored combination of all of the above, customized to its specific
  business units, stakeholders, and systems landscape.

The exam-relevant insight: Cornerstone CAT didn't design "Connected Predictive Service" from a blank page —
it moved along the continuum, starting from generic/reusable foundations and industry guidance, and only
added organization-specific customization where genuinely needed. This is the Enterprise Continuum's whole
purpose in practice.

## Key Terms to Memorize

- **Enterprise Continuum** — a model for classifying architecture/solution assets from generic to specific, to promote reuse.
- **Order (general → specific)**: Foundation → Common Systems → Industry → Organization-Specific.
- **Solutions Continuum** — the parallel classification applied to solution assets (SBBs and deployed products), mirroring the architecture spectrum.

## Practice Questions

**1. What is the correct order of the Enterprise Continuum's classifications, from most generic to most specific?**
A. Organization-Specific → Industry → Common Systems → Foundation
B. Foundation → Common Systems → Industry → Organization-Specific
C. Industry → Foundation → Organization-Specific → Common Systems
D. Common Systems → Foundation → Industry → Organization-Specific
<details><summary>Answer</summary>
**B**. This general-to-specific order is a direct memorization point.
</details>

**2. The primary purpose of the Enterprise Continuum is to:**
A. Enforce a single mandatory architecture for all organizations
B. Classify architecture and solution assets to promote reuse of generic, already-existing architectures before designing bespoke ones
C. Replace the ADM entirely
D. Track project budgets
<details><summary>Answer</summary>
**B**. Reuse-promotion via classification is the Enterprise Continuum's core purpose.
</details>

**3. At Cornerstone CAT, Caterpillar's published dealer-systems architecture guidance is best classified as:**
A. A Foundation Architecture
B. A Common Systems Architecture
C. An Industry Architecture
D. An Organization-Specific Architecture
<details><summary>Answer</summary>
**C**. It reflects standards specific to the heavy-equipment-dealer industry, more specific than a generic
Common Systems Architecture but less specific than Cornerstone CAT's own tailored design.
</details>

**4. What is the "Solutions Continuum"?**
A. An unrelated TOGAF concept with no connection to the Enterprise Continuum
B. The parallel classification of solution assets (from generic reusable SBBs to specific deployed products), mirroring the architecture spectrum
C. A synonym for the Architecture Repository
D. A synonym for the ADM
<details><summary>Answer</summary>
**B**. The Solutions Continuum mirrors the architecture classification but applies to solution
(implementation) assets.
</details>

**5. Why does Cornerstone CAT adopt a generic "API Gateway pattern" rather than inventing its own gateway
design from scratch?**
A. Because TOGAF forbids custom technology
B. Because the Enterprise Continuum encourages reuse of generic, already-existing Foundation Architectures before building bespoke ones
C. Because Caterpillar mandates this specific pattern
D. Because Phase D has no bearing on technology patterns
<details><summary>Answer</summary>
**B**. This is a direct, practical application of the Enterprise Continuum's reuse principle.
</details>
