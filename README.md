# Website Optimization Toolkit

A portable Agent Skill for building, auditing, improving, and maintaining websites. It gives you one workflow from the first review through post-launch monitoring, with specialist guidance available when you need it.

## Install

1. Clone this repository or download its ZIP from GitHub.
2. Copy the entire [website-optimization](skills/website-optimization/) directory into your agent's project or user skills directory. Use the location your agent documents. Keep `references/` and `assets/` beside `SKILL.md`.
3. Ask your agent to use the `website-optimization` skill. In an agent without skill discovery, open [SKILL.md](skills/website-optimization/SKILL.md) in the project or supply the file and its linked resources directly.

The toolkit follows the open Agent Skills standard and consists of Markdown files. Any agent or person who can read them can follow the workflow. A live review needs access to the site. Private site data, CMS changes, and deployment require appropriate access and authorization. The toolkit requires no package installation, API key, subscription, or specific CMS. [Agent Skills specification](https://agentskills.io/specification)

## Use

> Use website-optimization to audit our homepage, one service page, and the contact flow. Start with the browser and existing Search Console data if available. Keep the live site read-only. Give me the three highest-priority fixes, the evidence for each, and how you would verify them.

For a build, provide the audience, pages and key journeys, existing design or repository, and how to test changes. For ongoing maintenance, provide the target URLs, current dashboards or alerts, and who owns follow-up. Approve live modifications or publishing explicitly before any changes are applied there.

| File | Use it for |
| --- | --- |
| [Website optimization skill](skills/website-optimization/SKILL.md) | Discover, audit, prioritize, recommend, implement, validate, and monitor |
| [Upstream resource registry](skills/website-optimization/references/resources.md) | Choose a specialist skill or optional tool and see when the capabilities you already have are enough |
| [Audit and action plan](skills/website-optimization/assets/audit-report.md) | Share a short, evidence-backed list of priorities with a website owner |
| [Release and monitoring handoff](skills/website-optimization/assets/release-and-monitoring.md) | Record verification, ownership, and the checks to run after release |

## Scope and limits

The workflow covers development and design, content and conversion, local and technical search, structured data, AI discoverability, performance, accessibility, defensive security, privacy, CMS operations, testing, analytics, and monitoring. The toolkit adds shared evidence and prioritization rules, local business checks, and a release-to-monitoring handoff across the specialist resources.

Use existing browser tools, code, APIs, connectors, and tests first. Optional tools may need a browser or runtime, site access, a verified search property, or a host for unattended checks. The registry explains what each adds and which checks you can still do without it. This toolkit runs no background jobs. Record unmeasured areas explicitly. A sample is limited to the pages, journeys, and environments checked. Automated checks cover part of accessibility, security, and privacy. Search indexing, rich results, and AI citations remain at the provider's discretion.

## Acknowledgments

Thanks to Corey Haines and the Marketing Skills contributors, Addy Osmani and the Web Quality Skills contributors, the WordPress Agent Skills contributors, the squirrelscan team, and the Agent Skills contributors. The toolkit links to their work and uses original workflow instructions. Upstream material remains under its respective license. [Attribution and upstream licenses](skills/website-optimization/references/resources.md#upstream-skills)

Thanks also to the maintainers of SquirrelScan, Lighthouse, Playwright, axe-core, WP-CLI, Lychee, Uptime Kuma, Google Search Console, and SerpBear. [Tool registry](skills/website-optimization/references/resources.md#optional-tools)
