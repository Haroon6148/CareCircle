# 📱 CareCircle — AI-Driven Digital Wellbeing & Parental Monitoring System

An Android dual-application ecosystem (**Child App** and **Parent App**) built in **Kotlin** that combines on-device computer vision, real-time behavioral analytics, and WebRTC live screen streaming to promote healthy screen habits and protect ocular health.

---

## 📌 Project Overview

Prolonged smartphone and tablet exposure among children often leads to Computer Vision Syndrome (CVS), digital eye strain, and unhealthy viewing posture. **CareCircle** goes beyond conventional app-blocking tools by continuously monitoring real-time physiological and behavioral indicators on the child's device while giving parents a responsive supervision dashboard:

1. **Real-Time Ocular & Viewing Distance Monitoring (`FaceDistanceService.kt`):** Uses **Google ML Kit** and **CameraX** on the Child App to track face-to-screen distance (alerting when closer than 25 cm) and monitor eye-blink frequency to detect early visual fatigue (`BlinkEyeWarning`, `CloseScreenWarning`).
2. **Low-Latency Live Screen Supervision (`WebRTCStreamingService.kt`):** Implements peer-to-peer **WebRTC** with custom Firebase signaling (`FirebaseSignalingClient.kt`) and dynamic ICE servers (`IceServerApi`) so parents can view the child's screen in real time (`LiveScreenFragment.kt`).
3. **Screen-Time Analytics & Remote Controls:** Tracks app usage (`AppUsageMonitorService.kt`), detects uninstall attempts (`UninstallDetectService.kt`), and allows parents to remotely lock the device (`ManualLockService.kt`, `LockScreenActivity.kt`) or restrict specific apps (`RestrictedAppActivity.kt`).
4. **Cloud Synchronization & Instant Alerts:** Powered by **Firebase Authentication, Cloud Firestore, and Firebase Cloud Messaging (FCM)** for real-time data syncing and push alerts.

---

## 📱 App Screenshots

| Parent Login | Family Dashboard |
| :---: | :---: |
| <img src="screenshots/parent_login.png" width="250"/> | <img src="screenshots/family_dashboard.png" width="250"/> |

| Real-Time Alerts | Live Screen Supervision (WebRTC) |
| :---: | :---: |
| <img src="screenshots/alerts_list.png" width="250"/> | <img src="screenshots/live_screen_monitoring.png" width="250"/> |

| Child Monitoring Dashboard | Visual Fatigue / Distance Alert |
| :---: | :---: |
| <img src="screenshots/child_dashboard.png" width="250"/> | <img src="screenshots/eye_warning_alert.png" width="250"/> |

---

## 📂 Repository Structure

```text
CareCircle/
├── CareCircleChildApp/       # Background computer vision, blink/distance tracking & usage monitoring app
├── CareCircleParentApp/      # Supervisory dashboard, live screen viewer & remote control app
├── screenshots/              # UI screenshots of Parent & Child apps
└── README.md
```

---

## 🛠 Tech Stack

* **Language:** Kotlin, XML (Material Design)
* **Computer Vision & Camera:** Google ML Kit (Face Detection), Android CameraX
* **Real-Time Streaming:** WebRTC, Retrofit (Dynamic ICE Server API)
* **Backend & Cloud:** Firebase Authentication, Cloud Firestore, Firebase Cloud Messaging (FCM)
* **Build System:** Gradle (Kotlin DSL — `build.gradle.kts`)

---

## 🚀 Setup & Installation

> **Note:** For security and privacy, `google-services.json` (Firebase credentials) and `local.properties` are excluded from this repository.

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Configure Firebase:**
   * Create a project in the [Firebase Console](https://google.com).
   * Register two Android apps matching the package names (`com.example.carecirclechildapp` and `com.example.carecircleparentapp`).
   * Enable **Firebase Authentication**, **Cloud Firestore**, and **Firebase Cloud Messaging (FCM)**.
   * Download each app's `google-services.json` and place it inside `CareCircleChildApp/app/` and `CareCircleParentApp/app/` respectively.
3. **Build & Run:**
   * Open `CareCircleChildApp` and `CareCircleParentApp` separately in **Android Studio**.
   * Sync Gradle and run on Android devices (Android 10.0 / API 29+ recommended).

---

## 👤 Authors & Supervision

* **Haroon Shoaib** — BS Computer Science, COMSATS University Islamabad, Attock Campus (2022–2026)  
  [GitHub](https://github.com) | [LinkedIn](https://linkedin.com)
* **Muhammad Faizan** — Co-Developer (B.S. Final Year Project Partner, COMSATS University Islamabad)
* **Supervisor:** Ms. Faiza Khan, Lecturer, Department of Computer Science, COMSATS University Islamabad, Attock Campus
