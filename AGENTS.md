# Sound Map

HarmonyOS smart watch app that combines Map Kit and local audio. The screen shows a map of Turkey with markers for Istanbul, Ankara and Izmir; opening a marker's info window is meant to play the MP3 of that city, and a mini player below the map has previous, play and next. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model |
| SDK | HarmonyOS 5.0.0(12), compatible (`build-profile.json5`) |
| Kits | Map Kit (`MapComponent`, markers, custom info window), Media Kit (`AVPlayer`), AVSession Kit, Audio Kit, Background Tasks Kit, Image Kit, Localization Kit, Basic Services Kit |
| Permissions | `ohos.permission.KEEP_BACKGROUND_RUNNING` |
| Supported devices | Huawei Watch 5 (README) |
| Tests | `entry/src/test` and `entry/src/ohosTest` hold only the DevEco template case |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Entry page: fills `AppStorage`, creates the controllers, hosts `MapMusicPage` |
| `entry/src/main/ets/pages/MapMusicPage.ets` | Map, `CITY_MARKERS`, info window, mini player |
| `entry/src/main/ets/audio/MediaController.ets` | Singleton `AVPlayer` wrapper: `startByIndex`, `resume`, `pause`, next and previous |
| `entry/src/main/ets/audio/AVSessionController.ets` | AVSession creation and lock-screen callbacks |
| `entry/src/main/ets/audio/BackgroundUtil.ets` | Continuous task start and stop |
| `entry/src/main/ets/audio/CustomAudioManager.ets` | Reads media volume, minimum and maximum |
| `entry/src/main/ets/common/constants/MusicData.ets` | Playlist used by `MediaController` |
| `entry/src/main/ets/common/constants/CityMusicLocal.ets` | Plate code to track mapping (34, 6, 35, default) |
| `entry/src/main/resources/rawfile/` | `istanbul.mp3`, `ankara.mp3`, `izmir.mp3`, `default.mp3` |

## Before it runs

- Map Kit needs an app registered in AppGallery Connect with Map Kit enabled and a signing profile for it; set your own `bundleName` in `AppScope/app.json5` to match. The repo holds no such configuration.
- The map needs a network connection. The music files are local.

## State and known gaps

`EntryAbility` puts `context` in `AppStorage`; `Index` puts `musicList` there before it creates `MediaController`. Keep that order, because the controllers read both in their constructors.

These parts are incomplete in the code, so do not rely on them:

- `MediaController` copies `musicList` once. `playByCityName` replaces the `AppStorage` list with one track and calls `startByIndex(0)`, which still points to the first entry of the original list (`ankara.mp3`).
- `loadSongUrl` sets `fdSrc` and calls `play()` without `prepare()`; there is no `stateChange` handler.
- Nothing writes `isPlay`, `currentTime`, `progress` or `progressMax`, so the mini player icon and time do not change.
- `BackgroundUtil.startContinuousTask` and `AVSessionController.updateMetadata` are never called, and `module.json5` has no `backgroundModes`. There is no crown handling or volume dialog, although the README lists them.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later and let it sync (`ohpm install`).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Marker titles are lookup keys for `cityToPlate`: keep them lowercase and in sync.
- `IMediaController` is declared in both `MediaController.ets` and `AVSessionController.ets`; change both.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
