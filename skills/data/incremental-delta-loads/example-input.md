# Example Input

## Context

Harbourline Logistics loads work orders from its maintenance system into a Fabric lakehouse every night. The source exposes an OData feed with a `modified_at` timestamp and a `row_version` sequence. Bronze stores each delivery as received; silver holds `work_order_current` and `work_order_history` (SCD2). Engineers run unit tests locally on open-source Delta 3.2.

## Input provided

**Current design:**

- The load reads `modified_at > checkpoint` up to the time the job starts, and writes the checkpoint before the MERGE
- SCD2 is updated by comparing the new batch with `work_order_history`
- Keys missing from the nightly OData read are physically deleted from `work_order_current`
- Rows that fail validation are quarantined individually

**What went wrong:**

1. A late change to order WO-4471 (status B at sequence 4, after A at 1 and A at 7) left history with A then B; the A@7 version vanished
2. A deleted order reappeared when an older version arrived in a later batch
3. One night the OData read stopped after two pages and 60% of orders were deleted
4. Orders with one quarantined line were deleted as missing
5. A job crash after the checkpoint write skipped a window of changes
6. Local tests fail with "does not support truncate in batch mode", and one test reports a false out-of-order failure

**Ask:** redesign the incremental load so replays, late changes and deletes are safe.
