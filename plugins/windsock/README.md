# Windsock for Claude

Windsock estimates what general aviation aircraft are worth and shows the market data behind each estimate. This plugin connects Claude to Windsock's hosted MCP server and adds five skills for questions that owners, buyers, brokers, lenders and tax preparers ask about a specific aircraft.

Give Claude a tail number (a US N-number, or a registration from one of 17 other national registers) and ask what the aircraft is worth, who it's registered to, what it costs to fly for a year, or what a county assessor will want to see.

## What you can ask

- "What is N62WP worth?"
- "Who owns N62WP, and is there a lien on it?"
- "What does a Bonanza A36 cost to own if I fly 120 hours a year out of KDEN?"
- "I'm looking at N62WP. What should I check before I buy it?"
- "Help me get the records together for my aircraft's property tax in Texas."
- "Which airworthiness directives apply to a 1962 Cessna 172C?"

## Skills

| Skill | What it does |
|---|---|
| `value-aircraft` | Estimated market value with an uncertainty range, the inputs behind it, and how hours, avionics and condition move it. Comparables on request. |
| `registry-ownership` | Current registrant, ownership history, lien status and operator of record, plus the FAA title and airworthiness records search (a paid order, placed only after you see the price and agree). |
| `cost-of-ownership` | Yearly and per-hour cost: fuel, engine reserve, maintenance, insurance, storage, loan interest, depreciation, and crew for turbine aircraft. |
| `aircraft-prebuy` | A buyer's pass over one aircraft: value, cost to own, comparables, airworthiness directives, how it has been flown, and market timing. |
| `aircraft-tax-evidence` | A tax evidence case for an aircraft you own or manage: the questions your state asks, an estimated range for the charge, and a packet of your records for the tax office. Not tax advice. |

Claude picks the right skill from your question. You can also call one directly, for example `/windsock:value-aircraft N62WP`.

## Setup

In Claude Code:

```
/plugin install windsock --marketplace team-windsock/windsock-mcp
```

The plugin adds the Windsock MCP server (`https://windsock.ai/mcp`). The first time Claude calls it, you sign in to Windsock in your browser. If you don't have an account, one is created for free when you sign in. In Claude Code you can also run `/mcp` and choose `windsock` to sign in.

The free plan includes up to 100 tool calls a month: lookups, registry search, instant valuations, cost of ownership, reference data (ADs, STCs, avionics, make/models), market metrics, weather and fuel-price forecasts. Valuation reports, aircraft tracking, logbook search and portfolio tools need Windsock Pro, Enterprise or a paid API plan. An FAA title search is a separate per-order charge. When a tool needs a plan you don't have, Claude says which one and carries on with the free tools.

## How Windsock words its answers

- **Not tax, legal or financial advice.** Windsock gives estimates and organises records; for your own tax position, ask the tax office or a tax professional.
- Windsock values are model estimates, not certified appraisals.
- Lien and financing answers distinguish FAA filings from Windsock's own estimates, and say "unknown" when neither is on record.
- Tax figures are estimates from your answers and Windsock's value, never a bill. Windsock files nothing and doesn't tell you that you are compliant; the tax office sets the value and the rate.
- Ordering an FAA title search charges your saved card, so Claude shows the price and asks before ordering.

## Support

- Docs: https://windsock.ai/mcp
- Help: https://windsock.ai/contact or team@windsock.ai
- Privacy policy: https://windsock.ai/app/privacy-policy
- Terms: https://windsock.ai/app/terms-of-service

The plugin is MIT licensed.
