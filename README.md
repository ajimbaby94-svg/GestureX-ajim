# GestureX

**GestureX** is a native Kotlin and Jetpack Compose Android application for real-time camera hand gesture recognition and in-app touch gesture automation. Using **CameraX**, **MediaPipe Tasks Vision (`gesture_recognizer.task`)**, **Android AccessibilityService**, **AudioManager**, and **CameraManager**, GestureX maps real hand poses and wrist swipes to real Android OS actions without mock detections or simulated controls.

---

## Features

- **Cockpit (Live Camera Telemetry):** Real-time CameraX preview with a synchronized 21-point MediaPipe hand skeleton overlay, FPS and inference latency HUD, hold-stability progress ring, Front/Rear lens toggle, Torch toggle, and Foreground Service toggle.
- **Guide & Practice (Sandbox Mode):** Animated vector wireframe guides for every camera and touch gesture paired with a live detection sandbox that tracks verified passes and best confidence in Room without firing OS actions.
- **In-App Touch Pad:** Multi-touch `pointerInput` canvas recognizing Swipe Left/Right/Up/Down, Double Tap, Long Press, Two-Finger Pinch In/Out, and Circular Sweep.
- **Customizable Mappings & Calibration:** Persistent per-gesture bindings in Room (system navigation, `GLOBAL_ACTION_TAKE_SCREENSHOT`, Lock Screen, Media Play/Pause/Next/Prev, Volume Up/Down/Mute, Rear Flashlight, or launching installed apps) plus DataStore calibration sliders (Confidence Threshold, Hold Duration, Cooldown, Haptics, Low-Battery Engine Guard).
- **Background Camera Foreground Service:** Genuine `LifecycleService` (`foregroundServiceType="camera"`) with throttled notification updates, a working **Stop Engine** notification action, `SCREEN_OFF` suspension, and low-battery auto-pause.
- **Diagnostics & OS Restrictions Matrix:** Real-time readouts for Camera, Notifications, Accessibility Service, Battery optimization exemption, Battery temperature/voltage, Execution Audit Log, and physical device checklist.

---

## Technology Stack

- **Language & UI:** Kotlin, Jetpack Compose Material 3, Navigation Compose (`kotlinx.serialization`)
- **Camera & Computer Vision:** AndroidX CameraX `1.5.0` (`camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-view`), MediaPipe Tasks Vision `1.2.3` (`assets/gesture_recognizer.task`)
- **Persistence:** Room (`2.7.0` with KSP), Jetpack DataStore Preferences (`1.1.7`)
- **System APIs:** Android `AccessibilityService` (`GLOBAL_ACTION_*`), `ForegroundService` (`FOREGROUND_SERVICE_TYPE_CAMERA`), `AudioManager`, `CameraManager.setTorchMode`, `BatteryManager`
- **Build & Testing:** AGP `9.1.1`, Gradle `9.3.1`, JDK `21` (Java 11 bytecode target), JUnit 4, Robolectric `4.16.1`, GitHub Actions CI

---

## Installation Instructions

1. **Build or Download the Debug APK** (see Build Instructions below, or download the `gesturex-debug-apk` artifact from GitHub Actions).
2. **Install on Android (minSdk 24 / Android 7.0+):**
   ```bash
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   ```
3. **Grant Permissions In-App:**
   - Open **Cockpit** and grant **Camera** (`CAMERA`) and **Notifications** (`POST_NOTIFICATIONS` on Android 13+).
4. **Enable Accessibility Service (for System Actions & Screenshots):**
   - Tap the **Accessibility** pill in Cockpit to open Android Accessibility Settings and enable **GestureX Control Service**.
   - On Android 13–15 sideloaded/debug APKs (including Samsung One UI), first open **Settings → Apps → GestureX → ⋮ (top right) → Allow restricted settings** if the Accessibility toggle is grayed out.

---

## Build Instructions

### Prerequisites
- JDK 21 (Temurin or equivalent)
- Android SDK (`compileSdk` 36.1, `targetSdk` 36, `minSdk` 24)
- Debug keystore at project root (`debug.keystore` is excluded from Git; generate one locally after cloning if missing):
  ```bash
  keytool -genkeypair -v -keystore debug.keystore \
    -storepass android -alias androiddebugkey -keypass android \
    -keyalg RSA -keysize 2048 -validity 10000 \
    -dname "CN=Android Debug,O=Android,C=US"
  ```

### Build & Run Tests Locally
```bash
chmod +x gradlew
./gradlew testDebugUnitTest assembleDebug
```
The compiled debug APK is written to:
```text
app/build/outputs/apk/debug/app-debug.apk
```

### GitHub Actions CI Build
`.github/workflows/build-debug-apk.yml` automatically runs unit/Robolectric tests and builds a debug APK on pushes/PRs to `main`/`master` or via manual `workflow_dispatch`, uploading `gesturex-debug-apk` as a workflow artifact without publishing a release.

---

## Permissions Guide

| Permission / Service | Requirement | Purpose |
| :--- | :--- | :--- |
| `CAMERA` | Runtime | Captures live CameraX frames for on-device MediaPipe hand tracking and `camera` Foreground Service. |
| `POST_NOTIFICATIONS` | Runtime (Android 13+) | Displays the persistent Foreground Service status notification and **Stop Engine** action. |
| `FOREGROUND_SERVICE` & `FOREGROUND_SERVICE_CAMERA` | Install-time | Allows user-initiated background camera hand tracking while outside GestureX. |
| `VIBRATE` | Install-time | Optional brief haptic feedback when a gesture action executes. |
| `GestureAccessibilityService` | Manual OS toggle | Executes system navigation (Back, Home, Recents, Notifications, Quick Settings), `GLOBAL_ACTION_TAKE_SCREENSHOT` (API 28+), `GLOBAL_ACTION_LOCK_SCREEN` (API 28+), and background Activity launches. |

---

## Samsung Galaxy S25 Ultra Testing Checklist

> **Important:** Physical Samsung Galaxy S25 Ultra hardware testing has **not** yet been executed in this repository's build environment. Run the checklist below on a physical device to verify on-device behavior.

1. **Restricted Settings (One UI / Android 15):** Open **Settings → Apps → GestureX → ⋮ → Allow restricted settings** before enabling **GestureX Control Service** in Accessibility.
2. **Unrestricted Battery:** Open **Settings → Apps → GestureX → Battery** and select **Unrestricted** (also verify GestureX is excluded from **Device Care → Battery → Background usage limits → Sleeping / Deep sleeping apps**).
3. **Front & Rear Camera Selection:** Verify Cockpit initializes Front Lens cleanly, switches to Rear Lens without inverted mirroring, and recovers cleanly.
4. **Portrait, Landscape & Skeleton Alignment:** Rotate between portrait and landscape (`90°` / `270°`) in both Cockpit and Practice; verify the 21-point skeleton aligns directly with your fingers inside the `FIT_CENTER` preview.
5. **Hand Gestures & Confidence Slider:** Test Closed Fist (Screenshot), Open Palm, Victory, Thumb Up/Down, and Wrist Swipes (Left/Right/Up/Down); adjust **Confidence Threshold** in **Mappings → Calibration** and verify sensitivity changes.
6. **Flashlight & Media/Navigation Actions:** Test **Torch** on Front Lens (should toggle) vs. Rear Lens (expect `CAMERA_IN_USE`), plus Volume, Play/Pause, Back, Home, and Recents.
7. **Background Foreground Service & Screen-Off:** Enable **Background Camera Engine**, verify ~1 Hz notification updates, press Home to test system-wide hand gestures, stop via the notification's **Stop Engine** button, and test screen Lock/Unlock (`PAUSED_SCREEN_OFF` recovery).
8. **Persistence:** Force-close and reopen GestureX; verify custom mappings, logs, practice counts, and calibration sliders persist.

---

## Known Android Hardware Limitations

- **Screen-Off Camera Lock:** Android blocks camera sensor access while the display is off. GestureX suspends CameraX cleanly on `ACTION_SCREEN_OFF` and resumes on unlock.
- **Rear Camera + Rear Torch Lock:** On most devices (including Samsung Galaxy S25 Ultra), holding an active rear CameraX session locks the rear LED flash (`CameraAccessException.CAMERA_IN_USE`). Use the Front Lens for concurrent tracking + flashlight control.
- **Touch Pad Scope:** In-app Touch Pad gestures rely on Compose `pointerInput` (no `SYSTEM_ALERT_WINDOW` screen overlay) and operate inside GestureX only; system-wide control uses Camera + Accessibility.
- **Background FGS Survival:** Android 14/15 prohibits `camera` Foreground Services from restarting from background after OS termination (`START_NOT_STICKY`), and One UI battery savers may throttle background tracking unless set to **Unrestricted**.

---

## Automated Test Results *(JVM & Robolectric Only)*

Executed via `testDebugUnitTest` (no physical Samsung Galaxy S25 Ultra hardware attached in this build environment):

- **Total:** **18 / 18 passed**, **0 failed**, **0 skipped**
  - `ExampleUnitTest`: 1 passed
  - `GestureAnalyzersTest`: 7 passed (wrist swipe recognition, motion-blur frame recovery, jitter rejection, MediaPipe label mapping, `FIT_CENTER` portrait/landscape transforms, stability filter thresholds/cooldowns, touch gesture classification)
  - `ExampleRobolectricTest`: 1 passed
  - `GestureRepositoryRobolectricTest`: 2 passed (Room seeding, custom app mappings, audit logs, practice stats)
  - `DeviceActionExecutorRobolectricTest`: 3 passed (Accessibility `Unavailable` states, real `AudioManager` volume adjustment, API 26 vs API 28+ screenshot guard)
  - `CameraAndServiceRobolectricTest`: 4 passed (`PermissionInspector` states, `CameraGestureCoordinator` permission/low-battery guards, `GestureEngineService` lifecycle, `NotificationRateGate` throttling & deduplication)
