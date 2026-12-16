# Hermoso for Cursor

Launch and market from Cursor: put the site you built live with a domain, email and payments, then research ads,
make image and video ads, post and schedule to your own accounts, and run your own ad campaigns. Requires a Hermoso
account (free to start).

## What is in this plugin

- **The Hermoso MCP server**, connected remotely at `https://app.hermoso.ai/mcp` (see `mcp.json`). Nothing is
  installed for it and no key is stored: the first time one of its tools runs, you sign in with your Hermoso account
  in the browser.
- **A rule**, `rules/use-hermoso.mdc`, that tells the agent when to use Hermoso and to ask before anything public,
  paid or destructive.
- **52 skills** for the Hermoso command-line tool. They run `npx -y hermoso@0.1.735`, a fixed
  published version of the open-source CLI, so a skill always runs the exact version it was written for. The
  version changes only in a new release of this plugin.

- `hermoso-ad-from-brand`
- `hermoso-amazon-ads`
- `hermoso-apple-ads`
- `hermoso-applovin-ads`
- `hermoso-approval-checkpoints`
- `hermoso-article-everywhere`
- `hermoso-bluesky`
- `hermoso-chatgpt-ads`
- `hermoso-devto`
- `hermoso-discord`
- `hermoso-edit-timeline`
- `hermoso-facebook`
- `hermoso-generate`
- `hermoso-google-ads`
- `hermoso-google-business`
- `hermoso-hashnode`
- `hermoso-highlevel`
- `hermoso-imessage`
- `hermoso-instagram`
- `hermoso-launch-app`
- `hermoso-line`
- `hermoso-linkedin`
- `hermoso-linkedin-ads`
- `hermoso-lock-presenter`
- `hermoso-marketing`
- `hermoso-meta-ads`
- `hermoso-microsoft-ads`
- `hermoso-outbrain-ads`
- `hermoso-pinterest`
- `hermoso-pinterest-ads`
- `hermoso-product-photoshoot`
- `hermoso-reddit-ads`
- `hermoso-research`
- `hermoso-setup-check`
- `hermoso-shopify-blog`
- `hermoso-slack`
- `hermoso-sms`
- `hermoso-snapchat-ads`
- `hermoso-taboola-ads`
- `hermoso-telegram`
- `hermoso-threads`
- `hermoso-tiktok`
- `hermoso-tiktok-ads`
- `hermoso-trade-desk`
- `hermoso-webflow`
- `hermoso-whatsapp`
- `hermoso-whop`
- `hermoso-wix`
- `hermoso-wordpress`
- `hermoso-x`
- `hermoso-x-ads`
- `hermoso-youtube`

## Ask in your own words

- "Find my top three competitors and show me the ads they have been running longest."
- "Make a 9:16 video ad for our new cold brew."
- "Schedule this post to Instagram and LinkedIn for Tuesday at 9am."
- "How did my Meta campaigns do last week?"
- "Put the site in this folder live on my domain."

## Every public, paid or destructive step is previewed first

Publishing, activating a campaign, raising a budget, buying a domain or credits, and deleting are each shown to you
first and run only after you approve. New ads and campaigns are created paused.

## What it sends and stores

Each tool call sends its arguments to Hermoso at `app.hermoso.ai` over HTTPS, signed in with your Hermoso account.
Your brand, Library, connections and history are kept in your Hermoso workspace. Privacy policy:
https://hermoso.ai/privacy.

## Support

hello@hermoso.ai · https://hermoso.ai

## License

MIT
