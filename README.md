# Raghav Badhwar

![Governed AI, verifiable systems, and local-first product building](assets/portfolio-banner.png)

I build product systems where AI must be useful, inspectable, and bounded. My work spans governed agents, local-first software, research infrastructure, and evidence-backed automation across Python, TypeScript, and Swift.

I am especially enthusiastic about blockchain when it is used as infrastructure rather than spectacle: verifiable credentials, tamper-evident records, programmable ownership, and user-controlled digital identity. I enjoy connecting those primitives with thoughtful product design and governed AI—while staying honest about custody, privacy, security, and what still requires human trust.

## What I build

- **Governed AI:** explicit authority, approval gates, audit trails, and human escalation.
- **Product systems:** usable workflows that connect interfaces, services, data, and operational constraints.
- **Evidence-backed automation:** deterministic calculations, cited outputs, reproducible tests, and honest failure states.

```mermaid
flowchart TB
  R["Raghav — governed product builder"]
  R --> T["Tender Export OS<br/>12-agent workflow · evidence ledger · approval desk"]
  R --> C["Credity / CredVerse<br/>issuer · holder wallet · recruiter verification"]
  R --> A["AegisQuant<br/>13-agent research graph · deterministic risk · simulation"]
  R --> S["RStack<br/>product, engineering, QA, security, release specialists"]
  R --> F["Fitness Hub AI<br/>member app · owner admin · shared API · AI assistance"]
  R --> L["LeakProof AI<br/>document ingestion · reconciliation · evidence · review"]
  C -.->|"verifiable credentials"| B["Blockchain and user-controlled trust"]
  A -.->|"tamper-evident receipts"| B
  T -.->|"append-only events"| B
```

## Selected projects

| Project | Problem and contribution | Stack | Status and evidence |
| --- | --- | --- | --- |
| [Tender Export OS](https://github.com/raghavbadhwar/tender_export_os_v3_1_runtime_system) | Turns tender and export decisions into a gated workflow with an event ledger and explicit human approvals. I built the reference runtime, policy boundaries, and portfolio case study. | Python, FastAPI, PostgreSQL | **Reference implementation.** [Architecture and verification](https://github.com/raghavbadhwar/tender_export_os_v3_1_runtime_system#readme) |
| [Credity](https://github.com/raghavbadhwar/credity) | Explores issuing, holding, sharing, and verifying digital credentials. I developed the CredVerse product flow and security-hardening work across its web surfaces. | TypeScript, React, Supabase | **Prototype; hardening in progress.** [Capabilities and setup](https://github.com/raghavbadhwar/credity#readme) |
| [AegisQuant](https://github.com/raghavbadhwar/AegisQuant) | Makes AI-assisted investment research reproducible and constrained. I built deterministic simulation, risk gates, provenance controls, and research-only execution boundaries. | Python, FastAPI, Streamlit | **Research software.** [Methods, tests, and limitations](https://github.com/raghavbadhwar/AegisQuant#readme) |
| [RStack](https://github.com/raghavbadhwar/rstack) | Extends an inherited agentic engineering workflow with my own research and reach tooling while preserving upstream attribution. | Shell, Python, TypeScript | **Experimental toolkit.** [Original additions and attribution](https://github.com/raghavbadhwar/rstack#readme) |
| [Fitness Hub AI](https://github.com/raghavbadhwar/Fitness-Hub-AI) | Brings member and administrative gym workflows into one product surface. I built the role-separated UI, shared API layer, and operational prototype. | TypeScript, React, Node.js | **Prototype.** [Architecture and checks](https://github.com/raghavbadhwar/Fitness-Hub-AI#readme) |
| [LeakProof AI](https://github.com/raghavbadhwar/leakproof-ai) | Helps a reviewer investigate B2B revenue leakage without treating model output as fact. I built deterministic calculations, evidence citations, and human-review gates. | Python, TypeScript | **Decision-support prototype.** [Evidence model and limitations](https://github.com/raghavbadhwar/leakproof-ai#readme) |

## Core technologies

Python · TypeScript · React · Node.js · FastAPI · PostgreSQL · Supabase · Swift · SwiftUI · macOS · Solidity · Ethereum · Solana

## Operating principles

- Keep model output advisory until evidence and authority are checked.
- Prefer local-first data handling and least-privilege integrations.
- Separate prototypes, release candidates, and verified releases clearly.
- Make tests, provenance, security boundaries, and limitations easy to inspect.

Repository evidence demonstrates implementation work; it does not imply customers, revenue, production readiness, investment performance, or a live service unless a project explicitly proves those claims.
