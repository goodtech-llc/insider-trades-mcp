---
name: insider-trades-data
description: How to query SEC insider-trading data correctly with the insider-trades tools — which filters exist, how to page, the one-call views (a company's insider roster, one insider's record, Form 144 planned sales, late filings, CSV export), and the four ways a query returns a confident wrong answer. Use whenever answering questions about insider buying or selling, Form 4 or Form 144 filings, or what a company's executives and directors are doing with their own shares.
---

# Working with insider-trading data

Two tools: `search_insider_transactions` (individual filings, plus the views
below) and `insider_trading_analytics` (totals, time series, rankings). Reach
for analytics whenever the question is "how much", "which companies" or "who
bought most" — it aggregates server-side, where paging through filings would be
slow and easy to get wrong. One analytics call covers at most 365 days; for a
longer period, call once per year and add the results.

## One call instead of many

These read every filing in their range rather than a page, so prefer them to
paging and adding up:

- **Who a company's insiders are, and how many shares each holds:**
  `search_insider_transactions` with `view: roster` and the company. Not one
  search per insider.
- **One insider's whole record** ("their first buy since", "have they ever
  sold"): `view: history` with `reportingOwnerCik` (and a company to narrow
  it). It says the first date the data covers and which of their filings at
  SEC are not read here: mention both.
- **Form 144 planned sales:** `view: planned_sales` lists notices of proposed
  sales (insider, shares, market value, planned sale date). A notice is a plan,
  not a trade. Asked how many notices, give the notices and the amendments
  (Form 144/A) apart.
- **Late filings:** `minDaysLate` (3 for every late Form 4, 30 for trades a
  month or more old), across the market with a filing-date range, or for one
  company or insider.
- **Buys that raised a holding by a percent:** `minStakeChangePct` (e.g. 25),
  largest first, including buys into no prior holding (`newPosition`). Filing
  dates up to 92 days.
- **Companies where several insiders bought:** `insider_trading_analytics` with
  `minBuyers` (e.g. 3), most buyers first, with each buyer's name, role, amount
  and date. Filing dates up to 92 days.
- **An export:** `format: csv` writes every matching row to a file and returns
  a download link (valid for an hour). Give the user the link, not the rows. It
  needs one `transactionTypes` value (purchase, sale or grant), a company or an
  insider; filing dates up to 366 days.

## Get the entity right first

- A company is identified by **ticker** (`issuerTicker`) or **CIK**; an insider
  only by **CIK**. There is no name search: "find Elon Musk's trades" has to
  start by finding his CIK, usually from a filing at a company he is known to
  file for.
- CIKs are numeric and may arrive zero-padded. Either form works as a filter.

## The four ways to get a confident wrong answer

**1. Treating the first page as the whole answer.** A response carries
`hasMore` and `nextCursor`. If `hasMore` is true, there are more filings that
match, and any total computed from that page is wrong. Page with the cursor and
the same filters, or use the analytics tool instead. Never say "there were 25
buys" when 25 is the page size.

**2. Reading an empty page as "none".** A filtered search walks the data a
stretch at a time (an insider over a `filingDateInEst` range, or a trade-date
range with a type, role or title), so a page can come back short, even with
`count: 0`, and `hasMore: true`. That means "nothing in the part searched so
far", not "no such trades": keep paging with the cursor before saying there are
none. (Several transaction types at once, with a company or insider and either
kind of date range, are fine.)

**3. Using the type filter on older data.** It misses filings from before about
mid-2025, because older records lack the classification it reads. For history,
leave `transactionTypes` unset and separate buys from sales yourself using the
`action` field on each row.

**4. Repeating an impossible dollar amount.** A pipeline defect can multiply a
share count by a misread price, so an officer at a small company appears to have
bought billions of dollars of stock. Rows like that come back flagged
`amountSuspect`, and the result carries a warning. Quote the share count for
those, and say the dollar value looks wrong; do not include them in totals.

## What the data does and does not cover

- **History depends on the plan.** Free keys reach back one year, paid keys to
  the start of the data in 2025. Ask for a date range beyond the plan and the
  tools say so plainly, naming the earliest date allowed — that is a plan limit,
  not an absence of trades.
- **The data starts in 2025.** No trades found before then means they are not
  here, not that there were none. Say the data starts in 2025.
- **Dates:** `filed` is when the filing reached the SEC, `traded` is when the
  trade happened. They differ, often by days. Filters exist for both
  (`filingDateInEst*` and `periodOfReport*`); say which one an answer is about.
- **Late filings.** A row's `daysLate` is the days from its trade to its filing.
  "This week" or "recent" means filed in that time; call a row filed 30 or more
  days after its trade a late filing of an old trade, not new buying or selling.
- **"Bought" is not always "on the open market".** A purchase (code P) is an
  open-market or private purchase, which includes shares bought in an IPO or a
  placement. Say "bought" unless the filing's footnotes say open market.
- **Not every row is a purchase or a sale.** Grants, option exercises and shares
  withheld for tax are filed on the same forms and show as `action: "other"`.
  Counting them as buying is the most common way to overstate insider buying.
- **`scheduled10b51: true`** means the trade came from a plan set up in advance.
  Those carry far less signal than a discretionary trade — worth mentioning when
  a large sale turns out to be pre-scheduled.

## Reading the result

Each row is one filing, summarised: who, at which company, which direction, how
much, and the filing id. A filing with both purchases and sales carries `buyUsd` and
`sellUsd` as well as its net. Pass `detail: "full"` for a single filing when you
need every transaction leg, footnotes and the SEC links — it is much larger, so
do not use it for a list.

- **`formType`** is the form as filed: `4/A` is an amended Form 4. Say so when
  an amendment is the source.
- **`sharesOwnedAfter`** and **`stakeChangePct`** describe the holding the trades
  were made in (that share class, held directly or through trusts or funds),
  not every share the insider owns. `newPosition` means a buy into no prior
  holding.
- **`planAdoptionDate`** is when the 10b5-1 plan behind a scheduled trade was
  adopted or last changed: a plan adopted shortly before a large sale is worth
  mentioning.
- **`offeringKind`** marks shares bought from the company in an offering (an IPO,
  placement or subscription; `offeringUsd` of the amount). That is a deal's
  allocation, not a market buy: keep it out of "biggest buys". Rankings by
  purchases already take those amounts off and list them under
  `offeringsExcluded`.
- **`secUrl`** is the filing on sec.gov: cite it as the source.

## Rankings

- **Who bought most, by role:** `insider_trading_analytics` with `top: insiders`
  takes `officerTitles` (e.g. `CEO`, `CFO`; comma-separated for several) and
  `ownerRoles` (`director`, `officer`, `tenPercentOwner`). For "which CEOs
  bought" rank with `officerTitles: CEO` rather than paging through filings.
- **Which companies:** `top: issuers` leaves out issuers with no trading ticker
  (non-traded funds, trusts, private companies) and the result says which were
  left out; pass `includeUntraded: true` when the question is about them too.
- Totals and rankings already leave out flagged amounts and list them under
  `amountsExcluded`, and offering purchases under `offeringsExcluded`; mention
  an exclusion when it changes the answer.

## Answering well

- Say what the window was and whether more matched than you read.
- Link the filings you relied on (`secUrl`).
- Prefer share counts when a dollar amount is flagged.
- Distinguish open-market buying from grants and exercises.
- This is filing data, not investment advice. Describing what insiders did is
  useful and honest; recommending a trade off the back of it is neither.
