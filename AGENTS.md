# istanbul-travel-wearable

Cultural heritage guide to Istanbul for the smart wearable (HarmonyOS watch). The home screen leads to a category list (All, Museum, Monument, Mosque, Fortress, Palace) of 14 places; a place page shows a hero image, description, opening hours, an audio guide with play/pause, progress and speed cycling (1x, 1.25x, 1.5x, 2x, 0.75x), a QR code of the ticket purchase link and similar places of the same type. Place data and audio guides ship in `rawfile`; images load from the internet. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; one `@Entry` page with `Navigation` (`NavigationMode.Stack`) and a `navDestination` builder |
| SDK | HarmonyOS 5.1.1(19), target and compatible (`build-profile.json5`); hvigor model 5.1.1 |
| Kits | Media Kit (`@ohos.multimedia.media` AVPlayer, playback speed), Audio Kit (`@ohos.multimedia.audio`), Localization Kit (`@ohos.resourceManager` raw files), ArkTS (`@ohos.util` TextDecoder), ArkUI `QRCode` |
| Permissions | `ohos.permission.INTERNET` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Home screen, `Navigation` host; routes `CategoryList` and `PlaceDetail` |
| `entry/src/main/ets/pages/CategoryList.ets` | Category tabs and the place list |
| `entry/src/main/ets/pages/PlaceDetail.ets` | Place info, audio guide controls, ticket QR code, similar places |
| `entry/src/main/ets/components/PlaceItem.ets` | Place card in lists |
| `entry/src/main/ets/viewmodel/CategoryViewModel.ets` | Reads `0.json` to `13.json` from `rawfile` (loop bound 14), filters by tab |
| `entry/src/main/ets/model/AudioManager.ets` | Shared AVPlayer for `rawfile/mp3/<index>.mp3`; state in `AppStorage` (`bgPlayerAudioIndex`, `bgPlayerReady`) |
| `entry/src/main/ets/model/PlaceData.ets` | `Place` and `PlaceDetailParam` |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Puts the resource manager into `AppStorage` as `resmgr` |
| `entry/src/main/resources/rawfile/` | Place JSON files, `template.json`, `manifest.json` (`count`), `mp3/` audio guides |

## Data model

- Place JSON fields: `id`, `name`, `type`, `shortDescription`, `fullDescription`, `address`, `latitude`, `longitude`, `openCloseHours.regular|night`, `imageUrl`, `officialWebsite`, `ticketPurchaseLink`, `contact`. `template.json` is the starting point for a new place.
- The file number is the audio index: `<n>.json` plays `mp3/<n>.mp3`. To add a place, add both files and raise the loop bound in `CategoryViewModel.loadData` (it does not read `manifest.json`).
- `type` must match a tab name to show under that category.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator with internet access (place images are remote URLs). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- The audio guide keeps playing after leaving a place page by design (one shared player); a place does not preload its audio while another place is playing, and `AudioManager.release()` is never called.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
