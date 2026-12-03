# PitchCentric MCP

Turn your AI assistant into a podcast booking desk.

Most podcast pitches fail because they are generic and land on shows that are not booking. PitchCentric fixes both. It scores more than 1,000,000 podcasts by Booking Probability, then writes pitches that reference what the host actually said in recent episodes.

**Remote MCP server:** `https://pitchcentric.com/mcp` (streamable HTTP, OAuth with Dynamic Client Registration)
**Official MCP Registry:** `com.pitchcentric/mcp-server`

This repository holds client configuration only. The server is hosted by PitchCentric.

## Install

**Gemini CLI**
```
gemini extensions install https://github.com/usmancentric/pitchcentric
```
Then run `/mcp auth pitchcentric` and sign in with your PitchCentric account.

**Claude, Cursor, VS Code and other MCP clients**
Add a remote MCP server with the URL `https://pitchcentric.com/mcp`. Your client opens the PitchCentric sign in on first use. See `.mcp.json` in this repo.

## Try it
- Find 10 B2B marketing podcasts actively looking for guests this week, ranked by Booking Probability.
- Draft a pitch for my top match that references the host's latest episode, then show me a dry run.
- Summarize my active campaigns and list any new replies I need to answer.

Every action that sends email supports dry_run previews, and sending respects your approval mode and duplicate protection. A PitchCentric account is required; the public catalog is free with any account.

Website: https://pitchcentric.com · Docs: https://pitchcentric.com/connect-mcp · Support: https://pitchcentric.com/contact · Privacy: https://pitchcentric.com/privacy · Terms: https://pitchcentric.com/terms

Built by Centric (https://centricdxb.com).
