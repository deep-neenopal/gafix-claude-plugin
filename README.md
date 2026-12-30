# GAfix for Claude

Audit the analytics tracking of any website from Claude: Google Analytics 4, Google Tag Manager, Google Ads, Meta and other ad pixels, and cookie consent (including Google consent mode). Ask something like *"Audit the tracking on example.com"* or *"Check GTM-ABC1234"* and Claude returns a score, the issues it found, how to fix them, and suggested next steps.

## What's included

- **Public audit (no account needed).** The `gafix-audit` server loads a page of the website in a browser, or reads Google's public tag files for the GTM container and Google tag IDs you give it, and reports what it sees: GA4 measurement IDs and the events GA4 sends, GTM tags and triggers, ad pixels, consent tools and consent-mode settings, and what fires before and after accepting or rejecting the cookie banner.
- **Full audit (GAfix account).** The `gafix` server connects to your GAfix account. A full audit also checks what can't be seen from outside: key events and conversions, purchase accuracy, GA4 settings, data retention, filters, referral exclusions and attribution.
- **Monitoring and expert fixes (GAfix account).** Claude can show monitoring status and alerts. If you ask it to turn on monitoring, it can add the GAfix monitoring tag to a new, **unpublished** workspace in your Google Tag Manager container, only after you agree. Nothing goes live until you publish that workspace in GTM yourself. Claude can't publish it or turn monitoring off: to turn it off, delete the GAfix monitoring tag in GTM and publish the container. Claude can also open an expert-fix ticket, again only after you agree. Claude never changes your GA4 settings.
- **A skill** that tells Claude how to use both servers: public audit first, then offer the full audit, and start it (or add the monitoring tag, or request an expert fix) only after you say yes.

## Shopify stores

If your store runs on Shopify, Claude can compare your Shopify orders with what GA4 recorded. Ask, for example:

- *"Is GA4 recording all my Shopify orders?"*
- *"How much revenue is missing from GA4 this month?"*
- *"Are there any tracking alerts on my Shopify store?"*

You need the **GAfix Tracking** app installed from the Shopify App Store and linked to the same GAfix account you use in Claude.

## Data and privacy

- **Public audit:** the website addresses and tag IDs you ask about are sent to `mcp.gafix.ai`. GAfix loads the public page from a server in the US and blocks the site's tracking requests during the scan, so the site's analytics don't receive them. No login, cookies or personal data of yours are needed.
- **Full audit:** you sign in to your GAfix account when Claude first uses it. GAfix reads your GA4 and Google Tag Manager data through Google, only with the permission you grant to GAfix in Google's own consent screen. Claude never sees your Google password or tokens. You can disconnect at any time in Claude's connector settings.

See the [privacy policy](https://www.gafix.ai/privacy-policy) for details.

## Free and paid

- The public audit is free and needs no account. Fair-use limits apply (a few scans per site per hour).
- A free GAfix account includes one full audit and monitoring for one website (GA4, up to 5,000 events a month).
- Paid plans add scheduled audits, more monitored events and platforms, and expert fixes. See [pricing](https://www.gafix.ai/pricing).

## Install

Install GAfix from Claude's plugin directory. To try this repository locally in Claude Code:

```
git clone https://github.com/deep-neenopal/gafix-claude-plugin.git
claude --plugin-dir ./gafix-claude-plugin
```

Or add the servers yourself as custom connectors: `https://mcp.gafix.ai/audit` (public audit, no sign-in) and `https://mcp.gafix.ai/mcp` (your GAfix account).

## Links

- Website and docs: [gafix.ai](https://www.gafix.ai)
- Privacy policy: [gafix.ai/privacy-policy](https://www.gafix.ai/privacy-policy)
- Support: [support@gafix.ai](mailto:support@gafix.ai), or [open an issue](https://github.com/deep-neenopal/gafix-claude-plugin/issues) on GitHub

## License

[MIT](LICENSE)
