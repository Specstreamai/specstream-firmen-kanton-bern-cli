# Firmenliste Kanton BERN (2026 CSV und Excel)

Verified Swiss commercial registry companies structured by canton, city, industry, and active website presence for DACH market research.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **24,046 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (24,046 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/ch-firmen-lists/firmen-kanton-bern
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/ch-firmen-lists/firmen-kanton-bern.md
* **Browse all slices in this family:** https://specstream.ai/data/ch-firmen-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "company" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "live B2B directory 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `Firmenname` | Verified field from SpecStream |
| `Branche` | Verified field from SpecStream |
| `Stadt` | Verified field from SpecStream |
| `Kanton` | Verified field from SpecStream |
| `Website` | Verified field from SpecStream |
| `Status` | Verified field from SpecStream |
| `Vertrauen` | Verified field from SpecStream |
| `Source` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
