# Calorie Tracker

Smart wearable (HarmonyOS watch) app that tracks the day's calories, protein, fat and carbs against editable targets. The home page shows one progress card per macro and the average progress of all four; tapping a card opens an editor with a `Gauge`, a `Slider` and quick-add buttons (+1, +5, +50, +100) that switches between today's intake and the target. At the first launch on a new day the previous day's totals move into a 7-day history page and intake resets to zero. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkData (`preferences`), Ability Kit, ArkUI; Core File Kit only in the template backup extension |
| Permissions | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

All paths under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/Index.ets` | `Navigation` host; initializes `TrackerService`, then pushes `HomePage`; routes `HomePage`, `SetMacroPage`, `HistoryPage` |
| `pages/HomePage.ets` | Average progress and one card per macro; History button |
| `pages/SetMacroPage.ets` | Edits intake or target of the macro named in `NavigationService.arg` (`Calorie`, `Protein`, `Fat`, `Carbs`) |
| `pages/HistoryPage.ets` | Last 7 days |
| `core/services/TrackerService.ets` | Singleton state: current and target `MacroModel` (default target 2000 kcal, 150 g carbs, 150 g protein, 50 g fat), history, day rollover, average progress |
| `core/services/PersistenceService.ets` | `CalorieTrackerPrefs` preferences store: `current_macros`, `target_macros`, `macro_history`, `last_date` |
| `core/services/NavigationService.ets` | Shared `NavPathStack` and the page argument |
| `core/models/` | `MacroModel`, `HistoryRecord` |

## Data notes

- The day key is `new Date().toDateString()`; rollover only happens in `TrackerService.init`, i.e. when `Index` appears, not at midnight while the app is open.
- History keeps at most 7 records (newest first).
- Calorie values are scaled by 100 and macros by 10 for the gauge in `SetMacroPage`; keep the scaling consistent when changing ranges.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (README: 5.1.0.842).
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
