# How to Build Swipe to Refresh?

HarmonyOS smart watch codelab for pull-to-refresh: a message list (`List` inside the ArkUI `Refresh` component) starts with five mock messages; pulling down shows "Updating...", waits 1.1 s, prepends one to three new mock messages, keeps the newest 20 and updates the "Updated HH:MM" header. Senders and previews are picked with a crypto-backed random helper. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkUI (`Refresh`, `List`), Crypto Architecture Kit (`cryptoFramework.createRandom` for the mock data) |
| Permissions | None |
| Bundle | `com.hmosdemos.wearable.how_to_build_swipe_to_refresh` |
| Tested on | Huawei Watch 5, DevEco Studio simulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Everything: `Index` page (header, `Refresh` with `refreshOffset(40)` and `pullToRefresh(true)`, message cards), `Msg` type, `SENDERS`/`PREVIEWS`, `MsgFactory` (`make`, `fetchNewer`), `age` and `clock` formatters, `SecureRandom` (unbiased `int`, `range`, `pick`, `shuffle`) |

## How the refresh works

- `refreshing` is two-way bound with `$$this.refreshing`; `onRefreshing` must set it back to `false` (done in `.finally`) or the spinner never stops.
- `fetchNewer` stands in for a network call; replace it with a real request and keep the `finally` reset.
- `ForEach` keys are the message ids (`m1`, `m2`, …) from a running counter, so new items never collide with old ones.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
