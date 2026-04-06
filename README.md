# Vettt Audit — GitHub Action

Run [Vettt](https://vettt.me) security, functional, and quality audits on your codebase as part of your CI pipeline.

Each run costs **1 audit credit**. [Purchase credits →](https://vettt.me/pricing)

## Quick Start

```yaml
name: Vettt Audit
on:
  push:
    tags: ["v*"]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: miitheu/vettt-audit-action@v1
        with:
          api-key: ${{ secrets.VETTT_API_KEY }}
          app-id: "your-app-id"
```

## Setup

1. **Create a Vettt account** at [vettt.me](https://vettt.me/auth?mode=signup)
2. **Submit your app** at [vettt.me/submit](https://vettt.me/submit) — paste your GitHub URL, run the audit
3. **Copy your app ID** from the Dashboard (My Apps tab)
4. **Generate an API key** from Dashboard → Settings
5. **Add the secret** to your repo: Settings → Secrets → `VETTT_API_KEY`

## Inputs

| Input | Required | Description |
|-------|----------|-------------|
| `api-key` | Yes | Your Vettt API key (`vtk_...`). Generate in [Dashboard → Settings](https://vettt.me/dashboard?tab=settings). |
| `app-id` | Yes | The Vettt app ID to audit. Find it in your [Dashboard](https://vettt.me/dashboard). |

## Outputs

| Output | Description |
|--------|-------------|
| `score` | Overall audit score (0–100) |
| `tier` | Trust tier: `gold`, `silver`, `bronze`, or `none` |
| `status` | Resulting app status |

### Using outputs

```yaml
- uses: miitheu/vettt-audit-action@v1
  id: vettt
  with:
    api-key: ${{ secrets.VETTT_API_KEY }}
    app-id: "your-app-id"

- run: echo "Score is ${{ steps.vettt.outputs.score }}"
```

## Recommended Triggers

Don't run on every push — that burns credits. Recommended:

```yaml
# On version tags only (cheapest)
on:
  push:
    tags: ["v*"]

# On PRs to main (moderate)
on:
  pull_request:
    branches: [main]

# Manual trigger (on-demand)
on:
  workflow_dispatch:
```

## Pricing

| Pack | Price | Per audit |
|------|-------|-----------|
| 5 credits | $8 | $1.60 |
| 25 credits | $35 | $1.40 |
| 100 credits | $120 | $1.20 |

Your first audit is free. [Buy credits →](https://vettt.me/pricing)

## How It Works

1. The Action calls the Vettt audit API with your API key
2. Vettt runs a four-stage pipeline: security, functional, quality, and comparative analysis
3. Results are returned as step outputs (`score`, `tier`, `status`)
4. 1 audit credit is consumed per run
5. If credits are exhausted, the step fails with a clear error

The audit engine gets smarter with every run across all Vettt users. [Learn more →](https://vettt.me/methodology)

## License

MIT
