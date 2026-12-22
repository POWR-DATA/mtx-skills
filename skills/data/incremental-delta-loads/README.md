# Incremental Delta Loads

Design incremental loads into Delta tables that survive replays, late arrivals and deletes, covering watermark checkpoints and batch identity, SCD2 rebuilt from applied deliveries, soft deletes with snapshot guards, quarantine that does not delete keys, MERGE classification checked against operationMetrics, open-source Delta overwrite rules, and PySpark timestamp comparisons.

## What this skill does

Gives an agent a procedure for loading source changes into current-state and SCD2 Delta tables, in Microsoft Fabric or open-source Delta, so that crashes and replays are safe, late changes land in the right place in history, and deletes only happen on evidence. It also covers the runtime traps that break local tests and silent MERGE results.

## When to use it

- Designing a bronze-to-silver incremental load into Delta
- A replay duplicated rows or a crash skipped a window
- A late change lost an SCD2 version
- A deleted key came back, or a whole set of keys was wrongly deleted
- Local tests on open-source Delta fail on overwrite
- A load reports a false out-of-order failure on timestamps

## Example use cases

- Move a checkpoint so it advances only after the commit and the succeeded stage record
- Rebuild SCD2 history from applied bronze deliveries after a late change between equal versions
- Add soft deletes with an empty-delivery guard and a delete-share threshold
- Check MERGE classification against `operationMetrics` to catch a second writer

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |
| `reference.md` | Load-on-demand excerpts: checkpoint order, MERGE metrics check, `writeTo().overwrite`, boolean column backfill, timestamp comparison |

## How to use

Copy `SKILL.md` into your AI tool as an instruction or system prompt. Describe the source, its change column and snapshot behaviour, the target tables and the delete and quarantine rules, then follow the structured output. Load `reference.md` for code. Related skills: `medallion-architecture-designer` for the layer design, and `fabric-pipelines-as-code` for orchestrating the load in Fabric.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
