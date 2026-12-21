# Zliptal

**The AI-native ATS.** We build hiring software that does the busywork, and open-source the tools that connect it to the AI tools you already use.

[Website](https://zliptal.com) · [Pricing](https://zliptal.com/pricing) · [Blog](https://zliptal.com/blog)

## Open source

| Repo | What it is |
| --- | --- |
| [**talent-sourcing-skill**](https://github.com/zliptal/talent-sourcing-skill) | An agent skill that turns Claude Code, Codex, Cursor and others into a careful sourcing partner. |
| [**cli**](https://github.com/zliptal/cli) | Optional: sourcing from your terminal, plus a local MCP server. |

Start here: create an API key in [Zliptal](https://zliptal.com) → Settings → Developers, then add the hosted MCP server to your AI tool:

```bash
claude mcp add --transport http zliptal https://zliptal.com/api/v1/mcp \
  --header "Authorization: Bearer YOUR_KEY"
```

## Principles

- **You approve every spend and every send.** Cost is shown first; nothing is emailed without your yes.
- **Fair by design.** No filtering or ranking on protected characteristics.
- **Your data stays yours.** The open-source clients send no telemetry.

Security reports: use [private vulnerability reporting](https://github.com/zliptal/talent-sourcing-skill/security/advisories/new) on the affected repository.
