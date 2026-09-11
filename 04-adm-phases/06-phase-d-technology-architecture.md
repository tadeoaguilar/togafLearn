# Phase D: Technology Architecture

## Objective

Develop the target Technology Architecture — the logical software and hardware capabilities (platforms,
infrastructure, networks, middleware, standards) required to support the Business, Data, and Application
Architectures — and analyze the gap versus baseline.

## Key Activities

1. **Develop Baseline Technology Architecture** — current infrastructure, platforms, and standards.
2. **Develop Target Technology Architecture** — the platforms/infrastructure needed to realize the
   Application Architecture's components.
3. **Perform Gap Analysis**.
4. Consider **technology standards, interoperability requirements**, and, importantly, use of the
   **Enterprise Continuum** (Unit 11) and **Architecture Repository** (Unit 12) to identify reusable
   Foundation/Common Systems architectures rather than designing from scratch.

## Typical Technology Architecture Artifacts

- **Technology Portfolio catalog** — inventory of technology products/platforms/standards.
- **Platform Decomposition diagram** — shows the logical technology components (compute, storage,
  network, middleware) supporting the Application Architecture.
- **Environments and Locations diagram** — where technology components physically/logically run.
- **Processing/Networked Computing/Hardware diagrams** — as needed for the level of detail required.

## Inputs / Outputs

- **Inputs**: target Application Architecture, existing technology inventory, technology standards.
- **Outputs**: Technology Architecture (catalogs/diagrams above), Technology Architecture Gap Analysis
  Results, updated Requirements and Roadmap.

## Cornerstone CAT Walkthrough

**Baseline**: DBS runs on an aging on-premises server in the main branch's server room; the Field Service
Mobile App backend is a small AWS deployment set up independently by its vendor; VisionLink and SIS2 are
entirely Caterpillar-hosted, accessed over the public internet; branch locations have inconsistent
internet bandwidth (relevant for field technicians in rural service areas).

**Target Technology Architecture decisions**:
- The new **Integration Hub / API Gateway** (defined logically in Phase C) will be hosted in the cloud
  (extending the existing AWS footprint from the mobile app) rather than on-premises, both for elastic
  scaling around telematics data volume and to simplify secure connectivity to Caterpillar's cloud-hosted
  VisionLink APIs.
- **Edge/offline capability**: because rural service areas have unreliable connectivity, the Field Service
  Mobile App's technology architecture must support **offline-first operation with sync-on-reconnect** —
  a Technology Architecture requirement directly derived from a business constraint (technician
  productivity in the field) identified back in Phase B/A.
- **Standards**: adopt REST/JSON and OAuth2 as the standard for all new integrations through the hub
  (replacing ad hoc batch file exchange), formalized as a technology standard in the Architecture Repository.
- **Security architecture**: since VisionLink data is OEM-governed, the target architecture requires a
  dedicated API gateway layer enforcing authentication/authorization and data classification tagging
  (linking back to the data governance concern raised in the Data Architecture).

**Platform Decomposition diagram** would show: Field Service Mobile App (edge/offline-capable client) →
API Gateway (cloud) → Integration Hub (cloud, orchestration/business logic) → DBS (on-prem, system of
record, accessed via a new API adapter) + VisionLink API (external) + SIS2 (external).

## Key Terms to Memorize

- **Technology Architecture** — logical software/hardware capabilities: platforms, infrastructure,
  networks, middleware, standards.
- **Platform Decomposition diagram** — shows logical technology components supporting the application landscape.
- Phase D should actively check the **Enterprise Continuum**/**Architecture Repository** for reusable
  Foundation or Common Systems Architectures before designing new technology components from scratch.

## Practice Questions

**1. Phase D's Technology Architecture is primarily concerned with:**
A. Business process redesign
B. Logical software/hardware capabilities — platforms, infrastructure, networks, middleware, and standards
C. Data entity modeling
D. Stakeholder concern identification
<details><summary>Answer</summary>
**B**. This is the definition of Technology Architecture; process redesign is Phase B, data modeling is
Phase C (Data).
</details>

**2. Why should Phase D consult the Enterprise Continuum / Architecture Repository before designing new
technology components?**
A. It is optional and rarely useful
B. To identify reusable Foundation or Common Systems Architectures instead of designing everything from scratch
C. Because Phase D cannot use any external cloud services
D. Because the Continuum only applies to Phase B
<details><summary>Answer</summary>
**B**. The Enterprise Continuum exists precisely to promote reuse of more generic architectures before
building bespoke ones — a Phase D best practice.
</details>

**3. At Cornerstone CAT, the requirement for the Field Service Mobile App to work "offline-first" with
sync-on-reconnect originates from:**
A. A pure technology preference with no business driver
B. A business constraint (field technician productivity in low-connectivity rural areas) translated into a Technology Architecture requirement
C. Caterpillar's SIS2 licensing terms
D. Phase G governance policy
<details><summary>Answer</summary>
**B**. This illustrates how a business-level constraint (Phase A/B) flows through Requirements Management
into a concrete Phase D technology decision.
</details>

**4. Which artifact would show the API Gateway, Integration Hub, DBS, and external OEM systems as logical
technology components and their relationships?**
A. Business Footprint diagram
B. Platform Decomposition diagram
C. Data Entity/Business Function matrix
D. Architecture Vision document
<details><summary>Answer</summary>
**B**. The Platform Decomposition diagram is exactly the Technology Architecture artifact for this purpose.
</details>

**5. Adopting REST/JSON and OAuth2 as the standard for all new integrations is an example of:**
A. A Data Architecture entity
B. A Technology Architecture standard, documented for reuse via the Architecture Repository
C. A Business Architecture value stream
D. A Phase A stakeholder concern
<details><summary>Answer</summary>
**B**. Technology standards are a core Technology Architecture output, captured for future reuse.
</details>
