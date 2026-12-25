# XSI-Ai paid Apify Actors — Bruno collection

Importable [Bruno](https://www.usebruno.com/) collection for the 22 paid XSI-Ai Apify Actors.
This is an API-client collection, not an n8n workflow.

The buyer uses their own Apify token and pays on Apify. No Base USDC wallet is required. `maxTotalChargeUsd=1` caps the charge of each run.

[![Fetch in Bruno](https://fetch.usebruno.com/button.svg)](https://fetch.usebruno.com?url=https%3A%2F%2Fgithub.com%2Fxsi-hq%2Fpaid-apify-bruno.git)

Public page: https://xsi-hq.github.io/paid-apify-bruno/

## Open in Bruno

1. Click **Fetch in Bruno**, or clone `https://github.com/xsi-hq/paid-apify-bruno.git` and open the folder in Bruno.
2. Select the environment **Buyer**.
3. Set the secret `APIFY_TOKEN` to your own Apify token.
4. Send one request. Sending a request starts a paid Actor run on your Apify account.

## Requests

| Actor | Bruno request | curl / Node / Python |
| --- | --- | --- |
| [AI Agent & AI Search Readiness Audit: llms.txt, Schema](https://apify.com/xsi/agent-readiness-audit) | [`agent-readiness-audit.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/agent-readiness-audit.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/agent-readiness-audit) |
| [Agent Skills Discovery: SKILL.md Index Finder](https://apify.com/xsi/agent-skills-discovery) | [`agent-skills-discovery.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/agent-skills-discovery.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/agent-skills-discovery) |
| [Agent Tool Schema Linter: Strict, MCP, Anthropic, Gemini](https://apify.com/xsi/agent-tool-schema-linter) | [`agent-tool-schema-linter.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/agent-tool-schema-linter.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/agent-tool-schema-linter) |
| [AGENTS.md Validator: Coding-Agent Instructions QA](https://apify.com/xsi/agents-md-validator) | [`agents-md-validator.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/agents-md-validator.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/agents-md-validator) |
| [Career Site Jobs API: Company Job Postings Feed](https://apify.com/xsi/ats-jobs-api) | [`ats-jobs-api.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/ats-jobs-api.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/ats-jobs-api) |
| [C2PA & AI Disclosure Validator: Credentials, IPTC, Diff](https://apify.com/xsi/c2pa-ai-disclosure-validator) | [`c2pa-ai-disclosure-validator.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/c2pa-ai-disclosure-validator.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/c2pa-ai-disclosure-validator) |
| [Domain Availability Checker: RDAP Lookup & Expiry](https://apify.com/xsi/domain-rdap-checker) | [`domain-rdap-checker.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/domain-rdap-checker.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/domain-rdap-checker) |
| [ERC-8004 Agent Registration Validator](https://apify.com/xsi/erc8004-agent-registration-validator) | [`erc8004-agent-registration-validator.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/erc8004-agent-registration-validator.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/erc8004-agent-registration-validator) |
| [Federal Register and eCFR for AI Agents](https://apify.com/xsi/federal-register-ecfr-for-agents) | [`federal-register-ecfr-for-agents.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/federal-register-ecfr-for-agents.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/federal-register-ecfr-for-agents) |
| [MCP Conformance & Interop QA: Auth, Staging vs Prod](https://apify.com/xsi/mcp-remote-conformance-interop-qa) | [`mcp-remote-conformance-interop-qa.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/mcp-remote-conformance-interop-qa.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/mcp-remote-conformance-interop-qa) |
| [MCP Server Card Validator: .well-known/mcp.json QA](https://apify.com/xsi/mcp-server-card-validator) | [`mcp-server-card-validator.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/mcp-server-card-validator.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/mcp-server-card-validator) |
| [MCP Tool Change & Agent Skills Security Monitor](https://apify.com/xsi/mcp-tool-change-monitor) | [`mcp-tool-change-monitor.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/mcp-tool-change-monitor.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/mcp-tool-change-monitor) |
| [OAuth Protected Resource Validator for MCP (RFC 9728)](https://apify.com/xsi/oauth-protected-resource-validator) | [`oauth-protected-resource-validator.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/oauth-protected-resource-validator.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/oauth-protected-resource-validator) |
| [Official Company Registries: France SIRENE + GLEIF LEI](https://apify.com/xsi/official-company-registries) | [`official-company-registries.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/official-company-registries.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/official-company-registries) |
| [OpenAPI Spec Finder & Breaking-Change Diff + Agent Tools](https://apify.com/xsi/openapi-spec-finder-diff) | [`openapi-spec-finder-diff.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/openapi-spec-finder-diff.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/openapi-spec-finder-diff) |
| [PDF to Markdown for AI & RAG: Tables, OCR, Chunks](https://apify.com/xsi/pdf-to-markdown) | [`pdf-to-markdown.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/pdf-to-markdown.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/pdf-to-markdown) |
| [SaaS Pricing Page Extractor: Plans, Prices & Limits to JSON](https://apify.com/xsi/saas-pricing-page-extractor) | [`saas-pricing-page-extractor.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/saas-pricing-page-extractor.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/saas-pricing-page-extractor) |
| [Sitemap URL Extractor: All URLs, Lastmod & Status](https://apify.com/xsi/sitemap-url-extractor) | [`sitemap-url-extractor.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/sitemap-url-extractor.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/sitemap-url-extractor) |
| [Tech Stack Detector: BuiltWith & Wappalyzer Alternative](https://apify.com/xsi/tech-stack-detector) | [`tech-stack-detector.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/tech-stack-detector.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/tech-stack-detector) |
| [Web Bot Auth Monitor: JWKS, Agent Card, Key Health](https://apify.com/xsi/web-bot-auth-identity-monitor) | [`web-bot-auth-identity-monitor.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/web-bot-auth-identity-monitor.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/web-bot-auth-identity-monitor) |
| [Website Brand Kit: Logo, Colors, Fonts & Socials](https://apify.com/xsi/website-brand-kit) | [`website-brand-kit.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/website-brand-kit.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/website-brand-kit) |
| [x402 Payment Verifier: 402, Bazaar, Expected vs Observed](https://apify.com/xsi/x402-payment-requirements-verifier) | [`x402-payment-requirements-verifier.bru`](https://github.com/xsi-hq/paid-apify-bruno/blob/main/x402-payment-requirements-verifier.bru) | [examples](https://github.com/xsi-hq/paid-apify-examples/tree/main/x402-payment-requirements-verifier) |

## Links

- Public catalog: https://xsi-hq.github.io/paid-apify-catalog/
- Client examples: https://github.com/xsi-hq/paid-apify-examples
- Postman collection: https://github.com/xsi-hq/paid-apify-postman
- Public site: https://xsi-ai.com
