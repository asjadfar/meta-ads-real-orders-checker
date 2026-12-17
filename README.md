# Meta Ads vs Real Orders Checker — Claude Skill

Meta Ads Manager said 4 purchases and RM816 in revenue. The store had
exactly 2 real orders totalling RM408. Every purchase had been counted
twice. This skill exists so you catch that before you scale a budget on
numbers that are not real.

## What it does

- Lines Meta's reported purchases up against real Shopify orders, order by
  order, same date range and timezone.
- Classifies the gap: match, explained (attribution windows, view-through,
  COD in transit), exact-multiple double-counting, or tracking loss.
- Walks the tracking checks in the right order: duplicate Pixel sources
  (manual theme code vs the official Facebook & Instagram app), Browser +
  Server event deduplication and `event_id`, raw event counts per order,
  attribution settings, and a safe COD test purchase.
- Builds the evidence pack Meta support needs: IDs, screenshots, order
  list, dedup status, what you already fixed, previous case references.
- Reports cost per *real* order next to Meta's cost per purchase, always
  labelled — Meta's count is never presented as orders.

## How to use

Install the skill, then ask:

> Meta shows 12 purchases this week but I only have 7 Shopify orders.
> Campaign spent RM300. Help me reconcile.

Bring Ads Manager figures (or screenshots) and your order list for the
same dates. See `examples/` for a worked reconciliation.

## Honesty rules built in

- A mismatch is not automatically fraud — legitimate causes are checked
  first and named.
- "Still parsing" in Events Manager is reported as inconclusive, never as
  proof deduplication works.
- No promises that Meta support will fix or refund anything.
- Small order counts get a small-numbers warning instead of fake precision.

## Author

Asjad Farooq — Shopify store designer running Meta ads for a live
fragrance store (503 products / 53 brands), where ad results are judged by
real Shopify orders, not platform counts.
