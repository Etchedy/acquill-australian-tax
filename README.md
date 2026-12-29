# Acquill Australian Tax

Search Australian tax law, ATO public rulings and ATO guidance from Claude, ChatGPT or any other AI app that takes MCP connectors. It is free, needs no sign-in or API key, and has no monthly limit.

Address: `https://tax-au.acquill.com/mcp` (Streamable HTTP)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-etchedy-acquill-australian-tax-13354776/badge.svg)](https://www.tensorblock.co/mcp/servers/github-etchedy-acquill-australian-tax-13354776)

## What it covers

- Fifteen tax Acts and regulations, section by section, from the Federal Register of Legislation.
- ATO public rulings, determinations, practical compliance guidelines and practice statements.
- ATO guidance for businesses, individuals and tax professionals.
- Rates and thresholds by income year, each with its source.

Every result has the official page's address and the date it was read.

## Not covered

- Court and tribunal decisions.
- Private advice and class rulings.
- State and territory taxes such as payroll tax, stamp duty and land tax.
- Earlier versions of the Acts.

## Add it

- **Claude.** Settings, Connectors, Add custom connector, then paste the address.
- **ChatGPT.** Turn on developer mode in Settings, then create a connector with the address and no authentication.
- **Claude Code.** `claude mcp add --transport http acquill-australian-tax https://tax-au.acquill.com/mcp`
- **Cursor, VS Code and other MCP apps.** Add a remote server with this JSON:

```json
{ "mcpServers": { "acquill-australian-tax": { "url": "https://tax-au.acquill.com/mcp" } } }
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_tax` | Search Australian tax law and ATO material. Ask a whole question or give key words; a section ("s 8-1") or ruling number ("TR 2022/1") finds it directly. |
| `get_document` | Read a result of search_tax by its ID. Long documents come in windows: continue with next_start_char. To start at a search hit, give its passage_index as passage (the passage before it is included). |
| `get_legislation_section` | The current text of one section of an Australian tax Act or regulation, from the Federal Register of Legislation, e.g. act ITAA1997, section 8-1; act ITAA1936, section 109D; act GSTA1999, section 11-20; act FBTAA1986, section 58X. |
| `tax_rates` | Dated Australian tax rates from ATO pages and the Acts: personal (residents, foreign residents, Medicare levy), company, fringe_benefits, super, division_7a, gst, capital_gains, depreciation, luxury_car. year is an income year such as 2026-27; leave empty for the current one. |
| `check_coverage` | What is loaded, how current it is, and what is not covered. |

All tools are read-only.

## Try

> A company lent its shareholder $80,000 in May 2026. What does Division 7A need by the lodgment day, and what interest rate applies for 2026–27?

## About

This repository holds the connector's public listing files. The server runs at https://tax-au.acquill.com. It is published by [Acquill](https://acquill.com/australian-tax-connector), which makes an AI agent for accounting firms. Acquill also publishes a [Canadian tax connector](https://acquill.com/canadian-tax-connector) and a [New Zealand one](https://acquill.com/new-zealand-tax-connector).

It is a research tool, not tax advice. The Australian Taxation Office does not endorse it. Questions are answered and not stored. See the [privacy page](https://tax-au.acquill.com/privacy).

Support: hello@acquill.com
