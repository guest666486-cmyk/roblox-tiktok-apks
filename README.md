# Các APK đã tạo (tạo mới, file gốc trong `downloads/` không được đổi)

| Nhiệm vụ | File đã tạo | File gốc |
|---|---|---|
| Task 1: Roblox VR Mod (nâng Roblox lên 2.750.2046) | [RobloxVR-2.750.2046-JOAOLIMZ-BY-SAMRAT.apk](/data/data/ai.antigem/files/home/projects/RobloxVR-2.750.2046-JOAOLIMZ-BY-SAMRAT.apk) | [ROBLOXVR-JOAOLIMZ-BYSAMRAT.apk](/data/user/0/ai.antigem/files/home/storage/downloads/ROBLOXVR-JOAOLIMZ-BYSAMRAT.apk) |
| Task 2: TikTok Lite cho Android TV + chuột điều khiển bằng D-pad | [TikTokLite-TV-Mouse-48.2.2.apk](/data/data/ai.antigem/files/home/projects/TikTokLite-TV-Mouse-48.2.2.apk) | [TikTok+Lite+-+Faster+TikTok_48.2.2_APKPure.apk](/data/user/0/ai.antigem/files/home/storage/downloads/TikTok+Lite+-+Faster+TikTok_48.2.2_APKPure.apk) |

## 1) Roblox VR Mod (đã xong)

- Version mới: **[2.750.2046](/data/data/ai.antigem/files/home/projects/RobloxVR-2.750.2046-JOAOLIMZ-BY-SAMRAT.apk)** (versionCode `25104`), package **[`com.samrat.roblox.vr`](/data/data/ai.antigem/files/home/projects/RobloxVR-2.750.2046-JOAOLIMZ-BY-SAMRAT.apk)**, label `Roblox VR`.
- Giữ nguyên targetSdk 29, minSdk 26 (đúng bản mod gốc).
- Đã port đầy đủ: class/dependency của `com.phonexr.roblox`, toàn bộ hook smali/Java, `libphonexrvr.so`, các lib/assets bổ sung, các binary patch của `libroblox.so`.
- Không đổi sang WebView; tất cả tính năng + tính năng VR giữ nguyên.
- Kiểm chứng: `apksigner verify` (v1/v2/v3) OK; `zipalign -c -p 4` OK; badging đúng package/versionCode/versionName/targetSdk/label.

## 2) TikTok Lite cho Android TV + chuột D-pad (đã xong)

- Package giữ nguyên `com.zhiliaoapp.musically.go`, version `48.2.2`.
- Không rebuild resources bằng aapt2; giữ nguyên `resources.arsc` và cả 13 resource package động (chỉ thay `AndroidManifest.xml` (patch binary AXML), `classes.dex`, `classes2.dex` và 1 file drawable banner không bị dùng).
- Manifest patch:
  - thêm `uses-feature` cho `android.software.leanback`, `android.hardware.touchscreen`, `android.hardware.faketouch` (required=false);
  - thêm category `android.intent.category.LEANBACK_LAUNCHER` cho `MainActivity`;
  - `android:banner` (320x180) trên `<application>`;
  - `MainActivity` và `FeedDetailActivity` đổi `screenOrientation` sang `sensorLandscape` (giá trị 6).
- D-pad trên TV:
  - D-pad trái/phải/trên/dưới → di chuyển con trỏ (con trỏ là View hình tròn viền trắng trên DecorView).
  - OK / Enter / DPAD_CENTER / Numpad Enter / Nút A → bấm tại vị trí con trỏ (injected touch down/up/cancel qua `decor.dispatchTouchEvent`).
  - Back → vẫn là Back gốc.
  - Giữ lại toàn bộ tính năng gốc (không đổi WebView).

## Lưu ý

- File gốc không được sửa; chỉ tạo APK mới.
- Cả hai APK được ký bằng keystore chung (`CN=Roblox VR Mod`). Nếu máy đang cài bản cũ có chữ ký khác, hãy gỡ bản cũ (backup dữ liệu) rồi cài file mới.
- Không test trên thiết bị thật, chỉ validate bằng `apksigner verify`, `zipalign -c -p 4`, `aapt dump badging` / `aapt2 dump badging`.

- Link trực tiếp (GitHub công khai):
  - [Repo: roblox-tiktok-apks](https://github.com/guest666486-cmyk/roblox-tiktok-apks)
  - [Release v1.0](https://github.com/guest666486-cmyk/roblox-tiktok-apks/releases/tag/v1.0)
  - [RobloxVR-2.750.2046-JOAOLIMZ-BY-SAMRAT.apk (download)](https://github.com/guest666486-cmyk/roblox-tiktok-apks/releases/download/v1.0/RobloxVR-2.750.2046-JOAOLIMZ-BY-SAMRAT.apk)
  - [TikTokLite-TV-Mouse-48.2.2.apk (download)](https://github.com/guest666486-cmyk/roblox-tiktok-apks/releases/download/v1.0/TikTokLite-TV-Mouse-48.2.2.apk)
- Link trên máy này:
  - [APK Roblox VR](/data/data/ai.antigem/files/home/projects/RobloxVR-2.750.2046-JOAOLIMZ-BY-SAMRAT.apk)
  - [APK TikTok TV Mouse](/data/data/ai.antigem/files/home/projects/TikTokLite-TV-Mouse-48.2.2.apk)
  - [File gốc Roblox](/data/user/0/ai.antigem/files/home/storage/downloads/ROBLOXVR-JOAOLIMZ-BYSAMRAT.apk)
  - [File gốc TikTok](/data/user/0/ai.antigem/files/home/storage/downloads/TikTok+Lite+-+Faster+TikTok_48.2.2_APKPure.apk)
