# Website Optimization Toolkit

Use this toolkit to plan a site, audit the one you have, and check whether your fixes worked. It’s one Agent Skill with links to specialist guides and two templates for reporting audit findings and tracking a release.

## Install

1. Clone this repository or download its ZIP from GitHub.
2. Find your agent’s project or user skills directory in its documentation. Copy the entire [website-optimization](skills/website-optimization/) folder there. Keep `references/` and `assets/` beside `SKILL.md`.
3. Ask your agent to use `website-optimization`. If it doesn’t discover skills, give it [SKILL.md](skills/website-optimization/SKILL.md) and the linked files directly.

The files are Markdown and follow the open Agent Skills standard. You can give them to an agent or work through the instructions yourself. The same steps apply whichever content management system (CMS) you use. The toolkit requires no extra packages, API keys, or subscriptions. [Agent Skills Specification](https://agentskills.io/specification)

## Use

> Use website-optimization to check our homepage, one service page, and the contact form. Start in the browser and use Search Console if you have access. Keep the live site read-only. Tell me what to fix first, what you found, and how you’d check the fix.

For a new build, say who the site is for and what they need to do on it. List the pages, share any existing designs or code, and agree on how to test the work. For maintenance, share the pages to check, any dashboards or alerts you already use, and who will follow up. Get explicit approval before changing or publishing anything on a live site.

| File | Use it for |
| --- | --- |
| [Website Optimization Skill](skills/website-optimization/SKILL.md) | Plan the work, find problems, decide what to fix, and verify the changes |
| [Upstream Resource Registry](skills/website-optimization/references/resources.md) | Find a guide or check what a tool adds before you install it |
| [Website Audit and Action Plan](skills/website-optimization/assets/audit-report.md) | Give the site owner a short list of fixes and the evidence behind them |
| [Release and Monitoring Handoff](skills/website-optimization/assets/release-and-monitoring.md) | Record what passed, what to watch after release, and who will respond |

## Scope and Limits

The skill covers site design and development, content and conversion, search engine optimization (SEO), local listings, structured data, and how AI systems find and cite pages. It also covers site speed, accessibility, security, privacy, CMS work, testing, analytics, and monitoring. Use the same evidence across the work. If you find a problem in the audit, record the check you’ll repeat after the fix.

Start with the browser, site files, existing tests, and connected services. Use the registry to check whether a tool needs a runtime, verified site access, or an always-on host. To run checks on a schedule, use your existing monitoring or set up a tool that can run unattended.

Report the pages, tasks, and environments you checked and what’s missing. Automated scans catch some accessibility, security, and privacy problems. Search providers still decide whether to index a page or show a rich result, and AI products decide what to cite.

## Acknowledgments

Thanks to Corey Haines and the Marketing Skills contributors, Addy Osmani and the Web Quality Skills contributors, the WordPress Agent Skills contributors, the squirrelscan team, and the Agent Skills contributors. The toolkit’s instructions and templates are original. The registry links to the upstream guides and their licenses. [Upstream Skills](skills/website-optimization/references/resources.md#upstream-skills)

Thanks also to the maintainers of SquirrelScan, Lighthouse, Playwright, axe-core, WP-CLI, Lychee, Uptime Kuma, Google Search Console, and SerpBear. [Tool registry](skills/website-optimization/references/resources.md#optional-tools)
