# Android Emulator Smoke CI

Run Maestro smoke tests on a hosted Android emulator in CI without false results, covering a resilient emulator install, whole-node text selectors, clearing signed-in state from cached emulator images, and honest evidence for audio and harness failures.

## What this skill does

A smoke suite on a hosted emulator usually fails for harness reasons rather than app reasons. This skill covers the four that cost the most time: the emulator download that dies part-way, selectors that do not match because Maestro compares whole text nodes, cached emulator images that keep a signed-in session, and reports that call something passed when the emulator cannot prove it.

## When to use it

- Adding or repairing an emulator smoke job in CI
- The job fails with a truncated SDK download before the emulator boots
- A Maestro assertion cannot find text that is on screen
- A cached run starts already signed in
- Audio or other hardware behaviour is being reported as passed from an emulator

## Example use cases

- Add a retrying pre-step for the emulator and system image install
- Change a short exact selector to a regex for a sentence inside a longer text node
- Wipe app data from an EXIT trap so a cached image never keeps a session

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |

## How to use

Copy `SKILL.md` into your AI tool as an instruction or system prompt. Provide the CI setup, the build under test, the flows and what the emulator cannot prove, then follow the structured output.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
