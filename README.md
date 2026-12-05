# GA4 AI Traffic Regex & Analytics Guardrails

Ready-to-use GA4 regex patterns and data-hygiene guardrails for tracking **AI referral/assistant traffic** and preventing common B2B analytics distortions.

## 1. GA4 Regex: AI Search & Assistant Referrers

Use in GA4 **Explorations**, **Custom Channel Groups** (`Session source` matches regex):

```regex
^.*(chatgpt\.com|chat\.openai\.com|perplexity\.ai|claude\.ai|gemini\.google\.com|copilot\.microsoft\.com|edgeservices\.bing\.com|poe\.com|you\.com|phind\.com|kagi\.com|meta\.ai|grok\.com).*$
```

### Why manual filters undercount AI traffic
1. Matching only `chatgpt.com` misses `copilot.microsoft.com`, `perplexity.ai`, `claude.ai`, `gemini.google.com`, and `edgeservices.bing.com`.
2. Case sensitivity or missing subdomain wildcards drops mobile/in-app referrals.

## 2. B2B Web Analytics Guardrails Checklist
- **Bot Traffic Separation:** Monitor engagement rate spikes/drops by country, ISP, and `0s` sessions—bot surges can artificially drag site-wide engagement from >50% down to <20%.
- **QA & Internal Lead Filtering:** Exclude staging domains, QA test emails, and internal IP ranges from CRM lead conversion KPIs so automated tests don't inflate conversion growth.
- **UTM & Direct Attribution Hygiene:** Track internal AI assistant widgets (e.g., `/ask-ai`) as dedicated events/segments to compare lead conversion rates against organic search.

## Author
**Natalia Mikhailova** — Senior Product Manager (Growth, Web Strategy & AI) · [LinkedIn](https://www.linkedin.com/in/natalia-mikhailova/)
