# Swift Package Manager for ONNX Runtime

A light-weight repository for providing [Swift Package Manager (SPM)](https://www.swift.org/package-manager/) support for [ONNXRuntime](https://github.com/microsoft/onnxruntime). The ONNX Runtime native package is included as a binary dependency of the SPM package.


SPM is the alternative to CocoaPods when desired platform to consume is mobile iOS.

## This copy (MirrorAR's, not Microsoft's)

Microsoft's `microsoft/onnxruntime-swift-package-manager` and its download host
`download.onnxruntime.ai` stopped answering in November 2026, with no statement from Microsoft.
This copy keeps the 1.24.2 package resolvable: its `Package.swift` takes the binaries from this
repository's own release `1.24.2-mirrorar.1`, with the checksums pinned, and depends on nothing of
Microsoft's hosting. It is kept as a backup.

State of the other sources, checked 2026-12-21:

| Source | State |
|---|---|
| `microsoft/onnxruntime-swift-package-manager` | Not found |
| `download.onnxruntime.ai` | No answer; its storage address returns 404 |
| CocoaPods `onnxruntime-c` (1.30.0) | Listed, but downloads from the dead host |
| `microsoft/onnxruntime` GitHub releases (v1.32.0) | No iOS asset |
| NuGet `Microsoft.ML.OnnxRuntime` 1.32.0 | Carries `runtimes/ios/native/onnxruntime.xcframework.zip`: the one official source left |

**A newer version:** take the xcframework from the NuGet package (signed by Microsoft), check it,
publish it as a release here named `<version>-mirrorar.1`, and point `Package.swift` and its
checksum at it.

## Note

The `objectivec/` directory is copied from the [ORT repo](https://github.com/microsoft/onnxruntime/tree/main/objectivec) and it's expected to match. It will be updated periodically/before release to merge new changes.

## Contributing

This project welcomes contributions and suggestions.  Most contributions require you to agree to a
Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us
the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide
a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions
provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or
contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Trademarks

This project may contain trademarks or logos for projects, products, or services. Authorized use of Microsoft 
trademarks or logos is subject to and must follow 
[Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general).
Use of Microsoft trademarks or logos in modified versions of this project must not cause confusion or imply Microsoft sponsorship.
Any use of third-party trademarks or logos are subject to those third-party's policies.
