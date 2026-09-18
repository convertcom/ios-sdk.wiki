# Running Features

Features are resolved through variations of relevant experiences. When you run a feature, the SDK finds all experiences whose variations include a `fullStackFeature` change linked to that feature, evaluates targeting rules, buckets the visitor, and returns the resolved feature status and variable values. See the [data model](data-model) for the full resolution chain.

## Run a Single Feature

Returns a single feature's status and variable values for the current visitor.

```swift Swift
// Non-optional by contract: a miss or not-ready visitor yields a disabled Feature, never nil.
let feature = await context.runFeature("feature-key")
if feature.status == .enabled {
    // resolve variables…
}

// Suppress the outbound exposure and limit evaluation to specific experiences:
let scopedFeature = await context.runFeature(
    "feature-key",
    enableTracking: false,
    experienceKeys: ["checkout-test"]
)

// Note: enableTracking and experienceKeys are named Swift parameters on
// runFeature itself, not fields of an attributes object -- iOS has none.
// enableTracking suppresses only the outbound exposure; the in-process
// `.bucketing` event still fires, and this surface has no typeCasting.
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| featureKey | string | Yes | The feature's unique key |
| attributes | object | No | Bucketing attributes (see [creating a user context](visitor-context) for the full attributes reference), plus: |
| | | | `experienceKeys` (string[]) -- limit evaluation to specific experiences only |

## Run All Features

Returns all features with their status and variable values for the current visitor.

```swift Swift
let features = await context.runFeatures()
for feature in features where feature.status == .enabled {
    print("enabled:", feature.key)
}

// Suppress the outbound exposure and limit evaluation to specific experiences:
let scoped = await context.runFeatures(
    enableTracking: false,
    experienceKeys: ["checkout-test"]
)

// Note: enableTracking and experienceKeys are named Swift parameters on
// runFeatures itself, not fields of an attributes object -- iOS has none.
// enableTracking suppresses only the outbound exposure; the in-process
// `.bucketing` event still fires, and this surface has no typeCasting.
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| attributes | object | No | Bucketing attributes (see [creating a user context](visitor-context) for the full attributes reference), plus: |
| | | | `experienceKeys` (string[]) -- limit evaluation to specific experiences only |

**Returns:** An array of `BucketedFeature` objects.

## BucketedFeature Fields

Each resolved feature is returned as a `BucketedFeature` with the following fields:

| Field | Type | Description |
|-------|------|-------------|
| `featureId` | string | The feature ID |
| `featureKey` | string | The feature key |
| `status` | string / FeatureStatus | `"enabled"` or `"disabled"` (PHP uses the `FeatureStatus` enum) |
| `variables` | object / array | The feature variables with their resolved values |

## Complete Example

End-to-end flow: initialize the SDK, create a user context, run a feature, and check its status and variables.

```swift Swift
import ConvertSwiftSDK

let sdk = ConvertSwiftSDK(configuration: ConvertConfiguration(sdkKey: "your-sdk-key"))
try await sdk.ready()

let context = sdk.createContext(visitorId: "user-unique-id")
let feature = await context.runFeature("feature-key")

if feature.status == .enabled {
    // Typed accessor — returns nil on key miss or type mismatch:
    let ctaColor = feature.variable("ctaColor", as: String.self) ?? "#0066ff"
}
```
