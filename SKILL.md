---
name: classify-leads
description: Classify leads using Claude AI batch processing. Use when the user asks to classify leads, filter leads by type, sort leads into categories, or distinguish product SaaS from services.
argument-hint: [input-file-or-sheet-url] [classification-type]
disable-model-invocation: true
---

# Lead Classification with Claude AI

Classify scraped leads based on complex criteria using Claude Sonnet 4.5 and Anthropic Message Batches API. This handles distinctions that simple keyword matching cannot (product SaaS vs agencies, high-ticket vs low-ticket, B2B vs B2C business models).

## When to Use

Use LLM classification for **complex distinctions**:
- Distinguishing product SaaS from IT consulting/agencies
- Filtering high-ticket vs low-ticket businesses
- Identifying B2B vs B2C models
- Business model filtering (subscription vs one-time, software product vs custom services)

**Do NOT use** for simple industries:
- Realtors, dentists, restaurants — keyword matching is sufficient
- Clear single-industry scrapes where classification is obvious

**Rule of thumb**: If you cannot reliably determine the business type from the company name and industry alone, use LLM classification.

## Inputs

| Parameter | Description | Required | Default |
|-----------|-------------|----------|---------|
| `input_file` | JSON file path or Google Sheet URL with scraped leads | Yes | - |
| `classification_type` | `product_saas` or `custom` | No | `product_saas` |
| `confidence_level` | `high`, `medium`, or `low` | No | `medium` |
| `custom_prompt` | Custom classification prompt (required if type=`custom`) | No | - |
| `primary_class` | Primary classification value to keep | No | `product_saas` |
| `exclude_class` | Classification value to exclude | No | `service` |

## Prerequisites

**Environment variables**:
- `ANTHROPIC_API_KEY` — Set in `~/Projects/agency/.env`

**Authentication**:
- Google OAuth configured (for Sheet upload)

**Python dependencies**:
```bash
pip install anthropic python-dotenv
```

## Process

**Step 1: Load Leads**
Load leads from JSON file or download from Google Sheet URL. Expected fields:
- `company_name` (required)
- `company_description` (recommended)
- `keywords` (optional)
- `industry` (optional)

**Step 2: Create Batch Requests**
Build classification requests for Anthropic Message Batches API. Each request includes:
- Company name, industry, keywords, description (first 500 chars)
- Classification prompt with specific criteria
- `custom_id` to map results back to companies

**Step 3: Submit and Poll**
Submit batch to Anthropic API. Polling every 2 seconds until status = `ended`. Shows progress:
```
Progress: 2847/3000 completed, 153 processing, 0 errors
```

**Step 4: Parse Results**
Retrieve batch results and add `_classification` field to each company:
```json
{
  "company_name": "Acme Corp",
  "company_description": "We build custom software for enterprises",
  "_classification": "service"
}
```

**Step 5: Filter by Confidence**
Apply confidence level filtering:
- **High**: Include only `primary_class` (strictest)
- **Medium**: Include `primary_class` + `unclear` (default, balanced)
- **Low**: Exclude only `exclude_class` (loosest)

**Step 6: Upload to Google Sheet**
Save filtered results to JSON and optionally upload to new Google Sheet for client delivery.

## Built-in Classifications

### Product SaaS Classification

Default classification type. Distinguishes software products from service businesses.

**Classes**:
- `PRODUCT_SAAS` — Software products/platforms (SaaS, licenses, apps)
- `SERVICE` — Agencies, consultancies, custom dev shops
- `UNCLEAR` — Not enough information to determine

**Indicators for PRODUCT_SAAS**:
- "our platform", "subscription", "sign up", "dashboard"
- "API access", "pricing plans", "software product"

**Indicators for SERVICE**:
- "we help companies", "consulting", "agency"
- "custom development", "professional services", "we work with clients"

**Example usage**:
```bash
python3 ~/Projects/agency/outreach/workflows/Executions/classify_leads_llm.py \
  .tmp/scraped_leads.json \
  --classification_type product_saas \
  --min_confidence medium \
  --output .tmp/classified_leads.json
```

## Custom Classification

Provide your own classification criteria using `--classification_type custom`.

**Required parameters**:
- `--custom_prompt` — Classification prompt with placeholders
- `--primary_class` — Primary value to filter for
- `--exclude_class` — Value to exclude

**Prompt placeholders**:
- `{name}` — Company name
- `{industry}` — Industry field
- `{keywords}` — Keywords field
- `{desc}` — Company description (truncated to 500 chars)

**Example: High-ticket vs Low-ticket**:
```bash
python3 ~/Projects/agency/outreach/workflows/Executions/classify_leads_llm.py \
  .tmp/scraped_leads.json \
  --classification_type custom \
  --custom_prompt "Classify as HIGH_TICKET, LOW_TICKET, or UNCLEAR. HIGH_TICKET = enterprise software, B2B SaaS with complex sales. LOW_TICKET = self-serve products, consumer apps. Company: {name}. Industry: {industry}. Description: {desc}. Respond with ONLY one word." \
  --primary_class high_ticket \
  --exclude_class low_ticket \
  --min_confidence medium \
  --output .tmp/high_ticket_leads.json
```

## Confidence Levels

Control the aggressiveness of filtering:

### High Confidence
**Filter**: Keep only `primary_class`
**Use when**: You need maximum precision, willing to lose potential leads
**Example**: Only confirmed product SaaS companies, no uncertain cases

```bash
--min_confidence high --primary_class product_saas
```

### Medium Confidence (Default)
**Filter**: Keep `primary_class` + `unclear`
**Use when**: Balanced approach, want to preserve borderline cases for manual review
**Example**: Product SaaS + unclear companies (might be SaaS but lacking info)

```bash
--min_confidence medium --primary_class product_saas
```

### Low Confidence
**Filter**: Exclude only `exclude_class`
**Use when**: You want maximum leads, only exclude clear mismatches
**Example**: Everything except confirmed service agencies

```bash
--min_confidence low --exclude_class service
```

## Cost & Performance

**Speed**: ~2 minutes for 3,000 leads
**Cost**: ~$0.30 per 1,000 leads
- Calculation: 20 tokens/lead × $0.015/1K tokens (Claude Sonnet 4.5 input pricing)

**Model**: `claude-sonnet-4-20250514` (Claude Sonnet 4.5)
**API**: Anthropic Message Batches API (parallel processing, not sequential)

**Performance example** (3,000 companies):
```
Total companies: 3000
Product SaaS: 1213 (40.4%)
Services/Agencies: 1626 (54.2%)
Unclear: 161 (5.4%)

Filtering: MEDIUM confidence (product_saas + unclear)
Final count: 1374 companies
```

## Error Handling

**>80% unclear classifications**:
- **Problem**: Poor data quality, vague descriptions
- **Solution**:
  - Scrape with better keywords to get richer descriptions
  - Customize prompt with more specific indicators
  - Manually review sample leads to refine criteria

**API rate limits**:
- Script auto-polls batch status every 2 seconds
- No manual intervention needed
- Batches support up to 10,000 requests

**Batch polling timeout**:
- Batches typically complete in 1-3 minutes
- No hard timeout in script (polls until `ended`)

**Classification disagreement**:
- When uncertain, defaults to `unclear` classification
- `unclear` is included by default in medium confidence filtering

## Output

**Filtered JSON file**:
```json
[
  {
    "company_name": "Stripe",
    "company_description": "Payment infrastructure for the internet",
    "industry": "Financial Services",
    "keywords": "payments, API, developer tools",
    "_classification": "product_saas"
  }
]
```

**Google Sheet upload** (optional):
```bash
python3 ~/Projects/agency/outreach/workflows/Executions/update_sheet.py \
  .tmp/classified_leads.json \
  --sheet_name "Product SaaS Leads - Classified"
```

Returns Google Sheet URL for sharing with client or team.

## Python Code Template

### Basic Batch Classification

```python
import os
import anthropic
import json
from dotenv import load_dotenv

load_dotenv()
client = anthropic.Anthropic(api_key=os.getenv("ANTHROPIC_API_KEY"))

# Create batch requests
requests = []
for i, company in enumerate(companies):
    requests.append({
        "custom_id": f"company_{i}",
        "params": {
            "model": "claude-sonnet-4-20250514",
            "max_tokens": 20,
            "messages": [{
                "role": "user",
                "content": f"Classify as PRODUCT_SAAS, SERVICE, or UNCLEAR: {company['company_name']}"
            }]
        }
    })

# Submit batch
message_batch = client.messages.batches.create(requests=requests)
batch_id = message_batch.id

# Poll for completion
import time
while True:
    batch = client.messages.batches.retrieve(batch_id)
    if batch.processing_status == "ended":
        break
    time.sleep(2)

# Retrieve results
results = list(client.messages.batches.results(batch_id))

# Parse classifications
for result in results:
    company_idx = int(result.custom_id.split('_')[1])
    classification = result.result.message.content[0].text.strip().lower()
    companies[company_idx]['_classification'] = classification
```

### Custom Classification with Filtering

```python
# Define custom prompt
CUSTOM_PROMPT = """Classify as {class1}, {class2}, or UNCLEAR.

{class1} = {class1_description}
{class2} = {class2_description}

Company: {name}
Description: {desc}

Respond with ONLY one word."""

# Create request with formatted prompt
def create_request(company, idx, prompt_template):
    prompt = prompt_template.format(
        class1="HIGH_TICKET",
        class2="LOW_TICKET",
        class1_description="Enterprise B2B software with complex sales cycles",
        class2_description="Self-serve consumer products under $100/month",
        name=company['company_name'],
        desc=company.get('company_description', 'No description')[:500]
    )

    return {
        "custom_id": f"company_{idx}",
        "params": {
            "model": "claude-sonnet-4-20250514",
            "max_tokens": 20,
            "messages": [{"role": "user", "content": prompt}]
        }
    }

# Filter by confidence
def filter_by_confidence(companies, confidence_level, primary_class, exclude_class):
    if confidence_level == 'high':
        return [c for c in companies if c['_classification'] == primary_class]
    elif confidence_level == 'medium':
        return [c for c in companies if c['_classification'] in [primary_class, 'unclear']]
    else:  # low
        return [c for c in companies if c['_classification'] != exclude_class]
```

## Complete Example Workflow

**Scenario**: Filter 5,000 scraped software companies to find only product SaaS (exclude agencies)

```bash
# Step 1: Classify leads
python3 ~/Projects/agency/outreach/workflows/Executions/classify_leads_llm.py \
  ~/Projects/agency/outreach/.tmp/scraped_software_companies.json \
  --classification_type product_saas \
  --min_confidence medium \
  --output ~/Projects/agency/outreach/.tmp/product_saas_filtered.json

# Output:
# Total companies: 5000
# Product SaaS: 2100 (42.0%)
# Services/Agencies: 2650 (53.0%)
# Unclear: 250 (5.0%)
#
# Filtering: MEDIUM confidence (product_saas + unclear)
# Final count: 2350 companies

# Step 2: Upload to Google Sheet
python3 ~/Projects/agency/outreach/workflows/Executions/update_sheet.py \
  ~/Projects/agency/outreach/.tmp/product_saas_filtered.json \
  --sheet_name "Product SaaS - Classified 2026-02-24"

# Output:
# ✓ Sheet URL: https://docs.google.com/spreadsheets/d/...
```

**Result**: 2,350 high-quality product SaaS leads ready for outreach campaign.
