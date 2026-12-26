# Shoplive Shortform Editor SDK for iOS

Let your users pick a video, edit it, choose a cover image and upload it as a shortform, all inside your app.

| | |
|---|---|
| Minimum iOS | 15.0 |
| Installation | Swift Package Manager |
| Languages | Korean, English, Japanese, Chinese (Simplified, Traditional) |
| Changes | [CHANGELOG.md](CHANGELOG.md) |

## Installation

In Xcode, open **File → Add Package Dependencies…** and add these three packages.

| Package URL | Version | Products to add |
|---|---|---|
| `https://github.com/shoplive/shortform-editor-ios` | Exact `1.9.3` | `ShopLiveShortformEditorSDK`, `ShopliveFilterSDK` |
| `https://github.com/shoplive/common-ios` | Up to next major from `1.9.0` | `ShopliveSDKCommon` |
| `https://github.com/shoplive/ffmpeg-kit-spm` | Exact `5.1.3` | `FFmpeg-Kit` |

Add all four products to your app target. The editor package does not declare the other two packages, so add them yourself.

Then open your target's **General → Frameworks, Libraries, and Embedded Content** and check that `FFmpeg-Kit` is set to **Embed & Sign**. If it is not embedded, the app stops at launch with `Library not loaded: @rpath/FFmpeg-Kit.framework`.

## Permissions

Add these keys to your `Info.plist`, with text that explains the use to your users.

| Key | Used for |
|---|---|
| `NSPhotoLibraryUsageDescription` | Choosing a video or an image |
| `NSCameraUsageDescription` | Recording a video |
| `NSMicrophoneUsageDescription` | Recording sound |

## Quick start

You need the access key issued with your Shoplive account.

```swift
import ShopLiveShortformEditorSDK
import ShopliveSDKCommon
import UIKit

final class UploadViewController: UIViewController {

    func openEditor() {
        ShopLiveCommon.setAccessKey(accessKey: "{ACCESS_KEY}")

        ShopLiveShortformEditor.shared
            .setDelegate(delegate: self)
            .start(self)
    }
}

extension UploadViewController: ShopLiveShortformEditorDelegate {

    func onShopLiveShortformEditorUploadSuccess(result: ShopliveEditorResultData?) {
        print("Uploaded:", result?.shortsId ?? "-")
    }

    func onShopLiveShortformEditorError(error: ShopLiveCommonError) {
        print("Editor error:", error)
    }

    func onShopLiveShortformEditorClosed() {
        print("Editor closed")
    }
}
```

The SDK keeps a weak reference to the delegate, so keep the object alive while the editor is open. Every delegate method is optional.

## Identify the user

Set the user before you open the editor.

```swift
ShopLiveCommon.setAuthToken(authToken: "{USER_JWT}")
```

## Options

Pass `nil` for an option to keep its default. Durations are in seconds.

```swift
let configuration = ShopLiveShortformEditorConfiguration(
    videoCropOption: ShopLiveShortFormEditorAspectRatio(width: 9, height: 16, isFixed: true),
    visibleContents: ShopLiveShortFormEditorVisibleContent(editOptions: [.filter, .volume, .crop]),
    videoOutputOption: ShopLiveShortformEditorVideoOuputOption(
        videoOutputQuality: .high,
        videoOutputResoltuion: ._720
    ),
    mediaPickerVideoDurationOption: ShopLiveMediaPickerVideoDurationOption(minVideoDuration: 3, maxVideoDuration: 180),
    videoUploadOption: nil,
    minVideoDuration: 3,
    maxVideoDuration: 60
)

ShopLiveShortformEditor.shared
    .setConfiguration(configuration)
    .start(self)
```

| Parameter | What it sets |
|---|---|
| `videoCropOption` | Crop ratio, and whether it is fixed |
| `visibleContents` | Description and tag fields, and the editing tools: `.filter`, `.playBackSpeed`, `.volume`, `.crop` |
| `videoOutputOption` | Quality (`.normal`, `.high`, `.max`) and resolution (`._360`, `._480`, `._720`, `._1080`) |
| `mediaPickerVideoDurationOption` | Shortest and longest video the user can choose |
| `videoUploadOption` | Status of the shortform after upload |
| `minVideoDuration`, `maxVideoDuration` | Shortest and longest length after trimming |

## Language

The SDK follows the device language. To set it yourself:

```swift
ShopLiveShortformEditor.setLocale(Locale(identifier: "ja"))
ShopLiveShortformEditor.setLocale(nil) // follow the device again
```

The choice is kept when the app restarts. An unsupported language is shown in English.

## Using one screen at a time

You can also open each step on its own. Each returns a view controller for you to present.

| Class | Screen |
|---|---|
| `ShopLiveMediaPicker` | Choose a video or an image |
| `ShopliveVideoEditor` | Edit a video |
| `ShopLiveCoverPicker` | Choose a cover image |
| `ShopLiveVideoUploadPreview` | Preview a video |

```swift
ShopLiveMediaPicker.shared
    .setDelegate(self)
    .build(type: .video) { picker in
        self.present(picker, animated: true)
    }
```

## Troubleshooting

| Symptom | What to do |
|---|---|
| The app stops at launch with `Library not loaded: @rpath/FFmpeg-Kit.framework` | Set `FFmpeg-Kit` to **Embed & Sign** |
| Build error `No such module 'ShopliveSDKCommon'` or `'ffmpegkit'` | Add the `common-ios` and `ffmpeg-kit-spm` packages to your app target |
| The app stops when the picker or the camera opens | Add the three `Info.plist` keys in [Permissions](#permissions) |
| The delegate is not called | Keep a strong reference to your delegate object |

## Support

Contact your Shoplive representative. Include the SDK version (`ShopLiveShortformEditor.sdkVersion`), the iOS version and the error you received.
