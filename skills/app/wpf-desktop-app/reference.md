# WPF Desktop App - Reference

Load-on-demand excerpts for [`SKILL.md`](SKILL.md). Illustrative, load-bearing lines only; replace `<...>` placeholders.

---

## Implicit System.IO using (app and test projects)

```xml
<ItemGroup>
  <Using Include="System.IO" />
</ItemGroup>
```

## Test runner for xUnit v3 on Microsoft.Testing.Platform (.NET 10)

VSTest is unsupported in this combination, so set the runner in `global.json`:

```json
{
  "test": { "runner": "Microsoft.Testing.Platform" }
}
```

## Build and test while the app is running

The running app locks `bin\Debug`, so build to a scratch output path and run the tests through `dotnet exec` (which also uses the signed host when Smart App Control is enforcing):

```bash
dotnet build -p:BaseOutputPath=<scratch>/
dotnet exec <scratch>/<...>/<YourApp>.Tests.dll
```

## Self-contained single-file exe for a test PC

```bash
dotnet publish -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -p:DebugType=none
```

## Context menu binding without x:Reference

```xml
<ListBox x:Name="Items" Tag="{Binding}">
  <ListBox.ContextMenu>
    <ContextMenu DataContext="{Binding PlacementTarget.Tag, RelativeSource={RelativeSource Self}}">
      <!-- ... -->
    </ContextMenu>
  </ListBox.ContextMenu>
</ListBox>
```

## Background results and tray icon

```csharp
// Post worker answers below input priority; skip if nothing visible changed
Dispatcher.BeginInvoke(DispatcherPriority.Background, () => ApplyAnswer(answer));

// H.NotifyIcon: default true puts the process into Efficiency Mode
trayIcon.ForceCreate(false);
```

## Subclass follows the base implicit style

```csharp
public class NoteTextBox : TextBox
{
    public NoteTextBox() => SetResourceReference(StyleProperty, typeof(TextBox));
}
```

## Obfuscar-safe JSON type

```csharp
private sealed class SettingsDto
{
    [JsonPropertyName("hotkey")] public string Hotkey { get; set; } = "";
    [JsonPropertyName("darkMode")] public bool DarkMode { get; set; }
}
```
