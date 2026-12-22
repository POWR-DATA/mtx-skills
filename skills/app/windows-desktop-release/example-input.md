# Example Input

## Context

GardenTrack is a WPF app on .NET 10, released to customers as a signed installer. Signing uses Azure Artifact Signing with a Public Trust certificate profile. Updates are planned through Velopack from GitHub. The source repo is private and must stay that way.

## Input provided

**Signing machines:** one x64 desktop (works) and one Arm64 laptop with a Qualcomm chip

**Observed:**

- On the Arm64 laptop, signtool with the Artifact Signing dlib fails with exit code 3 / `0x80008096`
- GardenTrack checks its own files' Authenticode signatures at startup against a stored thumbprint; last week's signed build failed the check, though nothing in the code changed
- A new PDF export library was added this sprint
- The owner chose only state and country when creating the certificate profile and expects the city to be hidden
- Velopack's hooks are called from `App.OnStartup`; the project still uses the generated entry point from `App.xaml`

**Ask:** fix signing on both machines, make the integrity check reliable, confirm what the certificate shows, and set up Velopack updates without exposing the source.
