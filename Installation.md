# Installation

The Convert iOS SDK is published on **GitHub** and distributed via **Swift Package Manager** (primary) and **CocoaPods**. It has no third-party dependencies — only Foundation, the Security framework (Keychain), and `URLSession`.

## Swift Package Manager (primary)

### Xcode

1. In Xcode, choose **File ▸ Add Package Dependencies…**
2. Enter the package URL: `https://github.com/convertcom/ios-sdk.git`
3. Select **Up To Next Major Version** starting from `1.0.0`.
4. Add the **`ConvertSDK`** product to your app target (do not add `ConvertSDKCore` directly — it is pulled in transitively).

### Package.swift

Add the package to your `dependencies` array and list `ConvertSDK` in your target's dependencies:

```swift
// Package.swift
dependencies: [
    .package(url: "https://github.com/convertcom/ios-sdk.git", from: "1.0.0")
],
targets: [
    .target(
        name: "MyApp",
        dependencies: [
            .product(name: "ConvertSDK", package: "ios-sdk")
        ]
    )
]
```

Pin a specific version in production so your builds are reproducible; the `from:` lower-bound resolves to the latest compatible release unless you add an explicit upper bound.

## CocoaPods

Add the pod to your `Podfile`:

```ruby
pod 'ConvertSDK', '~> 1.0'
```

Then run:

```bash
pod install
```

Open the generated `.xcworkspace` (not `.xcodeproj`) after install. `ConvertSDK` pulls `ConvertSDKCore` transitively — you only name `ConvertSDK` in your `Podfile`.

## Toolchain requirements

| Toolchain | Minimum |
|---|---|
| Swift | 6.0 |
| Xcode | 16 or later (ships Swift 6.0 toolchain) |
| iOS (runtime) | 15.0 |
| macOS (runtime) | 12.0 |
| tvOS (runtime) | 15.0 |
| iPadOS | 15.0 (rides the iOS target) |

The SDK targets Swift language mode 6.0 with strict concurrency enabled. There is no watchOS support.

## No ProGuard / R8 equivalent

Swift Package Manager and CocoaPods distribute source-compatible Swift packages. There are no ProGuard or consumer-rules concerns — the Swift compiler handles optimization and dead-code stripping. No keep rules or obfuscation configuration is needed.

## Privacy Manifest

The SDK ships an Apple Privacy Manifest (`PrivacyInfo.xcprivacy`) inside the `ConvertSDK` target's resources. When you include `ConvertSDK`, the privacy manifest is bundled automatically — you do not need to copy any entries into your own manifest for the SDK's declared API usage.

See [Apple Privacy Manifest](https://github.com/convertcom/ios-sdk/wiki/AppPrivacy) for the full declared-use details.

## No special permissions

The SDK requires no `NSUsageDescription` entries and requests no runtime permissions. It does not access the IDFA (`ASIdentifierManager`), location, camera, or any other permission-gated API. Network access is handled through standard `URLSession` calls.

## Verifying the integration

After adding the dependency and initializing the SDK (see [Initialization](https://github.com/convertcom/ios-sdk/wiki/Initialization)), set `logLevel: .debug` in `ConvertConfiguration` and watch the Xcode console or the unified log stream:

```swift
let sdk = ConvertSDK(configuration: ConvertConfiguration(
    sdkKey: "your-sdk-key",
    logLevel: .debug
))
try await sdk.ready()
```

A successful integration logs the config fetch and resolves `ready()` without throwing. See [Troubleshooting](https://github.com/convertcom/ios-sdk/wiki/troubleshooting) if `runExperience` keeps returning `nil`.

## Next steps

- [Initialization](https://github.com/convertcom/ios-sdk/wiki/Initialization) — construct the SDK instance and await config
- [Configuration Options](https://github.com/convertcom/ios-sdk/wiki/Configuration) — every `ConvertConfiguration` parameter
