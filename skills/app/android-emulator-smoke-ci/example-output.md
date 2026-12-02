# Example Output

## 1. Install step

A pre-step script runs before the emulator action. It installs the emulator and the API 34 system image up to three times each, deletes a partial package between tries, and stops the job unless the emulator answers `-version` and the image folder contains `source.properties`. Three failures still fail the job.

## 2. Selector review

| Check | Selector | Reason |
|---|---|---|
| Contact reply sentence | `.*We usually reply within 2 business days\..*` | The sentence is part of one longer text node |
| Send button | `^Send$` | The button text is exactly Send |
| Report title | Exact | A whole text node |

## 3. State handling

An EXIT trap, registered before the first signed-in flow, force-stops the app, runs `pm clear` and requires `Success`, wipes the backup copy and syncs. If any step fails the job fails, so the cache action does not save an image holding a session.

## 4. Evidence table

| Flow | Result | Notes |
|---|---|---|
| Menu | Passed | |
| Theme picker | Passed | |
| Sound settings | Passed for controls | Playback untested: emulator runs with `-noaudio` |
| Sign in and sign out | Passed | State wiped on exit |
