---
name: android-emulator-smoke-ci
description: Run Maestro smoke tests on a hosted Android emulator in CI without false results, covering a resilient emulator install, whole-node text selectors, clearing signed-in state from cached emulator images, and honest evidence for audio and harness failures
author: PowerData
version: 1.0.0
license: MIT
---

# Android Emulator Smoke CI

## Purpose

Run a short Maestro smoke suite against a debug or preview Android build on a CI-hosted emulator, and trust the result. Most of the time lost on such suites goes into the harness rather than the app: an SDK download that dies part-way, selectors that never match, a cached emulator image that keeps a signed-in session, and a runner that reports green after a flow failed.

## When to use

When adding or repairing an emulator-based smoke job in GitHub Actions or a similar runner, when the job fails before the emulator boots, when a Maestro assertion cannot find text that is plainly on screen, or when results differ between a cold run and a cached run.

## Inputs expected

Partial inputs are fine.

- The CI system, runner image and the emulator action or script in use
- The build under test (how the APK is fetched and checked) and the Android API level and image
- The flows to run and any test accounts or fixtures they sign in with
- What cannot be tested on an emulator (for example audible playback) and how that is currently reported

---

## Guiding principles

- **Wrap the emulator install in a retry step.** On hosted runners, `sdkmanager --install emulator` can die with `Premature EOF` after a few seconds, and the emulator-runner action installs once without retrying. Add a pre-step that installs the emulator and the system image up to three times, deletes a partial package between tries, and fails fast if the emulator does not answer `-version` or the image lacks `source.properties`.
- **Maestro matches a whole text node.** A short exact string cannot match a sentence that is only part of a longer node. Assert partial text with a regex such as `.*phrase.*`, anchor exact labels (`^Send$`) so they stay strict, and check each selector against the screen's source or view hierarchy rather than guessing.
- **Clear app state from an EXIT trap before the cache is saved.** A cached emulator snapshot can preserve a signed-in session in app data, and the cache action saves only when the job succeeds. Register the wipe before the signed-in flows (force-stop, a `pm clear` that must print `Success`, backup wipe, sync) so it runs on pass and on failure, and fail the job if any wipe step fails so the cache is not saved.
- **Report what the emulator cannot prove as untested.** An emulator started with `-noaudio` cannot prove playback, so audio checks are recorded as untested rather than passed.
- **Fail closed on harness bugs.** Exit-status or stdin handling that lets a failed flow report green cost more time than the app bugs did. Make the runner exit non-zero on any flow failure and print the plan it actually ran.

## Process

1. **Fetch and verify the build**: download the APK and check its checksum before touching the emulator.
2. **Install the emulator tooling**: run the retrying pre-step, then the emulator action.
3. **Run the flows**: with selectors checked against the real screens, and a runner that propagates every failure.
4. **Wipe state on exit**: from the trap, with every wipe step required to succeed.
5. **Record evidence**: per flow: passed, failed or untested, with the reason for anything untested.

## Output format

1. **Install step**: retry count, partial-package cleanup and the fail-fast checks
2. **Selector review**: which selectors are exact, which are regex, and why
3. **State handling**: what is wiped, where, and what happens if a wipe step fails
4. **Evidence table**: each flow as passed, failed or untested, with notes

## Quality checklist

- [ ] The emulator and system image install is retried and verified before the emulator action runs
- [ ] Partial-text selectors use a regex; exact labels are anchored
- [ ] App state is wiped from an EXIT trap registered before signed-in flows, and a failed wipe fails the job
- [ ] Audio and other unprovable checks are reported as untested
- [ ] A failed flow always produces a non-zero exit status

## Avoid

- Trusting a single `sdkmanager` call on a hosted runner
- Writing short exact selectors for text that sits inside a longer node
- Letting a cache save an emulator image that still holds a signed-in session
- Reporting audio playback as passed from a `-noaudio` emulator
- Piping or redirecting in a way that hides a failed flow's exit status

## Example usage

> "Our Android smoke job fails before the emulator boots with a truncated download error, then once it runs, a contact page check never matches although the text is on screen. A later run starts already signed in. Make the job reliable and tell us honestly what it proves."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
