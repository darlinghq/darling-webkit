# darling-webkit

## Upstream URL

https://github.com/apple-oss-distributions/WebKit/tree/WebKit-7624.2.5.11.4

The tree is Apple's `WebKit` at Apple's newest release, `WebKit-7624.2.5.11.4` (2026-06-05).
It is `src/external/WebKit` in `darlinghq/darling`, and the superproject builds it through
`darling/CMakeLists.txt` (`darling_add_unit(jsc external/WebKit/darling)`).

`WebKit-7624.1.16.11.4` was the revision this tree used to carry;
`WebKit-7624.1.16.11.4` -> `WebKit-7624.2.5.11.4` is Apple's delta over the two releases in
between (1567 files, +107 424/-76 216).

Darling's own part of the tree is the `darling/` directory — the CMake build that turns the
Apple tree into WebKit.framework, `darling/toolchain.cmake.in`, the header and resource
scripts — the build wiring Darling patches in `Source/cmake/OptionsMac.cmake`,
`Source/cmake/WebKitMacros.cmake` and the per-framework `PlatformMac.cmake` files, and the
port guards in about 390 source files (`ENABLE(VIDEO) && USE(AVFOUNDATION)` conditions,
`DARLING` branches, Darling-side SPI fallbacks).

Apple's update moves the spatial-audio check out of
`MediaSessionManagerCocoa::supportsSpatialAudioPlaybackForConfiguration()` into the new
`WebCore::SpatialAudioPlaybackHelper`
(`platform/audio/cocoa/SpatialAudioPlaybackHelper.h`,
`platform/audio/mac/SpatialAudioPlaybackHelperMac.cpp`,
`platform/audio/ios/SpatialAudioPlaybackHelperIOS.mm`).  Darling's guard for it — the
AudioToolbox soft links belong to AVFoundation, so without `USE(AVFOUNDATION)` there is no
spatial audio — moved with it, into `SpatialAudioPlaybackHelperMac.cpp`.

## Updating Source

When updating the source code, make sure to refer to the [`Updating Sources`](https://docs.darlinghq.org/contributing/updating-sources/index.html#updating-sources) section from the Darling Docs website. Additional details (if any) can be found in [`darling/notes/UPDATE_SOURCE.md`](darling/notes/UPDATE_SOURCE.md).
