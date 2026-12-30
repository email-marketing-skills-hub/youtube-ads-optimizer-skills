# Reporting and measurement guide

Publisher: [Automations.app](https://automations.app/)

## Establish the reporting contract
- Record the Google Ads account, currency, account-local date range, report grain, campaign subtype, network/ad format, metric definitions, and retrieval timestamp.
- Retain spend in original currency: Google Ads API cost_micros uses millionths of the account currency; do not confuse conversion value with micros. Round only for display. Do not aggregate unlike currencies unless the conversion method and dates are explicitly defined.
- Paid TrueView views, YouTube public views, and organic analytics are not interchangeable. View definitions depend on ad format. Bumper/non-skippable metrics may be inapplicable. A missing row is not proof of zero activity.
- Recalculate ratios from totals at one non-overlapping grain, not averages of percentages or ratios: CTR = clicks/impressions × 100; CPM = spend/impressions × 1,000; CPV = spend/eligible paid views; CPA = spend/compatible primary conversions; ROAS = compatible monetary value/spend. If a denominator is zero, or requisite fields are missing, return unavailable. Use compatible existing impression denominator for each view-rate definition.
- Capture attribution basis (interaction date versus conversion date), action inclusion, window and event type. Primary conversion counts, all conversions, engaged-view and view-through fields may overlap; don't add without documented disjoint definition. Recent conversions may change. Report no finality claim from absence of a warning.

## Official documentation (reviewed 2026-12-30)
- https://developers.google.com/google-ads/api/docs/conversions/reporting
- https://developers.google.com/google-ads/api/fields/v26/video
- https://support.google.com/google-ads/answer/10048752
- https://support.google.com/google-ads/answer/10197127
- https://support.google.com/google-ads/answer/10682377
- https://support.google.com/google-ads/answer/13982458
- https://support.google.com/google-ads/answer/14783551
- https://support.google.com/google-ads/answer/15973205
- https://support.google.com/google-ads/answer/16105206
- https://support.google.com/google-ads/answer/2375431
- https://support.google.com/google-ads/answer/2375464
- https://support.google.com/google-ads/answer/2375497
- https://support.google.com/google-ads/answer/3123169
- https://support.google.com/google-ads/answer/7450050
- https://support.google.com/google-ads/answer/9424882

This pack is independent and recommendation-only. The links are for documentation and do not confer API access or permission.
