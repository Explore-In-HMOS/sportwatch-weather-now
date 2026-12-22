# WeatherNow

SportWatch app with three pages: a 3-second splash, a menu, and a "current weather" page. The weather page shows a random entry from three hard-coded mock records (sunny, cloudy, rainy: temperature, humidity, wind, background color) for a fixed city label "Ankara"; "Refresh Weather" picks another. The menu's "Get Location" button calls `@system.geolocation.getLocation` and prints latitude and longitude. No weather API is called. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` (FA model) |
| Language | JavaScript with HML and CSS (lite JS framework); no `.ets` code |
| SDK | compatible 5.0.0(12), no target set (`build-profile.json5`) |
| System modules | `@system.router`, `@system.app`, `@system.geolocation` |
| Permissions | `ohos.permission.LOCATION` |
| Bundle name | `com.hmosdemos.lite_wearable.sportwatch_how_to_use_location_kit` (left over from another sample) |
| Tested on | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, pages, `LOCATION` permission |
| `entry/src/main/js/MainAbility/pages/index/` | Splash with the app icon, swipe right exits, auto-routes to `main` |
| `entry/src/main/js/MainAbility/pages/main/` | Menu: "Current Location" opens the weather page, "Get Location" reads GPS (3 s delay, 3 s timeout) |
| `entry/src/main/js/MainAbility/pages/current/` | Mock weather data, random pick, back button |
| `entry/src/main/js/MainAbility/icons/` | Weather and button icons |

## Build and run

1. Open the repository root in DevEco Studio 5.0 or later and let it sync.
2. UI work: open a page `.hml` and use the Previewer; geolocation needs a device.
3. Signing: `signingConfigs` is empty; add a profile with the watch UDID. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.

## Conventions

- Lite JS only: `@system.*` modules, no `@kit.*` or ArkUI components.
- Weather data is mock data in `current.js`; say so in docs until a real source is added.
- Write "SportWatch" in this repo, not "Lite Wearable". Keep `liteWearable` and `lite_wearable` identifiers.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
