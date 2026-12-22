# Windows Desktop Release - Reference

Load-on-demand excerpts for [`SKILL.md`](SKILL.md). Illustrative, load-bearing lines only; replace `<...>` placeholders.

---

## Signing environment on Arm64 (release script)

The Artifact Signing client dlib is x64. Unpack the x64 .NET runtime zips to a folder (no install) and let the script set the environment itself:

```powershell
$env:DOTNET_ROOT_X64 = "<tools>\dotnet-x64"
$env:PATH = "<tools>\dotnet-x64;$env:PATH"

& "<path-to>\signtool.exe" sign /fd SHA256 /tr http://timestamp.acs.microsoft.com /td SHA256 `
  /dlib "<tools>\Microsoft.ArtifactSigning.Client\<...>\Azure.CodeSigning.Dlib.dll" `
  /dmdf "<tools>\metadata.json" "<publish>\<YourApp>.exe"
```

```json
{
  "Endpoint": "https://<region>.codesigning.azure.net",
  "CodeSigningAccountName": "<your-account>",
  "CertificateProfileName": "<your-profile>"
}
```

Without the x64 runtime, signtool fails with exit code 3 / `0x80008096`.

## Inspect the issued certificate subject

```powershell
(Get-AuthenticodeSignature "<publish>\<YourApp>.exe").SignerCertificate.Subject
# CN=<your-publisher>, O=<your-publisher>, L=<city>, S=<state>, C=<country>
```

`L=<city>` can appear even when the profile selected only state and country.

## Integrity check: pin the subject, allow-list signers

```csharp
static readonly string[] AllowedSigners =
{
    "CN=<your-publisher>",          // your Artifact Signing subject, never a thumbprint
    "CN=Microsoft Corporation",
    "CN=<approved-library-publisher>",
};
```

## Velopack entry point

```xml
<PropertyGroup>
  <StartupObject>GardenTrack.Program</StartupObject>
</PropertyGroup>
```

```csharp
public static class Program
{
    [STAThread]
    public static void Main(string[] args)
    {
        VelopackApp.Build().Run();          // first, before WPF starts
        var app = new App();
        app.InitializeComponent();
        app.Run();
    }
}
```

Remove any second entry point (for example a generated `Main` from `App.xaml` as `ApplicationDefinition`).

## Installed-only update check from a public release repo

```csharp
var mgr = new UpdateManager(new GithubSource("https://github.com/<your-org>/<your-app>-releases", null, false));
if (mgr.IsInstalled)
{
    var update = await mgr.CheckForUpdatesAsync();
    // ...
}
```
