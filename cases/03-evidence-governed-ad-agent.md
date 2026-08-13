# Evidence-governed Advertising Collaboration Agent

> `Agent System` · Sanitized private industry case study

## Context

An Agent for professional advertising teams cannot rely on plausible-sounding prose alone. Creative judgment needs real source material, the collaboration process needs a decision trail, and final deliverables must fit different modes such as reference judgment, script collaboration, proposal support, and feedback decoding.

The system turns open-ended creative work into a traceable workflow: inputs become structured task state and artifacts, video and references enter as evidence, quality gates decide when delivery is allowed, and replay evaluation checks whether updates regress existing behavior.

## My Role

- Defined product work modes for reference judgment, script collaboration, proposal support, and feedback decoding;
- Designed artifact contracts, an evented state machine, and the task lifecycle;
- Designed Agent prompts, video-reading requests, evidence integration, and knowledge context;
- Built replay evaluation, product smoke checks, release gates, and shareable delivery packs;
- Built a governed skill lifecycle spanning discovery, drafting, review, canary rollout, activation, and rollback;
- Connected local development, remote runtime hosts, and real communication-channel delivery to one acceptance path.

## Sanitized Architecture

```mermaid
flowchart LR
    A["Brief / Feedback / References"] --> B["Work Mode Router"]
    B --> C["Evented Job State Machine"]
    C --> D["Specialist Agent Stages"]
    D --> E["Structured Artifacts"]
    F["Direct Video / Source Evidence"] --> D
    F --> E
    E --> G["Quality & Release Gates"]
    G --> H["Shareable Delivery Pack"]
    G --> I["Team Communication Channel"]
    E --> J["Replay Evaluation"]
    J --> K["Prompt / Skill Governance"]
    K --> D
```

## Key Engineering Problems

### Preserving evidence provenance

The system distinguishes direct observation, retrieved material, user-provided information, and remembered context. It does not present indirect summaries as personally verified evidence. Downstream ranking, recommendations, and deliverables retain the evidence trail.

### Machine-verifiable state for natural-language work

Each stage produces contract-validated artifacts and events, not only prose. The system can therefore distinguish waiting for clarification, executing, requiring revision, and ready for delivery—and recover from the latest valid state after failure.

### Regressing Agent behavior like software

Representative cases, conflict cases, and negative cases that must stop are replayed after workflow, prompt, or skill changes. Contract checks, replay suites, product smoke tests, and output-shape checks reduce the risk that one answer improves while another capability silently regresses.

### The final deliverable is not a chat transcript

Different work modes produce different shareable packs and channel-ready replies. Internal reasoning artifacts, runtime state, and human-facing communication are intentionally separated.

## Engineering Capabilities

- Compiled, validated, and versioned artifact contracts;
- Evented task state and artifact persistence;
- Direct video evidence with downstream decision integration;
- Multi-case replay evaluation;
- Tiered smoke checks and a unified release gate;
- A governed skill lifecycle;
- Remote deployment, health verification, and real-channel delivery checks.

## Outcome

- Unified multiple open-ended advertising tasks under a traceable Agent runtime;
- Connected evidence, judgment, delivery, and quality checks into one system;
- Created repeatable replay cases and release gates;
- Produced format-governed deliverables for team communication channels.

## Disclosure

Brands, projects, videos, evaluation criteria, prompts, knowledge bases, communication records, host addresses, and authentication information have been removed or generalized.
