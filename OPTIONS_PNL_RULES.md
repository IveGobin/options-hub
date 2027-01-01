# Options P&L rules — IBKR Unified Analyzer

Reference for every change to how `IBKR Unified Analyzer.html` calculates option P&L, stock P&L from
assignments, or any P&L aggregation (monthly chart, Closed P&L matrix / quarters, KPIs, stat badges).
**Read this before such a change, keep the code consistent with it, check the invariants below, and
update this file (incl. the changelog) in the same change.**

## 1. Data sources (IBKR Activity Statement CSV)

| Section | Used for |
|---|---|
| `Trades` – `Order` rows (Equity and Index Options) | proceeds, commission, dates, codes `O` / `C` / `A` (assignment) / `Ex` (exercise) / `Ep` (expired); `Basis` column of `A`/`Ex` rows = option premium |
| `Trades` – `SubTotal` rows | IBKR realized P/L and net quantity per option symbol (one row per loaded file → summed) |
| `Realized & Unrealized Performance Summary` | list of option symbols, open vs. closed (`unrTotal`) |
| `Open Positions` | open options: quantity, cost basis (premium), value, unrealized P/L |
| `Financial Instrument Information` | option symbol aliases after corporate actions (see §4) |
| `Trades` – `Order` rows (Stocks) | FIFO stock lots; `C. Price` of `A` rows = stock close on the assignment day (win rate only) |

## 2. Assignment / exercise rule (the core rule)

**The option premium is realized OPTION P&L. Shares from an assignment are booked at the STRIKE price.**

- IBKR does the opposite: it reports realized P/L = 0 on the assignment row and rolls the premium into
  the share cost basis (`strike − premium/sh` for puts, `strike + premium/sh` for calls). This app does not.
- Formula, per option symbol:
  `realPL = Σ SubTotal Realized P/L + Σ Basis of the symbol's A / Ex rows` (Basis is signed:
  + credit kept on a short option, − debit paid on a long option that is exercised).
- Month of realization = date of the assignment (each closing trade, see §3).
- Examples (2026 statement):
  - `EOSE 16OCT26 3.5 P`: sold for $122 − $5.39 commission, assigned 2026-10-12 → realized **+$116.61** in Oct '26; 500 EOSE shares at **$3.50**.
  - `NFLX 17JUL26 75 P`: SubTotal −1,167.63 + assigned premium 88.30 → **−$1,079.34**.
  - `TEM 21AUG26 60 C` (short call assigned): premium +$24.96 is option P&L; the 100 TEM shares are sold at **$60**.
- In code: `optTradeMap[sym].realPL` / `optRealPL(sym)` is the **single source of truth**. It feeds
  `closedPL` (Closed P&L matrix, quarters, stat badges, win rate, “Options income”), `optByMonth`
  (monthly chart), `o.tradePL` (put/call split) and `assignedPositions[].realAtAssign`.
  Never compute realized option P/L from `proceeds + comm` or from the raw SubTotal value elsewhere.
- Stocks: the FIFO book (`STOCKS TABLE`) books assigned shares at the strike (`perShare = 0`); no premium adjustment.
- Assigned table: “Stock cost / share” = strike; break-even (strike ∓ premium) is shown for information only.
- Closed options detail table includes assigned contracts (status `Assigned`, buyback 0). It matches FIFO on
  both sides (sold → bought back, and bought → sold, marked `(long)`) with **signed** commissions (exchange
  rebates are positive), so the sum of all rows = `closedNet`.
- Win rate (count of wins / losses only, no P&L amount changes): an assigned short **put** is judged by its
  break-even. Result = `realPL − max(0, strike − stock close on the assignment day) × shares`; > 0 is a win,
  < 0 a loss. The close is the `C. Price` of the stock-side `A` row (same ticker and day); if it is missing,
  the sign of `realPL` decides. Later stock moves do not count (they are stock P&L). Assigned calls: sign of
  `realPL`. Because of this, `Gross win` / `Gross loss` (split by the sign of `realPL`) need not match the counts.
  Example: `EOSE 16OCT26 3.5 P` +116.61 − (3.50 − 2.39) × 500 = −438.39 → loss.

## 3. Month attribution

- Realized P/L is booked in the month of **each closing trade** (`optRealByMonth`: Realized P/L of the trade row
  + `Basis` of `A` / `Ex` rows). An option closed in several months is split between them. The split always adds
  up to `realPL`; what the trade rows do not explain goes to the month of `lastCloseDate` = last trade with code
  `C`, `Ep`, `A`, `Ex` or non-zero realized P/L (not simply the last trade — a symbol can be reopened).
- Win rate still counts each contract symbol once, whatever the number of months.
- Open option: its premium goes into the **expiry month** as open premium (hatched bar).
- Partially closed open option: realized part in the month of each closing trade; the open part in the expiry month.

## 4. Open vs. closed, symbol aliases

- An option is open when its (canonical) symbol is in `Open Positions`.
- Corporate actions can rename an option: e.g. `MOD 20NOV26 135 P` (Trades, R&U) → `MOD1 20NOV26 135 P`
  (Open Positions). `Financial Instrument Information` lists both OCC codes in one row with the new name as
  Description. `optAlias` maps old → new and every option symbol in Trades / SubTotal / R&U is canonicalised,
  otherwise the open position is treated as closed and its premium lands in the wrong month.

## 5. Stocks

- FIFO across all loaded files: buy cost = |proceeds| + |commission|; sell = proceeds − |commission|.
- Assigned shares at the strike (§2).
- Known limitation: fallbacks to IBKR’s own basis (quantity mismatch → `Open Positions` cost basis;
  shares sold that are not in the loaded history → `Basis` of the sell row; symbols with no trades → R&U)
  **include** assignment premium. Loading the full history avoids these fallbacks.
- The “IBKR statement” note under the stock table shows IBKR’s figures, which differ by the assigned premium.

## 5a. NAV flow and reconciliation (all amounts in base currency)

- Reconciliation: stock and option P&L are already net of commissions, so only Forex conversion commissions
  are added (never the total `Commissions` line of Change in NAV).
- Reconciliation, exchange rates: every USD cash flow counts at the rate of its own day, open values at the statement
  rate. Stocks = per-lot EUR result; options = USD result at the statement rate + `optFxEur`
  (Σ (proceeds + commission) × (1 / day rate − 1 / statement rate) over all option trades). IBKR's Forex P&L covers
  only the cash balance, so it is added in full: never subtract the currency effect of stocks from it.
  `optFxEur` is used only here; option P&L shown in EUR elsewhere still uses the statement rate.
- Reconciliation tolerance: 0.2% of the ending NAV, at least €5 (the app uses daily HNB rates, IBKR its own).
- R&U is kept from the newest statement only; Forex P&L = newest Forex total + Forex **realized** of the earlier ones.
- MtM breakdown comes from `Mark-to-Market Performance Summary` (position + transaction) summed over all files.
- Dividends, interest, withholding tax and fees come from Change in NAV (summed over all files). SYEP income is
  posted inside Interest: it is shown as lending and taken out of interest.
- Statements of one account that partly overlap are rejected when loading. One that lies completely inside another
  (saved or picked together) gives only its ending NAV; its trades are never counted.
- NAV log (`navLog`, IndexedDB store `meta`, also in backups): ending NAV of every statement ever loaded, one point per
  account and day (the last one loaded wins). It stays when a statement is replaced. `buildDashboard` adds the points
  of the loaded account inside the loaded period to `data.stmtEnds` (`kept: true`); with several accounts it adds none.
- Portfolio growth chart and put exposure % use `navTimeline`: actual NAVs (`.json` history first, a statement within
  3 days of a `.json` point is left out; then `stmtEnds`), estimates between them fitted through every actual value.
  These NAV points are never used in P&L or in the reconciliation.

## 6. Invariants — check after every change

Run the app with both statements loaded (2025 + 2026) and check:

1. For every month: closed part of the monthly options chart = same month in the Closed P&L matrix.
2. Sum of the quarters = sum of the months; a quarter with only one month so far equals that month
   (2026 statement to Oct 22: Oct '26 = Q4 '26 = **+$1,308.12**).
3. Moving premium between options and stocks must not change the total: options realized + stocks P&L in
   USD is the same before and after (2026: options +753.47 ⇔ USD stocks −753.47), and the NAV
   reconciliation difference is unchanged.
4. `MOD1 20NOV26 135 P` premium (+448.95) is in Nov '26 open premium, not in Sep '26.
5. Assigned shares show the strike as cost (EOSE lot 2026-10-12: $3.50/sh).
6. Sum of the profit column of the closed detail table = `closedNet` (statements to Oct 22, 2026: +$23,060.57).
7. The MtM breakdown adds up to Change in NAV's Mark-to-Market with no `Other` row; reconciliation difference
   ≈ +€16.25 (statements to Oct 22, 2026) and ≈ −€56.70 (to Dec 21, 2026), both within the tolerance.

## 7. Known pitfalls

- IBKR SubTotal realized P/L excludes the premium of assigned contracts; IBKR stock cost basis includes it.
- Renamed symbols after corporate actions (§4).
- Multi-leg positions (spreads, synthetics): use the signed premium (`premiumCollected`, long = debit = negative).
- Several loaded statements: SubTotal rows per file must be **summed**, not overwritten.
- The mobile cards (`make_mobile_preview.py`) have their own totals / fees / % kept code: when a table's calculation
  changes, change the cards too and check their TOTAL against the table.
- After changing the main HTML, regenerate the mobile preview (`python make_mobile_preview.py`), see CLAUDE.md.

## 8. Covered call figures per held stock (informational, not P&L)

`buildCoveredCalls` gives, per held stock, the current position and the call / assigned put premium that lowers
the effective cost of the shares. Its only user is the Ticker tab (§9); the former `Stocks & CC` tab was removed
in v2.28. It **reads** existing figures and changes none: avg cost stays FIFO at
the strike (§2, §5) and every premium stays realized option P&L.

- Current position ("lot") = shares since the stock's running quantity last went from 0 to > 0. Only
  premiums from then on count. Without the full history (`mismatch` / no trades) everything on the ticker counts.
- CC premium realized = `optRealPL(sym)` of short calls on the ticker (first trade is a sell), closed /
  expired / assigned on or after the lot start. Still-open calls count only their realized part, and only
  when IBKR reports a SubTotal (never `proceeds + comm`, which would be the open premium). Bought calls are excluded.
- Put premium = `premCollected` of short puts assigned into the lot (`assignedPositions`, date ≥ lot start),
  only for the assigned shares still held: × (remaining shares of the assigned FIFO lots / shares assigned).
  CC premium is not prorated (a call is not tied to particular shares).
  Skipped when the avg cost comes from IBKR's basis (`mismatch` / `eurBase`), which already contains it.
- Open CC: from `Open Positions` (short calls): contracts (`openContracts`) and premium (`openPrem`).
- Can still sell = `floor(shares / 100) − open short calls` (USD stocks only; negative = more calls than shares).
- Invariant: these figures do not move any figure in §6.

## 9. Ticker tab (informational view, not P&L)

The `Ticker` tab (`tickerOptions` / `buildTickerView` / `renderTickerDetail`) lists every stock and option
transaction of one selected ticker and shows the average price of the shares held with more and more premium
counted. Like §8 it only **reads** existing figures (FIFO book, `optRealPL`, `buildCoveredCalls`) and changes none.

- Selectable: every ticker with any activity (held stocks first, then sold stocks and options-only tickers).
  Without shares held there is no average; the transactions and their results are still listed.
- Groups: stock trades (FIFO book, assigned shares at the strike), short calls, short puts, bought options.
  All transactions are listed; only those of the current position (§8 lot rule) count in the averages,
  older ones are greyed. Bought options are never counted.
- Premium terms (USD stocks only):
  `A` closed calls = `ccReal` of §8; `B` open calls = full premium of open short calls (`openPrem`, as if they
  expire worthless); `C` assigned put premium = `putPrem` of §8 (only for assigned shares still held, not added
  when the avg cost comes from IBKR's basis); `D` closed puts = `optRealPL − assignBasis` of short puts realized
  in the current position, net with sign (a buyback at a loss raises the average); `E` open puts = full premium
  of open short puts.
- Averages, each `FIFO avg cost − premium / shares held`: #1 none, #2 `A`, #3 `A+B`, #4 `A+C`, #5 `A+B+C`,
  #6 `A+B+C+D`, #7 `A+B+C+D+E`.
- Mode switch under the ticker dropdown (`TK_MODE`, saved on the device): **Currently held** (default) is
  everything above. **All Time** counts the whole loaded history of the ticker:
  - base `#1` = FIFO avg cost − stock `realTotal` / shares held (net cost: a loss on shares sold earlier raises
    the average, a profit lowers it);
  - `A` = realized of every short call, `B` = full premium of every open short call, `C` = full `assignBasis`
    of every assigned short put (also for shares sold since; still 0 when the avg cost is IBKR's basis),
    `D` = `optRealPL − assignBasis` of every short put (also from before the shares were held), `E` as above.
    Nothing is greyed. Bought options are still never counted.
- Covered calls card at the top of the tab (collapsed by default, not filtered by the selected ticker): every held
  USD stock with ≥ 100 shares (or with open short calls) with `maxContracts`, open short call contracts and
  `canSell` from `buildCoveredCalls` (§8), plus shares not covered = shares − open contracts × 100.
- Invariants: in Currently held #1 = FIFO avg cost; #4 = avg cost − (`ccReal` + `putPrem`) / shares; #5 = #4 −
  `openPrem` / shares; sum of the "In average" columns = `A+B+C+D+E` (both modes); realized of all option groups =
  Σ `optRealPL` of the ticker. Loading this tab or switching the mode does not move any figure in §6.

## 10. Tax tab (informational view, not P&L)

The `Tax` tab (`buildTaxView` / `renderTaxView`) estimates Croatian capital gains tax (12%) if open positions were
closed now. It only **reads** the FIFO lots, `unrEur` and the open options' `unrPL`, and changes none.

- Five sections, all closed by default: lots held over 2 years, lots held under 2 years (both grouped by ticker,
  longest held first), Already realized (by calendar year), Tax gain and Tax loss (largest amount first).
- Already realized (`buildTaxYears`): options = `realPL` split by closing trade (`byDay`), each at the rate of its day;
  stocks = FIFO `realEur` per sale, without lots sold after more than 2 years. Must equal `IBKR Tax Calculator.html`
  for the same statements (it uses the same rules: assigned premium = option gain, shares at the strike).
- Lot = open FIFO lots of one ticker bought on one day. Tax-free from = purchase date + 2 calendar years + 1 day.
  Holding time is counted to today, prices are the statement's.
- Always calculated in EUR: stock lot = value at the statement rate − cost at the rate of the purchase day (assigned
  shares at the strike, §2); option = `unrPL` at the statement rate. The USD view only converts the result.
- Tax gain / loss are per position, as if all of it were closed: a stock counts only its lots under 2 years (result
  of older lots is shown but not counted). All open options count as taxable, whatever their age; options past expiry
  are left out. Closing commissions are not included.
- Stocks without lots (`mismatch` / `eurBase`) have no purchase dates: not in the lot lists (named in the note),
  counted as taxable in Tax gain / loss and marked.
- Invariant: taxable + not counted of all stocks = Σ `unrEur` of held stocks; options = Σ `unrPL` / statement rate.

## Changelog

- 2027-01-01 (v2.38): no P&L change. New `Tax` tab (§10): holding period of the lots, realized result by year, taxable
  gain / loss if closed now. Stock lots also carry `unitEur`. Mobile preview m31. `IBKR Tax Calculator.html` v1.1
  now counts the premium of assigned options and partly closed options, EUR stocks, COPA / COPAl and skips bad rates.

- 2026-12-22 (v2.32): no P&L change. Charts tab, options P&L by month: earlier years are folded into one row
  (total = sum of that year's months, closed + open); a year folds from April of the next year. Mobile preview m25.

- 2026-12-22 (v2.30): no P&L change. The ending NAV of every loaded statement is kept (NAV log, §5a) and used in the
  Portfolio growth chart and the put exposure % chart; older statements covered by a saved one add only their NAV
  instead of being rejected. Mobile preview m23.

- 2026-12-22 (v2.29): no P&L change. NAV reconciliation (§5a): options at the rate of each trade day, currency effect
  of stocks no longer subtracted from the Forex P&L, tolerance 0.2% of the NAV. The two errors cancelled out in the
  October statement (+€17.43) but not in the December one (−€962.57). Mobile preview m22.

- 2026-12-20 (v2.28): no P&L change. `Stocks & CC` tab removed; its figures are covered by the Ticker tab
  (averages per ticker, covered calls card). `buildCoveredCalls` stays (§8) without the fields only that tab used.
  Mobile preview m21.

- 2026-12-20 (v2.27): no P&L change. Ticker tab: collapsible covered calls card (all held stocks, contracts sold /
  left to sell), same figures as Stocks & CC. Mobile preview m20.

- 2026-12-20 (v2.26): no P&L change. Ticker tab (§9, GitHub issue #11 follow-up): `All Time` / `Currently held`
  switch. All Time counts the realized stock P&L of earlier sales in the base average and every premium on the
  ticker, also puts from before the shares were held (2026: TSLA #1 $340.92 → $349.94). Mobile preview m19.

- 2026-12-19 (v2.25): no P&L change. Loaded statements are saved on the device (IndexedDB) and open automatically;
  only the way files reach the unchanged pipeline (parse → checkOverlap → mergeSections → processIBKR) changed.
  Same-account overlap rules for saved statements (replace / reject), backup and restore. Mobile preview m18.

- 2026-12-19 (v2.24): no P&L change. New `Ticker` tab (§9, GitHub issue #11): all transactions of one ticker and
  seven premium-adjusted average prices. Mobile preview m17.

- 2026-12-01 (v2.23): no P&L change. Exposure charts replaced by one: put exposure as % of the NAV of that day (average
  and peak day by month, until the statement end). `navEstimate` / `navTimeline` give the NAV on any day.

- 2026-12-01 (v2.22): no P&L change in the main file. Mobile cards caught up with v2.20 / v2.21 (signed fees, cost to
  close and % kept with bought options, put premium of shares still held).

- 2026-12-01 (v2.21): realized option P/L is booked in the month of each closing trade instead of the month of the
  last one (§3). Totals and win rate unchanged; 2026: Jun 3,257.27, Jul 1,043.66, Aug 3,960.38, Sep 4,023.81
  ($158.54 moves from Q3 to Q2). Stocks & CC: put premium only for assigned shares still held (§8).

- 2026-12-01 (v2.20): NAV reconciliation no longer counts commissions twice and includes earlier years' Forex P&L;
  MtM breakdown from the MtM section (§5a); detail table with signed commissions and long round trips; income from
  Change in NAV, SYEP counted once; overlapping statements rejected. Realized option and stock P&L unchanged.
  Invariant 2 figure corrected: v2.9 code gives the same +1,308.12 on this statement.

- 2026-12-01 (v2.19): win rate judges assigned puts by break-even on the assignment day (§2) instead of always
  by the premium. Only the win / loss counts change (2026: 127/20 → 126/21); no P&L figure changes.

- 2026-11-13 (v2.16): added the `Stocks & CC` tab (§8): premium-adjusted avg cost per held stock, open
  covered calls, contracts still free to sell. Read-only view, no change to any P&L figure. Mobile preview m10.

- 2026-10-31 (v2.9): introduced the assignment rule (premium = option P&L, shares at strike) as a single
  source of truth (`optRealPL`); fixed monthly chart ≠ quarter matrix; added option alias mapping
  (MOD → MOD1); SubTotal rows summed across files; assigned contracts shown in the closed detail table.
