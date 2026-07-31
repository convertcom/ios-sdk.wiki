# Convert iOS SDK

The Convert iOS SDK brings **A/B testing**, **feature flags**, and **personalization** to native iOS, iPadOS, tvOS, and macOS applications. It resolves experiment and feature decisions on-device from a cached bucketing config, then batches, persists, and flushes tracking events — including after the app is suspended or terminated — over a background `URLSession` so nothing is lost when the network is unavailable.

**Source Repository:** [ios-sdk](https://github.com/convertcom/ios-sdk)

```mermaid
flowchart TD
    A0["ConvertSwiftSDK (init)"]
    A1["ConvertContext"]
    A2["ConfigStore / DataManager"]
    A3["RuleManager"]
    A4["BucketingManager"]
    A5["ConfigFetchService / EventQueue"]
    A6["FeatureManager"]
    A7["EventBus"]
    A8["iOS adapters (URLSession / Keychain / UserDefaults)"]
    A9["BackgroundSessionManager / LifecycleObserver"]
    A0 -- "Creates" --> A1
    A0 -- "Fetches config via" --> A5
    A0 -- "Wires" --> A8
    A0 -- "Fires events via" --> A7
    A1 -- "Runs experiences via" --> A4
    A1 -- "Runs features via" --> A6
    A1 -- "Reads config via" --> A2
    A1 -- "Gates with" --> A3
    A1 -- "Enqueues tracking via" --> A5
    A5 -- "Persists offline via" --> A8
    A5 -- "Schedules retry via" --> A9
    A6 -- "Buckets via" --> A4
    A2 -- "Fires events via" --> A7
```

## Key Differences from the JavaScript SDK

The iOS SDK shares the same bucketing algorithm as the [JavaScript SDK](https://github.com/convertcom/javascript-sdk/wiki), so variation assignment is deterministic and identical across SDKs. It is adapted for the Swift/Apple runtime:

- **Initializer, not builder** — `ConvertSwiftSDK(configuration: ConvertConfiguration(sdkKey: "..."))` replaces the Android `builder(context).build()` pattern. `ready() async throws` gates your first decision call instead of an `onReady { }` callback (a callback overload exists for UIKit-style call sites).
- **Swift concurrency** — Config fetch, event flush, and all SDK state are actor-isolated. Every public API is `async`; completion-handler twins are provided for non-async call sites.
- **Apple platform adapters** — `URLSession` for HTTP, Keychain for visitor-ID persistence, `UserDefaults` as a mirror, a coordinated file store for the offline event queue, and a background `URLSession` for post-suspension delivery.
- **Offline-safe by design** — Events queue durably to disk and flush via a background `URLSession` with background task support; a lifecycle observer triggers persist-on-background and flush-on-foreground.
- **Privacy-aware** — The default visitor ID is a UUID persisted in the Keychain under `ThisDeviceOnly` (no IDFA, no IDFV, no iCloud Keychain sync). An uninstall may surface a fresh visitor ID; continuity across reinstalls is best-effort only.
- **Typed Swift models** — Decisions return Swift types (`Variation`, `Feature`) and enums (`FeatureStatus`, `LogLevel`); feature variables use `ConvertValue` with typed accessor methods.
- **No Objective-C interop surface** — The public API is Swift-only; the SDK exposes no `@objc` bridge. Objective-C call sites wrap it in a small `@objc` Swift shim — see [Objective-C / Completion-Handler Interop](https://github.com/convertcom/ios-sdk/wiki/ObjCInterop).

## Getting Started

- [How Convert Works](https://github.com/convertcom/ios-sdk/wiki/how-convert-works)
- [Architecture Overview](https://github.com/convertcom/ios-sdk/wiki/architecture-overview)
- [Data Model Reference](https://github.com/convertcom/ios-sdk/wiki/data-model)
- [Quickstart Overview](https://github.com/convertcom/ios-sdk/wiki/quickstart-overview)
- [Requirements & Constraints](https://github.com/convertcom/ios-sdk/wiki/fullstack-constraints)

## iOS SDK

- [Quickstart](https://github.com/convertcom/ios-sdk/wiki/Quickstart)
- [Installation](https://github.com/convertcom/ios-sdk/wiki/Installation)
- [Initialization](https://github.com/convertcom/ios-sdk/wiki/Initialization)
- [Configuration Options](https://github.com/convertcom/ios-sdk/wiki/Configuration)
- [Return Types & Models](https://github.com/convertcom/ios-sdk/wiki/ReturnTypes)
- [Code Examples](https://github.com/convertcom/ios-sdk/wiki/CodeExamples)
- [Offline Behavior](https://github.com/convertcom/ios-sdk/wiki/OfflineBehavior)
- [Tracking Control](https://github.com/convertcom/ios-sdk/wiki/TrackingControl)
- [Apple Privacy Manifest](https://github.com/convertcom/ios-sdk/wiki/AppPrivacy)
- [Objective-C / Completion-Handler Interop](https://github.com/convertcom/ios-sdk/wiki/ObjCInterop)

## Core Concepts

- [Experiences & Variations](https://github.com/convertcom/ios-sdk/wiki/experiences-and-variations)
- [Feature Flags](https://github.com/convertcom/ios-sdk/wiki/feature-flags)
- [Bucketing Algorithm](https://github.com/convertcom/ios-sdk/wiki/bucketing-algorithm)
- [Rule Evaluation & Targeting](https://github.com/convertcom/ios-sdk/wiki/rule-evaluation)
- [Segments](https://github.com/convertcom/ios-sdk/wiki/segments)
- [Data Management](https://github.com/convertcom/ios-sdk/wiki/data-management)
- [Event System](https://github.com/convertcom/ios-sdk/wiki/event-system)
- [API Communication & Tracking](https://github.com/convertcom/ios-sdk/wiki/api-communication)

## How-To Guides

- [Running Experiences](https://github.com/convertcom/ios-sdk/wiki/running-experiences)
- [Running Features](https://github.com/convertcom/ios-sdk/wiki/running-features)
- [Tracking Conversions](https://github.com/convertcom/ios-sdk/wiki/tracking-conversions)
- [Visitor Context & Properties](https://github.com/convertcom/ios-sdk/wiki/visitor-context)
- [Persistent DataStore](https://github.com/convertcom/ios-sdk/wiki/persistent-datastore)
- [QA & Preview](https://github.com/convertcom/ios-sdk/wiki/qa-and-preview)
- [Mutually Exclusive Experiments](https://github.com/convertcom/ios-sdk/wiki/mutual-exclusion)
- [Direct Tracking Endpoint](https://github.com/convertcom/ios-sdk/wiki/direct-tracking-endpoint)
- [Troubleshooting](https://github.com/convertcom/ios-sdk/wiki/troubleshooting)

## Contributing

- [Testing](https://github.com/convertcom/ios-sdk/wiki/Testing)
