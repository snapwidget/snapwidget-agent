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

## Help

[SnapWidget docs](https://snapwidget.com/docs) · [AI agents](https://snapwidget.com/docs/ai-agents) · [Issues](https://github.com/snapwidget/snapwidget-agent/issues)

## License

MIT
