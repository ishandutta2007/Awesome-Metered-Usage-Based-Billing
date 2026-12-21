![Awesome Metered & Usage-Based Billing](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Metered & Usage-Based Billing

## 🌐 Top Metered & Usage-Based Billing Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Event Metering, Pricing Models & Self-Hosted Billing Engines*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Metered & Usage-Based Billing**. These tools turn high-volume usage events—API calls, tokens consumed, storage GB, compute seconds—into real-time balances, entitlements, and invoices, so products can charge for what customers actually use rather than a fixed seat count.



**Examples** include Stripe Usage-Based Billing, Orb, m3ter, Lago, Metronome, Amberflo, Stigg, Chargebee, Zuora, Togai, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **genuine open-source presence**, led by **OpenMeter** (Apache 2.0)—a real-time metering and billing engine built for AI, agentic, and DevTool monetization, with ClickHouse for usage aggregation and Kafka for event streaming . **Lago** provides a self-hostable billing platform with a clear distinction between **metered** (resets each period) and **recurring** (carries over) billable metrics . **Kill Bill** is the veteran open-source subscription billing platform (Apache 2.0)—in production since 2010, with usage metering, invoicing, payments, credits, tax, and dunning . The gap versus SaaS is **managed pricing iteration and enterprise governance**—Orb and Metronome provide pricing experimentation and revenue recognition depth that open-source engines approximate but do not fully replicate.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#open-source-github-projects)
- [🤝 How to Contribute](#how-to-contribute)
- [⭐ Star History](#star-history)
- [💖 Support](#support)
- [⚠️ Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global usage-based billing and subscription management market is estimated at **$7 billion to $11 billion+**, growing at an **11%–15%+ CAGR** driven by AI/LLM token metering and hybrid SaaS pricing. The sector is **moderately consolidated** at the legacy enterprise tier (e.g., Zuora, SAP, Oracle) but **fragmented and rapidly consolidating** at the modern developer-first layer, with major payment and CRM platforms actively acquiring pure-play metering startups (e.g., Stripe acquiring Metronome, Adyen acquiring Orb, Salesforce acquiring m3ter, and Zuora acquiring Togai).

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Usage-Based Billing](https://stripe.com/billing)** | Usage-based billing within Stripe Billing—metered subscriptions, tiered pricing, and usage records integrated with Stripe Payments. | **0.7% of billing volume** (pay-as-you-go, on top of standard 2.9% + $0.30 card processing). | **No permanent free tier** for production billing; supports configurable **API/sandbox testing** and custom trial periods (`trial_period_days`). | **$159B valuation** (~$6.8B 2025 revenue) |
| **[Chargebee](https://www.chargebee.com/)** | Subscription management platform with usage-based billing, tiered pricing, and revenue recognition. | **0.80% of billing volume** (Flow pay-as-you-go) or **~$599/mo** (Scale/Performance billed annually). | **Free sandbox & trial environment** for development/evaluation before committing to production billing. | **$3.5B valuation** (~$200M+ est. ARR) |
| **[Zuora](https://www.zuora.com/)** | Enterprise subscription billing—usage-based, hybrid, and consumption models with revenue recognition and ERP integration. | **Quote-based** (Launch/Enterprise tiers priced by ARR under management and modules). | **No permanent free tier**; offers **sales-administered sandbox/API trials** during POC evaluations. | **$1.7B valuation** (Silver Lake/GIC buyout; ~$430M–$450M TTM rev) |
| **[Metronome](https://www.metronome.com/)** | Usage-based billing platform focused on real-time revenue and pricing—metering, invoicing, and revenue recognition. | **0.8% of billing volume + $0.04 per 1,000 ingest events** (Starter tier). | **No permanent free tier** or self-serve trial; requires onboarding/sales conversation for Starter tier. | **~$1B valuation** (acquired by Stripe; ~$20M–$25M est. ARR) |
| **[Orb](https://www.orb.com/)** | Usage-based billing platform focused on pricing experimentation and revenue recognition without engineering changes. | **~$720/mo** estimated entry base fee (Core/Business; custom quotes by event volume, 0% revenue cut). | **No permanent free tier** for production usage; evaluation via sales demo/onboarding. | **$335M valuation** (acquired by Adyen) |
| **[m3ter](https://www.m3ter.com/)** | Usage-based billing and pricing platform for B2B SaaS—metering, pricing, and invoicing with real-time visibility. | **Custom enterprise pricing** (monthly platform fee + add-ons/integrations). | **No free trial** or self-serve tier; requires sales demo and Q2C scoping. | **$31.5M raised** (acquired by Salesforce; terms undisclosed) |
| **[Amberflo](https://www.amberflo.io/)** | Metering and billing platform—real-time usage metering, pricing, and invoicing for AI and cloud infrastructure. | **$99/mo** (Startup/Essential tier) or **$599/mo** (Growth) + variable usage fees. | **Free forever tier** including up to **1M meter events/month** for self-service ingestion and aggregation. | **$20M raised** (Series A; valuation undisclosed) |
| **[Lago (Cloud)](https://www.getlago.com/)** | Managed version of the open-source Lago platform—metered and recurring billable metrics, pricing plans, and invoicing. | **0.7% of billing volume + $20/1M events** (Launch) or **$12,000/yr min** (Scale, 0.6%). | **Free production allowance** on Launch: first **$100,000 in billings** and **5M events** free (plus free forever open-source self-hosting). | **Series A** (YC S21; valuation undisclosed) |
| **[Stigg](https://www.stigg.io/)** | Pricing and packaging platform—usage-based pricing, entitlements, and billing automation for SaaS and AI products. | **$399/mo** (Pro billed annually) or **$499/mo** (billed monthly) for 10k entities & 25M events. | **Free forever Build tier** including up to **10,000 managed entities** and **5M usage events/month**. | **~$8M–$15M+ est. valuation** (venture-backed) |
| **[Togai](https://www.togai.com/)** | Usage-based billing and pricing platform—metering, pricing, and invoicing for API and usage-based products. | **Custom quote-based** for paid/enterprise plans (integrated with Zuora suite). | **Free tier / self-service developer signup** to test event ingestion and metering pipelines before scaling. | **$3.1M raised** (acquired by Zuora; terms undisclosed) |



## 🛠️ Open-Source GitHub Projects

Sorted by GitHub stars (descending):

- **[Lago](https://github.com/getlago/lago)** [![GitHub stars](https://img.shields.io/github/stars/getlago/lago?style=social&color=white)](https://github.com/getlago/lago/stargazers)  
  **Open-source usage-based billing platform** (AGPL-3.0)—turns pricing and customer usage into invoices. **Core model**: **Products**, **Billable metrics**, **Rate Cards and Rates**, **Plans**, and **Contracts**. **Critical distinction**: **metered** billable metrics reset to zero at the end of each billing period; **recurring** metrics persist across periods and accumulate. **Best for**: teams wanting a self-hosted billing platform with clear metered vs. recurring semantics and rate-card-based pricing.

- **[Flexprice](https://github.com/flexprice/flexprice)** [![GitHub stars](https://img.shields.io/github/stars/flexprice/flexprice?style=social&color=white)](https://github.com/flexprice/flexprice/stargazers)  
  **Usage-based metering and billing for developers**—open-source and self-hostable, composable with existing payment processors (Stripe, Chargebee) rather than replacing them. **Best for**: teams wanting to add usage metering, credits, and pricing on top of existing billing infrastructure.

- **[Kill Bill](https://github.com/killbill/killbill)** [![GitHub stars](https://img.shields.io/github/stars/killbill/killbill?style=social&color=white)](https://github.com/killbill/killbill/stargazers)  
  **Open-source subscription billing and payments platform** (Apache 2.0)—**in production since 2010**. **Core capabilities**: catalogs and pricing, subscriptions, **usage metering**, invoicing, payments across gateways, credits, tax, and dunning. **Support model**: free to use with **no support and no SLA**—community help via mailing list and GitHub issues; **Aviate** is the enterprise edition with premium support. **Best for**: teams wanting a battle-tested, modular subscription billing platform with usage metering.

- **[OpenMeter](https://github.com/openmeterio/openmeter)** [![GitHub stars](https://img.shields.io/github/stars/openmeterio/openmeter?style=social&color=white)](https://github.com/openmeterio/openmeter/stargazers)  
  **Open-source metering and billing platform for AI, agentic, and DevTool monetization** (Apache 2.0). **Real-time metering**: ingest events in CloudEvents format, define meters with flexible aggregations (SUM, COUNT, AVG, MIN, MAX), and query usage in real time. **Architecture**: Go, PostgreSQL, ClickHouse, Kafka, TypeSpec. **Critical caveat**: **releases are beta and can include breaking changes**. **Best for**: teams wanting an Apache 2.0 metering and billing engine built for high-volume events and LLM cost tracking.

- **[Meteroid](https://github.com/meteroid-oss/meteroid)** [![GitHub stars](https://img.shields.io/github/stars/meteroid-oss/meteroid?style=social&color=white)](https://github.com/meteroid-oss/meteroid/stargazers)  
  **Open-source billing platform** designed for hybrid, subscription, and usage-based pricing models—offering end-to-end usage metering, plan definitions, credits, invoicing, and payments. **Best for**: teams looking for a modern open-source billing engine supporting hybrid usage + subscription workflows.

- **[Microsoft Metered Billing Accelerator](https://github.com/microsoft/metered-billing-accelerator)** [![GitHub stars](https://img.shields.io/github/stars/microsoft/metered-billing-accelerator?style=social&color=white)](https://github.com/microsoft/metered-billing-accelerator/stargazers)  
  **Open-source metering accelerator** designed for developers aggregating and reporting software usage data directly to marketplace metering APIs (such as the Microsoft Azure Marketplace SaaS metering service). **Best for**: ISVs publishing metered SaaS offers on Azure Marketplace.



**Frameworks for building custom systems**: For **real-time metering and billing for AI/DevTool products**, **OpenMeter** provides ClickHouse-backed usage aggregation, entitlements, prepaid credits, and LLM cost tracking—accepting beta releases . For **self-hosted billing with clear metered vs. recurring semantics**, **Lago** provides a product/metric/rate-card/plan/contract model with documented aggregation behavior . For **battle-tested subscription billing with usage metering**, **Kill Bill** offers a modular Apache 2.0 platform in production since 2010—with community support only on the open-source edition . **No open-source project matches Orb's pricing experimentation depth** or **Metronome's revenue recognition capabilities**—those are commercial capabilities built around pricing iteration and finance-grade reporting.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Metered-Usage-Based-Billing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Metered-Usage-Based-Billing&type=date&legend=top-left)

## 💖 Support

Thank you for checking out this curated list! If you find it useful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your team and community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Metered vs. recurring metrics are distinct**: Lago documents that **metered** billable metrics reset to zero each billing period—the customer is charged only for that period's usage . **Recurring** metrics persist across periods and accumulate . Not all aggregation types support recurring—`count_agg`, `max_agg`, and `latest_agg` are always metered . Verify your aggregation type before assuming carry-over behavior.

- **OpenMeter releases are beta**: The metering engine has run in production for years and processed billions of events, but **releases are beta and can include breaking changes**—review release notes and migration guides when upgrading .

- **Kill Bill has no support or SLA on the open-source edition**: It is free to use under Apache 2.0 with **no support and no SLA**—community help via mailing list and GitHub issues . **Aviate** is the enterprise edition with premium support .

- **OpenMeter is not a payment processor or tax engine**: It owns the path from raw usage to invoice—or only the parts your stack is missing—and works with your existing payment and tax providers . It is **not a bundled operator UI, payment processor, tax engine, or general-purpose accounting system** .



---



**Made for product managers, billing engineers, and developers evaluating metered and usage-based billing infrastructure.**  

Let's make usage-based billing choices more open, metric-aware, and honestly scoped.
