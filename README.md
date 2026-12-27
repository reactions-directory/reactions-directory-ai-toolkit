# Reactions Directory AI toolkit

Find ready-made, UGC-style reaction clips for Facebook ads, Instagram Reels, TikTok and YouTube Shorts from inside your AI app. Ask for "a skeptical face under three seconds" and get matching clips from [reactions.directory](https://www.reactions.directory), with private links to preview and download the ones you choose.

The clips are short, vertical (9:16) videos of one person reacting, without on-screen text, for UGC ads, video hooks, Reels, TikToks, Shorts and slideshows. They are AI-generated and already made. This toolkit searches and delivers that library. It does not generate, edit or publish video.

## What you get

- **A hosted MCP server** at `https://www.reactions.directory/mcp`, with sign-in through your browser (OAuth). There is nothing to install and no key to copy.
- **Eight tools**, all of which only read.
- **[Nine skills](skills/README.md)** for matching a clip to a hook, building a shortlist, testing UGC ads with different faces, planning a TikTok slideshow, checking the licence and downloading.

| Tool | What it does |
|---|---|
| `get_account` | Shows whether your plan is active, what it includes and what you used today |
| `list_facets` | Lists every reaction, format, tag, creator, gesture and other filter value, with counts |
| `search_clips` | Finds clips by words, reaction, creator, format, tag, gesture, marketing use and length |
| `get_clip` | Shows every detail of one clip, with a still image |
| `preview_clip` | Returns a private link that plays one clip |
| `get_download_links` | Returns private download links for up to 25 clips |
| `list_bundles` | Lists zip bundles by reaction, creator and format |
| `get_bundle_link` | Returns a private link to one part of a zip, for plans that include zips |

## Before you start

You need a reactions.directory account with an active plan. You can connect without one, but only `get_account` will work.

## Quick install

**Claude Code**, with the skills:

```
/plugin marketplace add reactions-directory/reactions-directory-ai-toolkit
/plugin install reactions-directory@reactions-directory-ai-toolkit
```

Then type `/mcp`, choose `reactions-directory` and sign in.

**Any other app:** add this address as a remote MCP server and sign in when the browser opens.

```
https://www.reactions.directory/mcp
```

## Setup by app

### Claude (web, desktop, mobile)

Open **Customize**, then **Connectors**, and add a custom connector with the address above. Choose **Connect** and sign in. The connector then also works in the mobile app.

### Claude Code, without the plugin

```bash
claude mcp add --transport http reactions-directory https://www.reactions.directory/mcp
```

Type `/mcp` and sign in.

### ChatGPT

Open [chatgpt.com/plugins](https://chatgpt.com/plugins), choose the plus button and **Add custom MCP server**. Enter the address, choose OAuth, create it as a plugin and sign in. Your plan or workspace may restrict custom servers.

### Codex

```bash
codex mcp add reactions-directory --url https://www.reactions.directory/mcp
codex mcp login reactions-directory
```

### Grok Build (formerly Cursor)

Put this in `~/.cursor/mcp.json`, or in `.cursor/mcp.json` in a project, then choose **Connect** next to the server in the MCP settings:

```json
{
  "mcpServers": {
    "reactions-directory": { "url": "https://www.reactions.directory/mcp" }
  }
}
```

### VS Code (GitHub Copilot)

The key is `servers`, not `mcpServers`. In `.vscode/mcp.json`:

```json
{
  "servers": {
    "reactions-directory": { "type": "http", "url": "https://www.reactions.directory/mcp" }
  }
}
```

### Windsurf and Antigravity

These use `serverUrl`, as in [`mcp_config.json`](mcp_config.json). For Windsurf the file is `~/.codeium/windsurf/mcp_config.json`.

```json
{
  "mcpServers": {
    "reactions-directory": { "serverUrl": "https://www.reactions.directory/mcp" }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/reactions-directory/reactions-directory-ai-toolkit
```

Then type `/mcp auth reactions-directory`.

## Try asking

- "Find five skeptical reactions under three seconds."
- "Which clips fit the hook 'You have been doing it wrong'? Give me three different faces."
- "Plan a UGC ad test with one hook and three faces, then get me the files."
- "Plan a six-slide TikTok slideshow with a shocked face on the first slide."
- "Can I use these clips in an ad for a client?"
- "How many downloads do I have left today?"

## How sign-in works

Your app opens a page on reactions.directory. You sign in with your account's email, see what the app is asking for, and choose **Allow**. The app receives an access token for this one server. It does not see your email address or payment details, and it cannot change your account.

To disconnect an app, open **Connected apps** on your [account page](https://www.reactions.directory/access/#apps). It stops working at once.

For scripts, and for apps that cannot open a sign-in page, an API key works as well. See the [setup page](https://www.reactions.directory/agents/#api-key).

## What this plugin sends and runs

It runs no code on your computer. It contains text, JSON and images only. When you use a tool, your app sends that request, such as a search word or a clip id, to `www.reactions.directory` and nowhere else.

Preview, download and zip links are private to your account and expire after 15 minutes. Opening one counts toward your plan's daily limits. Do not post them publicly.

## Licences

- **This toolkit** (the manifests, skills and documentation in this repository) is under the [MIT licence](LICENSE).
- **The clips are not.** They keep their own licence. In short: use clips you download while your plan is active in your own or client videos and ads, edited as you like. Do not resell or redistribute the clips, present the people in them as endorsing a named product, or train AI models on them. The [full clip licence](https://www.reactions.directory/agents/#licence) decides.

## Troubleshooting

| Problem | What to do |
|---|---|
| The sign-in page does not open | Check the address, remove the server in your app and add it again. |
| The email link opened in another browser | Go back to the first window and type the 8-digit code from the same email. |
| "No active plan" | You are signed in, but that account has no active plan. Check which address you used on your [account page](https://www.reactions.directory/access/). |
| A link stopped working | Links last 15 minutes. Ask for new ones. |
| "Too many requests" | Each connection can make 60 requests a minute. Wait a minute. |
| It worked before and now asks you to sign in | The app was disconnected or not used for 60 days. Connect again. |

## Help and policies

Reactions Directory is published by Browse (SMC-Private) Limited.

- Support: [reactions.directory/support](https://www.reactions.directory/support/) or support@reactions.directory
- Setup guide: [reactions.directory/agents](https://www.reactions.directory/agents/)
- [Privacy policy](https://www.reactions.directory/privacy/)
- [Terms of service](https://www.reactions.directory/terms/)

To report a security problem, email support@reactions.directory. Please do not open a public issue for it.
