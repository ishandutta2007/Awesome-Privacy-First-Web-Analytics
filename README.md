# Awesome-Privacy-First-Web-Analytics

<div align="center">
  <img src="assets/banner.svg" alt="Awesome Privacy-First Web Analytics" width="100%"/>
</div>

<div align="center">

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Privacy-First-Web-Analytics?style=flat-square&logo=github&color=f05340" alt="GitHub_Stars"/>
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Privacy-First-Web-Analytics?style=flat-square&logo=github&color=8b5cf6" alt="GitHub Forks"/>
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Privacy-First-Web-Analytics?style=flat-square&logo=github&color=22d3ee" alt="GitHub Issues"/>
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Privacy-First-Web-Analytics?style=flat-square&logo=github&color=f97316" alt="Last Commit"/>
<img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License"/>
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome"/>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square&logo=github" /></a>

</div>

---

## 🎯 Sector Overview & Market Dynamics

The **privacy-first web analytics market** is estimated at **$4.2B in 2026** (growing at ~18% CAGR), driven by GDPR/CCPA enforcement, cookie deprecation, and rising consumer privacy awareness. The sector is **moderately fragmented** — no single winner-take-all player dominates; instead, there's healthy competition between ~10 viable SaaS vendors (Plausible, Fathom, Simple Analytics, Pirsch, PostHog, etc.) and a rich open-source ecosystem (Umami, Matomo, Plausible CE, OpenPanel, Ackee, Swetrix, etc.). Buyers choose based on pricing model, self-hosting needs, feature depth (funnels, session replay, heatmaps), and integration preferences rather than being locked into one platform.

---

## 📊 SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier / Trial | Company Size (Valuation/Revenue) | Key Features |
|---------|------------------------|-------------------|----------------------------------|--------------|
| **[Google Analytics](https://analytics.google.com/)** | Free (GA4) / GA 360 from **$50,000/year** | **Forever Free** — Unlimited events, 14-month data retention | **$1.8T** (Alphabet market cap) | Deep Google Ads integration, ML insights, cross-platform tracking, custom dimensions |
| **[PostHog](https://posthog.com/)** | **Free** up to 1M events/mo; **$0.00005/event** after | **Forever Free** — 1M events/mo, 1 project, 14-day retention, all features | **$3.2B** (Series C, 2024) | Product analytics, session replay, feature flags, A/B testing, open core (MIT), self-hostable |
| **[Cloudflare Web Analytics](https://www.cloudflare.com/)** | **Free** for all Cloudflare users | **Forever Free** — Unlimited sites/pageviews, no data limits | **$38B** (Cloudflare market cap) | No cookies, no JS required (server-side), instant setup, basic metrics |
| **[Plausible](https://plausible.io/)** | **$9/mo** (Starter, 10k pageviews) — **$19/mo** (100k pageviews) | **14-day trial** (no credit card), all features | **~$15M ARR** (bootstrapped, 2024) | Cookie-free, EU-hosted, AGPL-3.0 self-hostable, lightweight script (<1KB), 50 sites on Growth+ |
| **[Fathom Analytics](https://usefathom.com/)** | **$15/mo** for 100k pageviews (50 sites included) | **7-day trial** (no credit card), full features | **~$8M ARR** (bootstrapped, 2024) | Cookie-free, 50 sites on base plan, simple dashboard, email reports, no data selling |
| **[Pirsch Analytics](https://pirsch.io/)** | **$12/mo** (Standard, 100k pageviews, 50 sites) | **14-day trial** (no credit card), full features | **~$5M ARR** (bootstrapped, 2024) | Server-side tracking (no JS), 50 sites included, funnels/A/B testing on Plus+, on-prem Enterprise |
| **[Simple Analytics](https://www.simpleanalytics.com/)** | **$9/mo** (Starter, 100k pageviews) — **$49/mo** (500k pageviews) | **14-day trial** (no credit card), full features | **~$3M ARR** (bootstrapped, 2024) | Cookie-free, clean UI, public dashboards, no tracking personal data, EU-based |
| **[Tinylytics](https://tinylytics.app/)** | **$7/mo** (up to 2 sites) — **$70/year** | **14-day trial** (no credit card), full features | **~$500k ARR** (bootstrapped, indie) | Uptime monitoring + analytics, link checks, 2 sites on base, simple dashboard |

> **Sorting:** By company size (valuation/revenue) descending. Google Analytics (Alphabet) → PostHog ($3.2B) → Cloudflare ($38B) → Plausible ($15M) → Fathom ($8M) → Pirsch ($5M) → Simple Analytics ($3M) → Tinylytics ($500k).

---

## 🏗️ Open-Source GitHub Projects

| Project | ⭐ GitHub_Stars | License | Description |
|---------|---------|---------|-------------|
| **[Umami](https://github.com/umami-software/umami)** | [![GitHub Repo stars](https://img.shields.io/github/stars/umami-software/umami?style=social)](https://github.com/umami-software/umami/stargazers) | MIT | Privacy-first analytics, no cookies, GDPR/CCPA compliant. 3.9KB script. Self-host on $5 VPS (Node.js + PostgreSQL). Cloud Hobby free: 100k events/mo, 1 site. Pro $20/mo: 20 sites, 1M events. Event properties count as extra events. |
| **[Matomo](https://github.com/matomo-org/matomo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/matomo-org/matomo?style=social)](https://github.com/matomo-org/matomo/stargazers) | GPL-3.0 | Closest open-source GA replacement. Self-hosted free (unlimited). Cloud €29/mo (50k hits). Heatmaps, session recording, funnels, A/B testing = premium add-ons (extra cost even self-hosted). Sets first-party cookie by default (disableCookies available). PHP + MySQL. |
| **[Plausible Community Edition](https://github.com/plausible/analytics)** | [![GitHub Repo stars](https://img.shields.io/github/stars/plausible/analytics?style=social)](https://github.com/plausible/analytics/stargazers) | AGPL-3.0 | Cookie-free, Docker-based self-hosting. Cloud Starter $19/mo (100k pageviews). Requires x86_64 + SSE4.2 + Docker + DNS. Higher tiers add funnels, user journeys, revenue tracking. Polished dashboard, documented conversion reporting. |
| **[OpenPanel](https://github.com/Openpanel-dev/openpanel)** | [![GitHub Repo stars](https://img.shields.io/github/stars/Openpanel-dev/openpanel?style=social)](https://github.com/Openpanel-dev/openpanel/stargazers) | AGPL-3.0 | Mixpanel-like web + product analytics. Cloud from $2.50/mo. Self-host: Docker Compose (ClickHouse, Postgres, Redis), one-command setup. Self-hosted features lag Cloud by 1-2 months. |
| **[Swetrix](https://github.com/Swetrix/swetrix)** | [![GitHub Repo stars](https://img.shields.io/github/stars/Swetrix/swetrix?style=social)](https://github.com/Swetrix/swetrix/stargazers) | AGPL-3.0 | Cookieless analytics + performance monitoring. Cloud from $5/mo. Self-hostable. Built-in Core Web Vitals, custom events, funnels. |
| **[Ackee](https://github.com/electerious/Ackee)** | [![GitHub Repo stars](https://img.shields.io/github/stars/electerious/Ackee?style=social)](https://github.com/electerious/Ackee/stargazers) | MIT | Minimalist self-hosted only (no cloud). Node.js + MongoDB. Simple dashboard, anonymized tracking, no personal data. |
| **[Pirsch (self-hosted)](https://github.com/pirsch-analytics/pirsch)** | [![GitHub Repo stars](https://img.shields.io/github/stars/pirsch-analytics/pirsch?style=social)](https://github.com/pirsch-analytics/pirsch/stargazers) | AGPL-3.0 | Server-side analytics without JavaScript. On-premise = Enterprise plan only. For orgs wanting Pirsch's tracking on own infra with support. |
| **[Runlight](https://github.com/runlight/runlight)** | [![GitHub Repo stars](https://img.shields.io/github/stars/runlight/runlight?style=social)](https://github.com/runlight/runlight/stargazers) | MIT | Python-native (Django, Flask, FastAPI, WSGI/ASGI). No cookies, no IP storage — hashes daily salt + site + IP + UA (salt deleted in 4 days). Dashboard at `/runlight`. SQLite/Postgres/MySQL/MariaDB. WordPress plugin tracks AI agents (ChatGPT, Claude, Perplexity). Goals, funnels, email reports. |
| **[Tiny Analytics](https://github.com/tinyanalytics/tiny-analytics)** | [![GitHub Repo stars](https://img.shields.io/github/stars/tinyanalytics/tiny-analytics?style=social)](https://github.com/tinyanalytics/tiny-analytics/stargazers) | MIT | Single Python file + templates. No cookies, no fingerprinting. Hashes IP+UA for anonymous visitor ID. Beacon-based time-on-page. Bot filtering, geo/device breakdown. SQLite. Deploy via systemd/nginx. |

> **Sorting:** By GitHub_Stars (descending). Stars_Badges link to each repo's stargazers page.

### 🔍 Additional Strong Open-Source Options

- **Cabin** — Free, open-source analytics mentioned as best free Pirsch alternative (2026). Verify maintenance status.
- **Rybbit** — Open-source with free self-hosted edition, mentioned alongside Plausible and Matomo. Cloud pricing exists; self-host removes subscription.
- **GoatCounter** — Privacy-friendly, open-source (EUPL-1.2), simple counter-style analytics. Self-host or hosted free for non-commercial.
- **Shynet** — Open-source (AGPL-3.0), cookie-free, Django-based. No external dependencies, simple deployment.

### 🛠️ Frameworks for Building Custom Systems

For a **MIT-licensed analytics stack with free cloud tier**, **Umami** is the primary choice — self-host on a $5 VPS or use the free Hobby tier. For **AGPL-licensed analytics with documented conversion reporting**, **Plausible Community Edition** offers a Docker-based path with managed Cloud as an escape hatch. For **the closest GA replacement with full data ownership**, **Matomo** covers the most features but gates heatmaps and funnels behind premium add-ons. For **Python-native analytics embedded in your app**, **Runlight** requires no external service and hashes IPs without storing them. For **minimal single-file deployment**, **Tiny Analytics** runs on one Python file with SQLite. None match Google Analytics' free unlimited scale or ecosystem integrations — self-hosting trades subscription cost for operational ownership.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing, free tier, company size (for SaaS), GitHub_Stars (for OSS), and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Pricing models vary significantly**: Umami's Hobby tier is free up to 100k events but **each stored event property counts as an additional event**. Plausible Starter is $19/month for **one site**; Growth $29 for three. Fathom and Pirsch include **50 sites** on their 100k plans. Matomo Cloud is €29/month for 50k hits, but premium features are extra even on-premise.
- **Cookie-free does not always mean consent-free**: Plausible, Umami, Fathom, Simple Analytics, and Pirsch store nothing in the browser and hash IP+UA with a daily salt — often allowing you to skip the banner. **Matomo sets a first-party cookie by default**; disabling it lowers returning-visitor accuracy. Always verify against your jurisdiction's rules.
- **Self-hosting is an operations commitment**: Plausible requires Docker and an x86_64 server with SSE4.2. Umami needs Node.js and PostgreSQL. Matomo runs on PHP and MySQL and is heavier than Docker-only tools. "Free" software still incurs server, backup, and operator time.
- **Feature parity between self-hosted and cloud varies**: OpenPanel, Plausible, Matomo, and Umami match features across self-hosted and cloud, but Plausible's higher-tier conversion features and Matomo's premium add-ons may not be included in the free edition. Verify before assuming "open source = full features".

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Privacy-First-Web-Analytics&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Privacy-First-Web-Analytics&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Privacy-First-Web-Analytics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Privacy-First-Web-Analytics&type=date&legend=top-left)

---

## ❤️ Support

Thank you for using **Awesome Privacy-First Web Analytics**! If this curated list helped you discover privacy-respecting analytics tools, please consider:

- ⭐ **Star** this repository
- 🍴 **Fork** it for your own curation
- 🔗 **Share** it with fellow developers and privacy advocates
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) — your support keeps this list updated and maintained!

---

<div align="center">

**Made for privacy-conscious developers, site owners, and organizations evaluating cookieless analytics and self-hosted measurement infrastructure.**

Let's make web analytics more open, consent-aware, and honestly scoped. 🚀

</div>

---

*Last updated: December 2026*
