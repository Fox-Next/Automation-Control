[English](README.md) | [Deutsch](README.de.md) | [Русский](README.ru.md) | [简体中文](README.zh.md) | [Türkçe](README.tr.md) | [हिन्दी](README.hi.md) | [Українська](README.uk.md) | [O‘zbekcha](README.uz.md) | [Bahasa Indonesia](README.id.md) | [فارسی](README.fa.md)

<p align="center"><img src="assets/foxnext-logo.png" alt="Fox Next" width="88" /></p>

# Automation Control (ACFN) by Fox Next

Automation Control is a workspace for businesses to coordinate eight AI agents, create and review content, manage connected websites, stores, social channels and customer conversations, and track catalog and order information. Available operations depend on the edition, plan, verified connections and workspace permissions.

[Official product site](https://foxnext.online/en/) · [Web workspace](https://app.foxnext.online/) · [Downloads](https://foxnext.online/en/download.html)

## What you can do

- Maintain business information and source priority, verified product variants, stock, price and purchase links in the catalog; connect compatible stores or warehouses to read order and inventory data.
- Work with one agent or a group in the meeting room; preserve business context, review agent roadmaps and approve sensitive actions.
- Create image, banner, logo and video drafts where eligible, review the output and prepare finite campaign batches. Choose the authorized account and schedule only after review.
- Use SEO analysis on public HTTPS websites; register each site once. Store verification and permission to perform operational changes are separate.

## Eight agents

- **TiTil** — Coordinate work, plan tasks and choose the right specialist.
- **Knowledge** — Organize verified business information, sources and catalog records.
- **Sales** — Match products and variants with verified prices, help with customer inquiries and orders.
- **Support** — Troubleshoot setup, connection errors and customer-reply behavior.
- **Platform** — Diagnose authorized platform and device connections.
- **Finance** — Review plan usage, order and payment status without initiating transfers.
- **Marketing** — Plan campaigns, review social analytics and prepare publication.
- **Designer** — Create and review visuals, media drafts and timelines.

## Supported platforms and integrations

The eight supported networks are Instagram, Telegram, YouTube, X (Twitter), LinkedIn, WhatsApp, TikTok and Facebook. Connect Facebook, Instagram, YouTube, LinkedIn and TikTok with one-click account sign-in through the respective platform's developer app, without manually entering API keys. Telegram connects using a bot token; X (Twitter) and WhatsApp use API-based connections. Public profile links are not operational connections. Use account authorization and the supported permissions for each action; not every platform supports every type of reply, analysis or publishing. Free allows two operational accounts: at most one Telegram and one Instagram account. Basic, Pro, Pro Plus and Lifetime each allow up to eight social accounts total, including at most two Telegram accounts, subject to platform permissions. Eligible paid/Lifetime accounts may separately connect Google Drive; Google sign-in does not grant Drive access. Email, desktop browser extensions, AI provider/model configuration and supported MCP tools depend on plan, edition and authorization. A public developer API is not documented.

### How ACFN works for you

At the first start, your agent asks a few questions to learn who you are, your business, audience, tone, needs and goals. Guide it with your answers and priorities. The agent uses that context to plan the work and coordinate specialists, then carries out the tasks you assign.

ACFN writes scenarios, scripts, posts, titles and descriptions tailored to your goals and each platform’s format. It creates text, images, audio and video teasers, and prepares content for publication. It analyzes social account performance and audiences, and audits public websites for SEO, so you can improve your content and online presence.

- **Instagram**: Create and publish posts, Reels and Stories; reply to comments and DMs and engage with your audience.
- **Telegram**: Personal assistant in Telegram: two-way text and voice messages, appointments, group replies and channel publishing.
- **YouTube**: Create and publish Shorts with titles and descriptions; reply to comments and engage with viewers.
- **X (Twitter)**: Create and publish posts; reply to mentions and direct messages and engage with your audience.
- **LinkedIn**: Create and publish professional posts; read and reply to comments and engage with your network.
- **WhatsApp**: Manage customer conversations, send and receive messages, and respond automatically with your AI assistant.
- **TikTok**: Create and publish short videos with captions tailored to your audience; manage video publishing.
- **Facebook**: Create and publish Page posts; read and reply to comments and Messenger messages.

[How ACFN works for you](https://foxnext.online/docs/acfn-overview.html)

[Supported connections and platforms](https://foxnext.online/en/integrations.html)

## Plans and editions

| Feature | Free | Basic | Pro | Pro Plus | Lifetime |
| --- | --- | --- | --- | --- | --- |
| Price (USD) | $0 | $5/mo / $50/yr | $12/mo / $120/yr | $19/mo / $190/yr | $49 (one-time) |
| Monthly AI tokens | [Current allowance](https://app.foxnext.online/api/public/pricing) | [Current allowance](https://app.foxnext.online/api/public/pricing) | [Current allowance](https://app.foxnext.online/api/public/pricing) | [Current allowance](https://app.foxnext.online/api/public/pricing) | Own resources / API |
| Storage | 20 MB | 200 MB | 200 MB | 200 MB | Own storage (server or Windows; no Fox Next cloud storage) |
| Connected websites | 1 | 10 | 10 | 10 | 10 |
| Monthly SEO pages (shared) | 50 | 300 | 600 | 900 | No shared monthly cap (verified personal edition) |
| Social accounts | 2 | 8 | 8 | 8 | 8 |
| Email accounts | 0 | 1 | 2 | 3 | 3 |
| Daily campaign drafts | 5 | 15 | 30 | 60 | 60 |
| Maximum video length | Not available | 30 s | 90 s | 180 s | Own resources / API |

Managed AI token allowances are supplied by the [current official public pricing policy](https://app.foxnext.online/api/public/pricing), not fixed in this document. Actual availability also depends on account eligibility and usage windows; see the workspace for the available balance.

Free is a standing plan, not a trial. Paid Cloud plans have usage windows and storage quotas. Video is not available on Free. The desktop browser extension and Android support video production; installing Windows is not mandatory. Mobile browsers do not support video production. Media processing depends on plan, compatible hardware and configured services. Lifetime is a licensed personal-server edition, not a Cloud subscription. Its owner obtains and pays for the chosen AI API/model and provides the hardware; output quality and operating cost depend on these choices. Fox Next is not responsible for third-party API quality, cost, interruptions or operation; contact the API provider for those issues. ACFN software support is the same for all plans. Download links remain inactive until the official release is authorized.

Personal API (BYOK) is available on Basic, Pro, Pro Plus and Lifetime, not Free. Up to two custom agents per workspace may be configured where eligible; they are restricted to permitted tools and information and cannot inherit protected core-agent privileges. Campaign batch requests can contain up to 1,000 drafts, subject to daily throughput and actual provider/plan restrictions.

[Plans](https://foxnext.online/en/plans.html) · [Full graphical plan comparison](https://foxnext.online/en/plan-comparison.html)

## Architecture and security

The hosted web workspace, Windows and Android clients, and personal Linux server deployments provide access to the agent workspace. Agents use business knowledge, account permissions and storage/memory; content is drafted, reviewed and delivered only through authorized channels. Heavy media processing uses configured provider APIs or user resources, not the hosted control server. Workspace access is isolated; enter credentials only in intended configuration screens, never in public issues or chat. Sensitive actions require the relevant approval or owner-authorized workflow. Use separate authorization for Google Drive and operational social/store connections.

[Installation and system compatibility](https://foxnext.online/en/system-requirements.html) · [Architecture, security and technical documentation](https://foxnext.online/en/technical-documentation.html)

## Getting started

1. Open the official workspace, sign in and choose your edition. For personal-server or installed clients follow the official setup guide and verified download destination when enabled.
2. Add business information and trusted sources; configure catalog, prices and inventory.
3. Connect the actual account or verified store domain and check individual permissions. Choose an agent, define a task and review its result.
4. Create one draft, inspect it and select the authorized publishing destination. Check plan allowances and storage before larger jobs.

## Product screenshots

[![Actual ACFN interface — Dashboard](https://foxnext.online/assets/img/app-v1/dashboard-20261223-en.png)](https://foxnext.online/en/program-images.html)

[![Actual ACFN interface — Settings](https://foxnext.online/assets/img/app-v1/settings-20261222-en.png)](https://foxnext.online/en/program-images.html)

[![Actual ACFN interface — Meeting room](https://foxnext.online/assets/img/app-v1/meeting-20261223-en.png)](https://foxnext.online/en/program-images.html)

## Official documentation

- [User guide](https://foxnext.online/docs/)
- [Full graphical plan comparison](https://foxnext.online/en/plan-comparison.html)
- [Supported connections and platforms](https://foxnext.online/en/integrations.html)
- [Installation and system compatibility](https://foxnext.online/en/system-requirements.html)
- [Architecture, security and technical documentation](https://foxnext.online/en/technical-documentation.html)
- [Architecture](ARCHITECTURE.md)
- [Security](SECURITY.md)
- [Code of ethics](CODE_OF_ETHICS.md)
- [License](LICENSE)
