# Personalized Content Production & WebAR System

> `Production System` · Sanitized private commercial case study

## Context

The product needed to connect customer customization, operational review, production files, and personalized WebAR content—not merely provide an upload form.

Customers edit photos, videos, and text within a preview close to the final physical artifact. Operators review submissions and handle exceptions. Production receives a stable file package, while each physical artifact remains correctly bound to its corresponding WebAR experience.

## My Role

- Turned the business concept into product specifications, state models, and acceptance boundaries;
- Designed the customer application, admin console, background processing services, and WebAR runtime;
- Implemented media upload, cropping, asynchronous processing, preview, review, locking, and production-file generation;
- Established automated tests, CI/CD, database migration, health checks, deployment, and rollback workflows;
- Diagnosed and fixed production issues involving large files, asynchronous races, asset consistency, and WebAR interaction.

## Sanitized Architecture

```mermaid
flowchart LR
    A["Opaque Access Link"] --> B["Customer Editing & Preview"]
    B --> C["Asset Validation & Object Storage"]
    C --> D["Async Media Processing"]
    D --> E["Operational Review & State Management"]
    E --> F["Production-file Generation"]
    E --> G["Personalized Content Manifest"]
    G --> H["WebAR Runtime"]
    I["Automated Tests & Release Gates"] --> B
    I --> D
    I --> E
    I --> H
```

## Key Engineering Problems

### One data model for three very different users

Customers care whether the final artifact looks correct. Operators care whether tasks can be reviewed and recovered efficiently. Production cares whether files are complete and stable. A shared page, slot, version, and task-state model connects these workflows without creating diverging copies of the same customization data.

### Large files and asynchronous processing

Media processing crosses upload, storage, external processing, preview generation, and final asset references. The system handles timeouts, duplicate requests, expired URLs, partial results, retry boundaries, and races where processing has completed but the client has not yet observed the new state.

### Keeping physical content and WebAR synchronized

Each artifact has a stable identifier, and the WebAR runtime loads versioned content through a manifest. Production files, customer previews, and WebAR cannot interpret the same customization independently; otherwise, later corrections create subtle inconsistencies.

### Privacy as a product-flow concern

Access identifiers are non-enumerable, sensitive assets are not exposed through public paths, and submission, return, and re-editing have explicit state boundaries. Consent, asset lifecycle, and safe logging are treated as system concerns rather than policy text added at the end.

## Quality and Delivery

- Multi-application architecture spanning customer, operations, processing, and WebAR surfaces;
- Automated coverage for core business rules, asset routes, state transitions, and failure cases;
- Delivery workflows covering build, migration, health checks, smoke tests, rollback, and recovery evidence;
- Production fixes based on reproducible evidence and explicit state boundaries rather than manual data repair.

## Outcome

- Delivered the end-to-end path from customer customization to production files and personalized WebAR publishing;
- Turned an error-prone, communication-heavy handoff into a traceable task workflow;
- Shipped to production and iterated on reliability, performance, and real-user experience;
- Created reusable product specifications, quality gates, and operational practices.

## Disclosure

The product name, client and brand information, user media, order data, private source code, internal resource addresses, and deployment topology have been removed or generalized.
