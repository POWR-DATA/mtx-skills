---
name: expo-react-native-app
description: Build cross-platform React Native apps with Expo — correct setup patterns, cross-platform gotchas, and hard-won lessons from native and web targets
author: PowerData
version: 1.7.0
license: MIT
---

# Expo React Native App

## Purpose

Guide the setup and development of a cross-platform React Native app using Expo, covering icon and font configuration, Metro bundler behaviour, web-platform API access, and UI component gotchas that only surface on specific targets or themes — plus the release-safety rules for deep links, sign-out, production builds and binaries already in the stores.

## When to use

When starting a new Expo project or debugging a problem that appears only on a specific platform (web, dark theme, after a package install). Apply at project setup time to avoid the class of silent failures that only surface on device or in the browser target.

## Inputs expected

- Expo SDK version and target platforms (native, web, or both)
- Icon set or UI library in use (e.g. `@expo/vector-icons`, custom assets)
- External API endpoints the app will call
- Known errors or unexpected rendering behaviour

---

## Guiding principles

- **Vector icon fonts must be explicitly preloaded.** `@expo/vector-icons` (Ionicons and others) renders blank boxes unless `useFonts(Iconset.font)` is called in the root layout and rendering is gated behind `fontsLoaded`. This is required even when the package is already installed — installation does not trigger font registration.
- **Clear Metro cache after every package install.** After `npx expo install <package>`, run `npm start -- --clear` or `npx expo start --clear`. A plain restart leaves stale module resolution and causes icons or modules to fail silently until the cache is cleared.
- **Proxy all external API calls — never branch by platform for CORS.** External REST API calls that work on native are silently blocked by CORS on Expo web. The fix is a proxy (e.g. a Supabase Edge Function) so both native and web use the same code path. A web-only fetch branch doubles the maintenance surface and will diverge.
- **Emoji ignores colour styling in TextInput rows.** Emoji characters inside `TextInput` rows are invisible on dark backgrounds because emoji rendering ignores the `color` style prop. Use a short text label (`SHOW`/`HIDE`) with an explicit `color` instead. Merge the label button into a shared bordered container using `flexDirection: 'row'` to avoid an unwanted internal dividing line.
- **Test on both native and web targets before considering a screen complete.** Behaviour differences between native and web (CORS, emoji rendering, font loading) only surface when the target is exercised — do not rely on native-only testing.
- **Expo Go is no longer available for SDK 56+ — use EAS development builds.** Expo Go was removed from the App Store for SDK 56 (confirmed May 2026). The correct local testing approach for iOS is an EAS development build with `expo-dev-client`, including when developing on Windows against a physical device.
- **The iOS `icon` field in `app.config.js` must point to a real PNG.** The Expo default template may leave a placeholder (e.g. `./assets/expo.icon`) that is not a valid image. Replace it with a real PNG path (e.g. `./assets/images/icon.png`) before building, or the iOS build fails.
- **Use a `Modal`-based dropdown when a list sits inside nested ScrollViews on Android.** A `ScrollView` inside an absolutely-positioned `View` that is itself inside a parent `ScrollView` cannot receive scroll touches — the parent clips touch events regardless of `nestedScrollEnabled`. The reliable fix: `measureInWindow` on the trigger ref to get screen coordinates, then render the list in a `Modal` positioned at those coordinates, placing it entirely outside the ScrollView hierarchy.
- **iOS `Modal` components ignore the app-level orientation lock.** Expo's `orientation: 'portrait'` config does not propagate to modals. Each `Modal` must explicitly declare `supportedOrientations={['portrait']}` or it rotates when the device is held sideways or in Stage Manager on iPad.
- **Local device and Windows dev setup has fixed traps.** The Android emulator's real path on Windows, Metro instances accumulating across ports, `adb reverse` for USB devices (never with `--localhost`), and OneDrive placeholder files in `node_modules` all break Metro silently; follow *Local device and Windows dev environment* in `reference.md`.
- **Expo/React Native and Flet/Flutter are entirely separate stacks; choose Expo for production mobile unless Python familiarity is the only constraint.** No runtime, packages, debugging approach or build tooling transfers between them (see *Expo versus Flet* in `reference.md`).
- **Expo only exposes `EXPO_PUBLIC_*` env vars to client code.** `app.config.js` `extra` must read the prefixed names (e.g. `process.env.EXPO_PUBLIC_SUPABASE_URL`), and CI workflows must inject under those names too. Reading the unprefixed `SUPABASE_URL` yields empty values and a runtime "supabaseUrl is required" crash.
- **`app.config.js` `extra` constants are Metro-cached.** After editing `app.config.js`, the old values persist until you restart with `npx expo start --clear`. A stale-config error that won't go away is usually this, not a code bug.
- **`EXPO_PUBLIC_*` values are inlined at export time — build production from `.env.production` only.** Exporting with the repo's `.env` (pointing at the dev backend) shipped a production web build that talked to the dev project for about 6 minutes. Grep the exported bundle for the dev host before deploying (see *Production web export gate* in [`reference.md`](reference.md)).
- **Consolidate per-app placeholders into one `template.config.json` + a generator script.** The generator stamps `app.config.js` / `package.json` / `eas.json` / the CI workflow and regenerates a single `src/constants/AppConfig.ts` the screens import — killing hardcoded URL/name sprawl and making a new app one edit plus one command.
- **Push notifications require a development build, not Expo Go.** Expo push was removed from Expo Go in SDK 53 (deprecated in 52) and only works in a dev build (`expo-dev-client`). The iOS Simulator cannot receive push (physical device required); EAS provisions the APNs/FCM credentials.
- **Native in-app review is a silent no-op on sideloaded/dev builds.** `expo-store-review` (Play In-App Review / `SKStoreReviewController`) only renders on store-distributed installs (Android: any Play track, Internal testing is enough; iOS: TestFlight/App Store). On a dev APK `requestReview()` does nothing — that is correct, not a bug. Verify it as a launch-time test on a real store track; never add a dev-only fallback to force it.
- **Lazy-load optional native modules with a synchronous `require()`.** Importing an optional native module (e.g. `expo-store-review`) at the top level crashes any dev build whose native binary predates the JS module ("Cannot find native module"); `await import()` then trips a Metro async-require bug ("Requiring unknown module N"). Use a synchronous `require()` inside the function (with an eslint-disable for `no-require-imports`) to keep graceful degradation.
- **Scope App Links / Universal Links to the landing path only (`/<slug>`, `/<slug>/`), never `/<slug>/*`.** Broadening the pattern hijacks web-only auth pages (e.g. `/<slug>/reset-password`, `/<slug>/confirm-email`) into the app and breaks them — those must complete in the browser. Links also stay inert until `assetlinks.json` (Android, signing SHA-256) / AASA (iOS, Apple Team ID) are deployed to `/.well-known/` and the app is rebuilt. Do not publish an AASA that claims new paths until the build that handles them is what most iPhones are running — claimed paths open the app instead of the website, and Apple's CDN can cache the file for about a day; deploy the web file separately from, and after, the native release.
- **`Alert.alert` is a silent no-op on react-native-web.** Message-type errors never appear on the web target — provide a cross-platform toast (a root-mounted host plus a plain `showToast` function) for one-way messages, and keep native `Alert` only for interactive prompts (action sheets, camera-permission dialogs).
- **Create `Animated.Value`s with a lazy `useState`, not `useRef(...).current`.** `useRef(new Animated.Value(0)).current` trips the newer `react-hooks/refs` lint rule ("cannot access refs during render") — use `useState(() => new Animated.Value(0))` for a value that is stable across renders without reading `.current` during render.
- **Resolve the current user via `getSession()`, not `getUser()`, in write paths.** supabase-js `getUser()` makes a network round-trip and returns null when offline (surfacing a misleading "not signed in"); `getSession()` reads the persisted local session and is offline-safe, so an offline action fails as a network error, not a false sign-out.
- **Supabase and fetch errors are frequently plain objects, not `Error` instances.** `e instanceof Error` misses their `.message` — extract `.message` from any object shape and map network strings ("failed to fetch", "network request failed") to a friendly line, so raw errors and the backend URL never reach users.
- **When adding a server-side block that old binaries will hit, reuse error wording shipped builds already map.** Builds already in the stores showed "Check your connection" for a new server refusal they did not recognise, while a blocked add read correctly because its error reused a phrase those builds already matched. Ship the proper message mapping in the next build.
- **A switch that must hold on a store binary that may never update cannot rely on a server flag alone.** For a seasonal freeze on writes, resolve it as fresh server read, then last good cache, then a built-in calendar date, and keep the server refusing the write either way. Config can turn a feature off early, but it cannot bring back code a build has deleted (see *Release-proof switches* in `reference.md`).
- **Make the server authoritative about onboarding.** Return an explicit `needs_onboarding` flag rather than inferring it client-side from a missing profile row — the client guess also fires on a transient read failure and wrongly bounces an onboarded user to the wizard. Self-heal the onboarding page too (redirect an already-onboarded user away) so a stale tab can't strand them there.
- **Persist the pending-confirmation email for an email-confirmation sign-up gate** (email only, never the password) so closing and reopening the app mid-wait restores the "confirm your email" state instead of a blank login with full re-entry. When a client-side timer expires during sign-up, do not show the success state that tells the user to check their email, and do not save a pending sign-up, because the account may not exist and a later sign-in hint would be wrong; keep the form on the last step and say the result could not be confirmed.
- **A timed-out read is not a miss.** A data read that times out and returns an empty list without throwing looks exactly like a genuine miss: the UI says nothing was found, results already on screen are cleared, and the failure is logged as unmatched. Treat a failed or timed-out read as a failed search that keeps the existing results, and record a miss only when the source answered and found nothing.
- **Key stored async results by the route parameter.** A screen that stores the result of async work for a route parameter keeps the previous item's result if the parameter changes without a remount, so a later action such as printing can use stale data (see *Async results keyed by route parameter* in `reference.md`).
- **Clear per-user device state on sign-out and key device caches by user id.** Sign-out that leaves the item cache (with per-user flags such as `isMine`/`myVote`), unlocks, sign-up defaults and the session id on the device lets the next account in that browser inherit them — and write the unlocks to its own profile (see *Sign-out cleanup* in `reference.md`).
- **Screens reached through a gate must keep account deletion and support or crisis links reachable.** Store listings promise deletion is always in the app, so when a gate (e.g. no usable connection) sends a user to a restricted screen, link deletion and support from it. Open those screens without the tab bar so its actions (such as an add button) are not exposed, and make guards on gated screens fail closed — never open the camera before the check returns.
- **Two web-target artefacts are not your code.** A coloured badge inside a form field is the browser's native autofill or a password-manager extension: `autocomplete` attributes (`given-name`/`family-name`/`tel`/`email`, and `off` on unique/credential fields) steer native autofill but cannot suppress a third-party extension (e.g. LastPass); confirm in a private window. The dismissable red bottom-left lightning-bolt popup for a runtime or network error is Expo's dev-only notification and does not ship to production.
- **Run the project's own `lint` script, not `npx eslint` directly.** A JS/TS project may lint with oxlint rather than eslint; invoking eslint applies a different (often stricter) ruleset and reports "errors" the project never gates on.
- **Prefer the light recipes for private files and inline links.** Open private Supabase Storage files via a short-lived signed URL and `WebBrowser.openBrowserAsync`, and render links in message text as nested `<Text onPress>` runs, with no extra file-system or rich-text library (see *Small recipes* in `reference.md`).
- **React error #418 (hydration mismatch) on a static web export means the first browser render differs from the exported HTML.** Typical causes are the export rendering with a 0x0 window so width-dependent layout differs, an icon font that loads before a suspended screen hydrates so glyphs replace empty icon text, and `new Date()` during render drifting from the build clock. Make the first client render reuse the export's window size, empty icon text and build-time clock, then update to the real values (see *Hydration-safe first render* in `reference.md`).
- **Select asset packs by exact id, never by name prefix.** A prefix match also pulls in sibling packs whose names start with the same prefix, so a first visit downloads far more than the active pack; load other packs only when chosen. If a pack is chosen while the first pack is still loading, keep loading until the loaded pack matches the current choice, or the chosen pack never appears.
- **When the website's URL path differs from the Expo `slug`, use a separate web-path value.** The slug is a technical id tied to the EAS project — don't derive web URLs or App-Link paths from it. Introduce `webSlug` / `extra.webPath` for the web path and keep the slug for builds/credentials; `+native-intent.tsx` should strip `extra.webPath`, not `Constants.expoConfig.slug`, so the landing link resolves to the app root even when slug ≠ URL segment.
- **A shared item link must load the item by id, not from what the current view has loaded.** A `/item/<id>` route that only redirected to `/?item=<id>` resolved the detail card from items already loaded for the current map viewport, with no client call to the single-item RPC, so the card did not open. Fetch it by id (`<item>_by_id`), upsert it, fly the map to it and keep it in state so the card does not depend on the viewport.
- **An on-mount default positioning effect must not override explicit deep-link params.** A map screen's on-mount "fly to the default area or device location" effect ran after the params fly, pulling area links (`/area/<slug>`) and list taps back to the default area. Treat explicit `lat`/`lng`, an item id and a pending fly token as an explicit opening and mark the opening fly as done (see *Deep-link opening on a map screen* in `reference.md`).

## Process

1. **Set up font preloading in the root layout.** For every icon set in use, call `useFonts(Iconset.font)` at the root layout level. Gate the return of any component tree behind `if (!fontsLoaded) return null`. Do not render icon-dependent components before `fontsLoaded` is true.
2. **Install packages via `npx expo install`.** This selects the SDK-compatible version. After every install, restart with `--clear` to flush Metro's module cache.
3. **Route all external API calls through a proxy.** Create a Supabase Edge Function (or equivalent server-side proxy) that forwards requests to the external API. Call the proxy from both native and web — do not use `Platform.OS` branching for fetch logic.
4. **Audit interactive UI for dark-theme compatibility.** Check any component that uses emoji, icon characters, or colour-reliant elements against a dark background. Replace emoji with text labels or `@expo/vector-icons` components that respect the `color` prop.
5. **Smoke test on web target.** Run `npx expo start --web` and exercise all screens. CORS errors, font failures, and silent `Alert.alert` no-ops that pass on native will surface here; on a static export, also check the browser console for hydration error #418.
6. **Harden auth/session paths.** `getSession()` for the current user in writes, object-shape error extraction with friendly network messages, server-driven `needs_onboarding`, persisted pending-confirmation email.
7. **Lint with the project's script** (`npm run lint`), not `npx eslint`.
8. **Harden links, accounts and releases.** Shared links load their item by id and win over the default opening; sign-out clears per-user keys; production web exports from `.env.production` only and passes the dev-host grep; AASA changes for new paths deploy after the native release; new server-side blocks reuse wording shipped builds already map.

## Output format

1. **Setup checklist** — font preloading wired, Metro cache strategy confirmed, proxy endpoint identified
2. **Screen-by-screen notes** — any platform-specific issues found and how they were resolved
3. **Remaining work** — items that need device testing beyond what the web target covers

## Quality checklist

- [ ] `useFonts(Iconset.font)` called for every icon set in the root layout
- [ ] Rendering gated on `fontsLoaded` before any icon-dependent component renders
- [ ] Metro restarted with `--clear` after every new package install
- [ ] All external API calls routed through a proxy — no `Platform.OS` branching for fetch
- [ ] Interactive TextInput components use text labels, not emoji, for dark-theme compatibility
- [ ] Web target tested with `npx expo start --web`
- [ ] iOS `icon` in `app.config.js` points to a real PNG, not a template placeholder
- [ ] iOS testing uses an EAS development build (`expo-dev-client`), not Expo Go, on SDK 56+
- [ ] Portrait-locked iOS modals declare `supportedOrientations={['portrait']}`
- [ ] Nested-ScrollView dropdowns on Android use a `Modal` rather than an inner ScrollView
- [ ] Client env vars use the `EXPO_PUBLIC_*` prefix in `app.config.js` `extra` and in CI
- [ ] Push notifications, in-app review, and other store-only features tested on a real store track — not a dev build
- [ ] Optional native modules lazy-loaded via synchronous `require()`, not top-level or `await import()`
- [ ] App Links / Universal Links scoped to the landing path only, with `assetlinks.json`/AASA deployed — an AASA claiming new paths only after the native release that handles them
- [ ] One-way messages use a cross-platform toast; native `Alert` reserved for interactive prompts
- [ ] Write paths resolve the user via `getSession()`; errors extracted by shape, network strings mapped to friendly text
- [ ] Onboarding driven by a server `needs_onboarding` flag; onboarding page self-heals; pending-confirmation email persisted (never the password)
- [ ] `Animated.Value` created via lazy `useState`; project `lint` script used
- [ ] Shared item links fetch by id and keep the item in state; explicit link params mark the opening fly done
- [ ] Sign-out clears per-user device keys; device caches keyed by user id
- [ ] Production web build exported from `.env.production` only; bundle grepped for the dev host before deploy
- [ ] Release-critical switches resolve server → last good cache → built-in date, with the server enforcing; new server-side blocks reuse error wording shipped builds already map
- [ ] Gated screens keep account deletion and support/crisis links reachable, hide the tab bar, and fail closed
- [ ] Static web export hydrates without error #418; async results keyed by route parameter; asset packs matched by exact id
- [ ] Timed-out reads keep existing results and are not logged as misses; a sign-up timeout shows "could not be confirmed", not check-your-email

## Avoid

- Assuming vector icons work without `useFonts` — they will render as blank boxes
- Restarting Metro without `--clear` after package installs — stale cache causes silent module failures
- Adding a web-only fetch branch for CORS — use a proxy that works on both targets
- Using emoji in TextInput interactive elements — emoji ignores `color` and disappears on dark backgrounds
- Testing only on the native simulator — web-specific failures (CORS, font loading) only surface in the browser target
- Applying Flet/Flutter patterns, packages, or mental models to Expo development — they are entirely separate stacks with no shared runtime
- Relying on Expo Go for SDK 56+ iOS testing — it is no longer available; use an EAS development build with `expo-dev-client`
- Leaving the Expo template's placeholder icon path in `app.config.js` — point the iOS `icon` field at a real PNG before building
- Nesting a scrollable list inside an absolutely-positioned `View` within a parent `ScrollView` on Android — touch events are clipped; render the list in a `Modal` instead
- Omitting `supportedOrientations={['portrait']}` on iOS modals when the app is portrait-locked — modals rotate independently of the app config
- Reading unprefixed env vars (`SUPABASE_URL`) in client code — only `EXPO_PUBLIC_*` names reach the client; the rest are empty at runtime
- Top-level importing an optional native module — it crashes dev builds whose native binary predates it; lazy-load with `require()`
- Broadening App Links to `/<slug>/*` — it hijacks web-only auth pages into the app; scope to the landing path only. Publishing an AASA that claims new paths before most iPhones run the build that handles them — Apple's CDN can cache it for about a day
- Passing `--localhost` to `expo start` for USB device debugging — it binds IPv6-only and breaks the adb-reverse tunnel
- Using `Alert.alert` for error messages — it is a silent no-op on web; use a toast
- Calling `getUser()` in write paths — offline it returns null and reads as "signed out"; use `getSession()`
- Testing errors with `instanceof Error` — Supabase/fetch errors are often plain objects; read `.message` by shape
- Inferring onboarding state client-side from a missing profile row — a transient read failure bounces onboarded users to the wizard
- Chasing a coloured autofill badge as a styling bug (check in a private window), or mistaking Expo's dev-only red error popup on web for your own toast
- Running `npx eslint` on an oxlint project — wrong ruleset, phantom errors
- Resolving a shared link's item only from what the current viewport loaded, or letting an on-mount default fly override explicit link params
- Leaving per-user caches, unlocks or the session id on the device at sign-out — the next account in that browser inherits them
- Exporting a production build with the dev-pointing `.env` in play — `EXPO_PUBLIC_*` values are inlined at export
- Holding a release-critical switch on a server flag alone, or giving a new server-side block wording old binaries do not map — they show "Check your connection"
- Treating a timed-out read that returned an empty list as "nothing found", clearing results already on screen
- Selecting asset packs by name prefix, which downloads every sibling pack on a first visit

## Example usage

> Starting a new Expo app — icons blank on first run, API calls working on iOS but failing on web, password toggle invisible in dark mode

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
