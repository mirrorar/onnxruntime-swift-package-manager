# MirrorAR's copy of ONNX Runtime 1.24.2 for Swift

Microsoft's `microsoft/onnxruntime-swift-package-manager` and `microsoft/onnxruntime` have
answered 404 since 2026-11-17 (~23:18 UTC), and `download.onnxruntime.ai` fails its TLS
certificate check, so no fresh SwiftPM resolve of 1.24.2 succeeds. This repository keeps
MirrorARKit building until Microsoft restores them. It changes nothing in ONNX Runtime.

- **History:** Microsoft's repository unchanged up to tag `1.24.2` (`b7fb7f7`), plus one
  commit that changes only the two `binaryTarget` URLs and checksums in `Package.swift`
  and adds this file. Tag: `1.24.2-mirrorar.1` (same convention as `mirrorar/opencv-apple`).
- **Binaries:** the release `1.24.2-mirrorar.1` carries `pod-archive-onnxruntime-c-1.24.2.zip`
  and `pod-archive-onnxruntime-extensions-c-0.13.0.zip`. Their *contents* are the files
  SwiftPM downloaded from `download.onnxruntime.ai` and verified against Microsoft's
  checksums (`f7100a99…600b54`, `346522d1…a6b5`). Microsoft's original zip files were not
  kept, so these were zipped again and have new checksums (`09b1987f…bbaa`,
  `86453d12…b73c`). To check independently, compare the unpacked `onnxruntime.xcframework`
  binaries against any SwiftPM cache that fetched 1.24.2 from Microsoft before 2026-11-17.
- **Licence:** MIT, Microsoft Corporation (`LICENSE`; the archives carry their own).
- **Frozen at 1.24.2.** No engine source here; nothing is patched, rebuilt or upgraded.
