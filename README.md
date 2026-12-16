# Hermoso plugins for Cursor

[Hermoso](https://hermoso.ai) is an AI marketing platform: research the ads that are working in your market, make
image and video ads, post and schedule to your own accounts, run and report on your own ad campaigns, and put the
site you built live. These plugins bring it into Cursor.

This repository holds the plugins and nothing else: manifests, skills, rules and READMEs, no code. Each plugin
connects to a hosted Hermoso MCP server over HTTPS; the first time a tool runs, you sign in with your Hermoso account
in the browser. The full plugin also carries skills for the open-source Hermoso command-line tool, which run one
fixed, published version of it from npm. Hermoso is free to start.

## Plugins

| Plugin | Folder | What it does |
| --- | --- | --- |
| Hermoso (`hermoso`) | [plugins/hermoso](plugins/hermoso) | Launch and market from your coding agent: put the site you built live with a domain, email and payments, then research ads, make image and video ads, post and schedule, and run campaigns. |
| Hermoso Ad Research (`hermoso-ad-research`) | [plugins/ad-research](plugins/ad-research) | Research the ads and posts already working in any market: find a brand's competitors, read their running ads in the Meta, Google and LinkedIn ad libraries, search organic TikTok, Instagram, YouTube, Reddit and Threads, break down a video ad, and check ad copy against Meta's advertising standards. |
| Hermoso Social Scheduler (`hermoso-social-scheduler`) | [plugins/social-scheduler](plugins/social-scheduler) | Publish and schedule your own posts to your own connected accounts (Facebook, Instagram, Threads, X, LinkedIn, Pinterest, Bluesky, Telegram, YouTube and TikTok, plus Google Business Profile, WordPress, Webflow, Wix, a Shopify blog, Slack, Discord and Whop where connected), see what is queued, and see which posts performed. |
| Hermoso Ads Manager (`hermoso-ads-manager`) | [plugins/ads-manager](plugins/ads-manager) | Build and manage the campaigns on your own Meta, Google Ads and TikTok ad accounts from Cursor: campaigns, ad sets and ad groups, ads, keywords and budgets. |
| Hermoso Ads Reporting (`hermoso-ads-reporting`) | [plugins/ads-reporting](plugins/ads-reporting) | Read campaign and ad performance from your own connected ad accounts (Meta, Google Ads, LinkedIn, TikTok, Microsoft Advertising, Reddit, Pinterest, X and ChatGPT Ads) and your website analytics (Google Analytics 4 and Search Console), then turn it into one honest report. |
| Hermoso AI Ad Generator (`hermoso-ai-ad-generator`) | [plugins/ai-ad-generator](plugins/ai-ad-generator) | Make on-brand image and video ads from your website or product: draft your brand once, plan an ad, render finished image and video ads, product photos and thumbnails, or clone the structure of an ad that is already working. |
| Hermoso Creators & Affiliates (`hermoso-creator-campaigns`) | [plugins/creator-campaigns](plugins/creator-campaigns) | Run creator campaigns and affiliate programs. |
| Hermoso Launch Your Business (`hermoso-launch`) | [plugins/launch-your-business](plugins/launch-your-business) | Put the website you built live on Hermoso hosting, connect your domain, set up DNS and email forwarding, take payments on the site through Stripe, and see visits, sign-ups and payments. |
| Hermoso SEO & AI Search (`hermoso-seo-ai-search`) | [plugins/seo-ai-search](plugins/seo-ai-search) | Get your website found in search engines and named in AI answers: see whether AI assistants name, cite or recommend your brand for the questions your buyers ask, audit any page for search and AI answers, write llms.txt and structured data, research keywords, write briefs and blog posts and publish them after you approve them, and submit pages to Google, Bing and IndexNow. |
| Hermoso Email & Leads (`hermoso-email-leads`) | [plugins/email-leads](plugins/email-leads) | Find companies to contact and email them from your own mailbox: build lead lists, find the address a company publishes, check addresses before you send, write sequences that stop when someone replies, sort the replies and draft answers, and keep HubSpot current. |

The full plugin covers everything. Each focused plugin connects to a server scoped to one job, so the agent loads
only the tools that job needs.

## Install

Install from the Cursor Marketplace by searching for Hermoso. Each plugin's folder has a README with what it does,
what it sends and stores, and example requests.

## Safety

- Publishing, ad spend, purchases and deletions are shown to you as a preview first and run only after you approve.
- Ads are created paused, so nothing spends until you switch it on.
- Your connected accounts stay in your Hermoso workspace; no key is stored in Cursor or in this repository.

Privacy policy: https://hermoso.ai/privacy. Terms: https://hermoso.ai/terms. Support: hello@hermoso.ai.

## Layout

```
.cursor-plugin/marketplace.json   the list of plugins
plugins/<name>/.cursor-plugin/plugin.json
plugins/<name>/mcp.json           the hosted MCP server it connects to
plugins/<name>/skills/            skills (SKILL.md)
plugins/<name>/rules/             rules (.mdc), where the plugin has any
```

## License

MIT. See [LICENSE](LICENSE).
