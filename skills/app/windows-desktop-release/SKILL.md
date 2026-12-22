---
name: windows-desktop-release
description: Sign and ship a Windows desktop app with Azure Artifact Signing and Velopack, covering the x64 signing client on Arm64, short-lived certificates and publisher-pinned self-integrity checks, the validated locality in the certificate subject, Velopack hooks at the start of Main and releases in a separate public repo
author: PowerData
version: 1.0.0
license: MIT
---

# Windows Desktop Release

## Purpose

Sign and ship a Windows desktop app so that signing works from any dev machine, the app's own integrity check survives certificate renewals, the certificate shows only what the owner expects, and updates install cleanly from a public release feed while the source stays private.

## When to use

When setting up or fixing the release pipeline for a Windows desktop app signed with Azure Artifact Signing and updated with Velopack. Also when signtool fails on an Arm64 machine with exit code 3 / `0x80008096`, when a signed build fails its own integrity check after a renewal or a new library, when the owner asks what the certificate reveals, or when updates must come from GitHub without making the source repo public. For building and testing the app itself, and the Smart App Control rule that makes signing required, use `wpf-desktop-app`.

## Inputs expected

Partial inputs are fine.

- The app type and entry point (WPF, `App.xaml` startup or a custom `Program.Main`)
- The signing machine's architecture (x64 or Arm64) and the release script in use
- The Artifact Signing account and certificate profile (Public Trust, which subject fields were selected)
- Whether the app verifies its own files' signatures, and which third-party libraries it ships
- Where releases are published and whether the source repo is private

---

## Guiding principles

- **The signing client is x64, even on Arm64.** The Azure Artifact Signing client (`Microsoft.ArtifactSigning.Client` dlib for signtool) needs the x64 .NET runtime on an Arm64 dev machine. It failed with exit code 3 / `0x80008096` until x64 .NET runtime zips were unpacked (no install) and `DOTNET_ROOT_X64` pointed at them.
- **The release script sets its own environment.** Have the script set `PATH` and `DOTNET_ROOT_X64` itself, so signing does not depend on what a given shell or machine already has.
- **Pin the publisher subject, never a thumbprint.** Artifact Signing certificates are short-lived and renew every few days, so an app that verifies its own files' Authenticode signatures must pin the publisher subject name.
- **Every shipped library needs an approved signer.** Each newly shipped third-party library must be signed by Microsoft, by you, or by a publisher on an allow-list, or the integrity check fails in signed builds. Review the allow-list whenever a dependency is added.
- **Selected profile fields do not hide validated ones.** A Public Trust certificate profile created with only state and country selected still produced a certificate showing the validated locality (`L=<city>`). Tell the owner before they rely on the city being hidden.
- **Velopack hooks run first.** Run Velopack's hooks at the very start of `Main`, before WPF starts: a custom `Program.Main` set as `StartupObject`, and no second entry point.
- **Only installed copies check for updates.** A copy run from a build folder or a test hand-off must not check for updates.
- **Keep release assets apart from the source.** Publish release assets to a separate public GitHub repo used as the `GithubSource`, so the source repo can stay private.

## Process

1. **Prepare the signing toolchain**: on Arm64 machines, unpack the x64 .NET runtime zips to a folder (no install) alongside the Artifact Signing client dlib.
2. **Script the environment**: in the release script, set `PATH` and `DOTNET_ROOT_X64` before calling signtool with the Artifact Signing dlib.
3. **Inspect the certificate**: sign a test file and read the certificate subject; confirm with the owner which fields appear, including the validated locality.
4. **Set the integrity check**: pin the publisher subject name, and build the signer allow-list (Microsoft, your publisher, approved third-party publishers).
5. **Check dependencies**: for every newly shipped third-party library, confirm its signer is Microsoft, you, or on the allow-list before release.
6. **Wire Velopack**: add a custom `Program.Main` as `StartupObject`, remove any second entry point, run the Velopack hooks first, and gate the update check on the app being installed.
7. **Publish**: upload release assets to the separate public release repo and point `GithubSource` at it.
8. **Verify**: install a signed build, confirm the integrity check passes, then ship a newer version and confirm the installed copy updates.

## Output format

1. **Signing toolchain**: machine architecture, runtime location, environment the script sets, signtool result
2. **Certificate subject**: profile settings, fields in the issued certificate, owner confirmation
3. **Integrity check**: what is pinned, the signer allow-list, library signer review
4. **Update integration**: entry point, hook placement, installed-only update check
5. **Release publishing**: release repo, `GithubSource` setting, source repo visibility
6. **Verification results**: install, integrity and update test outcomes

## Quality checklist

- [ ] The release script sets `PATH` and `DOTNET_ROOT_X64` itself
- [ ] Signing was tested on every architecture the team signs from, including Arm64
- [ ] The integrity check pins the publisher subject name, not a thumbprint
- [ ] Every shipped third-party library has a signer that is Microsoft, you, or on the allow-list
- [ ] The owner has seen the issued certificate subject, including any locality
- [ ] Velopack hooks run at the start of `Main` before WPF starts, with a single entry point
- [ ] Only installed copies check for updates
- [ ] Release assets live in a separate public repo; the source repo stays private

## Avoid

- Installing or expecting the Arm64 .NET runtime to satisfy the x64 signing client
- Relying on a developer's shell to have `DOTNET_ROOT_X64` set
- Pinning a certificate thumbprint in a self-integrity check
- Adding a third-party library without checking who signed it
- Telling the owner the city is hidden because the profile only selected state and country
- Letting `App.xaml` or a second entry point start before the Velopack hooks
- Making the source repo public just to serve updates from GitHub

## Example usage

> "We're shipping GardenTrack, our WPF app, signed with Azure Artifact Signing and updated through Velopack from GitHub. Signing fails on my Snapdragon laptop with 0x80008096, last week's signed build failed its own integrity check, and the source repo has to stay private. Set up the release properly."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
