<p align="center">
  <img src="assets/ship-it-pixel.svg" alt="Ship It pixel-art ship" width="72" height="72" />
</p>

<h1 align="center">Ship It</h1>

<p align="center">Engineering guidance for AI-built applications.</p>

<p align="center"><code>Review</code> · <code>Fix</code> · <code>Verify</code></p>

---

Ship It is a practical skill for AI coding agents. It reviews an application, explains concrete risks in plain English, applies only approved changes, and verifies each fix. It also loads relevant engineering guidance before feature work begins.

## When to use it

- Review an AI-built app before release.
- Check security, authentication, permissions, and tenant isolation.
- Inspect payments, billing logic, and webhooks.
- Improve performance, design quality, accessibility, and user experience.
- Review SEO, privacy, legal requirements, tests, backups, and deployment.
- Load the right engineering rules before implementing a feature.

## What it reviews

| Area | Examples of checks |
|---|---|
| Security | Input validation, secrets, uploads, headers, errors, logs, dependencies |
| Access and tenancy | Authentication, sessions, roles, tenant boundaries, database row policies |
| Payments and integrity | Prices, totals, inventory, idempotency, transactions, migrations |
| Abuse and webhooks | Rate limits, bot controls, signatures, replay protection |
| Performance | Queries, lists, caching, bundles, realtime usage |
| Design and UX | Visual consistency, accessibility, responsive layouts, forms, interaction states |
| SEO and legal | Metadata, indexing, privacy, consent, product disclosures |
| Release and operations | Backups, monitoring, rollback, environment configuration, deployment controls |
| Testing | Regression coverage, high-risk flows, browser checks, build verification |

Only relevant areas are reviewed. Any skipped areas are identified in the report.

## How it works

1. **Understand the project.** Read the repository first and ask only for context the code cannot establish.
2. **Map the application.** Identify the stack, entry points, authentication, data access, sensitive flows, and available checks.
3. **Review applicable areas.** Use specialist read-only agents in parallel when supported; otherwise review sequentially.
4. **Rank findings.** Explain severity, practical impact, affected files, proposed fix, effort, and risk.
5. **Ask before changing code.** The default is approval before each fix. Production writes, migrations, data deletion, payment changes, and deployment require explicit approval.
6. **Fix and verify.** Add a regression check, make one focused change at a time, run relevant checks, and have a separate verifier review the result.

## Example requests

```text
Review this app before release. Map the project, inspect the relevant areas,
rank the findings, and ask me before changing anything.
```

Other useful requests:

- "Check whether tenant data is properly isolated."
- "Review the payment and webhook flows."
- "Check this app's security and explain the highest-risk issues."
- "Before implementing this feature, load the relevant Ship It rules."
- "Fix the approved findings one at a time and run a test for each."

## Installation

Download the skill package from the [latest release](https://github.com/Rohith1460/shipitt/releases) and follow the instructions for your AI coding agent.

The skill entry point is `SKILL.md`. Keep the accompanying agent instructions, checklists, concepts, graph, and tools together when installing it manually.

## Maintain the knowledge graph

The graph is generated from the concept tables and has no external dependencies. From the repository root, run:

```bash
node tools/build-graph.mjs
```

Resolve duplicate concept IDs and references to unknown IDs before publishing changes. Preserve the concept table schema and complete the maintainer checklist before contributing.

## Scope and limitations

Ship It is an engineering review aid, not a security certification, penetration-test guarantee, or substitute for qualified legal or compliance review. A clean report means only that the checks performed did not identify further issues; it does not prove an application is secure. Reports must state what could not be inspected or verified.

Never provide production credentials to an agent. Back up important data and use a staging environment for risky changes. Production changes and deployments require explicit approval.

## License

This project is licensed under the [MIT License](LICENSE).
