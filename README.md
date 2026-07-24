# AppLovin MAX - iOS YSO Network Mediation Adapter

The AppLovin MAX YSO Network mediation adapter for iOS, distributed via Swift Package Manager.

## Requirements

- iOS 13.0+
- Xcode 15.0+
- AppLovin MAX iOS SDK 13.0.0+

## Installation

### Xcode

1. In Xcode, choose **File > Add Package Dependencies…**
2. Enter the repository URL:
   ```
   https://github.com/AppLovin/AppLovin-MAX-Swift-Package-YSONetwork
   ```
3. Select **Exact Version** and enter the encoded version (e.g. `1020100.0.0` for adapter version `1.2.1.0`).
4. Add the `AppLovinMediationYSONetworkAdapter` product to your app target.

### Package.swift

```swift
dependencies: [
    .package(
        url: "https://github.com/AppLovin/AppLovin-MAX-Swift-Package-YSONetwork.git",
        exact: "1020100.0.0"
    )
]
```

## Included dependencies

- [`AppLovinSDK`](https://github.com/AppLovin/AppLovin-MAX-Swift-Package) (>= 13.0.0)
- [`YsoNetwork`](https://bitbucket.org/ysocorp/ysonetwork-ios-sdk) (pinned to the version certified for this adapter release)

## More information

- [AppLovin MAX iOS Integration Guide](https://support.applovin.com/en/max/ios/overview/integration)
