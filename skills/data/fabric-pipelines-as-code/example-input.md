# Example Input

## Context

A team generates Microsoft Fabric data pipelines from environment files and deploys them with fabric-cicd. Analysts also need to open the pipelines in the Fabric UI. The workspace is on a small capacity. After a bronze JSON load, a dbt job runs against the lakehouse SQL analytics endpoint. Failed runs should send an email and remain visible as Failed in Monitor.

## Input provided

**Deploy path:** fabric-cicd from a generated pipeline definition, run by a CI service principal with workspace Contributor

**Observed in testing:**

- A pipeline whose transform activity is named `Transform (dbt)` deploys and runs, but nobody can save it (or a parent pipeline that calls it) in the Fabric editor
- An On-fail Outlook email is sent, yet Monitor shows the run as Succeeded
- The second notebook activity in the same pipeline fails with HTTP 430; retries sometimes hide the failure
- dbt occasionally sees no rows after a successful bronze load of landed JSON
- A Job Scheduler schedule cannot pass the list of sources as a parameter

**Constraint:** the Outlook OAuth connection does not yet exist; recipients must not be committed.

**Ask:** fix the generator and the run design so pipelines stay editable, failed runs stay Failed, Spark and dbt are reliable, and alerting is code-managed.
