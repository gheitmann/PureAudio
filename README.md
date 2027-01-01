# PureAudio Music Player for MediaPortal 1.39

## Original project

- Original repository: https://github.com/symphy/pureaudio-mediaportal-plugin
- Original author(s): Sieds Tilstra (Symphy)
- Licence: GNU GPL (as stated in NOTICE.md).
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial MediaPortal 1.39 port of **PureAudio Music Player** (source 0.2.9,
package version 0.2.9.999) by Sieds Tilstra / Team MediaPortal.

## Status

| Item | Value |
|---|---|
| Version | source 0.2.9.0 → package **0.2.9.999** |
| Package | `PureAudio-0.2.9.999-MP139.mpe1`, **267,906 bytes**, 9 entries |
| Platform | MediaPortal 1.39 x86 and x64 (AnyCPU plugin, architecture-specific native interop) |
| Client test | x64 and x86 clean clients: packet install, PureAudio external player loaded, fixture MP3 played end-to-end through PureAudio (BASS, DirectSound default device, mixer/output streams, `Starting output...`, track end, session stop); **0 MediaPortal log errors** |
| Interop check | rebuilt `ASIO.Interop.dll` and `WMPEffects.Interop.dll` version 0.2.9.0 load in 64-bit and 32-bit processes (9 / 3 exported types) |
| Extension GUID | original package GUID retained |

## Changes

- Retargeted to .NET Framework 4.7.2 and MediaPortal 1.39 assemblies
  (`Core`, `Utils`, `Common.Utils`, `Bass.Net` 2.4.14.1, `BassRegistration`).
- Rebuilt **ASIO.Interop** and **WMPEffects.Interop** from C++/CLI source for
  **Win32 and x64** using ASIO SDK 2.3.3, VS 2022/18 Build Tools toolset v145,
  Windows SDK 10.0.26100 and the .NET Framework 4.7.2 SDK (`mscoree.lib`).
  Added x64 project configurations and PCH creation rules.
- Package keeps both interop architectures under
  `%Plugins%\ExternalPlayers\x86\` and `\x64\`; a static `AssemblyResolve`
  handler in `PureAudioPlugin` loads the matching architecture for
  `ASIO.Interop` and `WMPEffects.Interop`.
- Fixed DirectSound output initialization: `InitDevice()` now returns `true`
  for `OutputMode.DirectSound` (it previously fell through with `false`, so
  DirectSound playback never started).
- Fixed zero device min/max sample rates from current BASS (`minrate=0`,
  `maxrate=0`) by falling back to the stream input rate instead of clamping the
  output rate to 0 (`BASS_MIXER_StreamCreate` failed with `BASS_ERROR_FORMAT`).
- Updated assembly version to 0.2.9.999.

## Build requirements

- ASIO SDK 2.3.3 (`asio.h`, `asiosys.h` in `Dependencies`; not redistributed here)
- Visual Studio Build Tools with C++/CLI support, toolset v145
- Windows SDK 10.0.26100, .NET Framework 4.7.2 Developer Pack / NETFXSDK 4.7.2
- MediaPortal 1.39 assemblies (`Core`, `Utils`, `Common.Utils`, `Bass.Net`,
  `BassRegistration`) in `Dependencies`

Build outputs: `ASIO.Interop\output\Win32\Release`, `ASIO.Interop\x64\Release`
(or project output paths), `WMPEffects.Interop` equivalent, then
`Bin\Release\PureAudio.dll`.

## Limits

- ASIO output depends on an installed ASIO driver; no ASIO hardware was present,
  so runtime ASIO streaming was not tested (interop assemblies load in both
  architectures).
- Playback was verified with the 8-second mono MP3 fixture using DirectSound;
  WASAPI, WMP visualisation and the configuration dialog were not exercised
  headlessly.

## Origin

Upstream source: `https://github.com/Symphy/pureaudio-mediaportal-plugin`
(0.2.9). See `NOTICE.md`.
