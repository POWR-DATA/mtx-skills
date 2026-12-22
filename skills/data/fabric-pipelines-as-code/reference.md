# Outlook alert activities

The Office 365 Outlook connection must already exist (created in the Fabric UI). Inject `<recipients;separated>` and `<connection-id>` at render time from a gitignored environment file. The Fail activity uses dependency `Completed` so the run stays Failed whether or not the email was sent.

```json
[
  {
    "name": "Alert on failure",
    "type": "Office365Email",
    "dependsOn": [
      {
        "activity": "Each source",
        "dependencyConditions": ["Failed"]
      }
    ],
    "typeProperties": {
      "to": "<recipients;separated>",
      "subject": "Run failed",
      "body": "<p>Run ID: @{pipeline().RunId}</p>"
    },
    "externalReferences": {
      "connection": "<connection-id>"
    }
  },
  {
    "name": "Fail run",
    "type": "Fail",
    "dependsOn": [
      {
        "activity": "Alert on failure",
        "dependencyConditions": ["Completed"]
      }
    ],
    "typeProperties": {
      "message": "One or more sources failed",
      "errorCode": "SourcesFailed"
    }
  }
]
```

# OneLake integration check

Read the tables straight from OneLake after a feed runs, so the check does not trust the notebooks' own evidence.

```python
token = credential.get_token("https://storage.azure.com/.default").token
opts = {"bearer_token": token, "use_fabric_endpoint": "true"}
uri = "abfss://<workspace>@onelake.dfs.fabric.microsoft.com/<lakehouse>.Lakehouse/Tables/<table>"

dt = DeltaTable(uri, storage_options=opts)
t = ...  # read dt with engine="datafusion": Fabric tables have deletion vectors
t = t.cast(pa.schema([f.with_type(pa.string()) if f.type == pa.string_view() else f for f in t.schema]))
rows = t.filter(pc.field("pipeline_run_id") == job_instance_id)   # @pipeline().RunId == API job instance id
```
