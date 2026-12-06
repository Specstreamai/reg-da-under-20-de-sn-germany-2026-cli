# Emerging Web Presence Commercial Businesses 2026

Structured zero PII CC BY 4.0 sample of 50 records drawn from 48,763 verified entities in the SpecStream Global Registry directory Emerging Web Presence Commercial Businesses 2026 . Includes clean company attributes, geography, domain signals, and verified source attribution.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **48,763 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (48,763 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/global-registry-industry-geo-lists/da-under-20-de-sn-germany
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/global-registry-industry-geo-lists/da-under-20-de-sn-germany.md
* **Browse all slices in this family:** https://specstream.ai/data/global-registry-industry-geo-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "company" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "global B2B directory 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `business_name` | Verified field from SpecStream |
| `domain` | Verified field from SpecStream |
| `category` | Verified field from SpecStream |
| `city` | Verified field from SpecStream |
| `region` | Verified field from SpecStream |
| `country` | Verified field from SpecStream |
| `authority_score` | Verified field from SpecStream |
| `referring_domains` | Verified field from SpecStream |
| `source` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
