## AstroTalk x Firebolt — Queries, data needs, and `poc` table fit

### Overview
This README summarizes the SQL in the workbook, the base data required, whether the existing single table `poc` can satisfy each query, and suggested indexing and modeling choices to make these workloads fast and reliable.

### What’s in the workbook (by intent)
- Campaign targeting and outcome summary (cohorts, AL/PO/Add in 24h window)
- VIP analysis with daily activity breakdown (app launches, paid consult, live spend)
- Signup → PO → R1 → R2/R5 funnel with time windows (D0, D1, D2, D3, D7)
- ARPU from R1 date across multiple windows (D7 → 1Y)
- DAU/MAU stickiness by VIP tag

### Can the single `poc` table satisfy these?
- Campaign targeting and outcome summary: No — needs event-level notifications, app launches, wallet transactions, rating reviews.
- VIP daily breakdown: Partially — VIP bucket from `total_recharge_amount` exists, but daily launches/consult/spend require event rows.
- Signup → PO → R1 → R2/R5 funnel: No — needs event-level PO and wallet rows with timestamps and `recharge_number`.
- ARPU windows from R1: No — needs all wallet events and amounts by time window.
- DAU/MAU stickiness: Partially — VIP tagging in `poc`, but DAU/MAU require day/month aggregates over event rows.

Conclusion: `poc` is a user-profile snapshot. Most workbook queries depend on event-grain data (launches, notifications, wallet, rating reviews). `poc` alone cannot accurately power them.

### What `poc` can support today
- VIP segmentation by `total_recharge_amount` (VIP1–VIP7 bucketing).
- High-level counts by `business_id`, `app_id`, `is_foreign`, `registration_date`.
- Rough approximations of recharge timings using `recharge_time_first..fifth` and `last_successful_recharge_time_millis` (accuracy depends on population and semantics).

### Minimal data model to satisfy all queries
- Keep `poc` for user attributes.
- Add event/fact tables (or views) with timestamps to support windowed logic:
  - `fact_wallet_events(user_id, creation_time, transaction_type, transaction, recharge_number, admin_id, service_id, calling_transaction_id, business_id)`
  - `fact_rating_review(user_id, creationtime, is_po, is_valid, service_type_id, live_event_id)`
  - `fact_app_launch(user_id, creationTime, businessId)`
  - `notification_events(userID, campaignName, delivered, viewed, creationTime)`
- Optional daily rollups for convenience/performance: `daily_user_launches`, `daily_user_consultation`, `daily_user_live_spend`.

### `poc` index and type recommendations (Firebolt-oriented)
- Current primary index is `last_consultation_date`. For the queries above, a user- and business-centric index will be more selective and scan-friendly.
- Recommended primary index orders (choose one based on dominant access pattern):
  - User-centric joins and filtering: `PRIMARY INDEX (user_id, business_id, app_id)`
  - Segmentation with time slicing: `PRIMARY INDEX (business_id, app_id, is_foreign, registration_date, user_id)`
  - VIP tagging and recent activity lookups: `PRIMARY INDEX (business_id, app_id, user_id, registration_date)`
- Data type cleanups:
  - Convert BIGINT millisecond fields to TIMESTAMP/TIMESTAMPTZ where supported: `creation_time`, `updation_time`, `last_successful_recharge_time_millis`, `recharge_time_*`.
  - `first_recharge_time_in_ms` is TEXT — convert to BIGINT or TIMESTAMP.
  - Convert integer flags to BOOLEAN: `is_native`, `is_foreign_temp` (if semantically boolean).
- Note: Some engines require recreating a table to change the primary index. In that case, create `poc_v2` with the new primary index and `INSERT INTO ... SELECT ...` from `poc`.

### Index recommendations for future event tables
- Wallet events: `PRIMARY INDEX (user_id, creation_time)`; consider orderings that keep common filters leftmost (e.g., `(business_id, creation_time, user_id)`).
- Rating reviews: `PRIMARY INDEX (user_id, creationtime)` to support PO-in-window checks.
- App launches: `PRIMARY INDEX (user_id, creationTime)` and/or `(businessId, creationTime)` for period scans.
- Notifications: `PRIMARY INDEX (userID, creationTime)`; add `campaignName` early in the order if campaign filters are dominant.

### Appendix — Query-to-table mapping (base data)
- Campaign targeting:
  - Needs: notifications, app launches, wallet, rating_review.
  - `poc` coverage: No (events missing).
- VIP daily breakdown:
  - Needs: app launches, rating_review, wallet, calling_transaction; plus VIP tagging from user profile.
  - `poc` coverage: Partial (VIP tag only).
- Signup → PO → R1 → R2/R5:
  - Needs: user signup time, rating_review for PO, wallet events with `recharge_number`.
  - `poc` coverage: No (event windows need full rows).
- ARPU from R1:
  - Needs: wallet event amounts and timestamps.
  - `poc` coverage: No (aggregates only).
- DAU/MAU stickiness:
  - Needs: wallet events by day/month; VIP tagging.
  - `poc` coverage: Partial (VIP tag only).

### Next steps
1) Confirm the dominant access patterns and set the `poc` primary index accordingly.
2) Ingest/define the required event tables (wallet, rating_review, launches, notifications).
3) Optionally add daily rollups or views for the VIP breakdown and stickiness queries.
4) Re-run the workbook queries against the new model.


