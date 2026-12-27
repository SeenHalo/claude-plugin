# SeenHalo for Claude Code

Bring your [SeenHalo](https://seenhalo.com) data into Claude Code: your website's Visibility Score,
which AI assistants (ChatGPT, Gemini, Claude, Perplexity, Google AI Overviews) mention you, and
your SEO, AEO and GEO issues. Then fix them in your own code.

## Install

In Claude Code:

```
/plugin marketplace add SeenHalo/claude-plugin
/plugin install seenhalo@seenhalo
```

Then run `/mcp`, pick **seenhalo** and sign in. A browser window opens. Sign in to SeenHalo,
choose a workspace and approve. There are no API keys to copy.

You need a SeenHalo account with a website added: [app.seenhalo.com](https://app.seenhalo.com).

## What you can ask

- "What's my Visibility Score?"
- "Which AI assistants mention us, and for which questions?"
- "What should I fix first?"
- "Fix the SEO issues SeenHalo found in this repo"

## Skills

| Skill                   | What it does                                                                                          |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| `/seenhalo:get-started` | Your score and where to start                                                                         |
| `/seenhalo:fix-first`   | The top issues, highest impact first                                                                  |
| `/seenhalo:fix-in-code` | Fixes issues in this repository: titles, meta, canonicals, schema, `llms.txt`, `robots.txt`, sitemaps |

Claude also picks these skills up by itself when your question fits.

## What it can and can't do

- It connects only to SeenHalo's MCP server at `https://app.seenhalo.com/api/v1/mcp`. The
  skills send nothing anywhere else, and no code from your repository is sent to SeenHalo.
- It reads your SeenHalo data. With the "Start new scans" permission it can also start a scan.
- It never changes your live website by itself. Code changes happen in your repository, and you
  review them before you commit.
- Disconnect any time in SeenHalo under **Account → Connected AI assistants**.

## Using an API key instead

On plans with API access, you can skip the sign-in and use a key from **Developer** in SeenHalo:

```
claude mcp add --transport http seenhalo https://app.seenhalo.com/api/v1/mcp \
  --header "Authorization: Bearer YOUR_KEY"
```

## Help

[seenhalo.com/contact](https://seenhalo.com/contact) · [Privacy](https://seenhalo.com/privacy) ·
[Terms](https://seenhalo.com/terms)
