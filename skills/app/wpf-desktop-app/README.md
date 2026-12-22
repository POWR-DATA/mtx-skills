# WPF Desktop App

Build and test a WPF desktop app on modern .NET on Windows, covering the Adreno GPU colour swap, a bare-app memory baseline, runtime XAML smoke tests, dispatcher feedback loops, tray Efficiency Mode, csproj and test-runner traps, Smart App Control blocks, single-file test hand-offs, subclass styles and Obfuscar with System.Text.Json.

## What this skill does

Many WPF failures pass the build and the unit tests and only show on a real machine. This skill gives the rules and checks that catch them: padding bitmaps and software rendering on Qualcomm Adreno GPUs, measuring memory against a bare app, opening every changed window at runtime, keeping dispatcher loops off Normal priority, and handing test PCs a build that actually starts.

## When to use it

- Colours are wrong (red and blue swapped) on a Qualcomm Arm64 laptop
- Memory looks high and you are about to hunt for a leak
- A XAML change built cleanly but the app crashes when a window opens
- The UI freezes under hover or background work
- A tray app reacts slowly to global hotkeys
- Tests or freshly built exes are blocked by Smart App Control
- A build copied to a test PC asks for the .NET Desktop Runtime

## Example use cases

- Fix a capture viewer that swaps colours on wide bitmaps and add a software-rendering fallback for zooming windows
- Replace a ContextMenu `x:Reference` with a `PlacementTarget`/`Tag` binding after a runtime crash
- Stop a hover request/answer loop from freezing a full-screen overlay
- Keep JSON settings readable after obfuscating the app assembly with Obfuscar

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |
| `reference.md` | Load-on-demand excerpts: csproj using, test runner, build-while-running and publish commands, context menu binding, dispatcher and tray calls, subclass style, JSON attributes |

## How to use

Copy `SKILL.md` into your AI tool as an instruction or system prompt. Describe the .NET version, machines (GPU, Smart App Control), libraries and the symptom, then work through the structured output. Load `reference.md` for commands and snippets. Related skills: `windows-desktop-release` for signing and shipping, and `windows-cli-gotchas` for running the .NET CLI from PowerShell.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
