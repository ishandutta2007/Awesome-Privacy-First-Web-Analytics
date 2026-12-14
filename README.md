# Awesome-Privacy-First-Web-Analytics

# Top Privacy-First Web Analytics Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cookieless Tracking, Self-Hosted Analytics & Consent-Free Measurement*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Privacy-First Web Analytics**. These tools measure traffic without cookies, fingerprinting, or personal data collection—hashing IP addresses and user agents with a rotating salt so you can count visitors without identifying them, and often skipping the consent banner entirely.

**Examples** include Cloudflare Web Analytics, Plausible, Fathom Analytics, Simple Analytics, Umami, PostHog, Matomo, Pirsch, Tinylytics, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **mature open-source foundation**, though licensing and feature parity vary. **Umami** is MIT-licensed with a free cloud Hobby tier and self-hosting on a $5 VPS. **Plausible** is AGPL-3.0 with a documented Docker Community Edition. **Matomo** is GPL-3.0 and the closest open-source Google Analytics replacement, but premium features like heatmaps and funnels cost extra even when self-hosted. The gap versus SaaS is operational ownership—self-hosting removes the subscription but adds server, backup, and upgrade work.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Web Analytics](https://www.cloudflare.com/)**  
  Free, privacy-first analytics available to all Cloudflare users; no cookies and no consent banner required. Limited data export compared to dedicated analytics platforms.

- **[Plausible](https://plausible.io/)**  
  Cookie-free, privacy-first analytics made and hosted in the EU. **Starter $19/month for 100k pageviews** (monthly billing); **$9/month** entry tier; Growth $29/month for 3 sites, Business $39/month for 10 sites. Self-hostable Community Edition under AGPL-3.0.

- **[Fathom Analytics](https://usefathom.com/)**  
  Cookie-free analytics priced by pageviews. **$15/month for 100k pageviews** (monthly billing); **$60/month at 1 million**. Includes **50 sites** on the 100k plan; extra sites sold 50 at a time for $10/month. Full history while subscribed. Closed-source.

- **[Simple Analytics](https://www.simpleanalytics.com/)**  
  Cookie-free, privacy-first analytics. **$40/month at 500k pageviews** (self-serve). Positioned for teams wanting a clean dashboard without self-hosting.

- **[Pirsch Analytics](https://pirsch.io/)**  
  Cookie-free analytics with **server-side tracking without JavaScript**. **Standard $12/month for 100k pageviews** (monthly billing); **$54/month at 1 million**. Includes **50 sites** on Standard. Funnels, teams, A/B testing, and custom domains require Plus or above; on-premise is Enterprise-only.

- **[Tinylytics](https://tinylytics.app/)**  
  Cookie-free analytics with uptime and link checks. **$7/month for up to 2 sites** (monthly billing); $70/year. Suited for personal sites and small publishers wanting analytics and monitoring in one place.

- **[PostHog](https://posthog.com/)**  
  Product analytics platform with a **generous free tier** and MIT-licensed open core. Combines web analytics, session replay, feature flags, and experiments. Self-hosting is possible but unsupported; cloud is the primary distribution model.

- **[Google Analytics](https://analytics.google.com/)**  
  The default free analytics platform, deeply integrated with Google Ads. **Sets cookies by default**, so many sites need a consent banner. Closed-source and complex to learn.

## Open-Source GitHub Projects

- **[Umami](https://github.com/umami-software/umami)**  
  Open-source, privacy-first analytics (MIT). **No cookies, no personal data collection, GDPR and CCPA compliant out of the box**. Tracking script **3.9 KB gzipped**. Self-host on a **$5 VPS** with Node.js and PostgreSQL. **Cloud Hobby tier free up to 100k events/month for one site**; Pro **$20/month covers 20 sites and 1 million events**. **Pricing caveat**: each stored event property counts as one more event—tracking a signup with three properties counts as four events, not one. v3.5 adds browser error tracking, improved date comparisons, and required 2FA enrollment on self-hosted installs. **Best for**: developers wanting MIT-licensed analytics with a free cloud tier and lightweight self-hosting.

- **[Plausible Community Edition](https://github.com/plausible/analytics)**  
  Open-source (AGPL-3.0) cookie-free analytics. **Docker-based Community Edition** is free to self-host; Cloud Starter is **$19/month for 100k pageviews** (monthly). Documented runtime requires x86_64 server with SSE4.2, Docker, and DNS control. Higher plans add funnels, user journeys, revenue tracking, and custom properties. **Best for**: teams wanting a polished dashboard and documented conversion reporting, with the option to pay for managed hosting rather than operate the stack.

- **[Matomo](https://github.com/matomo-org/matomo)**  
  Open-source (GPL-3.0) analytics and the **closest open-source Google Analytics replacement**. **Self-hosted Community edition is free with unlimited users and hits**. Cloud starts at **€29/month for 50k hits** (EU-hosted, Frankfurt). **Critical caveat**: Heatmaps, Session Recording, Funnels, and A/B testing are **premium add-ons that cost extra even when self-hosted**. **Sets a first-party visitor cookie by default**, so you need consent unless you call `disableCookies`, which lowers returning-visitor accuracy. PHP and MySQL are heavier to run than Docker-only tools. **Best for**: organizations wanting the most complete self-hostable feature set and full data ownership, accepting premium add-on costs and cookie configuration.

- **[Runlight](https://pypi.org/project/runlight/)**  
  Open-source (MIT) privacy-friendly analytics that runs **inside your own Python app** (Django, Flask, FastAPI, or any WSGI/ASGI app) or as a standalone server. **No cookies, no IP storage**—counts visitors with a hash of a daily salt, site, IP, and user agent; the salt is deleted within four days. Dashboard served from your domain at `/runlight`. SQLite, Postgres, MySQL, or MariaDB backends. **WordPress plugin also available**: records AI agents like ChatGPT, Claude, and Perplexity that fetch pages without running JavaScript, and includes goals, funnels, and email reports. **Best for**: Python developers wanting analytics embedded in their existing app with no external service.

- **[Tiny Analytics](https://pypi.org/project/tiny-analytics/)**  
  Minimal, privacy-focused analytics (MIT) in a **single Python file + templates**. No cookies, no fingerprinting, no personal data stored. Hashes IP+UA to create an anonymous visitor ID (never stored raw); tracks time-on-page via beacon; includes bot filtering, geo/device breakdown, and a dashboard at `localhost:8000`. SQLite-backed; deploy via systemd or behind nginx. **Best for**: solo developers or small sites wanting a zero-dependency, single-file analytics server.

- **[OpenPanel](https://github.com/Openpanel-dev/openpanel)**  
  Open-source (AGPL-3.0) web and product analytics positioned as a Mixpanel-like alternative. **Cloud from $2.50/month**; self-hosting runs on Docker Compose with ClickHouse, Postgres, and Redis behind a one-command setup script. Self-hosted features arrive **one to two months after Cloud**. **Best for**: teams wanting web and product analytics in one open-source tool.

- **[Ackee](https://github.com/electerious/Ackee)**  
  Minimalist self-hosted analytics (MIT). No cloud option; self-host only. **Best for**: developers wanting the simplest possible privacy-first tracking with no vendor relationship.

- **[Swetrix](https://github.com/Swetrix/swetrix)**  
  Open-source (AGPL-3.0) cookieless analytics with performance monitoring. **Cloud from $5/month**; self-hostable. **Best for**: teams wanting cookieless analytics with built-in performance metrics.

- **[Pirsch (self-hosted)](https://github.com/pirsch-analytics/pirsch)**  
  Pirsch's core is AGPL-3.0 and self-hostable, though **on-premise installation is listed only on the Enterprise plan**. Provides server-side analytics without JavaScript. **Best for**: organizations wanting Pirsch's server-side tracking on their own infrastructure with enterprise support.

### Additional Strong Open-Source Options

- **Cabin** — Free, open-source analytics mentioned as the best free Pirsch alternative in a 2026 comparison. Verify current maintenance status.
- **Rybbit** — Open-source analytics with a **free self-hosted edition**, mentioned alongside Plausible and Matomo. Cloud pricing exists; self-host removes the subscription.

**Frameworks for building custom systems**: For a **MIT-licensed analytics stack with free cloud tier**, **Umami** is the primary choice—self-host on a $5 VPS or use the free Hobby tier. For **AGPL-licensed analytics with documented conversion reporting**, **Plausible Community Edition** offers a Docker-based path with managed Cloud as an escape hatch. For **the closest GA replacement with full data ownership**, **Matomo** covers the most features but gates heatmaps and funnels behind premium add-ons. For **Python-native analytics embedded in your app**, **Runlight** requires no external service and hashes IPs without storing them. For **minimal single-file deployment**, **Tiny Analytics** runs on one Python file with SQLite. None of these match Google Analytics' free unlimited scale or ecosystem integrations—self-hosting trades subscription cost for operational ownership.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Pricing models vary significantly**: Umami's Hobby tier is free up to 100k events but **each stored event property counts as an additional event**. Plausible Starter is $19/month for **one site**; Growth $29 for three. Fathom and Pirsch include **50 sites** on their 100k plans. Matomo Cloud is €29/month for 50k hits, but premium features are extra even on-premise.
- **Cookie-free does not always mean consent-free**: Plausible, Umami, Fathom, Simple Analytics, and Pirsch store nothing in the browser and hash IP+UA with a daily salt—often allowing you to skip the banner. **Matomo sets a first-party cookie by default**; disabling it lowers returning-visitor accuracy. Always verify against your jurisdiction's rules.
- **Self-hosting is an operations commitment**: Plausible requires Docker and an x86_64 server with SSE4.2. Umami needs Node.js and PostgreSQL. Matomo runs on PHP and MySQL and is heavier than Docker-only tools. "Free" software still incurs server, backup, and operator time.
- **Feature parity between self-hosted and cloud varies**: OpenPanel, Plausible, Matomo, and Umami match features across self-hosted and cloud, but Plausible's higher-tier conversion features and Matomo's premium add-ons may not be included in the free edition. Verify before assuming "open source = full features".

---

**Made for privacy-conscious developers, site owners, and organizations evaluating cookieless analytics and self-hosted measurement infrastructure.**  
Let's make web analytics more open, consent-aware, and honestly scoped.
