# Awesome-Metered-Usage-Based-Billing

# Top Metered & Usage-Based Billing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Event Metering, Pricing Models & Self-Hosted Billing Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Metered & Usage-Based Billing**. These tools turn high-volume usage events—API calls, tokens consumed, storage GB, compute seconds—into real-time balances, entitlements, and invoices, so products can charge for what customers actually use rather than a fixed seat count.

**Examples** include Stripe Usage-Based Billing, Orb, m3ter, Lago, Metronome, Amberflo, Stigg, Chargebee, Zuora, Togai, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, led by **OpenMeter** (Apache 2.0)—a real-time metering and billing engine built for AI, agentic, and DevTool monetization, with ClickHouse for usage aggregation and Kafka for event streaming . **Lago** provides a self-hostable billing platform with a clear distinction between **metered** (resets each period) and **recurring** (carries over) billable metrics . **Kill Bill** is the veteran open-source subscription billing platform (Apache 2.0)—in production since 2010, with usage metering, invoicing, payments, credits, tax, and dunning . The gap versus SaaS is **managed pricing iteration and enterprise governance**—Orb and Metronome provide pricing experimentation and revenue recognition depth that open-source engines approximate but do not fully replicate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Usage-Based Billing](https://stripe.com/billing)**  
  Usage-based billing within Stripe Billing—metered subscriptions, tiered pricing, and usage records that feed invoice generation. Integrated with Stripe Payments for collection.

- **[Orb](https://www.orb.com/)**  
  Usage-based billing platform focused on pricing experimentation and revenue recognition—define meters, pricing models, and iterate on pricing without engineering changes.

- **[m3ter](https://www.m3ter.com/)**  
  Usage-based billing and pricing platform for product-led growth companies—metering, pricing, and invoicing with real-time visibility.

- **[Lago (Cloud)](https://www.getlago.com/)**  
  Managed version of the open-source Lago platform—usage-based billing with metered and recurring billable metrics, pricing plans, and invoicing .

- **[Metronome](https://www.metronome.com/)**  
  Usage-based billing platform focused on real-time revenue and pricing—metering, invoicing, and revenue recognition for usage-based businesses.

- **[Amberflo](https://www.amberflo.io/)**  
  Metering and billing platform—real-time usage metering, pricing, and invoicing with a focus on AI and cloud infrastructure monetization.

- **[Stigg](https://www.stigg.io/)**  
  Pricing and packaging platform—usage-based pricing, entitlements, and billing automation for SaaS and AI products.

- **[Chargebee](https://www.chargebee.com/)**  
  Subscription management platform with usage-based billing capabilities—metered billing, tiered pricing, and revenue recognition.

- **[Zuora](https://www.zuora.com/)**  
  Enterprise subscription billing—usage-based, hybrid, and consumption models with revenue recognition and ERP integration.

- **[Togai](https://www.togai.com/)**  
  Usage-based billing and pricing platform—metering, pricing, and invoicing for API and usage-based products.

## Open-Source GitHub Projects

- **[OpenMeter](https://github.com/openmeterio/openmeter)**  
  **Open-source metering and billing platform for AI, agentic, and DevTool monetization** (Apache 2.0) . **Real-time metering**: ingest events in CloudEvents format, define meters with flexible aggregations (SUM, COUNT, AVG, MIN, MAX), and query usage in real time . **Usage-based billing**: generate invoices from metered usage—tiered, graduated, and flat-fee pricing with automated invoice lifecycle . **Usage limits and entitlements**: enforce quotas per feature with real-time balance tracking, boolean feature flags, and grace periods . **Prepaid credits**: paid or promotional credit grants with priority-based burn-down and expiration . **LLM cost tracking**: first-class support for metering AI token usage and computing model-specific costs . **Architecture**: Go, PostgreSQL (billing/subscriptions/entitlements), ClickHouse (real-time usage aggregation), Kafka (event streaming), TypeSpec (API-first design) . **Self-hosted**: Docker Compose quickstart; Helm chart for Kubernetes . **Critical caveat**: **releases are beta and can include breaking changes**—review release notes and migration guides when upgrading . **Best for**: teams wanting an Apache 2.0 metering and billing engine built for high-volume events—accepting beta release cadence.

- **[Lago](https://github.com/getlago/lago)**  
  **Open-source usage-based billing platform**—turns pricing and customer usage into invoices . **Core model**: **Products** (what you sell), **Billable metrics** (how usage is measured), **Rate Cards and Rates** (pricing), **Plans** (reusable offers), and **Contracts** (billing terms for a customer) . **Critical distinction**: **metered** billable metrics reset to zero at the end of each billing period (customer charged only for that period's usage); **recurring** metrics persist across periods and accumulate . **Aggregation types**: `sum_agg`, `unique_count_agg`, `weighted_sum_agg` can be recurring; `count_agg`, `max_agg`, `latest_agg` are always metered . **Pricing example**: $100/month fixed + $0.01 per API call → 2,000 calls = $120 before tax . **Best for**: teams wanting a self-hosted billing platform with clear metered vs. recurring semantics and rate-card-based pricing.

- **[Kill Bill](https://github.com/killbill/killbill)**  
  **Open-source subscription billing and payments platform** (Apache 2.0)—**in production since 2010** . **Core capabilities**: catalogs and pricing, subscriptions, **usage metering**, invoicing, payments across gateways, credits, tax, and dunning . **Modular architecture**: disable functionality you don't need or replace with existing systems; plugins extend without forking the core . **Deployment**: on-premises or cloud; scales as subscription business grows . **Multi-tenancy**: manage multiple customers under a single instance . **Admin console**: Kaui provides subscription, invoice, payment, and tenant management . **Support model**: free to use with **no support and no SLA**—community help via mailing list and GitHub issues; **Aviate** is the enterprise edition with premium support . **Best for**: teams wanting a battle-tested, modular subscription billing platform with usage metering—accepting no vendor SLA on the open-source edition.

### Additional Strong Open-Source Options

- **Flexprice** — Usage-based metering and billing for developers—open-source and self-hostable, composable with existing payment processors (Stripe, Chargebee) rather than replacing them . **Best for**: teams wanting to add usage metering and pricing on top of existing billing infrastructure.

**Frameworks for building custom systems**: For **real-time metering and billing for AI/DevTool products**, **OpenMeter** provides ClickHouse-backed usage aggregation, entitlements, prepaid credits, and LLM cost tracking—accepting beta releases . For **self-hosted billing with clear metered vs. recurring semantics**, **Lago** provides a product/metric/rate-card/plan/contract model with documented aggregation behavior . For **battle-tested subscription billing with usage metering**, **Kill Bill** offers a modular Apache 2.0 platform in production since 2010—with community support only on the open-source edition . **No open-source project matches Orb's pricing experimentation depth** or **Metronome's revenue recognition capabilities**—those are commercial capabilities built around pricing iteration and finance-grade reporting.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Metered vs. recurring metrics are distinct**: Lago documents that **metered** billable metrics reset to zero each billing period—the customer is charged only for that period's usage . **Recurring** metrics persist across periods and accumulate . Not all aggregation types support recurring—`count_agg`, `max_agg`, and `latest_agg` are always metered . Verify your aggregation type before assuming carry-over behavior.
- **OpenMeter releases are beta**: The metering engine has run in production for years and processed billions of events, but **releases are beta and can include breaking changes**—review release notes and migration guides when upgrading .
- **Kill Bill has no support or SLA on the open-source edition**: It is free to use under Apache 2.0 with **no support and no SLA**—community help via mailing list and GitHub issues . **Aviate** is the enterprise edition with premium support .
- **OpenMeter is not a payment processor or tax engine**: It owns the path from raw usage to invoice—or only the parts your stack is missing—and works with your existing payment and tax providers . It is **not a bundled operator UI, payment processor, tax engine, or general-purpose accounting system** .

---

**Made for product managers, billing engineers, and developers evaluating metered and usage-based billing infrastructure.**  
Let's make usage-based billing choices more open, metric-aware, and honestly scoped.
