# Juan Mojica

WordPress and WooCommerce developer moving into AI integration work. Based in Costa Rica, remote since 2013, fluent in English and Spanish.

For 13 years I've supported and built on a wide range of client sites: custom plugins and child themes, WooCommerce and ERP/CRM integrations, payment and checkout problems, hosting and performance issues, and security cleanups. Now I'm putting that experience into connecting AI models to the systems businesses already use.

## Main project: BrokenPress

**[BrokenPress](https://github.com/jPdeveloper26/brokenpress)** generates broken WordPress sites for training and evaluating AI agents on real support work. An agent gets only the customer's ticket and a set of tools (WP-CLI, the error log, page fetches, file reads). It has to investigate over many steps and fix the real cause. Then it's scored on three things: whether the problem is gone, whether anything else on the site changed, and whether it named the right root cause.

- Eight fault families from common support tickets: plugin conflicts, a must-use plugin fatal error, spam signups, URL mismatches, stuck maintenance mode, damaged admin roles, a hacked site, and missed scheduled posts.
- Each family has a reference fix and at least four plausible wrong fixes. A soundness check proves the reference fixes work and the wrong ones fail: 400/400 locally, and every family also passes on WP-Bench's official Docker image.
- It runs any OpenAI-compatible model, local or hosted. First baseline: Qwen3 8B, run locally, resolved 0 of 8 sites. It often found the cause but rarely acted, and in 6 of 8 episodes it reported fixes it never made ([write-up](https://github.com/jPdeveloper26/brokenpress/blob/main/results/baseline-qwen3-8b.md)).
- Packaged for [OpenEnv](https://huggingface.co/docs/openenv) (passes `openenv validate`), with a public Docker image: `docker run -p 8000:8000 ghcr.io/jpdeveloper26/brokenpress-env:latest`.

Related: [wp-troubleshoot-bench](https://github.com/jPdeveloper26/wp-troubleshoot-bench), a one-shot troubleshooting suite in the format of [WP-Bench](https://github.com/WordPress/wp-bench), the official WordPress AI benchmark, proposed upstream in [WordPress/wp-bench#102](https://github.com/WordPress/wp-bench/issues/102).

## Open-source contributions

- [WooCommerce #72862](https://github.com/woocommerce/woocommerce/pull/72862): deleting a tax class could remove the tax rates of another class with a similar name, such as `1` and `001`. Approved by a WooCommerce maintainer after testing.
- [WooCommerce #72856](https://github.com/woocommerce/woocommerce/pull/72856): with HPOS caching, an order written while it was being read could stay cached with old data. In review.
- [WordPress core #17257](https://github.com/WordPress/wordpress-develop/pull/17257): network options couldn't be updated when the object cache outlived their database row ([Trac #63594](https://core.trac.wordpress.org/ticket/63594)).
- Test reports on WordPress core patches in Trac.

Each fix comes with regression tests that fail without it.

## AI integration projects

All of these, BrokenPress included, were built with Claude (Anthropic's AI model). I defined each problem and its requirements from real support and maintenance work, Claude wrote the code and tests, and I reviewed and tested them. Each README explains how it works and the design decisions.

| Project | What it does |
|---|---|
| [repro-agent](https://github.com/jPdeveloper26/repro-agent) | Agent that turns a WordPress bug report into a verified Playground blueprint that shows the bug. Every reproduction is run before it is accepted. The eval set has 10 real core bugs, and each submitted blueprint is re-run on the release that fixed the bug, so a check that always says "reproduced" fails |
| [trac-tester](https://github.com/jPdeveloper26/trac-tester) | Tests a WordPress core patch from a Trac ticket in Playground, without and with the patch, and drafts the Trac test report from the recorded results. A model can write the check; its verdicts must match the results. Built after testing nine core patches by hand, three of which missed a case |
| [wp-mcp-server](https://github.com/jPdeveloper26/wp-mcp-server) | MCP server that lets Claude check a WordPress and WooCommerce site: orders, products, plugin updates, Site Health. Read-only by default, with optional write tools that need a preview and approval. Includes an agent loop with step and cost limits. Listed on [Glama](https://glama.ai/mcp/servers/jPdeveloper26/wp-mcp-server) with an A grade for tool quality |
| [wp-support-rag](https://github.com/jPdeveloper26/wp-support-rag) | Support assistant that answers only from a help center, cites its sources and escalates when unsure, with an eval suite that tracks retrieval and answer quality |
| [support-email-to-ticket](https://github.com/jPdeveloper26/support-email-to-ticket) | Turns raw customer emails into validated JSON tickets using Claude tool use with a strict schema |
| [support-email-to-ticket-py](https://github.com/jPdeveloper26/support-email-to-ticket-py) | The same tool in Python with Pydantic, with a TypeScript vs Python comparison |
| [wp-api-client](https://github.com/jPdeveloper26/wp-api-client) | Typed TypeScript client and CLI for the WordPress.org plugins API, my first TypeScript project |

## WordPress plugins

[One-Click Site Health Fixer](https://github.com/jPdeveloper26/One-Click-Site-Health-Fixer) ·
[Update Manager](https://github.com/jPdeveloper26/update-manager) ·
[Sensitive Data Scanner](https://github.com/jPdeveloper26/sensitive-data-scanner) ·
[Resource Usage Analyzer](https://github.com/jPdeveloper26/resource-usage-analyzer) ·
[Broken Shortcode Finder](https://github.com/jPdeveloper26/Broken-Shortcode-Finder) ·
[Guest Checkout Blocker by Product Type](https://github.com/jPdeveloper26/guest-checkout-blocker-by-product-type) ·
[Admin UI Night Mode](https://github.com/jPdeveloper26/admin-ui-night-mode)

## Skills

**AI integration:** Claude API, tool use and structured outputs, MCP servers, RAG, evals, agent environments and benchmarks, prompt-injection defenses
**Languages:** PHP, JavaScript, TypeScript, Python, SQL
**WordPress:** plugin and theme development, WooCommerce, ACF, Elementor, REST API, performance, security
**Integrations:** REST APIs, webhooks, payment gateways, HubSpot, Salesforce, Zapier, ERP and CRM sync
**Hosting:** WP Engine, Kinsta, SiteGround, Cloudways, Pantheon, cPanel, staging and migrations

## Contact

[Upwork profile](https://www.upwork.com/freelancers/~019a8bb3a7a060bee2)
