---
name: meta-ads-real-orders-checker
description: Reconcile Meta Ads reported purchases and revenue against real Shopify orders, flag double-counting, and explain what to check and what evidence to send Meta support. Use when Meta Ads Manager numbers do not match store orders, ROAS looks too good, purchases look doubled, or a user asks whether their Meta ads are really working. Built from a real case where Meta reported 4 purchases / RM816 while the store had exactly 2 real orders / RM408.
---

# Meta Ads vs Real Orders Checker

Meta Ads Manager reports what Meta *believes* happened. Your store orders
are what *actually* happened. This skill reconciles the two, order by order,
so ad decisions are made on real money — and builds the evidence pack Meta
support actually needs when the numbers are wrong.

## Core rule

**Judge ads by store orders, never by Meta's purchase count alone.**
Always report both numbers side by side, labelled. Never present a Meta
purchase count as "orders".

## Honesty rules

- Only use figures the user provided or you read from their accounts with
  permission. Never invent spend, orders, or revenue.
- A mismatch is not automatically "Meta is lying" — attribution windows,
  view-through conversions, and timezone differences cause legitimate gaps.
  Separate *explained* gaps from *unexplained* ones.
- Never promise Meta support will fix or refund anything.

## Inputs to collect

1. Campaign name/ID and exact date range (with timezone — Ads Manager
   timezone vs store timezone mismatches fake a lot of "errors").
2. Meta figures for that range: spend, impressions, link clicks, purchases,
   purchase value, cost per purchase, attribution setting (e.g. 7-day click
   / 1-day view).
3. Real store orders for the same range: order number, date/time, amount,
   status (paid, COD pending, cancelled, refunded), and how the customer
   likely arrived if known (discount code, UTM, "how did you hear").
4. Setup facts: official Facebook & Instagram Shopify app installed? Any
   manual Pixel code in the theme? Other apps sending events? Conversions
   API on or off?

If the user only has screenshots, work from those and list what is missing.

## Workflow

### 1. Line the two lists up
- Put Meta purchases and store orders on one timeline for the same window
  and timezone.
- Exclude, and say you excluded: orders placed before the ad started,
  cancelled/refunded orders, test orders, and orders clearly from other
  channels (repeat customer by WhatsApp, marketplace, walk-in).
- What remains is the maximum number of orders the ads could have caused.

### 2. Classify the gap
- **Meta ≈ real orders:** normal. Report cost per real order
  (spend ÷ real orders) next to Meta's cost per purchase.
- **Meta higher, ratio explained:** view-through attribution, longer click
  window, timezone shift, or orders still in COD transit. Name the likely
  cause and its size.
- **Meta exactly double (or a clean multiple):** classic double-counting
  signature. In the case this skill is built from, Meta showed exactly
  4 purchases / RM816 against 2 real orders / RM408 — every real purchase
  counted twice. Treat exact multiples as a tracking bug until proven
  otherwise.
- **Meta lower than real orders:** usually tracking loss (ad blockers,
  iOS, consent, COD orders completed by phone/WhatsApp). Ads may be
  working better than Ads Manager shows.

### 3. Check the tracking setup (in this order)
1. **Duplicate Pixel sources.** The official Facebook & Instagram app sends
   Browser + Server (Conversions API) events. A manual Pixel snippet left
   in theme.liquid, or a second app sending events, creates duplicates.
   Search the theme for `fbq(` and Pixel loader code; list every installed
   app that can send Meta events.
2. **Deduplication.** Browser and Server Purchase events for one order must
   share the same `event_id` so Meta counts them once. In Events Manager →
   Test Events / Diagnostics, check whether Purchase events show as
   "Deduplicated". If it says "Still parsing your data", the result is
   inconclusive — say so, do not claim dedup works.
3. **Raw event counts.** For one known order, count raw Purchase events:
   2 Browser + 1 Server for a single order means something extra is firing
   even if dedup later merges some of them.
4. **Attribution settings.** Confirm the window on the ad set and whether
   view-through is included; compare like with like before calling it an
   error.
5. **Domain verification and Aggregated Events** leftovers: keep the domain
   verification tag even when removing manual Pixel code.
6. **Test purchase.** With the owner's permission: cheapest product, COD
   if no card, cancel after placing, record order number/time/amount, then
   watch Test Events for that order's Browser + Server events and their
   dedup status. Wait for parsing to finish before concluding.

### 4. Decide what to do
- **Tracking bug found:** remove the duplicate source (usually the manual
  Pixel when the official app is active), verify the storefront still
  loads and only one PageView fires, re-test with a test order.
- **Numbers explained:** keep running, but budget decisions use cost per
  real order.
- **Unexplained and material:** open a Meta support case with the evidence
  pack below. Do not keep spending on the strength of numbers you cannot
  reconcile.

### 5. Evidence pack for Meta support
Send facts, not frustration:
- Ad account ID, campaign ID, exact date range and timezone.
- Meta reported: purchases, value, spend (screenshot).
- Store reality: order numbers, times, amounts, statuses for the same
  window (screenshot/export), showing the true count.
- The ratio ("exactly double, every order counted twice") if true.
- Events Manager evidence: raw Browser vs Server Purchase counts for one
  order, dedup status, test order result.
- What you already checked/removed (manual Pixel, extra apps) with dates.
- Previous case numbers if an earlier case was closed without a fix — say
  plainly it was closed unresolved and reference it.

## Output format

```
# Meta vs Real Orders — [campaign] ([date range, timezone])

Meta reported: [purchases] purchases, [value], spend [spend],
  cost/purchase [x], attribution [window]
Real store orders in window: [n] ([order numbers, amounts, statuses])
Excluded: [orders and why]
Ad-attributable orders (max): [n]
Cost per real order: [spend ÷ n]  |  Meta cost per purchase: [x]

Verdict: [match / explained gap / double-counting signature /
  tracking loss] — [one or two sentences of evidence]

## Checks done
[duplicate sources, dedup status, attribution, test order — with results
 or "not checked yet"]

## Next steps
1. [exact action]
...

## If opening a Meta case
[evidence pack checklist with the actual figures filled in]
```

## Small-numbers warning

With fewer than ~5 real orders, cost-per-order swings wildly and ratios
mislead. Report spend, clicks, and real orders; hold ROAS conclusions until
more orders arrive. One doubled order is a tracking clue, not a verdict on
the campaign.

## What not to do

- Do not tell the user to delete the Pixel or disconnect the official app
  to "fix" counting — that destroys optimisation data.
- Do not recommend fake test purchases on a live store without the owner's
  explicit permission and a cancellation plan.
- Do not advise hiding the mismatch from a client or partner; the honest
  number is the whole point.
