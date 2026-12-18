# Meta Ad Library MCP server (AdRadar)

Search the public Meta Ad Library (Facebook and Instagram ads) from Claude, ChatGPT, Cursor, Codex or any MCP client. Ask for a keyword and a country and get back the active ads, how many days each one has been running, the hook and angle it uses, and a Winning Score from 0 to 100. No Meta access token, no ad account and no Meta developer app needed.

AdRadar is not affiliated with Meta Platforms, Inc.

- **MCP endpoint (Streamable HTTP):** `https://adradarmcp.cloud/mcp`
- **Auth:** OAuth 2.1 sign-in (claude.ai, ChatGPT) or `Authorization: Bearer <your API key>`
- **Free to try:** 3 free scans after Google sign-in
- **Website:** https://adradarmcp.cloud/en/?utm_source=github&utm_medium=repo&utm_campaign=meta_ad_library_mcp

> This repository only holds the setup guide and client configs. AdRadar is a hosted service; the server code is not open source.

## Connect it

**Claude (claude.ai or desktop) and ChatGPT:** add a custom connector with the URL `https://adradarmcp.cloud/mcp` and sign in with Google when asked.

**Claude Code:**
```bash
claude mcp add --transport http adradar https://adradarmcp.cloud/mcp
```

**Cursor, Windsurf, VS Code or any client that reads `mcp.json`:** copy [`mcp.json`](mcp.json), or add:
```json
{
  "mcpServers": {
    "adradar": { "url": "https://adradarmcp.cloud/mcp" }
  }
}
```
Clients without OAuth can send a key instead: `"headers": { "Authorization": "Bearer <your API key>" }`. Get a key at https://adradarmcp.cloud/en/account?utm_source=github&utm_medium=repo&utm_campaign=meta_ad_library_mcp

Step by step guides for each client: https://adradarmcp.cloud/en/setup/?utm_source=github&utm_medium=repo&utm_campaign=meta_ad_library_mcp

## Tools

| Tool | What it does | Cost |
|---|---|---|
| `ad_radar_spy` | Search the Meta Ad Library by keyword and country. Returns active ads with days running, creative reuse, hook type, angle, audience, CTA, price, guarantee and social proof signals, ranked by Winning Score. | 1 credit |
| `ad_radar_google` | List a domain's Google ads from the Google Ads Transparency Center, with first shown, last shown and days running. | 1 credit |
| `ad_radar_evaluate` | Score any ad copy before you launch it. | 1 credit |
| `ad_radar_balance` | Remaining credits. | Free |

Failed or empty scans are refunded automatically.

## What a result looks like

One row from a UK scan for "solar panels" on December 17, 2026:

```json
{
  "page_name": "The Independent",
  "days_running": 141,
  "hook_type": "audience_callout",
  "primary_angle": "speed_convenience",
  "winning_score": 65
}
```

Winning Score: 45% longevity (days running on a log scale that tops out at 180 days for Meta, plus rank within the scan), 35% scale (creative reuse, separate ads running the same hook, active ads from the same page, the same copy run by other pages), 20% copy (CTA, clarity, urgency). An ad that keeps running is usually one the advertiser keeps paying for.

## Example prompts

- "Find the longest-running sauna blanket ads in the US and group them by angle."
- "Which hooks do UK solar panel installers keep running on Facebook?"
- "Score this ad copy and tell me what to fix before I launch it."

## Pricing

3 free scans after Google sign-in. Packs from $3 for 60 scans; VietQR packs from 75,000 VND. Credits never expire. Current prices: https://adradarmcp.cloud/en/pay?utm_source=github&utm_medium=repo&utm_campaign=meta_ad_library_mcp

Agents with a USDC wallet can also pay $0.01 per call over x402 with no account: spec at https://adradarmcp.cloud/openapi.json

## Data and privacy

AdRadar reads only the ads that Meta and Google publish in their public ad libraries. Privacy policy: https://adradarmcp.cloud/en/privacy

Questions: egg@adradarmcp.cloud
