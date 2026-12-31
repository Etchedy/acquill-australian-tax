# Acquill Australian Tax

Search Australian tax law, ATO public rulings and ATO guidance from Claude, ChatGPT or any other AI app that takes MCP connectors. It is free, needs no sign-in or API key, and has no monthly limit.

Address: `https://tax-au.acquill.com/mcp` (Streamable HTTP)

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-etchedy-acquill-australian-tax-13354776/badge.svg)](https://www.tensorblock.co/mcp/servers/github-etchedy-acquill-australian-tax-13354776)

## What it covers

- Fifteen tax Acts and regulations, section by section, from the Federal Register of Legislation.
- ATO public rulings, determinations, practical compliance guidelines and practice statements.
- ATO guidance for businesses, individuals and tax professionals.
- Rates and thresholds by income year, each with its source.
- Calculators for individual and company tax, salary or dividend, depreciation, Division 7A loans, car fringe benefits, super, capital gains, GST, PAYG withholding, due dates, and late lodgment penalties and interest.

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
| `tax_rates` | Dated Australian tax rates from ATO pages and the Acts: personal (residents, foreign residents, working holiday makers), medicare (levy thresholds and surcharge), study_loans, company, fringe_benefits, super, division_7a, gst, capital_gains, depreciation (write-off, pool, car limit), luxury_car, interest_penalties. year is an income year such as 2026-27; leave empty for the current one. |
| `individual_income_tax` | Works out Australian income tax for an individual for a full income year (2023-24 to 2027-28): tax by band for a resident, foreign resident or working holiday maker, the low income tax offset, Medicare levy with the low income and family reductions, Medicare levy surcharge, study loan (HELP) repayment, franking credits, and the refund or amount to pay. taxable_income is after deductions and includes franking credits. For the surcharge give days_without_hospital_cover; for a study loan give study_loan_balance. Leaves out: part-year residents, tax averaging, the seniors and pensioners offset amount, private health insurance rebate, foreign income offset, capital gains minimum tax and the working Australians offset (2027-28). |
| `company_tax` | Works out company income tax for 2021-22 to 2026-27: the base rate entity test (aggregated turnover under $50 million and no more than 80% passive income) that decides 25% or 30%, tax after offsets and instalments, and the most a dividend can be franked, which uses last year's turnover and income. Passive income means dividends (other than non-portfolio), franking credits, interest, royalties, rent and net capital gains. The previous-year figures are optional; without them this year's are used. Leaves out: not-for-profit companies, life insurers, credit unions, consolidated groups, the loss tests, loss carry-back (years from 1 July 2026), R&D and minimum tax rules. |
| `salary_vs_dividend` | Compares ways to pay out a year's company profit to one owner-director who is an Australian resident, for 2023-24 to 2026-27: all salary (with super guarantee on top), all fully franked dividend, and a mix if salary is given. Shows company tax, personal tax with franking credits and Medicare levy, super after 15% tax in the fund, Division 293 tax and the cash left. company_profit is before the director's own salary and super. base_rate_entity false means 30% company tax. Leaves out: payroll tax, workers compensation, personal services income rules, salary sacrifice, Medicare levy surcharge, study loans, more than one shareholder, trusts, and retained profits. |
| `depreciation` | Works out the decline in value of one asset year by year under the general capital allowance rules: prime cost (cost x days / 365 x 100% / life) or diminishing value (opening value x days / 365 x 200% / life), from the day it is first used or installed ready for use, with the car limit for the year and the business share. cost excludes any GST credit claimed. For a passenger car set is_car; the car limit is stored for cars first held in 2020-21 to 2026-27. Leaves out: small business pooling and the instant asset write-off (use small_business_pool), low-value pools, the $300 immediate deduction, balancing adjustments on sale, second-hand rental assets, and temporary full expensing. |
| `small_business_pool` | Works out a small business's simplified depreciation for one income year, 2023-24 to 2026-27: assets costing less than $20,000 written off at once, dearer ones added to the pool at 15%, 30% of the opening pool, and the whole pool written off when it is under $20,000 before the deduction. Give each new asset's full cost less any GST credit, and its business share: the $20,000 test uses the full cost. is_car applies the car limit. disposals are the business share of sale proceeds of pooled assets. Leaves out: assets under the general rules, improvements to assets already written off, sale of an asset written off earlier, changed business use, and lock-out rules. |
| `division_7a_loan` | Works out the minimum yearly repayment, interest and balance of one private company loan to a shareholder or associate under a complying Division 7A agreement, for income years up to 2026-27: 7 years unsecured, or up to 25 if fully secured by a registered mortgage. Give the loan, the lodgment day (the earlier of the due date and the actual day of lodgment of the company's return for the loan year) and every repayment. Repayments before the lodgment day come off the first year's principal. benchmark_rates overrides the stored 30 June rates, for a substituted accounting period or an older loan. Leaves out: the distributable surplus limit, unpaid trust entitlements, repayments funded by re-borrowing, the hardship discretion, and other payments treated as dividends. |
| `fbt_car` | Works out the taxable value of one car fringe benefit by the statutory formula, and the fringe benefits tax, for FBT years ending 31 March 2023 to 2027: base value x 20% x days available / days in the year, less the employee's after-tax contributions, then the gross-up (type 1 when a GST credit was available, type 2 when not) and 47%. cost_price includes GST, luxury car tax and delivery, not registration or stamp duty. first_held gives the one-third cut after four years. Set exempt_electric_car for a car that meets the electric car exemption: the tax is nil but the value is still reported. Leaves out: the operating cost (logbook) method, commitments from before 10 May 2011, exempt employers, pooled cars, and other vehicles. |
| `super_guarantee` | Works out the minimum super guarantee an employer owes on an employee's earnings for 2021-22 to 2026-27, with the rate for the day the pay is made and the maximum contribution base (a quarterly limit to 30 June 2026, a yearly one from 1 July 2026). earnings are ordinary time earnings, or qualifying earnings from 1 July 2026: no overtime, but with salary sacrificed to super. The rate follows the day of payment, not the period worked. For pay dates and due dates use due_dates. Leaves out: the super guarantee charge for late payment, Norfolk Island rates, defined benefit funds, awards that require more, and under-18s working 30 hours a week or less. |
| `super_contribution_caps` | Works out one person's super contribution room for 2021-22 to 2026-27: the concessional (before-tax) cap with unused amounts carried forward from the five years before, any excess, the non-concessional (after-tax) cap with the bring-forward by total super balance, and Division 293 tax over $250,000. Concessional contributions include super guarantee, salary sacrifice and deductible personal contributions, counted when the fund receives them. List contributions for each earlier year to carry room forward; a year not listed adds none. Leaves out: a bring-forward already started in an earlier year, defined benefit funds, downsizer and small business contributions, tax on excess contributions, and release elections. |
| `capital_gains` | Works out the net capital gain for one income year from a list of sales, for CGT events from 1 July 2021 to 30 June 2027: gain or loss on each asset, losses taken off in the best order (gains without the discount first), earlier years' losses, then the discount of 50% for resident individuals and trusts, one-third for complying super funds, none for companies. The discount needs 12 clear months, leaving out the days of purchase and sale; the date is the contract date. All sales must fall in one income year. Leaves out: events from 1 July 2027, when the discount rules change, indexation for assets bought before 21 September 1999, small business concessions (flagged only), main residence, rollovers, and part discounts for foreign or temporary residents. |
| `gst_check` | Works out Australian GST in an amount (one eleventh of a GST-inclusive price, or 10% on top of a GST-exclusive one), and checks whether an enterprise must register: current turnover (this month and the 11 before) or projected turnover (this month and the 11 after) of $75,000 or more, $150,000 for a non-profit body, or any turnover for taxi and ride-sourcing. Turnover leaves out GST, input taxed sales and sales not connected with Australia. Give an amount, turnovers, or both. Leaves out: whether a sale is taxable, GST-free or input taxed, the margin scheme, credits you can claim, GST groups, imported services and low value goods. |
| `due_dates` | Gives the Australian lodgment and payment date for one obligation, moved to the next business day where the ATO's rule allows: company or individual tax return, quarterly or monthly BAS, PAYG instalments, the FBT return, and super guarantee (quarterly to 30 June 2026, then 7 business days after each payday). period_end is the last day of the income year, quarter, month or FBT year, or the payday for payday super. A public holiday for the whole of any state counts everywhere; holidays are stored for July 2026 to June 2027. through_agent uses the agent lodgment program, stored for 2025-26 returns and 2026-27 activity statements. Leaves out: deferrals, substituted accounting periods, consolidated groups, trusts and super funds. |
| `late_penalty_interest` | Works out the failure to lodge penalty (one penalty unit for each 28 days or part, up to five, times 2, 5 or 500 for larger entities, at the unit value when each 28 days began) and interest on unpaid tax, compounded daily at each quarter's rate, for 1 July 2021 to 31 March 2027. Use general interest for tax unpaid after its due date: end_date is the day it is paid. Use shortfall interest for extra tax on an amended assessment: due_date is the original due date and end_date the day of the notice. Give due and lodged dates for the penalty, or amount and dates for interest, or both. Leaves out: remission, part payments, shortfall penalties, the super guarantee charge, and running balance account interest. |
| `payg_withholding` | Works out the tax to withhold from one weekly, fortnightly, monthly or quarterly pay by the ATO's formulas (Schedules 1 and 8), for pay made from 1 July 2024 to 30 June 2027: the scale from the tax file number and Medicare declarations, study loan component, tax offsets claimed, and the family Medicare levy adjustment. earnings are gross pay plus taxable allowances, after salary sacrifice. The payday picks the table, not the days worked. ATO tax tables can differ by a dollar through rounding; both are accepted. Leaves out: working holiday makers, seniors, lump sums, bonuses and back pay, termination pay, daily or casual tables, shearers, performers, 53-week years and extra withholding asked for by the employee. |
| `check_coverage` | What is loaded, how current it is, and what is not covered. |

All tools are read-only.

## Try

> A company lent its shareholder $80,000 in May 2026. What does Division 7A need by the lodgment day, and what interest rate applies for 2026–27?

## About

This repository holds the connector's public listing files. The server runs at https://tax-au.acquill.com. It is published by [Acquill](https://acquill.com/australian-tax-connector), which makes an AI agent for accounting firms. Acquill also publishes free tax connectors for [Canada](https://acquill.com/canadian-tax-connector), [New Zealand](https://acquill.com/new-zealand-tax-connector), [the United Kingdom](https://acquill.com/uk-tax-connector) and [the United States](https://acquill.com/us-tax-connector).

It is a research tool, not tax advice. The Australian Taxation Office does not endorse it. Questions are answered and not stored. See the [privacy page](https://tax-au.acquill.com/privacy).

Support: hello@acquill.com
