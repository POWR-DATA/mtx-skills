---
name: wpf-desktop-app
description: Build and test a WPF desktop app on modern .NET on Windows, covering the Adreno GPU colour swap, a bare-app memory baseline, runtime XAML smoke tests, dispatcher feedback loops, tray Efficiency Mode, csproj and test-runner traps, Smart App Control blocks, single-file test hand-offs, subclass styles and Obfuscar with System.Text.Json
author: PowerData
version: 1.0.0
license: MIT
---

# WPF Desktop App

## Purpose

Build, test and hand off a WPF desktop app on modern .NET without the failures that pass the build and only show on a real machine: wrong colours on Qualcomm GPUs, XAML that crashes when a window opens, a frozen UI from a dispatcher loop, and a test PC that refuses to run the build.

## When to use

When building or testing a WPF app on .NET (including .NET 10) on Windows, especially on Arm64 laptops with Qualcomm Adreno GPUs. Also when colours are wrong on some machines, memory looks high, the UI freezes under load, a tray app reacts slowly to hotkeys, tests or freshly built exes are blocked by Windows, or a build copied to another PC will not start. For signing and shipping releases, use `windows-desktop-release`.

## Inputs expected

Partial inputs are fine.

- The .NET version, target runtimes and the test framework in use
- The development and test machines, including GPU (Adreno or other) and whether Smart App Control is enforcing
- The symptom: crash, wrong rendering, freeze, memory figure, blocked exe, slow hotkey
- Libraries in use (H.NotifyIcon, Obfuscar, System.Text.Json) and how builds reach test PCs

---

## Guiding principles

- **Pad wide bitmaps on Adreno and fall back to software for scaled windows.** On a Qualcomm Adreno GPU with hardware rendering, a bitmap wider than 512 px whose width is not a multiple of 16 draws with red and blue swapped. Pad the width to a multiple of 16 and clip to the real width on screen; clipboard and file output keep the exact pixels. When the GPU scales a large image (zooming as a window resizes) padding is not enough, so render those windows in software on Qualcomm adapters, with an environment variable to force it on or off.
- **Compare memory against a bare app on the same machine.** On an Adreno laptop any hardware-rendered WPF process idles near 290 MB private (115 MB in software rendering), and the managed heap after captures was only 2-16 MB; the rest is native WPF and driver memory. Measure a bare `dotnet new wpf` app first and compare against that, not an absolute number.
- **A passing build does not prove the XAML works.** An `x:Reference` from a ContextMenu to its own ListBox (a reference cycle) passed the build and every unit test, then crashed the app when the window opened. Bind context menus through `PlacementTarget`/`Tag` instead of `x:Reference`.
- **Never let an answer trigger the same request.** A request/answer loop at Normal dispatcher priority (hover, request, worker answer, re-request) starved input and froze both monitors of a full-screen overlay. Deduplicate requests, post background results at `DispatcherPriority.Background`, invalidate only when the visible state changes, and log request/answer counters.
- **Call `ForceCreate(false)` on a responsive tray app.** H.NotifyIcon's `TaskbarIcon.ForceCreate()` defaults to `true`, which puts the process into Windows Efficiency Mode and noticeably slows global hotkey response.
- **Expect the WPF csproj and test-runner traps.** `UseWPF` drops the implicit `System.IO` global using, so add `<Using Include="System.IO" />` to app and test projects. On .NET 10 with xUnit v3 on Microsoft.Testing.Platform, VSTest is unsupported, so set the test runner in `global.json`.
- **Run tests through the signed host when Smart App Control enforces.** Windows sometimes blocks freshly built unsigned exes, including the test host ("An Application Control policy has blocked this file"). Use `dotnet exec <tests>.dll`, and treat code signing of release builds as required, because customers' PCs block the same way.
- **Hand test PCs one self-contained single-file exe.** A complete framework-dependent zip failed with "You must install .NET Desktop Runtime". Publish self-contained single-file for quick test-PC hand-offs.
- **Point control subclasses at the base implicit style.** A subclass does not pick up the base control's implicit style, so a derived TextBox showed white in dark mode. Call `SetResourceReference(StyleProperty, typeof(<BaseControl>))` in the subclass constructor.
- **Protect JSON contracts from Obfuscar.** Obfuscar renames the properties of private types serialised with System.Text.Json, breaking the contract. Put `[JsonPropertyName]` on every property of such types (or exclude them), and obfuscate only the assembly that needs it.

## Process

1. **Baseline**: on the target machine, measure a bare `dotnet new wpf` app's memory in hardware and software rendering, and note the GPU and Smart App Control state.
2. **Configure projects**: add `<Using Include="System.IO" />` to app and test projects and set the test runner in `global.json` for xUnit v3 on Microsoft.Testing.Platform.
3. **Build while the app runs**: the running app locks `bin\Debug`, so build a check with `-p:BaseOutputPath=<scratch>/` and run tests with `dotnet exec <scratch>/.../Tests.dll`.
4. **Smoke test XAML**: after any XAML change, launch the app, open the changed window (a command-line switch is enough) and check the log for an unhandled UI exception before handing back.
5. **Check rendering**: on an Adreno machine, view bitmaps wider than 512 px with widths not a multiple of 16, and resize any zooming window; apply padding and the software-rendering fallback.
6. **Check responsiveness**: watch request/answer counters under hover and load; confirm tray hotkeys respond with `ForceCreate(false)`.
7. **Check styles**: switch to dark mode and confirm every control subclass follows the themed style.
8. **Obfuscate selectively**: obfuscate only the assembly that needs it, and round-trip JSON for every serialised private type after obfuscation.
9. **Hand off**: publish a self-contained single-file exe for the test PC.

## Output format

1. **Environment and baseline**: machine, GPU, Smart App Control state, bare-app memory figures
2. **Project and test configuration**: usings, test runner, build-while-running commands
3. **Rendering**: bitmap padding, windows forced to software, environment variable override
4. **UI correctness**: XAML smoke test result, context menu bindings, subclass styles
5. **Responsiveness**: dispatcher priorities, deduplication, counters, tray `ForceCreate` setting
6. **Packaging and hand-off**: obfuscation scope and JSON attributes, publish command, signing status

## Quality checklist

- [ ] Memory claims compare against a bare WPF app on the same machine
- [ ] Every changed window was opened at runtime and the log checked for UI exceptions
- [ ] No ContextMenu uses `x:Reference` back to its owner
- [ ] Background results post at `DispatcherPriority.Background` and cannot re-trigger the same request
- [ ] Tray apps call `ForceCreate(false)`
- [ ] Bitmap padding and software fallback were checked on an Adreno machine
- [ ] Serialised private types carry `[JsonPropertyName]` or are excluded from obfuscation
- [ ] Test-PC builds are self-contained single-file; release builds are signed

## Avoid

- Chasing a memory leak from an absolute private-bytes figure
- Handing back a XAML change because the build and unit tests passed
- Posting worker results at Normal priority in a request/answer loop
- Leaving H.NotifyIcon's `ForceCreate()` at its default in a hotkey-driven app
- Running freshly built unsigned test hosts on a Smart App Control machine
- Copying a framework-dependent zip to a test PC
- Obfuscating every assembly, or private JSON types without attributes

## Example usage

> "ScreenNote is our WPF tray app on .NET 10. On the Snapdragon laptop some captures show red and blue swapped, the full-screen overlay freezes both monitors when I hover, and the tester's PC says it needs the .NET Desktop Runtime. Work through it."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
