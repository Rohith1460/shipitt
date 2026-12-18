```text
               /|      ##### #   # ##### ####    ##### #####
              / |      #     #   #   #   #   #     #     #  
             /  |      #     #   #   #   #   #     #     #  
            /___|       #### #####   #   ####      #     #  
               ||          # #   #   #   #         #     #  
          ____/||\____       # #   #   #   #         #     #  
         /____________\   ##### #   # ##### #       #####   #  
           ~~~~~~~~~~~~   

                          REVIEW  /  FIX  /  VERIFY
               ENGINEERING GUIDANCE FOR AI-BUILT APPLICATIONS
```

# Ship It

A practical skill for reviewing, hardening, and improving applications built with AI coding tools.

Ship It helps an AI coding agent understand a project, inspect the areas that matter, explain risks in plain English, and work through approved fixes with verification.

## What it covers

- **Security and access:** authentication, authorization, secrets, input handling, and tenant isolation.
- **Payments and data integrity:** pricing, billing logic, transactions, inventory, and migrations.
- **Abuse and integrations:** rate limits, webhooks, signature checks, and replay protection.
- **Performance:** database queries, caching, bundles, and application responsiveness.
- **Design and user experience:** responsive layouts, accessibility, interaction states, and visual consistency.
- **SEO and legal considerations:** metadata, indexing, privacy, consent, and relevant disclosures.
- **Release operations:** tests, backups, monitoring, rollback plans, and deployment configuration.

## How it works

1. **Understand the project.** Inspect the repository and ask focused questions only when important context is missing.
2. **Choose relevant checks.** Review the application architecture and identify the areas that apply.
3. **Report clearly.** Rank findings by severity and explain their impact, affected files, and recommended action.
4. **Get approval.** Present proposed changes before editing. Keep production-impacting actions behind explicit approval.
5. **Fix and verify.** Make focused changes, run relevant tests, and verify each fix before moving on.

The skill can also load relevant engineering guidance before implementing a new web or mobile feature.

## Example prompts

```text
Check this app before release. Inspect the project, rank the risks,
and explain what should be fixed first. Do not change files without approval.
```

```text
Review authentication, tenant isolation, payments, and webhooks.
Show me the evidence for each finding and suggest a test for every fix.
```

## Installation

Download the `ship-it.skill` package from this repository and install it using the instructions for your AI coding environment.

[View the skill package](ship-it.skill)

## Important limitations

Ship It is an engineering review aid, not a security certification or a guarantee that an application is safe. Findings depend on the repository, available tools, and checks that can actually be run. The report should identify areas that could not be inspected or verified.

Do not expose production credentials to an AI agent. Use backups and a staging environment for risky changes. Production data changes, migrations, payment changes, and deployments require explicit approval.

## License

Distributed under the [MIT License](LICENSE).
