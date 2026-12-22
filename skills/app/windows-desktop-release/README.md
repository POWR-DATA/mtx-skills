# Windows Desktop Release

Sign and ship a Windows desktop app with Azure Artifact Signing and Velopack, covering the x64 signing client on Arm64, short-lived certificates and publisher-pinned self-integrity checks, the validated locality in the certificate subject, Velopack hooks at the start of Main and releases in a separate public repo.

## What this skill does

Sets up the signing and update side of a Windows desktop release. It gets the x64 Artifact Signing client working on Arm64 machines from the release script itself, keeps a self-integrity check working across certificate renewals and new libraries, checks what the issued certificate actually reveals, and wires Velopack so updates come from a public release repo while the source stays private.

## When to use it

- Setting up Azure Artifact Signing for a desktop app
- signtool fails on an Arm64 machine with exit code 3 / `0x80008096`
- A signed build fails its own integrity check after a renewal or a new dependency
- The owner asks whether the certificate shows their city
- Adding Velopack updates to a WPF app
- Updates must come from GitHub but the source repo is private

## Example use cases

- Make a release script sign from a Snapdragon laptop by setting `DOTNET_ROOT_X64` to unpacked x64 runtime zips
- Replace a thumbprint pin with a publisher subject pin and a signer allow-list
- Move Velopack hooks into a custom `Program.Main` set as `StartupObject`
- Publish release assets to a separate public repo used as the `GithubSource`

## Files in this folder

| File | Description |
|---|---|
| `SKILL.md` | Full skill definition |
| `README.md` | This file |
| `example-input.md` | Example input for this skill |
| `example-output.md` | Example output produced by this skill |
| `reference.md` | Load-on-demand excerpts: Arm64 signing environment and signtool call, certificate subject check, signer allow-list, Velopack entry point and installed-only update check |

## How to use

Copy `SKILL.md` into your AI tool as an instruction or system prompt. Describe the app's entry point, the signing machines, the certificate profile, the integrity check and where releases are published, then work through the structured output. Load `reference.md` for commands and snippets. Related skill: `wpf-desktop-app` for building and testing the app, including the Smart App Control rule that makes signing required.

---

## Source and attribution

| Item | Details |
|---|---|
| Source library | [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) |
| Maintained by | [PowerData](https://powrdata.com.au) |
| More context | [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills) |
| Licence | MIT |
