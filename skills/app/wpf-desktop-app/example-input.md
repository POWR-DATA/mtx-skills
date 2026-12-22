# Example Input

## Context

ScreenNote is a WPF tray app on .NET 10 that captures screen regions, shows them in a zoomable viewer, and opens a full-screen overlay across two monitors for selection. Development is on an Arm64 laptop with a Qualcomm Adreno GPU and Smart App Control enforcing. Tests use xUnit v3.

## Input provided

**Observed:**

- Some captures show red and blue swapped in the viewer; the saved PNG files look correct
- The viewer's colours go wrong again while zooming as the window resizes
- Task Manager shows about 300 MB for ScreenNote at idle; a leak is suspected
- Hovering over the overlay sometimes freezes both monitors
- The capture hotkey feels sluggish since the tray icon was added (H.NotifyIcon)
- After adding a context menu to the history list, the app crashed opening the history window, although the build and all tests passed
- `dotnet test` reports VSTest is unsupported; the test host exe is sometimes blocked by "An Application Control policy has blocked this file"
- A zip of `bin\Release` sent to a tester fails with "You must install .NET Desktop Runtime"
- The custom `NoteTextBox` stays white in dark mode
- Settings stopped loading after Obfuscar was added to the release build

**Ask:** diagnose each issue and give the fixes and checks.
