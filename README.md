# viclone-skills

Agent skills for [Viclone](https://viclone.net) — paste a winning video ad link, and Viclone rebuilds its structure (hook, beats, pacing, CTA) into brand-new AI-generated UGC-style videos for your own product, batched into A/B variants across hook, host, language, and aspect ratio.

This repo teaches any AI agent (Claude Code, Cursor, OpenCode, OpenCode-compatible tools, …) to drive the Viclone v1 API end-to-end:

- **SKILL.md** — the task guide your agent reads: workflow, polling etiquette, failure codes, billing semantics.
- **api-reference.md** — the full v1 REST contract (endpoints, fields, errors, webhooks).

No MCP server, no SDK, no build step — your agent calls the REST API directly.

## Setup

**1. Get an API key** — sign in at [viclone.net](https://viclone.net), open **Dashboard → API keys** (or [/developers](https://viclone.net/developers)), and create a key. It starts with `vc_` and is shown only once.

**2. Install the skill**

```bash
# Claude Code — personal skills (available in all projects):
git clone https://github.com/viclone-ai/viclone-skills ~/.claude/skills/viclone-skills

# Claude Code — single project:
git clone https://github.com/viclone-ai/viclone-skills .claude/skills/viclone-skills

# Other agents (Cursor, OpenCode, …): copy the two markdown files
# into the agent's skills/rules directory and point it at SKILL.md.
```

**3. Give the agent your key**

```bash
export VICLONE_API_KEY="vc_..."   # the skill reads this on every request
```

## Use it

Ask your agent in plain language:

- "Clone this ad for my product: https://example.com/winning-ad.mp4 — product is HydraBottle Pro, keep it under 30s, English."
- "Check my Viclone task 7c9e… and download the video when it's done."
- "List my running Viclone tasks and cancel the stuck one."

The agent submits the task, polls (~30s interval, or webhooks), and hands you the finished `videoUrl` — which is temporary, so it should save the file locally.

## Billing

Credits follow your Viclone account on every channel (API, agents, web). A minimum-balance check runs at creation, the per-second quote is charged automatically when the script is ready, and failed generations are auto-refunded in full. Flagship models require Pro.

## Links

- Developer docs: https://viclone.net/developers
- Machine-readable API reference: https://viclone.net/docs/api-v1.md
- Terms & content policy: https://viclone.net/legal

## License

MIT
