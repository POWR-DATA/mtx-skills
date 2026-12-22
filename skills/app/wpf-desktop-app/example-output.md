# Example Output

## 1. Environment and baseline

| Item | Value |
|---|---|
| Machine | Arm64 laptop, Qualcomm Adreno GPU |
| Smart App Control | Enforcing |
| Bare `dotnet new wpf` app, hardware rendering | About 290 MB private at idle |
| Bare `dotnet new wpf` app, software rendering | About 115 MB private at idle |
| ScreenNote at idle | About 300 MB private; managed heap 2-16 MB after captures |

ScreenNote is within a few MB of the bare app. The rest is native WPF and driver memory, so there is no leak to hunt.

## 2. Project and test configuration

- Added `<Using Include="System.IO" />` to the app and test projects, because `UseWPF` drops the implicit `System.IO` global using.
- Set the test runner in `global.json`, because VSTest is unsupported for xUnit v3 on Microsoft.Testing.Platform on .NET 10.
- Builds while ScreenNote is running use `dotnet build -p:BaseOutputPath=<scratch>/`, since the running app locks `bin\Debug`.
- Tests run with `dotnet exec <scratch>/.../ScreenNote.Tests.dll`, which uses the signed host and is not blocked by Smart App Control.

## 3. Rendering

| Case | Fix |
|---|---|
| Bitmaps wider than 512 px, width not a multiple of 16 | Pad the width to a multiple of 16; clip to the real width on screen. Clipboard and saved PNG keep the exact pixels |
| Viewer zooming as the window resizes | Padding is not enough while the GPU scales; the viewer renders in software on Qualcomm adapters |
| Override | Environment variable `SCREENNOTE_SOFTWARE_RENDER` forces software rendering on or off |

## 4. UI correctness

- **Crash cause:** the history list's ContextMenu used `x:Reference` to its own ListBox, a reference cycle that only fails when the window opens. Replaced with a `PlacementTarget`/`Tag` binding.
- **Smoke test:** launched ScreenNote with `--open history`, opened the window, and checked the log: no unhandled UI exception. This runs after every XAML change before handing back.
- **Dark mode:** `NoteTextBox` now calls `SetResourceReference(StyleProperty, typeof(TextBox))` in its constructor and follows the themed implicit style.

## 5. Responsiveness

| Item | Before | After |
|---|---|---|
| Overlay hover requests | Re-requested on every worker answer at Normal priority | Deduplicated; an answer never triggers the same request |
| Worker results | Normal priority | `DispatcherPriority.Background` |
| Invalidation | Every answer | Only when the visible state changes |
| Diagnostics | None | Request/answer counters logged |
| Tray icon | `ForceCreate()` default (`true`), process in Efficiency Mode | `ForceCreate(false)`; hotkey responds promptly |

## 6. Packaging and hand-off

- **Obfuscation:** only the ScreenNote app assembly is obfuscated. The private settings type serialised with System.Text.Json now has `[JsonPropertyName]` on every property; settings round-trip after obfuscation.
- **Test PC:** replaced the framework-dependent zip with one self-contained single-file exe:
  `dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=none`
- **Signing:** release builds must be signed, because customers' PCs with Smart App Control block unsigned exes the same way. See `windows-desktop-release`.
