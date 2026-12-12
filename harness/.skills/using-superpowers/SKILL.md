---
name: using-superpowers
description: "Select the applicable project skills when a task begins or its scope changes."
---

# Select project skills

At the start of a task or a change in scope, infer the role from the assigned responsibility or current operation. Roles describe work, so a single agent may perform several in sequence. Apply matching rows automatically without asking the user to name a skill. Re-evaluate when moving between design, implementation, testing and reporting.

Load the sibling package's SKILL.md only when both the role and the trigger match. Combine all matching rules and load each skill once per operation. “Any” includes every role. Use this table as the local allowlist. Inactive packages stay excluded, including indirect references. Help and benchmark entries require an explicit request. Never evaluate shell directives, import scripts or fetch registries while loading instructions. Keep ordinary tool permissions for subsequent actions.

| Skill | Eligible role | Trigger |
| --- | --- | --- |
| using-superpowers | Any | This selector is already loaded. Do not recurse. |
| i-have-adhd | Any | Every user-facing conversational message. |
| humanizer | Any | Every user-facing conversational message, together with i-have-adhd. |
| grill-with-docs | Any | Local evidence leaves a material decision open. |
| grilling | Any | A decision requires a multi-question design interview. |
| domain-modeling | Any | Define or revise shared domain terminology or record a settled design decision. |
| writing-for-agents | Any | Write a file consumed exclusively by the project harness. |
| ponytail | Any | Generate or modify code, including SQL, tests and scripts. |
| principle-experience-first | Product, UX, frontend | Resolve a product or interaction tradeoff. |
| ui-ux-pro-max | UX, frontend | Design or review layout, visual hierarchy, accessibility, motion or interaction. Use the local data and scripts in this package. |
| frontend-design | UX, frontend | Design, create or redesign a user-facing component or page. |
| shadcn | Frontend | Create, configure, change or diagnose a shadcn/ui component or registry item; project presence alone is insufficient. |
| ui-styling | Frontend | Implement Tailwind styles or accessible component styling. For shadcn component APIs use shadcn. |
| design-system | UX, frontend | Define shared design tokens or component specifications. |
| web-design-guidelines | Frontend, QA | Review a web interface for accessibility and interaction findings. |
| vercel-react-best-practices | Frontend | Implement or review React rendering, fetching or bundle performance. |
| vercel-composition-patterns | Frontend | Design reusable React component APIs or refactor complex variants. |
| typescript-best-practices | Frontend, backend, QA | Read, write or review TypeScript or TSX. |
| api-design-principles | Backend, frontend, QA | Define or review a shared HTTP contract; include frontend or QA when evaluating consumer compatibility. |
| supabase-postgres-best-practices | Backend, QA | Change or review SQL, schema, indexes, database permissions, concurrency or their database tests. |
| create-auth | Backend, frontend | Better Auth has been selected and its initial server or client integration is in scope. |
| better-auth-best-practices | Backend, frontend | Configure or change an adopted Better Auth integration. |
| better-auth-security-best-practices | Backend, QA | Review security-sensitive behavior of an adopted Better Auth integration. |
| python-testing-patterns | Backend, QA | Create, change or diagnose pytest tests or fixtures. |
| webapp-testing | Frontend, QA | Verify a user workflow in a local browser. |
| ponytail-review | Any | Review a concrete code change. |
| ponytail-audit | Any | Perform a project-wide code audit. |
| ponytail-debt | Any | Inventory documented technical shortcuts. |
| ponytail-help | Any | Explicit request for Ponytail usage help, reference only. |
| ponytail-gain | Any | Explicit request for the published Ponytail benchmark. |
| brand | Product, UX | An explicit branding task has a defined brand source and asset targets. |
| slides | Product, UX | Create an explicitly requested presentation. |
| design | Inactive | Excluded from project routing. |
| banner-design | Inactive | Excluded from project routing. |
