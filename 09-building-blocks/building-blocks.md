# 9. Building Blocks

## Definition

A **Building Block** is a package of functionality defined to meet business needs, with specified
interfaces, that can be combined with other building blocks to deliver architectures and solutions.
Building blocks are the reusable "Lego pieces" of TOGAF architecture.

## Architecture Building Blocks (ABBs) vs. Solution Building Blocks (SBBs) — THE Key Distinction

| | Architecture Building Block (ABB) | Solution Building Block (SBB) |
|---|---|---|
| Nature | Logical, **technology-agnostic** capability | Physical, **specific product/technology** implementation |
| Defined in | Phases B, C, D (target architecture design) | Phase E onward (Opportunities & Solutions, once sourcing is decided) |
| Example | "Fault Alert Processing capability" | "The specific iPaaS vendor's connector module implementing fault alert processing" |
| Answers | "What capability is needed?" | "What specific product/component provides it?" |

**Memory aid**: ABB = the *requirement/spec* for a piece of capability. SBB = the *actual product* that
fulfills that spec. One ABB can, in principle, be realized by different candidate SBBs — which is exactly
what the build-vs-buy evaluation in Phase E is comparing.

## Building Block Characteristics

TOGAF describes building blocks (both ABBs and SBBs) as having:
- A **defined boundary** and **specified interfaces**.
- The ability to be **combined with other building blocks** to deliver a broader architecture/solution.
- Ideally, **reusability** across multiple architectures.
- Documented in the **Architecture Repository** as reusable assets once mature (linking to Units 11–12,
  the Enterprise Continuum and Architecture Repository).

## Cornerstone CAT Walkthrough

- **ABB example**: In Phase C, the team defines an Architecture Building Block called **"Machine Fault
  Alert Processing"** — a logical capability that ingests fault code events, correlates them against
  warranty/service history, and produces a prioritized alert. This is defined without naming any specific
  product — it's a specification of *what* is needed and its interfaces (inputs: Fault Code Event data;
  outputs: prioritized Alert record).

- **SBB candidates evaluated in Phase E**: (1) a custom-built module inside the new Integration Hub, or
  (2) a pre-built "predictive maintenance" module offered by the iPaaS vendor as an add-on. Both are
  **Solution Building Blocks** — specific, physical/product realizations competing to satisfy the same
  ABB. Cornerstone CAT selects the iPaaS vendor's module (an SBB) to satisfy the "Machine Fault Alert
  Processing" ABB, because it's faster to deploy and the vendor already has a Caterpillar-certified
  connector.

- **Reusability**: Because "Machine Fault Alert Processing" was defined as a clean ABB with a specified
  interface, when Cornerstone CAT later acquires the competing dealership (Phase H walkthrough), the
  *same ABB* can be reused for the acquired company's systems — potentially realized by a *different* SBB
  (since the acquired dealership uses different underlying telematics tooling), without redesigning the
  architecture from scratch. This is the concrete payoff of the ABB/SBB separation.

## Key Terms to Memorize

- **Building Block** — a reusable package of functionality with defined boundary/interfaces, combinable
  with others.
- **Architecture Building Block (ABB)** — logical, technology-agnostic capability specification.
- **Solution Building Block (SBB)** — physical, specific product/technology realizing one or more ABBs.
- ABBs are defined in Phases B–D; SBBs are selected/evaluated from Phase E onward.

## Practice Questions

**1. Which statement correctly distinguishes an ABB from an SBB?**
A. ABBs are physical products; SBBs are logical capabilities
B. ABBs are logical, technology-agnostic capabilities; SBBs are specific physical/product implementations of them
C. ABBs and SBBs are interchangeable terms for the same thing
D. Only SBBs appear in the Architecture Repository
<details><summary>Answer</summary>
**B**. This is the defining ABB vs. SBB distinction, one of the most tested pairs in the whole syllabus.
</details>

**2. In which ADM phase(s) are Architecture Building Blocks primarily defined?**
A. Phases B, C, and D
B. Only the Preliminary Phase
C. Only Phase H
D. Only Phase G
<details><summary>Answer</summary>
**A**. ABBs emerge from target Business/Data/Application/Technology architecture design in Phases B–D.
</details>

**3. At Cornerstone CAT, the "Machine Fault Alert Processing" capability defined in Phase C — before any
product is chosen — is an example of:**
A. A Solution Building Block
B. An Architecture Building Block
C. An Architecture Contract
D. A Transition Architecture
<details><summary>Answer</summary>
**B**. It's logical and technology-agnostic at the point it's defined — exactly an ABB.
</details>

**4. Why does defining a clean ABB before selecting an SBB pay off when Cornerstone CAT later acquires
another dealership?**
A. It doesn't — ABBs must be redefined for every acquisition
B. The same ABB can be reused and satisfied by a different SBB suited to the acquired company's systems, avoiding a full redesign
C. ABBs automatically transfer ownership of the acquired company's data
D. SBBs make ABBs obsolete once selected
<details><summary>Answer</summary>
**B**. This illustrates the practical reuse value of separating the logical capability (ABB) from its
specific implementation (SBB).
</details>

**5. Which of the following are characteristics TOGAF ascribes to building blocks generally?**
A. Undefined boundaries and no interfaces, by design
B. A defined boundary, specified interfaces, and the ability to combine with other building blocks
C. They can never be reused across architectures
D. They must always be custom-built, never bought
<details><summary>Answer</summary>
**B**. Defined boundary, specified interfaces, and combinability are the core building block characteristics.
</details>
