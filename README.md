# European Startups & Tech Funding News Feed (EU-Startups) — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://www.eu-startups.com/feed/` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/eu-startup-news-sifted-rss
- **Apify Actor ID:** `furkan_orbeyi/eu-startup-news-sifted-rss`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-eu-startup-news-sifted-rss": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/eu-startup-news-sifted-rss"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "NVIDIA backs British AI startup Hiverge in €37 million round to accelerate algorithm discovery",
  "link": "https://www.eu-startups.com/2026/12/nvidia-backs-british-ai-startup-hiverge-in-e37-million-round-to-accelerate-algorithm-discovery/",
  "updated": "Thu, 03 Dec 2026 15:07:17 +0000",
  "summary": "<p>Hiverge, a British AI company building a discovery engine that supercharges algorithms for complex problems across science and industry, has raised €37 million ($40 million) in funding to expand the team and commercial capabilities, accelerate platform development; the Hive, and push the boundaries of their underlying research. The round was led by Plural, with participation [&#8230;]</p> <p>The post <a href=\"https://www.eu-startups.com/2026/12/nvidia-backs-british-ai-startup-hiverge-in-e37-m",
  "_sourceUrl": "https://www.eu-startups.com/feed/",
  "_extractedAt": "2026-12-03T19:44:05.368Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~eu-startup-news-sifted-rss/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
