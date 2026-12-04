<div align="center">

# EL evento

**An Android event discovery, creation, and crew-coordination app built with Java and Firebase.**

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Language](https://img.shields.io/badge/Language-Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com)
[![Min SDK](https://img.shields.io/badge/Min%20SDK-21%20(Lollipop)-blue?style=for-the-badge)](https://developer.android.com/about/versions/lollipop)
[![Target SDK](https://img.shields.io/badge/Target%20SDK-29%20(Android%2010)-blue?style=for-the-badge)](https://developer.android.com/about/versions/10)
[![Firebase](https://img.shields.io/badge/Backend-Firebase%20Auth%20%26%20RTDB-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [App Flow & Architecture](#app-flow--architecture)
- [Firebase Data Model](#firebase-data-model)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started & Commands](#getting-started--commands)
- [Roadmap](#roadmap)

---

## Overview

Organizing an event from scratch—whether a campus competition, workshop, or community meetup—often involves fragmented communication when looking for reliable teammates, volunteers, and sponsors.

**EL evento** is a native Android application designed to centralize event workflows in one place:
- **Organizers & Students** can register with their academic institution and contact details, create events, and publish event metadata in real time.
- **Participants & Sponsors** have dedicated entry points in the UI to discover events to join or fund, streamlining collaboration between event organizers, crew members, and backers.

---

## Features

### Implemented
- **Branded Splash Screen (`firstscreen`)**: Displays the launch screen on startup before routing users to authentication.
- **Firebase Email & Password Authentication (`login_Activity`)**:
  - Client-side email format validation (`Patterns.EMAIL_ADDRESS`) and minimum password length enforcement.
  - Sign-in powered by `FirebaseAuth.signInWithEmailAndPassword` and session sign-out via an options menu (`menu_logout_layout.xml`).
- **Role-Based Onboarding Choice (`signupchoice`, `signup_studentinfopage`)**:
  - Entry screen offering **Student** and **Sponsor** registration paths.
  - Student signup form capturing **Name**, **Institution**, **Phone Number**, **Email**, and **Password** (with confirmation matching), creating accounts in Firebase Auth and persisting profile records to Firebase Realtime Database.
- **Event Participation Hub (`event_participation_choice_activity`)**:
  - Central dashboard featuring **Create an Event**, **Join an Event**, **Fund an Event**, and **Skip** actions, plus an action bar **Logout** menu.
- **Event Creation (`Eventdetails_Activity`, `Eventdetails`)**:
  - Form validation for **Event Name**, **Event Date**, and **Location**.
  - Publishes events to Firebase Realtime Database under unique push keys (`event/<postuid>`) tagged with the creator's Firebase `uid`.
- **Profile Viewing & Editing (`studentprofile_activity`, `update_profile_activity`)**:
  - Real-time profile binding via Firebase `ValueEventListener` to display Name, Email, Institution, and Phone Number.
  - Profile update flow allowing users to edit Name, Institution, and Phone Number in Firebase Realtime Database.
- **Multi-Density Custom UI**: ConstraintLayout-based screens backed by custom drawable assets across `ldpi`, `mdpi`, `hdpi`, `xhdpi`, `xxhdpi`, and `xxxhdpi` densities.

### Scaffolded / Work in Progress
- **Profile Photo Upload (`upload_photo_activity`)**: Onboarding screen with **Upload Photo** and **Skip** buttons (image picker & cloud storage upload pending).
- **Sponsor Registration Flow (`signupchoice`)**: Sponsor role button currently routes to the standard signup flow pending sponsor-specific fields.
- **Join & Fund Event Workflows (`event_participation_choice_activity`)**: UI controls are laid out and ready to be wired to event discovery feeds and sponsorship flows.

---

## App Flow & Architecture

```mermaid
flowchart TD
    A["firstscreen (Splash - 1.2s)"] --> B["login_Activity"]
    B -->|Sign In Success| C["event_participation_choice_activity"]
    B -->|New User / Sign Up| D["signupchoice"]
    D -->|Student / Sponsor| E["signup_studentinfopage"]
    E -->|Registration Success| F["upload_photo_activity"]
    F -->|Skip / Continue| C
    C -->|Create an Event| G["Eventdetails_Activity"]
    C -->|Menu: Logout| B
    H["studentprofile_activity"] -->|Update Button| I["update_profile_activity"]
    I -->|Save| H
    H -->|Menu: Logout| B
```

### Activities & Models Reference

| Component | Layout / Type | Responsibility |
| :--- | :--- | :--- |
| `firstscreen` | `activity_firstscreen.xml` | Launcher activity displaying splash background before navigating to login |
| `login_Activity` | `activity_login_.xml` | Email/password validation and Firebase sign-in |
| `signupchoice` | `activity_signupchoice.xml` | Role selection between Student and Sponsor accounts |
| `signup_studentinfopage` | `activity_signup_studentinfopage.xml` | Student account creation in Firebase Auth and profile write to RTDB |
| `upload_photo_activity` | `activity_upload_photo_activity.xml` | Optional profile photo onboarding step with Skip navigation |
| `event_participation_choice_activity` | `activity_event_participation_choice_activity.xml` | Main hub for Create, Join, and Fund Event actions + Logout menu |
| `Eventdetails_Activity` | `activity_eventdetails_.xml` | Event creation form pushing `Eventdetails` records to RTDB |
| `studentprofile_activity` | `activity_studentprofile_activity.xml` | Displays user profile data from Firebase RTDB + Logout menu |
| `update_profile_activity` | `activity_update_profile_activity.xml` | Edits user Name, Institution, and Phone Number in Firebase RTDB |
| `student_userprofile` | Java POJO Model | Models user profile fields for Firebase serialization |
| `Eventdetails` | Java POJO Model | Models event metadata (`eventname`, `eventdate`, `eventlocation`, `uid`) |

---

## Firebase Data Model

EL evento uses **Firebase Realtime Database** with two primary nodes:

```json
{
  "user": {
    "<firebase_uid>": {
      "username": "Jane Doe",
      "useremail": "jane@university.edu",
      "userphoneno": "+1234567890",
      "userinstitution": "State University",
      "userpassword": "...",
      "userconfirmpassword": "..."
    }
  },
  "event": {
    "<generated_push_key>": {
      "eventname": "Tech Fest Hackathon",
      "eventdate": "2026-05-15",
      "eventlocation": "Main Auditorium",
      "uid": "<creator_firebase_uid>"
    }
  }
}
```

---

## Tech Stack

| Category | Technology / Version |
| :--- | :--- |
| **Language** | Java |
| **Android SDK** | `minSdkVersion 21` / `compileSdkVersion 29` / `targetSdkVersion 29` |
| **Build System** | Gradle `5.4.1`, Android Gradle Plugin `3.5.3`, Build Tools `29.0.2` |
| **UI & Compatibility** | `androidx.appcompat:appcompat:1.1.0`, `androidx.constraintlayout:constraintlayout:1.1.3` |
| **Authentication** | `com.google.firebase:firebase-auth:19.2.0` |
| **Cloud Database** | `com.google.firebase:firebase-database:19.2.0` |
| **Google Services** | `com.google.gms:google-services:4.3.3` |
| **Testing** | JUnit `4.12`, AndroidX Test Ext JUnit `1.1.1`, Espresso Core `3.2.0` |

---

## Project Structure

```text
EL-evento/
├── app/
│   ├── build.gradle                          # Module dependencies, SDK & Firebase config
│   ├── google-services.json                  # Firebase project configuration
│   ├── proguard-rules.pro
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml           # Activity declarations & launcher config
│       │   ├── java/com/example/copyproject/
│       │   │   ├── Eventdetails.java
│       │   │   ├── Eventdetails_Activity.java
│       │   │   ├── MainActivity.java
│       │   │   ├── event_participation_choice_activity.java
│       │   │   ├── firstscreen.java
│       │   │   ├── login_Activity.java
│       │   │   ├── signup_studentinfopage.java
│       │   │   ├── signupchoice.java
│       │   │   ├── student_userprofile.java
│       │   │   ├── studentprofile_activity.java
│       │   │   ├── update_profile_activity.java
│       │   │   └── upload_photo_activity.java
│       │   └── res/
│       │       ├── drawable*/                # Multi-density UI assets (ldpi to xxxhdpi)
│       │       ├── layout/                   # 10 ConstraintLayout XML screens
│       │       ├── menu/                     # Logout options menu (menu_logout_layout.xml)
│       │       ├── mipmap*/                  # Launcher icons
│       │       └── values/                   # colors.xml, strings.xml, styles.xml
│       ├── test/                             # Local JUnit unit tests
│       └── androidTest/                      # Espresso instrumented UI tests
├── gradle/wrapper/                           # Gradle 5.4.1 wrapper
├── build.gradle                              # Top-level Gradle build configuration
├── gradle.properties                         # JVM args & AndroidX/Jetifier flags
├── settings.gradle
├── gradlew
└── gradlew.bat
```

---

## Getting Started & Commands

### Prerequisites
- **Java Development Kit (JDK)**: JDK 8 recommended for AGP `3.5.3` / Gradle `5.4.1`.
- **Android SDK**: Android SDK Platform `29` and Build Tools `29.0.2` (via Android Studio or `sdkmanager`).
- **Firebase Project**:
  1. Enable **Email/Password** sign-in in **Firebase Console → Authentication → Sign-in method**.
  2. Enable **Firebase Realtime Database** and configure appropriate security rules.
  3. *(Optional)* Replace `app/google-services.json` with your own Firebase project's config file if deploying to a separate Firebase instance.

### 1. Clone the Repository

```bash
git clone https://github.com/HaaaSiiiib/EL-evento.git
cd EL-evento
```

### 2. Configure Permissions & Verify Android SDK

```bash
# Make the Gradle wrapper executable (Linux/macOS)
chmod +x gradlew

# Verify connected devices or running emulators
adb devices
```

### 3. Build the Application

```bash
# Clean and assemble a debug APK
./gradlew clean assembleDebug

# Assemble a release APK
./gradlew assembleRelease
```

> **Windows (CMD / PowerShell):** Replace `./gradlew` with `gradlew.bat` (e.g., `gradlew.bat assembleDebug`).

The generated debug APK will be located at:
```text
app/build/outputs/apk/debug/app-debug.apk
```

### 4. Install & Launch on Device/Emulator

```bash
# Build and install directly onto a connected device/emulator
./gradlew installDebug

# Or install the built APK manually via ADB
adb install -r app/build/outputs/apk/debug/app-debug.apk

# Launch the app from the terminal
adb shell am start -n com.example.copyproject/.firstscreen
```

### 5. Run Tests & Lint Checks

```bash
# Run local JUnit unit tests
./gradlew test

# Run instrumented Espresso tests (requires a running emulator or connected device)
./gradlew connectedAndroidTest

# Run Android Lint static analysis
./gradlew lint
```

### 6. Inspect Logs During Debugging

```bash
# Stream application logs via ADB Logcat
adb logcat -s AndroidRuntime:E FirebaseAuth:D
```

---

## Roadmap

- [ ] **Event Discovery & Joining**: Implement a `RecyclerView`-backed feed in the **Join an Event** flow to browse, search, and register for upcoming events.
- [ ] **Sponsor & Funding Flow**: Complete dedicated Sponsor registration and connect **Fund an Event** to sponsorship matching and organizer contact workflows.
- [ ] **Profile Photo Uploads**: Integrate Android image selection and **Firebase Storage** in `upload_photo_activity`.
- [ ] **Profile Path & Security Hardening**:
  - Align `studentprofile_activity` and `update_profile_activity` database references with the `user/<uid>` node used during registration, and add a no-arg constructor to `student_userprofile` for reliable Firebase deserialization.
  - Remove plaintext password fields from the `student_userprofile` Realtime Database schema (relying solely on Firebase Auth for credentials).
- [ ] **Navigation & Branding Polish**: Wire profile navigation from the main hub, update `app_name` in `strings.xml` to `EL evento`, and migrate the package namespace from `com.example.copyproject` to a dedicated production ID.
