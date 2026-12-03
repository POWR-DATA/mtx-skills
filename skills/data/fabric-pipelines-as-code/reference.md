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
