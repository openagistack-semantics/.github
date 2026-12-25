<div align="center">

# Open AGI Stack Semantics

### Intelligence into the products

**The Semantic Intelligence for enterprise AI**

*From AI that sounds right to AI that understands.*
*Give your AI the context your people already carry.*


</div>

[![Open AGI Stack Semantic Intelligence](/assets/semantic-intelligence.png)](https://www.openagistack.com/articles/open-agi-stack-semantic-article/)

---

## Overview

Enterprise AI stalls on **meaning**, not model quality. **Open AGI Stack Semantics** turns human-written policies, glossaries, and schemas into executable semantic intelligence that AI agents can **verify, cite, and run**.

*Next* marks what is on the roadmap and not live yet.

### The Four-Plane Operating Architecture for Enterprise AI

[![Four-Plane Architecture Blueprint](https://www.openagistack.com/images/products/semantic-intelligence-semantics.png)](https://www.openagistack.com/images/products/semantic-intelligence-semantics.png)

---

## The Four-Plane Architecture

| Plane | Character | Role |
|-------|-----------|------|
| **Meaning Plane** | Slow, Governed | Authoritative repository of business meaning |
| **Facts Plane** | Fast, Validated | Gate-checked operational data |
| **Policy Plane** | Security & Audit | Access control, regulatory boundaries, audit trail |
| **Agent Plane** | Grounding & Execution | Runtime interface where agents converse and act |

```text
┌──────────────────────────────────────────────────────────────┐
│  AGENT PLANE      Grounding & Execution                      │
│  resolve concepts · broker context · check answers           │
├──────────────────────────────────────────────────────────────┤
│  POLICY PLANE     Security & Audit                           │
│  role-based access · semantic labels · audit trail · receipts│
├──────────────────────────────────────────────────────────────┤
│  FACTS PLANE      Fast, Validated                            │
│  map & ingest · ABox store · SHACL gates · audit stamps      │
├──────────────────────────────────────────────────────────────┤
│  MEANING PLANE    Slow, Governed                             │
│  author · validate · evaluate · version · pin                │
└──────────────────────────────────────────────────────────────┘
        ▲                                                │
        └──────── Continuous Feedback Backlog ◄──────────┘
        (next: failures and unmapped queries return as draft change sets)
```

---

## Meaning Plane
**Slow, Governed**

The authoritative repository of business meaning. Curated by domain archivists and stewards, where concepts are authored, validated, evaluated, and versioned before pinning.

**Key Services**

- Official Archivist & Stewardship
- Authoring & Change Service
- Registry & Release Service
- Reasoning (TBox) & Validation
- Evaluation & Consistency Service

---

## Facts Plane
**Fast, Validated**

Governed ingestion pipeline. Raw enterprise data is mapped into instances (ABox), materialized, and gate-checked with SHACL schemas before receiving audit stamps.

**Key Services**

- Mapping & Ingestion Service
- ABox Instance Store (Asserted & Inferred)
- Quarantine & Provenance Isolation
- Materializer Engine
- SHACL Validator & Audit Stamping

---

## Policy Plane
**Security & Audit**

Role-based security and regulatory boundaries keep agents to the data they are authorized to use. Vocabulary changes, approvals, and releases go into a hash-chained audit trail with signed checkpoints, and every agent run leaves a receipt.

**Key Services**

- Policy & Access Service (role-based; attribute-based *next*)
- Semantic Labels (Security Bundles *next*)
- Action Layer & Action Log (*next*)
- Audit & Receipt Service (PROV-O receipts *next*)

---

## Agent Plane
**Grounding & Execution**

The runtime interface where enterprise AI agents converse and execute. Brokers context, resolves concepts, and checks tool calls, answers, and citations against the vocabulary. *Next:* plan checks, and failures fed back as draft change sets.

**Key Services**

- Resolution Service (Lexical; Vector *next*)
- Context Broker & Token Budgeter
- Grounding (Tool-Call, Answer & Citation Checks; Plan Checks *next*)
- API Gateway (SPARQL & MCP Endpoints *next*)
- Continuous Feedback Backlog (*next*)

---

## Semantics Design Principles

### Slow, Governed Meaning
Humans define and approve vocabulary once; machines never guess semantic truth.

### Fast, Validated Facts
Data ingestion enforced by deterministic SHACL constraints and validation gates.

### Security & Audit
Vocabulary changes, approvals, and releases are recorded in a hash-chained, signed audit trail, and every agent run leaves a receipt. *Next:* a PROV-O receipt for every read, write, and inference.

### Continuous Feedback
*Next:* execution failures and unmapped queries feed back to curators as draft change proposals.

### Traceable & Versioned
Every concept, rule, and fact pin is versioned. Models can change, but meaning never drifts.

---

## Related

- **[SenseGraph](https://github.com/openagistack-sensegraph)**: the Agent Interaction layer, a 6-stage query understanding pipeline that resolves user queries into grounded concepts and scoped retrieval.
- Product page: [openagistack.com](https://go.openagistack.com)

---

<div align="center">

**Open AGI Stack Semantics** · Semantic Intelligence for enterprise AI

</div>
