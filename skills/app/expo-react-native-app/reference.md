# Expo React Native App — Reference Excerpts

Load-on-demand excerpts for [`SKILL.md`](SKILL.md). Illustrative — load-bearing lines only; replace `<...>` placeholders.

---

## Deep-link opening on a map screen

A shared link must open what it names regardless of the viewport, and the on-mount default fly must stand down when the screen was opened explicitly.

```tsx
const { lat, lng, item } = useLocalSearchParams<{ lat?: string; lng?: string; item?: string }>();
// Explicit opening: coordinates, an item id, or a fly token left by a list tap
const openingFlyDone = useRef(Boolean((lat && lng) || item || hasPendingFlyToken()));

// Load the linked item by id — never resolve it from items loaded for the current viewport
useEffect(() => {
  if (!item) return;
  supabase.rpc('<item>_by_id', { p_id: item }).then(({ data }) => {
    if (!data) return;
    upsertItems([data]);        // into the local item store
    setSelectedItem(data);      // card state independent of the viewport
    flyTo(data.lat, data.lng);
  });
}, [item]);

// On-mount default: only when nothing explicit asked for a position
useEffect(() => {
  if (openingFlyDone.current) return;
  openingFlyDone.current = true;
  flyToDefaultAreaOrDeviceLocation();
}, []);
```

## Sign-out cleanup

On web, device storage is `localStorage` shared by every account that signs in on that browser.

```ts
const itemCacheKey = (userId: string) => `item-cache:${userId}`; // holds isMine / myVote
const PER_USER_KEYS = ['unlocks', 'signup-default-area', 'session-id'];

export async function signOut() {
  const userId = (await supabase.auth.getSession()).data.session?.user.id;
  await supabase.auth.signOut();
  await AsyncStorage.multiRemove([...PER_USER_KEYS, ...(userId ? [itemCacheKey(userId)] : [])]);
}
```

## Production web export gate

`EXPO_PUBLIC_*` values are inlined when the bundle is exported, so the env files present at export time decide which backend production talks to.

```bash
# Production export: only .env.production may supply EXPO_PUBLIC_* values (no dev-pointing .env in play)
npx expo export --platform web
# Gate: refuse to deploy if the dev backend host was inlined
if grep -rq "<dev-project-ref>" dist/; then echo "dev backend in production bundle"; exit 1; fi
```

## Release-proof switches

For a switch that must hold on binaries that may never update (e.g. a seasonal freeze on writes).

```ts
const FREEZE_FROM = new Date('<yyyy-mm-dd>T00:00:00Z'); // built-in calendar fallback

async function writesFrozen(): Promise<boolean> {
  try {
    const value = await fetchServerFlag('writes_frozen');   // 1. fresh server read
    await cache.set('writes_frozen', value);
    return value;
  } catch {
    const cached = await cache.get('writes_frozen');        // 2. last good cache
    if (cached !== undefined) return cached;
    return Date.now() >= FREEZE_FROM.getTime();              // 3. built-in date
  }
}
// The server refuses the write during the freeze whatever the client resolved.
```

## Hydration-safe first render

React error #418 on a static web export means the first browser render differs from the exported HTML. Render the first client pass with the values the export used, then switch to the real ones after mount.

```tsx
const BUILD_TIME = Number(process.env.EXPO_PUBLIC_BUILD_TIME); // stamped at export
function useHydrated() {
  const [hydrated, setHydrated] = useState(false);
  useEffect(() => setHydrated(true), []);
  return hydrated;
}
// in the screen
const hydrated = useHydrated();
const { width } = useWindowDimensions();
const layoutWidth = hydrated ? width : 0;                // export rendered with a 0x0 window
const now = hydrated ? new Date() : new Date(BUILD_TIME); // no render-time clock drift
<Ionicons name={hydrated ? 'search' : undefined} />      // empty icon text until hydrated
```

## Async results keyed by route parameter

A screen that stays mounted while its route parameter changes must not reuse the previous item's result.

```tsx
const { id } = useLocalSearchParams<{ id: string }>();
const [result, setResult] = useState<{ id: string; data: Report } | null>(null);
useEffect(() => { buildReport(id).then((data) => setResult({ id, data })); }, [id]);
const report = result?.id === id ? result.data : null; // stale result for another id is ignored
```

## Local device and Windows dev environment

- **On Windows, the Android emulator lives at `C:\Users\<username>\Android\sdk\emulator\emulator.exe`**, not `%LOCALAPPDATA%\Android\Sdk\emulator`. Multiple `expo start` invocations accumulate Metro instances across ports 8081, 8083, 8085…; kill all processes on ports 8081–8090 before starting a new Metro instance, then run `adb reverse tcp:8081 tcp:8081` so the emulator can reach Metro on the host.
- **Reach Metro from a physical Android device over USB with `adb reverse`.** Run `adb reverse tcp:8081 tcp:8081`, start with plain `npx expo start --dev-client` (default 0.0.0.0 binding), and in the dev launcher enter `http://localhost:8081`. Do not pass `--localhost`: it binds Metro to IPv6 `::1` only, breaking the IPv4 adb-reverse tunnel ("unexpected end of stream" / UNAUTHORIZED).
- **On Windows under OneDrive, mark `node_modules` "Always keep on this device".** OneDrive's on-demand placeholder files make Metro bundling fail with `readlink EINVAL` until the files are materialised locally.

## Expo versus Flet

Expo/React Native and Flet/Flutter are entirely separate stacks, and no patterns transfer between them. Expo uses TypeScript → React Native → native platform UI (UIKit on iOS, Jetpack Compose on Android). Flet uses Python → Flutter (Dart) → canvas-based rendering. No runtime is shared; packages, debugging approaches and build tooling are completely different.

Choose Expo over Flet for production mobile unless Python familiarity is the only constraint. Expo's hot reload dev cycle, EAS build/signing/OTA tooling, native push notification support and ecosystem size substantially outweigh Flet's sole advantage of Python. If the team is comfortable with TypeScript, choose Expo.

## Small recipes

- **View a private Supabase Storage file with a signed URL + `WebBrowser.openBrowserAsync`.** Create a short-lived signed URL and open it with `expo-web-browser` (usually already installed) rather than adding `expo-file-system` or a download step; open plain links with `Linking.openURL`.
- **Render tappable links inside message text with nested `<Text onPress>`.** Split the string on a URL regex and return the URL segments as nested `<Text onPress={() => Linking.openURL(url)}>` within the parent `<Text>`. RN honours press handlers on nested Text runs, so you get inline links with no rich-text library.
