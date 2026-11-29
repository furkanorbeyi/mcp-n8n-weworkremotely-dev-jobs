# We Work Remotely Programming Jobs RSS Feed — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://weworkremotely.com/categories/remote-programming-jobs.rss` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/weworkremotely-dev-jobs
- **Apify Actor ID:** `furkan_orbeyi/weworkremotely-dev-jobs`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-weworkremotely-dev-jobs": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/weworkremotely-dev-jobs"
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
  "title": "Lemon.io: Senior Magento Developer",
  "link": "https://weworkremotely.com/remote-jobs/lemon-io-senior-magento-developer",
  "updated": "Wed, 11 Nov 2026 16:41:48 +0000",
  "summary": "<p> <strong>Headquarters:</strong> New York, NY <br /><strong>URL:</strong> <a href=\"https://lemon.io\">https://lemon.io</a> </p> <p><a href=\"https://lemon.io/for-developers/?utm_source=weworkremotely&amp;utm_medium=job_ad&amp;utm_campaign=supply_en_magento_nov_2026_job_ad\">Lemon.io</a> helps companies in the US and Europe hire experienced engineers, from funded startups to teams like Klarna, Retool, and Pinterest. We’ve been doing this since 2015, and more than 1,500 companies have hired enginee",
  "_sourceUrl": "https://weworkremotely.com/categories/remote-programming-jobs.rss",
  "_extractedAt": "2026-11-29T14:33:52.841Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~weworkremotely-dev-jobs/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
