# Saisify for Claude

Saisify is an AI marketing workspace. This plugin connects Claude to your Saisify account so you can research what is already selling, write ads from it, build and publish the website or sales funnel behind them, and run the email automations that follow up with every lead.

It adds two things to Claude:

- **The Saisify connector**, a remote MCP server at `https://app.saisify.com/claude-mcp`. You sign in to your own Saisify account. There is no API key.
- **Four skills** that teach Claude the order to call the connector's tools in, what to ask you before anything goes live, and how to present results.

## What you need

- A Saisify account with an active paid plan or trial. Connecting needs one.
- Some actions use credits from your Saisify plan. Ask Claude "how many Saisify credits do I have left?" at any time.

## Set it up

1. Add the Saisify plugin from the Claude directory.
2. Open the plugin and connect **Saisify** under **Connectors**.
3. Sign in to Saisify in the window that opens and click **Allow**.

In Claude Code, run `/mcp`, choose `saisify`, and sign in.

## What you can do

### Research ads and social posts

Search the ad library for active ads by phrase and country. Search TikTok, Instagram Reels, X and YouTube by keyword, hashtag or trending. Get a transcript of any public video post so you can read its hook and script. Transcripts are saved to your Saisify Files.

Try:

- "Find the longest-running active ads for meal-prep coaching in the US and tell me what their hooks have in common."
- "What is trending on TikTok for #sidehustle this week? Transcribe the top three videos."

### Write ad creative

Claude turns that research into ad copy: hooks, primary text, headlines and calls to action, plus a written brief for the image or video you will shoot. This skill writes; it does not create images or video.

Try:

- "Write five Facebook ad variations for my bookkeeping course, based on what is working for competitors."

### Build and publish websites and funnels

Ask Saisify to build a website, sales funnel, online course, membership site or business app, follow the build, answer its questions, and open a preview. Claude asks you to approve the exact version before anything goes public, and before connecting a custom domain.

Try:

- "Ask Saisify to build a one-page sales funnel for my yoga retreat."
- "Publish the latest version of my bakery website."
- "How many leads and orders did my funnel get in the last 30 days?"

### Run email automations

Start from Saisify's suggested automations or describe your own, edit the emails, publish them, and choose how sending works: watch only, ask you first, or send automatically. Claude records an approval only after you give it.

Try:

- "Set up a welcome sequence for new leads in my coaching app."
- "Show me last month's results for my abandoned-checkout automation."

## Data

When you use the plugin, Claude sends your requests and the details needed to carry them out to your Saisify account through `https://app.saisify.com/claude-mcp`: search phrases, messages to Saisify, app and automation edits, and your approval decisions. Saisify returns your chats, apps, automation settings and results, file lists and research results to Claude.

The plugin itself runs no code on your computer and stores nothing. It talks only to the Saisify connector. Chats that Claude starts, apps, automations and saved transcripts stay in your Saisify account until you delete them, as described in the privacy policy.

To disconnect, open **Settings → MCP** in Saisify, choose the connection and click **Disconnect**. It stops working at once.

## Privacy Policy

Saisify's privacy policy is at https://saisify.com/privacy/. It covers what data Saisify collects, how it is used and stored, who it is shared with, how long it is kept, and how to contact us.

## Troubleshooting

- **Claude says it needs a plan.** Connecting needs an active paid plan or trial in Saisify.
- **Claude says it reached the limit of connected agents.** You can have up to five. Disconnect one in **Settings → MCP** in Saisify, then connect again.
- **A build is waiting.** Ask Claude to check its progress. Saisify may have a question or a plan for you to approve.
- **Something else.** Email support@saisify.com.

## License

MIT. See [LICENSE](LICENSE).
