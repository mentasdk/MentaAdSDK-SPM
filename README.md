# MentaGlobal (SPM)

Version: **1.0.39**

## Install

```swift
dependencies: [
    .package(url: "https://github.com/mentasdk/MentaAdSDK-SPM.git", from: "1.0.39")
]
```

Products:

- `MentaGlobal` — 全量（推荐）
- `MentaVlionGlobalAdapter`
- `MentaVlionGlobal`
- `MentaMediationGlobal`
- `MentaBaseGlobal`

## Import (ObjC)

```objc
#import <MentaMediationGlobal/MentaMediationGlobal-umbrella.h>
#import <MentaBaseGlobal/MentaAdSDK.h>
#import <MentaVlionGlobal/VlionAdSplash.h>
```

> CocoaPods 里可用的 `#import <MentaAdSDK.h>`（无模块前缀）在 SPM 下不可用，请写成 `#import <MentaBaseGlobal/MentaAdSDK.h>`。

Binary XCFrameworks are **dynamic** and hosted on Aliyun OSS; `VlionGlobal.bundle` is shipped as a source resource target.
