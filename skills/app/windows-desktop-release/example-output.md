# Example Output

## 1. Signing toolchain

| Item | x64 desktop | Arm64 laptop |
|---|---|---|
| Artifact Signing client | x64 dlib | x64 dlib (same) |
| .NET runtime for the client | x64, already present | x64 runtime zips unpacked to `<tools>\dotnet-x64`, no install |
| Environment set by the release script | `PATH`, `DOTNET_ROOT_X64` | `PATH`, `DOTNET_ROOT_X64` |
| signtool result | Signed | Signed (previously exit code 3 / `0x80008096`) |

The release script now sets `PATH` and `DOTNET_ROOT_X64` itself, so signing no longer depends on either machine's shell setup.

## 2. Certificate subject

| Item | Value |
|---|---|
| Profile | Public Trust, state and country selected |
| Issued subject | `CN=<your-publisher>, O=<your-publisher>, L=<city>, S=<state>, C=<country>` |
| Finding | The validated locality appears even though it was not selected |
| Owner | Told before release; accepted that the city is visible |

## 3. Integrity check

- **Cause of last week's failure:** the certificate renewed (Artifact Signing certificates are short-lived and renew every few days), so the stored thumbprint no longer matched.
- **Fix:** the check now pins the publisher subject name `CN=<your-publisher>`.
- **Signer allow-list:** Microsoft, `<your-publisher>`, and `<pdf-library-publisher>`.

| Shipped library | Signer | Allowed |
|---|---|---|
| .NET runtime files | Microsoft | Yes |
| GardenTrack assemblies | `<your-publisher>` | Yes |
| PDF export library (new) | `<pdf-library-publisher>` | Yes, added to the allow-list |

## 4. Update integration

- Added a custom `Program.Main`, set as `StartupObject`; removed the generated `App.xaml` entry point so there is no second entry point.
- Velopack's hooks now run on the first line of `Main`, before WPF starts, instead of in `App.OnStartup`.
- The update check runs only when GardenTrack is installed; copies run from a build folder skip it.

## 5. Release publishing

| Item | Value |
|---|---|
| Source repo | `<your-org>/<your-app>`, private |
| Release repo | `<your-org>/<your-app>-releases`, public, release assets only |
| `GithubSource` | Points at the public release repo |

## 6. Verification results

| Test | Result |
|---|---|
| Sign on the Arm64 laptop from the release script | Pass |
| Install signed 1.4.0; integrity check at startup | Pass |
| Install signed build after a certificate renewal | Pass (subject pin unchanged) |
| Publish 1.4.1 to the release repo; installed 1.4.0 updates | Pass |
| Run from `bin\Release`; no update check | Pass |
