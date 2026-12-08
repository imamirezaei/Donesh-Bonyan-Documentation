---
name: daneshbonyan-evidence
description: Use when extracting verifiable software dossier evidence from repositories, Git history, product docs, public pages, tests, deployment configuration, or authorized read-only operational data.
---

# Collect and validate evidence

Use the [evidence register](assets/evidence-register.md) to link each claim to its source, where to verify it, and its limits. Check the supplied sources before asking the team to explain something they can answer.

## Product pages and documentation

- Open the supplied landing pages and check the navigation or sitemap to locate relevant product pages. Read the blog or academy, help center, and developer documentation where available. Record what each source shows about users, workflows, capabilities, and integrations.
- Check the provided dashboard or demo where access is authorized. Use code and tests to substantiate technical details, and use release or operational evidence for claims about live use. Record inaccessible sources or contradictions that affect the product recommendation or PDF.

## Code, architecture, and tests

- Start from the product's normal entry points. For each module, identify inputs, outputs, responsibility, interface, durable records, and failure cases. For material processes, record state transitions, permissions, retry or compensation, and external dependencies as supported by the sources.
- Cite repository, commit or version, and path or symbol for code. Record URL and date observed for public pages. For a test, record the version, environment, input, metric, actual execution, and result. Keep the existence of a test file separate from its execution result.
- Infer logical architecture from code and configuration. Use direct evidence from the relevant environment and time period for deployment, runtime behavior, throughput, and capacity claims.
- For an R&D feature, describe the design, implementation state, test scope, and pilot method. Use synthetic tests to support claims about the test, and use field evidence for claims about operational use and impact.

## Operational metrics

1. Use authorized read-only access or an export provided by the team. If access is missing, record a request for aggregated data or an anonymized sample.
2. Establish the counting grain before joining data. Compare raw rows and distinct identifiers before and after each join. Aggregate transactions and refunds at the appropriate grain before joining. Record how missing identifiers, duplicate rows, tests, cancellations, and refunds are handled.
3. Record the period, time zone, eligible statuses, and payment and refund rules. For mixed-service projects or campaigns, calculate the overall unique count and the counts per service, and show any overlap.
4. Label financial figures with the currency and their gross or net basis. For reported revenue, cite the matching financial evidence from the team. Order counts and operational transaction volumes are recorded as their own metrics.
5. Deliver aggregated or anonymized evidence. Keep real identifiers in the authorized case workspace only when needed to reconcile a sample.

## Deliverable

Return the sources inspected, the module and process inventory, and the findings that support the proposed group and dossier structure. Include the evidence register and reproducible metric definitions when relevant. For each question that needs team input, record the affected claim and the sources already checked.
