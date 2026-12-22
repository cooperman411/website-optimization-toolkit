# Website Optimization Toolkit

Use one Agent Skill to plan a site, find problems, and check whether fixes worked. It works with any AI provider, content management system (CMS), or host. The toolkit requires no extra packages, API keys, or subscriptions. [Agent Skills Specification](https://agentskills.io/specification)

## Install

1. Clone this repository or download its ZIP from GitHub.
2. Copy the entire [website-optimization](skills/website-optimization/) folder to the skills directory listed in your agent's documentation. Keep `references/` and `assets/` beside `SKILL.md`.
3. Ask your agent to use `website-optimization`. If your agent cannot load skills, give it [SKILL.md](skills/website-optimization/SKILL.md) and the linked files.

## Use

**Quick Audit** is the default. Use it to check a few priority pages and one important task. You get a short list of fixes, the evidence, and a way to check each fix.

**Comprehensive Audit** covers the site templates and tasks you agree to review. It uses available site files, tests, and dashboards to check how far problems reach. You get a report and action plan with evidence, owners, and verification steps.

> Run a Quick Audit of our homepage, one service page, and the contact form. Keep the live site read-only. Tell me what to fix first and how to check the fix.

For a new build, say who the site is for and what they need to do. Share the planned pages and any designs or code. For maintenance, share the pages to check and the dashboards or alerts you already use.

The skill starts by checking what it can access. It uses the browser, site files, existing tests, and connected services first. It records gaps when access is limited. Live changes require explicit human approval.

| File | Use it for |
| --- | --- |
| [Website Optimization Skill](skills/website-optimization/SKILL.md) | Plan, audit, improve, and verify site work |
| [Upstream Resource Registry](skills/website-optimization/references/resources.md) | Find specialist guidance, tools, and link maintenance steps |
| [Website Audit and Action Plan](skills/website-optimization/assets/audit-report.md) | Record findings, priorities, and checks for fixes |
| [Release and Monitoring Handoff](skills/website-optimization/assets/release-and-monitoring.md) | Record what passed, what to watch, and who will respond |

The audit covers design, content, conversion, search and local listings, AI discoverability, structured data, speed, accessibility, security, privacy, functionality, and analytics. Report which pages and tasks you checked. Automated scans cover part of the work. Search and AI providers decide which pages to index, surface, or cite.

## Business AI Discoverability

For a deeper GEO/AEO review, use the [Business AI Discoverability guide](skills/website-optimization/references/ai-discoverability.md) and [AI Visibility Scorecard](skills/website-optimization/assets/ai-visibility-scorecard.md). Establish approved business facts, check external sources, benchmark AI answers and competitors, and measure changes over time. No paid platform is required.

## License

Cooperman411 licenses the toolkit's original instructions and templates under the [MIT License](LICENSE). Upstream skills and tools have their own authors and licenses. Follow those licenses and keep any required notices if you reuse their material. [Upstream Skills and Licenses](skills/website-optimization/references/resources.md#upstream-skills)
