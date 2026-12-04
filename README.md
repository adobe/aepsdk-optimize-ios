# Adobe Experience Platform Optimize Mobile SDK

[![SPM](https://img.shields.io/github/v/release/adobe/aepsdk-optimize-ios?color=orange&label=SPM&logo=apple&logoColor=white&sort=semver)](https://github.com/adobe/aepsdk-optimize-ios/releases)[![CircleCI](https://img.shields.io/circleci/project/github/adobe/aepsdk-optimize-ios/main.svg?logo=circleci&label=Build)](https://circleci.com/gh/adobe/workflows/aepsdk-optimize-ios)[![Code Coverage](https://img.shields.io/codecov/c/github/adobe/aepsdk-optimize-ios/main.svg?logo=codecov&label=Coverage)](https://codecov.io/gh/adobe/aepsdk-optimize-ios/branch/main)

## About this project

The AEPOptimize Mobile SDK provides APIs to enable real-time personalization workflows in the Adobe Experience Platform Mobile SDKs using Adobe Target or Adobe Journey Optimizer Offer Decisioning. It requires AEPCore and AEPEdge extensions to send personalization query events to the Experience Edge network.

## Requirements

- Xcode 15.3 (or newer)
- Swift 5.10 (or newer)

## Installation

AEPOptimize is distributed through Swift Package Manager and as an XCFramework.

### [Swift Package Manager](https://github.com/apple/swift-package-manager)

To add the AEPOptimize Package to your application, from the Xcode menu select:

`File > Swift Packages > Add Package Dependency...`

Enter the URL for the AEPOptimize package repository: `https://github.com/adobe/aepsdk-optimize-ios.git`. Click Next.

Specify the Version rule for the package options. Click Next and Finish.

Alternatively, if your project has a `Package.swift` file, you can add AEPOptimize directly to your dependencies:

```
dependencies: [
    .package(url: "https://github.com/adobe/aepsdk-optimize-ios.git", .upToNextMajor(from: "5.0.0"))
],
targets: [
       .target(name: "YourTarget",
               dependencies: ["AEPOptimize"],
               path: "your/path"),
    ]
]
```

### Binaries

To generate `AEPOptimize.xcframework`, run the following Makefile target from the project root directory:

```ruby
$ make archive
```

This generates the xcframework under the `build` folder. Drag and drop the `.xcframework` to your app target in Xcode.

## Development

The project uses Swift Package Manager only. AEPOptimize supports iOS only.

| Path | Purpose |
| --- | --- |
| `Package.swift` | The shipped `AEPOptimize` library |
| `TestApps/AEPOptimizeSPMTests/AEPOptimizeSPMTests.xcodeproj` | Unit, functional and integration tests. Uses this checkout as a local package and resolves AEPCore, AEPEdge and AEPEdgeIdentity by URL |
| `TestApps/AEPOptimizeTestApps.xcodeproj` | Sample apps (`AEPOptimizeDemoSwiftUI` with its share extension `AEPOptimizeDemoAppExtension`, `AEPOptimizeDemoObjC`) |
| `AEPOptimize.xcodeproj` | Framework target used only to build the release XCFramework |

To try local changes of another AEP package, drag its folder into the open project in Xcode (local package override). Do not commit that change.

#### Open the projects

~~~
make open-tests   # test project
make open-app     # sample apps
make open         # framework project (downloads the core XCFrameworks into .deps first)
~~~

#### Command line integration

| Command | What it does |
| --- | --- |
| `make test` | Unit, functional and integration tests on iOS |
| `make unit-test-ios`, `make functional-test-ios`, `make integration-test-ios` | One test suite |
| `make build-sample-apps` | Builds every sample app |
| `make archive` | Builds `AEPOptimize.xcframework` against the released core XCFrameworks (`make setup-deps`) |
| `make test-SPM-integration` | Builds a package that depends on this checkout |
| `make build-swift6`, `make test-swift6-consumer` | Swift 6 language mode build and Swift 6 consumer |
| `make build-min-toolchain` | Builds the package with the active toolchain (CI runs it on Xcode 15.4) |
| `make check-test-setup` | Checks that tests stay out of `Package.swift` and the framework project matches it |
| `make lint` | Runs SwiftLint (`brew install swiftlint`) |

### Kept until aepsdk-commons is fixed
The GitHub `build-and-test.yml` workflow calls the shared [aepsdk-commons](https://github.com/adobe/aepsdk-commons) workflows, which still run CocoaPods steps in their released versions. Until those steps become optional, this repository keeps a stub `Gemfile` (for `bundle install`) and the no-op `make ci-pod-install` and `make test-podspec` targets. CocoaPods is not used anywhere else.

## Documentation

Check out the [Documentation](./Documentation/README.md) directory to learn more about the Optimize extension. 

Try out this [Optimize extension tutorial](https://opensource.adobe.com/aepsdk-optimize-ios/#/tutorials/README) to retrieve and track Adobe Target offers fetched via Experience Edge network using the provided sample application.

## Related Projects

| Project                                                      | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| [AEPCore Extensions](https://github.com/adobe/aepsdk-core-ios) | The AEPCore extensions provide a common set of functionality and services required by all the Mobile SDK extensions. |
| [AEPEdge Extension](https://github.com/adobe/aepsdk-edge-ios) | The AEPEdge extension enables sending data to Adobe Experience Platform from Mobile Apps. |

## Contributing

Contributions are welcome! Read the [Contributing Guide](./.github/CONTRIBUTING.md) for more information.

## Licensing

This project is licensed under the Apache V2 License. See [LICENSE](LICENSE) for more information.
