# The Running Scenario: Cornerstone CAT

Every file in this repository applies TOGAF concepts to the **same fictional company** so you build one
coherent mental model instead of juggling a different example per topic. Read this file first — everything
else assumes you know it.

## Company Snapshot

**Cornerstone CAT** is an authorized independent dealer of Caterpillar heavy equipment, engines, and
power systems, operating across a mid-sized region (think: one metro area plus several rural counties).
It is a privately held, ~1,400-employee **service company** — it makes money not just by selling machines,
but by keeping them running for customers over a 15–20 year equipment lifecycle. This "sell the iron, make
the money in aftermarket" model is why service, parts, and uptime are as strategically important as sales,
which is exactly the kind of nuance the exam likes to probe (the *business* architecture drives everything
downstream).

### Business Units (Value Streams)

| Unit | What it does | Primary customers |
|---|---|---|
| **New & Used Equipment Sales** | Sells/finances excavators, dozers, wheel loaders, backhoes, generators | Construction firms, mining contractors, government fleets |
| **Rental** | Short/long-term equipment rental with delivery | Contractors needing equipment without capital purchase |
| **Parts** | Sells OEM and aftermarket parts, runs regional parts warehouses | Own service techs, other repair shops, walk-in customers |
| **Product Support / Service** | Scheduled maintenance, breakdown repair, rebuilds, field service trucks | All equipment owners, including competitors' machines |
| **Power Systems** | Sells/services standby & prime power generators, marine and petroleum engines | Hospitals, data centers, oil & gas operators |
| **Technology & Solutions (Telematics)** | Sells/monitors Cat Connect / VisionLink telematics: GPS, fuel burn, idle time, fault codes | Fleet managers wanting utilization & predictive maintenance data |

### Key Stakeholders (used throughout for viewpoints/concerns examples)

- **CEO** — growth, profitability, competitive differentiation vs. other CAT dealers and third-party repair shops
- **VP of Product Support** — technician utilization, first-time-fix rate, warranty cost recovery
- **VP of Sales & Rental** — deal velocity, financing turnaround, fleet availability
- **CIO** — the sponsor of the EA function; owns the Dealer Business System (DBS) modernization program
- **Parts Manager** — inventory accuracy, fill rate, obsolescence
- **Service Technicians (field & shop)** — access to machine history, parts availability, work order clarity
- **Fleet Customers** (e.g., a mining contractor's Equipment Manager) — uptime, predictive maintenance alerts, invoice accuracy
- **Caterpillar Inc. (OEM/franchisor)** — brand standards, warranty policy, mandated system integrations (e.g., must connect to Cat's SIS2 parts catalog and VisionLink data feeds)
- **Compliance/Finance** — equipment financing regulations, warranty audit trails, safety (OSHA) record-keeping

### Current Systems Landscape (the "as-is" baseline referenced in Business/Data/App/Tech Architecture)

- **Dealer Business System (DBS)** — an aging on-premises ERP-like system (bought as a package, customized
  heavily) handling sales orders, work orders, parts inventory, invoicing, and accounting. This is the
  system at the center of most modernization pain.
- **Cat SIS2** — Caterpillar's OEM parts catalog/lookup service, externally hosted by Caterpillar, integrated
  via nightly batch file exchange (a known pain point — technicians want real-time lookup).
- **VisionLink / Cat Connect** — Caterpillar's cloud telematics platform; Cornerstone CAT consumes machine
  health and location data via API, but today it lives in a silo, not linked to the DBS work order data.
- **Field Service Mobile App** — a newer app given to technicians for on-site work orders, weakly integrated
  with the DBS (data re-entry required).
- **Website/Customer Portal** — lets customers request service and view invoices; not integrated with
  telematics, so it can't yet show "your machine is throwing a fault code" proactively.
- **Rental Fleet Management tool** — a separate SaaS product tracking rental unit availability, utilization,
  and maintenance due dates.

### The Core Business Problem (the driver used across ADM phases)

Cornerstone CAT's leadership has sponsored an Enterprise Architecture initiative to enable
**"Connected Predictive Service"**: use telematics fault-code data to proactively schedule maintenance
before a breakdown, automatically check parts availability, and give the technician one integrated view
of machine history, parts, and the work order — instead of five disconnected systems. This single business
driver is used, phase by phase, throughout this repository:

- **Phase A (Vision)** scopes it as a headline transformation initiative.
- **Phase B (Business)** redesigns the service value stream and capability model around it.
- **Phase C (Data)** defines the shared "Machine," "Work Order," "Part," and "Fault Code" data entities.
- **Phase C (Applications)** decides whether to extend the DBS, buy a Field Service Management (FSM)
  package, or build integration middleware.
- **Phase D (Technology)** decides on cloud hosting, API gateway, and edge/IoT connectivity for telematics.
- **Phase E–H** carry it through solution selection, migration waves, governance, and change management.

Keep this scenario in mind as you read every other file — when a file says "at Cornerstone CAT, this looks
like...", it's building directly on what's described here.
