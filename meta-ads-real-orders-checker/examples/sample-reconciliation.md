# Sample reconciliation (based on a real case, figures as reported)

# Meta vs Real Orders — 12.12 Sales Campaign (14–15 Dec, MYT)

Meta reported: 4 purchases, RM816 value, spend RM129.48 of RM138 budget,
  7,418 impressions, 222 link clicks
Real store orders in window: 2
  - #1018, 14 Dec, RM248 COD (bundle order)
  - #1019, 15 Dec, RM160 COD (single product)
Excluded: none in window; earlier orders predate the campaign.
Ad-attributable orders (max): 2
Cost per real order: RM64.74  |  Meta cost per purchase: RM32.37

Verdict: Double-counting signature — Meta's purchases (4) and value
(RM816) are exactly double the real orders (2 / RM408). Attribution
windows explain small gaps, not a clean 2× on both count and value.

## Checks done
- Order timeline vs campaign start: both orders fall inside the window.
- Duplicate sources, dedup status, test order: to be checked in Events
  Manager (Browser vs Server Purchase counts for #1018/#1019, whether
  events show "Deduplicated", manual Pixel code in theme).

## Next steps
1. Events Manager: raw Purchase events for the two orders; dedup status.
2. Theme check for manual `fbq(` Pixel code alongside the official app.
3. COD test order (owner permission), cancel after, watch Test Events.
4. Budget decisions until fixed: use RM64.74 cost per real order.

## If opening a Meta case
- Ad account + campaign IDs, date range, timezone (MYT).
- Ads Manager screenshot: 4 purchases / RM816.
- Shopify orders screenshot: #1018 RM248 + #1019 RM160 = RM408.
- Events Manager dedup evidence and test-order result.
- Reference any earlier case closed without a fix.
