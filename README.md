# MCP Web Data & Intelligence Tools (Claude Desktop · Cursor · n8n · Python)

A curated suite of **fast, zero-browser, MCP-ready web data & financial intelligence Actors** built for AI agents, RAG pipelines, B2B lead generation, and automated monitoring.

All 5 tools run live on Apify Cloud with **Pay-Per-Event pricing** (no monthly subscriptions, pay only per item extracted) and connect natively to **Claude Desktop, Cursor, Windsurf, Cline, LangGraph, CrewAI, and n8n** via `@apify/actors-mcp-server`.

## Live Tools

| Tool | Use Case | Live Store Page | Pricing |
|---|---|---|---|
| **Webpage to LLM Markdown Reader** | Zero-browser HTTP-to-Markdown converter with readability stripping, token estimates, headings, JSON-LD & links | [apify.com/dylan_ng/llm-webpage-markdown-reader](https://apify.com/dylan_ng/llm-webpage-markdown-reader) | `$0.002` / page |
| **Website Change & Pricing Diff Monitor** | Stateful SHA-256 diff tracking for competitor pricing pages, ToS, changelogs & compliance alerts | [apify.com/dylan_ng/website-change-diff-monitor](https://apify.com/dylan_ng/website-change-diff-monitor) | `$0.005` / check |
| **Y Combinator Companies & Hiring Leads API** | Filter YC startups by batch (`W26`, `F25`, `S25`), industry, keyword, and active hiring status | [apify.com/dylan_ng/yc-startup-leads-extractor](https://apify.com/dylan_ng/yc-startup-leads-extractor) | `$0.005` / lead |
| **Remote Tech & AI Jobs Aggregator** | Deduplicated remote AI, ML, LLM, Python & Rust jobs across public boards with salary & direct apply URLs | [apify.com/dylan_ng/remote-tech-ai-jobs-aggregator](https://apify.com/dylan_ng/remote-tech-ai-jobs-aggregator) | `$0.005` / job |
| **SEC EDGAR Credit Covenant & Footnote Extractor** | Official `data.sec.gov` 10-K/10-Q/8-K debt covenant, leverage ratio & footnote extraction | [apify.com/dylan_ng/sec-covenant-footnote-extractor](https://apify.com/dylan_ng/sec-covenant-footnote-extractor) | `$0.02` / filing |

## 1-Click MCP Setup (Claude Desktop / Cursor / Cline)

Add all 5 tools to your `claude_desktop_config.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "web-data-tools": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "dylan_ng/llm-webpage-markdown-reader,dylan_ng/website-change-diff-monitor,dylan_ng/yc-startup-leads-extractor,dylan_ng/remote-tech-ai-jobs-aggregator,dylan_ng/sec-covenant-footnote-extractor"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

## Quick Start (Python)

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_API_TOKEN")

# Convert documentation URLs into clean LLM-ready Markdown
run = client.actor("dylan_ng/llm-webpage-markdown-reader").call(
    run_input={"urls": ["https://docs.python.org/3/whatsnew/index.html"], "includeLinks": True}
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["title"], item["estimated_tokens"], "tokens")
```

## Quick Start (n8n / Make / cURL)

```bash
curl -X POST "https://api.apify.com/v2/acts/dylan_ng~yc-startup-leads-extractor/run-sync-get-dataset-items?token=YOUR_APIFY_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"batches": ["W26", "F25"], "hiringOnly": true, "maxCompanies": 25}'
```

## License

MIT
