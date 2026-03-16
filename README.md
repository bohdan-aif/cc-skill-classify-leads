# Classify Leads

> A Claude Code skill for classifying scraped leads using Claude AI batch processing -- distinguish product SaaS from agencies, high-ticket from low-ticket, B2B from B2C

## What This Does

Takes a JSON file of scraped leads and classifies each one using Claude AI in efficient batch processing mode. Supports built-in classification types (product vs. SaaS, agency detection, B2B vs. B2C) as well as fully custom classification schemas for any use case.

## Installation

```bash
git clone https://github.com/bohdan-aif/cc-skill-classify-leads.git ~/.claude/skills/classify-leads
```

Then invoke with `/classify-leads` in Claude Code.

## Prerequisites

- Python (anthropic, python-dotenv)

## Required API Keys

| Variable | Purpose |
|----------|---------|
| `ANTHROPIC_API_KEY` | Claude batch classification |

## Usage Examples

```
/classify-leads leads.json product_saas
```

```
/classify-leads leads.json --classification_type custom --primary_class high_ticket
```

## License

MIT
