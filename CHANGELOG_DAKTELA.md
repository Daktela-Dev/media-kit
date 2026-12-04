# Daktela fork

This file records the changes Daktela carries on top of [upstream media-kit](https://github.com/media-kit/media-kit).

## Versioning

- Windows audio releases use `daktela-<upstream Windows audio package version>+<n>`. Start at `+1` for each upstream package version and use the matching `<version>+<n>` in the Windows package's `pubspec.yaml`.
- Daktela pins the tag in its Git override for `media_kit_libs_windows_audio`.
- When releasing a new Windows `.7z`, attach it to the GitHub Release for that tag and update the CMake download URL and checksum together. Releases that reuse an archive keep its published URL and checksum.
- Use a clean Windows build after changing the archive. The Windows package reuses its `libmpv/` extraction directory when it already contains files.

## daktela-1.0.9+1

- Name the release after the Windows audio package and record the Daktela patch as version `1.0.9+1` in its `pubspec.yaml`.
- Carry forward the Windows x64 packaging and tested libmpv from `daktela-1.2.6+2`. CMake downloads the existing DLL archive from `daktela-1.2.6+1`.

## daktela-1.2.6+2

- Base `media_kit_libs_windows_audio` on the published `1.0.9` package to restore the previous Windows x64 packaging. The published `CMakeLists.txt` matches upstream commit [`b4be482`](https://github.com/media-kit/media-kit/commit/b4be48244ddbed5ab11ab9f5beb598204b081087) and declares a single archive URL that the native dependency audit can resolve correctly.
- Reuse the tested `libmpv-win-x64-652a1dd-daktela.1.7z` archive from `daktela-1.2.6+1`. The archive and extracted DLL match the SHA-256 values listed below.

## daktela-1.2.6+1

- Bundle a patched `libmpv-2.dll` for Windows x64, built from [mpv `652a1dd`](https://github.com/mpv-player/mpv/commit/652a1dd90711839acdccc08004056d25514ef2d8) with [upstream fix `31d1def`](https://github.com/mpv-player/mpv/commit/31d1defb7a092277a5d726e592416a5b3dbe6b0c). If OpenAL fails to create a context, mpv logs the error, closes the audio device and exits initialization without dereferencing a null pointer.
- The tested archive is `libmpv-win-x64-652a1dd-daktela.1.7z`.
  - Archive SHA-256 `a307848c3b5d5ab4169ade7f0a27555ae9952d30786e529fa142610ffaae47ee`
  - DLL SHA-256 `03561a2d10dd1427d995e1eb621641e219ece0599e6326945eacf6ea982bf349`
- The Windows x64 media_kit smoke test exercised library loading and playback control. In Daktela, an incoming ringtone switched between a Bluetooth headset and the built-in speakers.
