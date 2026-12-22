# Incremental Delta Loads: Reference

Load-on-demand excerpts for [`SKILL.md`](SKILL.md). Illustrative, load-bearing lines only; replace `<...>` placeholders.

---

## Checkpoint order

```python
hwm = read_high_water_mark(source)                    # 1. capture before reading
window = (checkpoint - overlap, hwm)                  # inclusive at both ends
batch_id = make_batch_id(source, window, backfill_range)
if not stage_applied(batch_id):
    df = read_source(source, ">=", window[0], "<=", window[1])
    # ... classify, MERGE, check metrics, rebuild SCD2
    record_stage(batch_id, "succeeded")               # 2. after the target commit
advance_checkpoint(source, hwm)                       # 3. last; a replay catches up here
```

A backfill run passes `backfill_range`, stores its own state, and skips `advance_checkpoint`.

## MERGE metrics check

```python
from delta.tables import DeltaTable

expected_inserts = n_inserted
expected_updates = n_updated + n_marked_deleted       # includes WHEN NOT MATCHED BY SOURCE updates

# ... MERGE ... whenNotMatchedBySourceUpdate(set={"_is_deleted": "true", "_deleted_batch_id": "<batch-id>"})

m = DeltaTable.forName(spark, "<table>").history(1).collect()[0]["operationMetrics"]
if int(m["numTargetRowsInserted"]) != expected_inserts or int(m["numTargetRowsUpdated"]) != expected_updates:
    raise RuntimeError("MERGE metrics differ from classification: another writer touched the table")
```

## Overwrite that open-source Delta 3.2 and Fabric accept

```python
# Rejected by OSS Delta 3.2 ("does not support truncate in batch mode"):
# df.write.format("delta").option("replaceWhere", cond).saveAsTable("<table>")
# df.write.format("delta").mode("overwrite").saveAsTable("<existing-table>")

from pyspark.sql import functions as F
df.writeTo("<table>").overwrite(F.col("<key>").isin(touched_keys))
```

## Boolean marker column

```sql
ALTER TABLE <table> ADD COLUMNS (_is_deleted BOOLEAN);
UPDATE <table> SET _is_deleted = false WHERE _is_deleted IS NULL;   -- straight after the ALTER
```

## Timestamps

```python
from datetime import datetime, timezone
cutoff = datetime(2026, 1, 1, tzinfo=timezone.utc)
late = df.filter(F.col("changed_at") < F.lit(cutoff))   # compare in Spark, not in Python
```
