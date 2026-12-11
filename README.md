# Faraday

Configure and operate your [Faraday](https://faraday.ai) account from Antigravity, in plain language.

Faraday is a customer context platform. Bring in customer data, resolve identities, build audiences and personas, train predictive models (churn, conversion, LTV, lead scoring), and send person-level fields and predictions to your destinations: ad platforms, ESPs, CRMs, and warehouses.

## What you can do

- **Orient**: "Show me what's set up in my Faraday account and how it connects."
- **Bring in data**: add connections and datasets, then check what was ingested.
- **Build audiences**: create cohorts from customer behavior, demographics, and locations.
- **Predict**: train and review propensity outcomes, persona sets, and recommenders.
- **Deliver**: send per-person data and predictions to your destinations.

Every change applies to the Faraday account you sign in to.

## Setup

1. Install the Faraday plugin from the Antigravity Marketplace, or from this repo:

   ```bash
   agy plugin install https://github.com/faradayio/faraday-antigravity-plugin
   ```

2. Run `/plugin`, choose **faraday**, then **Sign in**. Antigravity opens a browser so you can sign in to Faraday and approve access.

The plugin needs no API keys. It connects to Faraday's hosted MCP server at `https://mcp.faraday.ai/mcp`.

## Requirements

- A [Faraday](https://faraday.ai) account.

## Links

- Documentation: https://faraday.ai/docs
- Privacy policy: https://faraday.ai/legal
- Support: support@faraday.ai
