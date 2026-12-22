# TapRhythm

Smart watch rhythm trainer. One screen with a round `Canvas`: each tap on it plays a click sound, vibrates, and scores how close the interval since the previous tap is to the target BPM (accuracy in percent, pulse ring colored green, yellow or red). Two buttons change the target BPM by 10 (default 120). The canvas is redrawn at about 60 fps with `setInterval`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

|  |  |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`); hvigor model 5.1.0 |
| Kits | Sensor Service Kit (`vibrator`, file-based haptics), Localization Kit (`resourceManager` raw file descriptor), Core File Kit (`fileIo`), Ability Kit |
| Third-party | `@ywl5320/libwlmedia` ^4.2.0 (root `oh-package.json5`): `WlPlayer` plays the click sound |
| Permissions | `ohos.permission.MICROPHONE`, `ohos.permission.VIBRATE` (`module.json5`). The code does not record audio |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| entry/src/main/ets/pages/Index.ets | Canvas drawing loop, tap handler, BPM buttons |
| entry/src/main/ets/viewmodel/TapRhythmViewModel .ets | View model (the file name has a space before `.ets`; the import in `Index.ets` matches it) |
| entry/src/main/ets/model/RhythmModel.ets | `analyzeTap`: interval vs `60 / bpm` seconds, accuracy 0 to 100 |
| entry/src/main/ets/model/AudioModel.ets | Copies `rawfile/testvideos/click.mp3` to the sandbox and plays it with `WlPlayer` |
| entry/src/main/ets/model/VibratorModel.ets | Plays the haptic file `rawfile/xxx.json` with `vibrator.startVibration` type `file` |
| entry/src/main/ets/utils/FileUtil.ets | Raw file to sandbox copy |

## Gotchas

- `setBpm` has no lower bound: at 0 BPM the expected interval is infinite. Clamp it if you add controls.
- A tap calls `playClick` twice (in `Index.ets` and again in `onTap`).
- The draw `setInterval` is never cleared.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a Huawei watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
