# Simple Women Safety App

---

## 1. Project Introduction

### Project Title

**Simple Women Safety App**

### Problem Statement

Women often face unsafe situations while traveling alone, working late hours, or being in unfamiliar environments. In emergency situations, it becomes difficult to quickly contact trusted people, share live location, or access nearby help services.

### Solution Overview

The **Simple Women Safety App** is a **native Android application** designed to act as a personal safety companion for women. The app provides essential emergency features such as SOS alerts, live location sharing, fake calls, nearby help centers, and an in-app chatbot — all accessible from a single dashboard.

### Hackathon Context

This project was developed during a **Hackathon** with the objective to:

* Learn **Android application development** using Android Studio
* Build a **real-world problem-solving mobile app**
* Implement core Android features like **SMS, Location, Call, Maps, and Permissions**

The primary focus was functionality, learning, and real-world usability.

---

## 2. Project Description

The Simple Women Safety App helps users respond quickly during emergency situations. With minimal interaction, users can alert emergency contacts, share their real-time location, access nearby help centers, or use safety tools to escape uncomfortable situations.

---

## 3. Key Features

### SOS / Bulk Message Alert

* Sends emergency SMS to multiple saved contacts
* Automatically attaches Google Maps live location link

### Live Location & Maps

* Displays the user’s current location
* Shows nearby help centers
* Calculates distance between user and help centers

### Fake Call Feature

* Simulates a realistic incoming call
* Plays ringtone with call timer
* Helps users escape unsafe or uncomfortable situations

### ChatBot Assistance

* Simple rule-based chatbot
* Guides users on how to use different app features

### Dashboard

* Centralized screen to access all safety features easily

---

## 4. Technology Stack

| Component       | Technology Used                |
| --------------- | ------------------------------ |
| Platform        | Android                        |
| Language        | Java                           |
| IDE             | Android Studio                 |
| Backend         | Firebase Realtime Database     |
| APIs            | Google Maps, Location Services |
| Device Features | SMS, Call, Internet            |

---

## 5. Android Studio & Project Setup

### Android Studio

Android Studio is the official IDE for Android development. It provides tools for UI design, coding, debugging, emulation, and APK generation.

### Project Creation Steps

* New Project → **Empty Activity**
* Language selected: **Java**
* Build system: **Gradle (Groovy DSL)**

**Why Groovy?**

* Default and stable Gradle DSL
* Better documentation and community support
* Compatible with most Android libraries

### SDK Configuration

* **minSdkVersion: 23**

  * Supports most Android devices
  * Required for runtime permission handling
* **targetSdkVersion:** Latest

  * Ensures compatibility with recent Android versions

---

## 6. Emulator & Testing

### Emulation ::

An Android Emulator simulates a real Android device on a computer, allowing developers to test applications without physical devices.

### Emulator Setup

* AVD Manager → Create Virtual Device
* Select device model and Android version
* Run application directly from Android Studio

The app was tested using both emulator and physical devices.

---

## 7. Project Structure (Android Studio)

The project follows the standard Android structure. Only the **important folders and files** are shown below for clarity.

```
SimpleWomenSafetyApp
└── app
    └── src
        └── main
            ├── java
            │   └── com.example.simplewomensafetyapp
            │       ├── MainActivity.java
            │       ├── DashboardActivity.java
            │       ├── BulkMessageActivity.java
            │       ├── FakeCallActivity.java
            │       ├── MapsActivity.java
            │       ├── HelpCenterDetailActivity.java
            │       ├── ChatBot.java
            │       ├── LoginActivity.java
            │       ├── Registration Activities
            │       └── Helper & Model Classes
            │
            └── res
                ├── layout
                │   ├── activity_main.xml
                │   ├── activity_dashboard.xml
                │   ├── activity_bulk_message.xml
                │   ├── activity_fake_call.xml
                │   ├── activity_maps.xml
                │   ├── chatbot.xml
                │   └── other layout files
                │
                ├── drawable
                ├── mipmap
                └── values
```

---

## 8. AndroidManifest.xml

The `AndroidManifest.xml` file defines essential app configurations.

### Key Responsibilities

* Declares all Activities
* Requests required permissions
* Defines launcher activity
* Registers Google Maps API key

### Permissions Used

* ACCESS_FINE_LOCATION
* ACCESS_COARSE_LOCATION
* SEND_SMS
* CALL_PHONE
* INTERNET
* READ_CONTACTS
* WRITE_CONTACTS

These permissions enable location tracking, emergency messaging, and calling features.

---

## 9. Gradle Configuration

### build.gradle (Module: app)

* Defines SDK versions
* Manages dependencies
* Enables ViewBinding

### Dependencies Used

* Firebase Authentication & Database
* Google Maps & Location Services
* Material UI Components
* Gson for JSON parsing

### gradle.properties

* Improves build performance
* Manages JVM arguments

Gradle automates dependency management and project builds.

---

## 10. Feature Logic Overview

### SOS / Bulk Message

* Requests runtime permissions
* Fetches last known location
* Sends SMS with Google Maps link to emergency contacts

### Fake Call

* Plays ringtone
* Displays incoming call UI
* Starts call timer after answer

### Help Center

* Displays nearby help centers
* Calculates distance using GPS coordinates
* Allows direct call and SMS

### ChatBot

* RecyclerView-based chat interface
* Rule-based responses
* Helps users understand app features

---

## 11. Security & Permissions

* Runtime permission handling
* User consent before accessing sensitive features
* No background tracking without user action

---

## 12. Future Enhancements

* AI-powered chatbot
* Real-time tracking for emergency contacts
* Wearable device integration
* Direct integration with police helplines

---

## 13. Application Screenshots

### Dashboard
![Dashboard](screenshots/dashboard.jpeg)

### SOS / Bulk Message
![SOS](screenshots/sos.jpeg)

### Fake Call Feature
![Fake Call](screenshots/fake_call.jpeg)

### Nearby Help Centers (Map)
![Maps](screenshots/maps.jpeg)

### ChatBot Assistance
![ChatBot](screenshots/chatbot.jpeg)

---

## 14. Conclusion

The Simple Women Safety App demonstrates the practical use of Android development concepts to solve real-world safety problems. This project enhanced understanding of Android Studio, Java, permissions, APIs, and mobile application architecture.

