# Saisify for Claude

Saisify hosts websites, sales funnels and web apps, with checkout, contacts and email follow-ups built in. This plugin connects Claude to your Saisify account. Claude writes and edits the site, Saisify builds and hosts it, and nothing goes public until you approve it.

It adds two things to Claude:

- **The Saisify connector**, a remote MCP server at `https://app.saisify.com/claude-mcp`. You sign in to your own Saisify account. There is no API key.
- **Four skills** that teach Claude the order to call the connector's tools in, what to ask you before anything goes live, and how to present results.

## What you need

- A Saisify account. Any account can connect and see its apps, automations, files and results.
- An active paid plan or trial to build, edit, publish or upload. Without one, Claude tells you when a step needs it.
- Some things in Saisify use credits from your plan. Ask Claude "how many Saisify credits do I have left?" at any time.

## Set it up

1. Add the Saisify plugin from the Claude directory.
2. Open the plugin and connect **Saisify** under **Connectors**.
3. Sign in to Saisify in the window that opens and click **Allow**.

In Claude Code, run `/mcp`, choose `saisify`, and sign in.

## What you can do

### Build and publish websites and funnels

Claude creates a new site or changes one you have: it reads the files, edits them, checks the build and gives you a preview link. It can set who may open the site, connect a domain, attach a file or a video that buyers get, and read page views, leads and orders. Claude asks you to approve the exact version before anything goes public.

Try:

- "Build a one-page site for my yoga retreat and show me the preview."
- "Add a pricing section to my bakery website."
- "Publish the latest version of my bakery website."
- "How many leads and orders did my funnel get in the last 30 days?"

### Run email automations

Start from Saisify's suggested automations or describe your own, edit the emails, publish them, and choose how sending works: watch only, ask you first, or send automatically. When you choose "ask me first", you read and approve the waiting emails in Saisify.

Try:

- "Set up a welcome sequence for new leads in my coaching app."
- "Show me last month's results for my abandoned-checkout automation."

### Manage files

Claude can send your photos, documents and video to your private Saisify Files, sort them into folders, and place pictures on your site. In a chat that cannot send files, add them on the Files page in Saisify and Claude will find them.

Try:

- "Put the photos in this folder into my Saisify files and use them on the gallery page."

### Write ad creative

Claude writes hooks, primary text, headlines, calls to action, short video scripts and a brief for the visuals, based on your offer and the page it points to. This skill writes. Finished ads, pictures, video and voice are made in Saisify itself.

Try:

- "Write five ad variations for my bookkeeping course that match its landing page."

## What Claude can change

With your OK, Claude can:

- make a site public, replace the live version, or take it offline
- change who can open a site and how people sign in
- connect a domain to a site, and choose the domain its emails come from
- replace the file or video that buyers of a plan or product get
- turn an automation on or off and choose how it sends email to your contacts
- edit and delete files in your site's project, and move files in your Saisify Files

Publishing always takes two steps: Claude shows you the version, and only your yes publishes it. If a new version would delete live data, Claude names that data and asks again.

Claude cannot use this connector to buy anything, change your plan, delete an app, or approve emails that wait for your review.

## Data

When you use the plugin, Claude sends the details needed for your request to your Saisify account through `https://app.saisify.com/claude-mcp`: site files and text, files you ask it to upload, automation edits, settings and your approvals. Saisify returns your apps, site files, build results, automation settings and results, file lists and credit balance to Claude. When you upload a file, Claude sends it straight to Saisify's file storage with a link that works once.

The plugin itself runs no code on your computer and stores nothing. It talks only to the Saisify connector. Apps, automations and files stay in your Saisify account until you delete them, as described in the privacy policy.

To disconnect, open **Settings → MCP** in Saisify, choose the connection and click **Disconnect**. It stops working at once.

## Privacy Policy

Saisify's privacy policy is at https://saisify.com/privacy/. It covers what data Saisify collects, how it is used and stored, who it is shared with, how long it is kept, and how to contact us.

## Troubleshooting

- **Claude says a step needs a plan.** Any account can connect and see its apps, automations, files and results. Reading or changing a site's source files, sorting files, publishing and uploading need an active paid plan or trial.
- **Claude says it reached the limit of connected agents.** Open **Settings → MCP** in Saisify, disconnect one you no longer use, then connect again.
- **A build failed.** Ask Claude to read the build status and fix it. The last working version stays as it was, and your live site does not change.
- **Claude cannot find a tool a skill names.** Update the plugin, then reconnect Saisify.
- **Something else.** Email support@saisify.com.

## License

MIT license.
