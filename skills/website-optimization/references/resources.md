# Upstream Resource Registry

Pick a guide or tool that answers a question you have about the site. Before you use a tool, check what it needs to run, what access it requires, where it sends data, and what it costs. If a guide or tool is unavailable, use what you have and record what you could not check.

## Upstream Skills

Use the parts of each guide that fit the job. Get explicit approval before applying changes to a live site.

### Marketing Skills

Plan which pages you need and how people will find them with [site-architecture](https://github.com/coreyhaines31/marketingskills/blob/main/skills/site-architecture/SKILL.md). Check how search and AI products see the site with [seo-audit](https://github.com/coreyhaines31/marketingskills/blob/main/skills/seo-audit/SKILL.md), [ai-seo](https://github.com/coreyhaines31/marketingskills/blob/main/skills/ai-seo/SKILL.md), and [schema](https://github.com/coreyhaines31/marketingskills/blob/main/skills/schema/SKILL.md).

For planning and writing pages, use [content-strategy](https://github.com/coreyhaines31/marketingskills/blob/main/skills/content-strategy/SKILL.md) and [copywriting](https://github.com/coreyhaines31/marketingskills/blob/main/skills/copywriting/SKILL.md). For improving and measuring conversion, see [cro](https://github.com/coreyhaines31/marketingskills/blob/main/skills/cro/SKILL.md) and [analytics](https://github.com/coreyhaines31/marketingskills/blob/main/skills/analytics/SKILL.md).

By Corey Haines and contributors. [Repository](https://github.com/coreyhaines31/marketingskills) · [MIT License](https://github.com/coreyhaines31/marketingskills/blob/main/LICENSE)

### Web Quality Skills

Start with [web-quality-audit](https://github.com/addyosmani/web-quality-skills/blob/main/skills/web-quality-audit/SKILL.md) for a broad site review. If you’ve already found a problem, go directly to [performance](https://github.com/addyosmani/web-quality-skills/blob/main/skills/performance/SKILL.md), [core-web-vitals](https://github.com/addyosmani/web-quality-skills/blob/main/skills/core-web-vitals/SKILL.md), [accessibility](https://github.com/addyosmani/web-quality-skills/blob/main/skills/accessibility/SKILL.md), or [best-practices](https://github.com/addyosmani/web-quality-skills/blob/main/skills/best-practices/SKILL.md).

By Addy Osmani and contributors. [Repository](https://github.com/addyosmani/web-quality-skills) · [MIT License](https://github.com/addyosmani/web-quality-skills/blob/main/LICENSE)

### WordPress Agent Skills

Use [wp-project-triage](https://github.com/WordPress/agent-skills/blob/trunk/skills/wp-project-triage/SKILL.md) to see how the site is set up. The guides cover [blocks](https://github.com/WordPress/agent-skills/blob/trunk/skills/wp-block-development/SKILL.md), [block themes](https://github.com/WordPress/agent-skills/blob/trunk/skills/wp-block-themes/SKILL.md), [plugins](https://github.com/WordPress/agent-skills/blob/trunk/skills/wp-plugin-development/SKILL.md), and [WP-CLI and site administration](https://github.com/WordPress/agent-skills/blob/trunk/skills/wp-wpcli-and-ops/SKILL.md). Make sure the guide applies to the version of WordPress the site runs. For other content management systems, start with their documentation and the admin tools you already have.

By WordPress contributors. [Repository](https://github.com/WordPress/agent-skills) · [GPL-2.0-or-later License](https://github.com/WordPress/agent-skills/blob/trunk/LICENSE)

### SquirrelScan Skills

Use the [squirrelscan setup guide](https://github.com/squirrelscan/skills/blob/main/skills/squirrelscan/SKILL.md) and [audit-website](https://github.com/squirrelscan/skills/blob/main/skills/audit-website/SKILL.md) when you need to crawl and compare many pages. For a specific check, use [broken-link-checker](https://github.com/squirrelscan/skills/blob/main/skills/broken-link-checker/SKILL.md), [structured-data-audit](https://github.com/squirrelscan/skills/blob/main/skills/structured-data-audit/SKILL.md), or [agent-experience-audit](https://github.com/squirrelscan/skills/blob/main/skills/agent-experience-audit/SKILL.md).

By squirrelscan and contributors. [Repository](https://github.com/squirrelscan/skills) · [MIT License](https://github.com/squirrelscan/skills/blob/main/LICENSE)

## Optional Tools

Reuse your crawler's link report. Use a file link checker only if you also need to check documents or build output.

| Tool | Add it when | Requirements, limits, and fallback |
| --- | --- | --- |
| [SquirrelScan](https://github.com/squirrelscan/squirrelscan) | You need to crawl many pages or compare two scans. | Confirm the crawl scope and use the local `squirrel` command in offline mode when available. Signed-in scans can spend credits, publish reports, or turn on recurring audits. Get approval for those effects. For a small sample, use a browser or HTTP checks and read the sitemap. |
| [Google Lighthouse](https://github.com/GoogleChrome/lighthouse) | You need to repeat a lab test under the same conditions and compare results. | The command-line interface (CLI) needs compatible versions of Node.js and Chrome. Use browser traces to investigate specific slowdowns. For real-user data, use Search Console, the Chrome User Experience Report (CrUX), or the monitoring you already have. |
| [Playwright](https://github.com/microsoft/playwright) | You need to test a task such as checkout across browsers, screen sizes, or accounts. | Needs the package for your language, browser binaries, and test data. Reuse the site’s test runner if it can do the job. For a one-off check, walk through the steps in a browser. |
| [axe-core](https://github.com/dequelabs/axe-core) | You need to run the same accessibility rules each time on a screen or state, such as an open menu. | Runs in a browser and can use your existing tests. Use any accessibility scan you already have to find the first issues. Check keyboard access, reflow, and assistive technology manually as well. |
| [WP-CLI](https://wordpress.org/cli/) | You need to list what’s installed, script WordPress work, or target one site in a multisite setup. | Needs compatible PHP and WordPress versions and the appropriate access. Confirm which site and environment you’re working on. Use WordPress admin or an authorized connector for work it can handle. |
| [Lychee](https://github.com/lycheeverse/lychee) | You need to check links in source files, build output, or a list of URLs on each build. | Use the standalone binary or a packaged integration. A browser or HTTP check is enough for a few links. Confirm `403`, `429`, and temporary failures separately. Use a browser to check links generated by JavaScript. |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | You need independent uptime, certificate, or endpoint checks your current alerts don’t cover. | Needs an always-on host, persistent storage, and somewhere to send alerts. Reuse the web host’s monitoring if it can do the job. A successful check shows the site was reachable from the location that ran it. |
| [Google Search Console](https://search.google.com/search-console/about) | You want to know what Google indexed, how the site did in Google Search, or what field performance it recorded. | Needs access to the verified property through the interface, a connector, or the API. Search Analytics covers Google and can omit rows. The URL Inspection API reports on the indexed version. Use a browser or HTTP check to see what the page does now. |
| [SerpBear](https://github.com/towfiqi/serpbear) | You need to check rank over time for the same keywords and markets. | Needs a host and a compatible search data provider or proxy. Check price and usage terms. Rankings vary by location, device, and time. For actual Google impressions and clicks, use Search Console if you have access. |

## Standards and Provider Guidance

- Follow the [Agent Skills Specification](https://agentskills.io/specification) for the skill format and the [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/) for accessibility criteria.
- Check how the performance metrics are defined and which users and pages the data covers. [Web Vitals](https://web.dev/articles/vitals) · [CrUX Methodology](https://developer.chrome.com/docs/crux/methodology)
- Check what Google reports about indexing and search. [URL Inspection API](https://developers.google.com/webmaster-tools/v1/urlInspection.index/inspect) · [Search Analytics API](https://developers.google.com/webmaster-tools/v1/searchanalytics/query)
- Read Google's advice on local ranking. [Business Profile Local Ranking Guide](https://support.google.com/business/answer/7091)
- Check Schema.org markup and Google rich result eligibility with the appropriate tests. For private pages, run a local check or use code input if you have permission to share that code. [Schema Markup Validator](https://validator.schema.org/) · [Rich Results Test](https://search.google.com/test/rich-results)

## AI and Crawler Guidance

Use the robots protocol and the current documentation for each provider in scope. The provider documents below give examples of different crawler purposes and settings. Check the provider's rules before applying them to a site.

- [Robots Exclusion Protocol (RFC 9309)](https://www.rfc-editor.org/info/rfc9309/)
- [llms.txt Proposal](https://llmstxt.org/)
- [Anthropic Crawler Guidance](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler)
- [Google Crawler Guidance](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers) and [AI Optimization Guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)
- [OpenAI Crawler Guidance](https://developers.openai.com/api/docs/bots)

## Maintain Links

Check all external links before each release and every three months during regular maintenance. Use a browser or an existing link checker. Follow redirects and confirm that the final page, file, or section still answers the question. For upstream skills, confirm the current file path and license.

Retry rate limits and temporary errors. Check blocked responses in a browser before you mark a link broken. Replace outdated links with the current official destination. Remove links that have no suitable replacement. Record the date, changes, and unresolved links in the maintenance commit or review notes.
