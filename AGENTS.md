# How to make Light Bulb Game

Smart wearable (HarmonyOS watch) memory game on a single page: tap the screen to start a round, one of four bulbs (toggle switches in a 2 x 2 grid) lights up for 1 second, then the player turns on the bulb they remember. A correct guess adds a point and shows a toast; a wrong guess reveals the target bulb. The round resets after 1.5 to 1.8 seconds. The target is picked with a secure random number from Crypto Architecture Kit. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page (`LightBulbGame` in `Index.ets`) |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (`Grid`, `Toggle`, prompt action toasts), Crypto Architecture Kit (`cryptoFramework.createRandom`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_make_light_bulb_game` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Whole game: colors and sizes as module constants, state, round logic, UI |
| `entry/src/mock/mock-config.json5` | Empty previewer mock config |
| `screenshots/` | README preview images |

## How a round works

- State is `@State` on the page: `bulbs` (immutable `Bulb` objects, replaced as a new array on every change), `targetBulb`, `userGuessedIndex`, `score`, `message`, `isPlaying`, `isSystemFlashing`, `revealTargetOnWrong`.
- The game phase is tracked through the `message` string itself (`'Tap screen to start!'`, `'Watch the light!'`, `'Your turn!'`). `startRound()`, `checkGuess()`, the toggle `enabled` condition and the root `onClick` all compare against these literals; change them in every place together.
- `startRound()` picks `Math.round(generateSecureRandomNumber(0, numberOfBulbs - 1))`, then two nested `setTimeout`s turn the target on and off.
- `determineBulbColor()` maps state to orange (system flash or revealed target), green (correct guess) and red (wrong guess). The glow shadow color comes from `applyOpacityToHexColor()`.
- `ForEach` keys are `${index}_${isOn}`, so a bulb's item is rebuilt whenever it toggles.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install` (no third-party packages).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable), emulator: [Previewer and Emulator](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#4-previewer-and-emulator).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep the UI sized for a round watch screen (grid at 90% width, aspect ratio 1).
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
