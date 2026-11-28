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
  "title": "Terac: Offensive Cybersecurity Engineers: Build RL Environments for AI Evaluation",
  "link": "https://weworkremotely.com/remote-jobs/terac-offensive-cybersecurity-engineers-build-rl-environments-for-ai-evaluation",
  "updated": "Mon, 09 Nov 2026 09:06:52 +0000",
  "summary": "<p> <strong>Headquarters:</strong> United States <br /><strong>URL:</strong> <a href=\"https://terac.com\">https://terac.com</a> </p> <h2>What We're Researching</h2><p>We're hiring offensive cybersecurity experts for a long-term paid project focused on AI evaluation. Our goal is to build and harden reinforcement learning environments that test the limits of frontier AI models. This work directly contributes to understanding and mitigating advanced security risks in emerging technologies.</p><h2>Ho",
  "_sourceUrl": "https://weworkremotely.com/categories/remote-programming-jobs.rss",
  "_extractedAt": "2026-11-28T11:32:46.692Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~weworkremotely-dev-jobs/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
