---
name: incremental-delta-loads
description: Design incremental loads into Delta tables that survive replays, late arrivals and deletes, covering watermark checkpoints and batch identity, SCD2 rebuilt from applied deliveries, soft deletes with snapshot guards, quarantine that does not delete keys, MERGE classification checked against operationMetrics, open-source Delta overwrite rules, and PySpark timestamp comparisons
author: PowerData
version: 1.0.0
license: MIT
---

# Incremental Delta Loads

## Purpose

Load source changes into Delta tables (Microsoft Fabric or open-source Delta) incrementally so that a crash, a replay, a late-arriving change or a partial snapshot never loses, duplicates or wrongly deletes a record. The traps are checkpoints that move too early, SCD2 history rebuilt from already-collapsed versions, missing-key deletes on incomplete snapshots, and MERGE results nobody checks.

## When to use

When designing or reviewing an incremental load from a source system into a current-state or SCD2 Delta table, typically the bronze-to-silver step of a medallion lakehouse (see `medallion-architecture-designer`). Apply before the first incremental run, when adding deletes or quarantine, and when a load produced lost history, resurrected deletes, duplicated rows or a false out-of-order failure. For orchestrating the load in Fabric pipelines, see `fabric-pipelines-as-code`.

## Inputs expected

Partial inputs are fine; state assumptions for the rest.

- The source: change column (timestamp or sequence), whether it can send a complete snapshot, and how it pages
- Target tables: current-state, SCD2 history, or both, with business keys
- Delete semantics: explicit delete flags, missing-key detection, or none
- Whether bad rows are quarantined, and how backfills are requested
- Runtime: Fabric, or open-source Delta (and version) for local tests

---

## Guiding principles

- **Capture the high-water mark before reading.** Read `>= checkpoint - overlap` up to that mark, inclusive, so rows with equal values are re-read, not lost.
- **Advance the checkpoint last.** Only after the target commit and after the stage is recorded as succeeded. A crash in between re-reads the same window, gets the same batch id, finds it applied, and catches the checkpoint up.
- **Backfills have their own state.** A backfill range is part of the batch identity and never moves the forward checkpoint.
- **Rebuild SCD2 history from applied deliveries, never from stored history.** Use every delivery already applied to the key (the bronze rows of batches whose apply succeeded) plus the new batch. Stored history has already collapsed unchanged versions, so a late change between two equal versions (A@1, A@7, then B@4) cannot be placed correctly and the A@7 version is lost.
- **Mark deletes; do not remove rows.** Set `_is_deleted` plus the deleting batch id in the current-state table. With a source sequence, a late older version is then stale against the delete instead of resurrecting the key.
- **Missing-key deletes need a complete, consistent snapshot.** A paged OData read is not one. Refuse an empty delivery, and any delivery that would delete more than a configured share of the keys.
- **Quarantine and missing-key deletes do not mix.** A quarantined row's key looks missing from the snapshot and gets deleted. Quarantine every row of an affected key rather than some of them, and replace the batch's quarantined rows on replay so they do not duplicate.
- **Classify before MERGE, then check the commit.** Count inserted, updated, unchanged, stale and deleted rows first, then compare with the commit's `operationMetrics`. A mismatch means another writer touched the table. `numTargetRowsUpdated` includes `WHEN NOT MATCHED BY SOURCE` updates, so expected updates equal changed rows plus rows marked deleted.
- **Write overwrites that open-source Delta accepts.** Open-source Delta 3.2 rejects `saveAsTable` with `replaceWhere`, and `mode("overwrite")` on an existing table, with "does not support truncate in batch mode". Use `df.writeTo(table).overwrite(condition)`, which Fabric also accepts.
- **Compare timestamps in Spark, not Python.** PySpark returns stored timestamps as naive local times, so comparing them in Python with a UTC value gives wrong answers. Compare in Spark against a timezone-aware literal, and build test data with `tzinfo=UTC`.

## Process

1. **Define batch identity** from the source, the read window (checkpoint minus overlap up to the captured high-water mark) and any backfill range, so a replay of the same window yields the same batch id.
2. **Record stage state** per batch: read, applied, succeeded. Skip the apply when the batch is already applied, then catch the checkpoint up.
3. **Classify the batch** against the target: inserted, updated, unchanged, stale, deleted. Compare in Spark with timezone-aware literals.
4. **Decide deletes.** Use explicit delete flags where the source sends them. Use missing-key deletes only from a complete, consistent snapshot; refuse empty deliveries and any delivery over the delete-share threshold.
5. **Quarantine whole keys**, never part of a key, and exclude quarantined keys from missing-key detection. On replay, replace the batch's quarantined rows.
6. **Apply with MERGE** for current state, marking deletes with `_is_deleted` and the batch id.
7. **Check `operationMetrics`** against the classification, counting rows marked deleted as updates. Fail the stage on a mismatch.
8. **Rebuild SCD2** for touched keys from all applied deliveries plus the new batch, and overwrite with `writeTo(table).overwrite(condition)`.
9. **Record the stage as succeeded, then advance the checkpoint.**
10. **When adding a boolean marker column**, backfill it to false straight after the `ALTER`, or rows with NULL drop out of `NOT col` filters.

See [`reference.md`](reference.md) for the checkpoint order, the metrics check and the overwrite call.

## Output format

1. **Batch identity and checkpoint**: window rule, overlap, high-water mark capture, backfill state, advance order
2. **Classification and MERGE**: row classes, MERGE clauses, `operationMetrics` check
3. **SCD2 history**: rebuild source, scope of keys rebuilt, write method
4. **Deletes**: delete source, soft-delete columns, snapshot guards and thresholds
5. **Quarantine**: key-level rule, interaction with deletes, replay behaviour
6. **Runtime notes**: open-source Delta and Fabric write calls, boolean column backfills, timestamp handling in code and tests
7. **Replay and failure test plan**: crash points and the expected outcome of each

## Quality checklist

- [ ] The high-water mark is captured before the read, and the window is inclusive with an overlap
- [ ] The checkpoint advances only after the commit and the succeeded stage record
- [ ] Backfill ranges are part of batch identity and never move the forward checkpoint
- [ ] SCD2 is rebuilt from applied deliveries plus the new batch, not from stored history
- [ ] Deletes are soft (`_is_deleted` plus batch id); late older versions are stale against them
- [ ] Missing-key deletes only run on a complete, consistent snapshot, with empty-delivery and delete-share guards
- [ ] Quarantine covers whole keys, never triggers a delete, and is replaced on replay
- [ ] MERGE results are checked against `operationMetrics`, with deletes counted as updates
- [ ] Overwrites use `writeTo(table).overwrite(condition)`
- [ ] New boolean markers are backfilled to false after the `ALTER`
- [ ] Timestamp comparisons happen in Spark with timezone-aware literals; tests use `tzinfo=UTC`

## Avoid

- Reading up to "now" instead of a high-water mark captured first, or an exclusive lower bound
- Advancing the checkpoint before the target commit or before the stage is recorded
- Letting a backfill move the forward checkpoint
- Rebuilding SCD2 from the stored history table
- Physically deleting rows from the current-state table
- Missing-key deletes from a paged read, an empty delivery, or a delivery that deletes most keys
- Quarantining some rows of a key, or combining quarantine with missing-key deletes unguarded
- Trusting a MERGE without comparing its `operationMetrics`
- `saveAsTable` with `replaceWhere`, or `mode("overwrite")` on an existing table, under open-source Delta
- Comparing Spark timestamps with UTC values in Python

## Example usage

> "Our nightly load from the work-order system into a Fabric lakehouse lost an SCD2 version after a late change, resurrected a deleted order, and deleted a batch of keys whose rows had been quarantined. Local tests on open-source Delta also fail on overwrite. Redesign the incremental load."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
