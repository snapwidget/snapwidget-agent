# SnapWidget for Claude

Ask Claude to add your Instagram feed or your Google reviews to your website. It makes the widget and puts it on your site for you.

[SnapWidget](https://snapwidget.com) works with your Instagram, Facebook, TikTok, X and YouTube accounts, your Google and G2 reviews, and your testimonials. This plugin has three parts:

- **A skill** (`skills/snapwidget/SKILL.md`) that tells Claude how to make a widget and add it to a site, with the steps for WordPress, Wix, Shopify, Squarespace, many other website builders and the JavaScript frameworks.
- **A second skill** (`skills/local-business-website/SKILL.md`) that builds a one-page website for a local business from its Google Maps listing, with its Google reviews and its Instagram feed.
- **The SnapWidget MCP server** (`https://snapwidget.com/mcp`). Claude uses its tools to work in your SnapWidget account.

## Install

```
/plugin marketplace add snapwidget/snapwidget-agent
/plugin install snapwidget@snapwidget
```

## Use it

Ask Claude, for example:

- "Add my Instagram feed to the home page."
- "Show our Google reviews on the contact page."
- "Put the videos of my YouTube channel on this site."
- "Build a website for my client, a plumber in Austin, and show their Google reviews on it."

The first time, you sign in to the SnapWidget MCP server. With a new account, you type in the code that SnapWidget emails to you. To show the posts of an Instagram, Facebook, TikTok or X account, the owner of the account opens a link from Claude and clicks Allow.

## What the tools can do

The SnapWidget MCP server works only in the SnapWidget account that you sign in to. Its tools can:

- **Read** your plan, widgets, connected accounts, review sources, reviews, campaigns, invoices and widget analytics.
- **Make and change** widgets, review sources, reviews, hashtag campaigns and product tags. A change to a widget shows on each website that has the widget, within a few minutes. A hashtag campaign has a public join page.
- **Show or hide** posts and reviews on your widgets, and approve reviews that wait for approval.
- **Delete** widgets, reviews, review sources (with all their reviews), hashtag campaigns and the people in a campaign, and remove connected social accounts. A deleted widget shows empty on a site that still has its code. The skill tells Claude to ask you before it deletes a widget, an account or a review source.
- **Start access to a social account.** For Instagram, Facebook, TikTok or X, the tool gives a link. The owner of the account opens it and clicks Allow. Without that click, nothing is connected.

The tools do not pay and do not change your plan. They give you a link to the payment page, and you pay there. They send no emails or messages, and they do not post to your social accounts.

## Help

[SnapWidget docs](https://snapwidget.com/docs) · [AI agents](https://snapwidget.com/docs/ai-agents) · [Issues](https://github.com/snapwidget/snapwidget-agent/issues)

## License

MIT
