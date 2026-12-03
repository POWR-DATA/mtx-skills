# Fabric Pipelines as Code

Author Microsoft Fabric pipelines as code, covering UI activity-name rules, failure alerting that keeps a run Failed, UI-only Outlook connections, child-run monitoring, parameterless schedules, long-running getDefinition, Spark session sharing, SQL endpoint refresh before dbt, and typeless bronze JSON.

## What this skill does

Pipelines that deploy through fabric-cicd or the REST API can still fail in the Fabric UI, in Monitor, and at run time. This skill captures the mismatches that block a UI save, turn a failed run green, hide child runs, and starve Spark or dbt, and it gives the checks and activity patterns that prevent them.

## When to use it

- Generating or deploying Fabric pipelines as code
- A pipeline runs but cannot be saved in the Fabric editor
- A failed run looks Succeeded in Monitor after an On-fail alert
- Consecutive notebook activities fail with HTTP 430 on a small capacity
- dbt or another warehouse query misses rows that just landed in the lakehouse
- A schedule needs per-environment values but cannot take parameters

## Example use cases

- Rename generated activities so a pipeline stays editable in the Fabric UI
- Add a Fail activity after an Outlook alert so the run stays Failed
- Share one Spark session across consecutive notebooks with a `sessionTag`
- Refresh the SQL analytics endpoint before a dbt run after a bronze load

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |
| `reference.md` | Load-on-demand excerpt: Outlook alert and Fail activity JSON |

## How to use

Copy `SKILL.md` into your AI tool as an instruction or system prompt. Provide the pipeline definition or generator, the deploy path, and any alerting, scheduling or capacity constraints, then follow the structured output.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
