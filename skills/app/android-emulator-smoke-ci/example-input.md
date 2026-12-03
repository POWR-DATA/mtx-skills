# Example Input

## Context

A mobile app team runs a Maestro smoke suite (menu, theme picker and sound settings) on a hosted Android emulator in GitHub Actions against a preview APK. The emulator image is cached between runs to save time.

## Input provided

**Runner:** hosted Linux runner with an emulator-runner action, API 34 image, emulator started with `-noaudio`

**Observed:**

- Some runs end after about ten seconds of the emulator install with `Premature EOF`, then an `adb` connection error
- A contact page check for "We usually reply within 2 business days." never matches
- A later cached run starts already signed in as the test account
- The report lists "sound plays" as passed

**Constraint:** keep the flows as they are; only the harness may change.

**Ask:** make the job reliable and make the report honest.
