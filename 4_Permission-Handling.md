# Permission Handling

This tutorial challenges you to build a "Permission Dashboard" app. You will learn how to request, check, and handle various system permissions on both iOS and Android.

**Goal:** Build an app that correctly handles the permission lifecycle for Location, Notifications, and File Storage.

## 1. Project Setup & Dependencies

**Challenge 1: Environment Setup**
1.  **Initialize Project:** Create a new React Native project.
2.  **Install Library:** Install `react-native-permissions`. This is the industry-standard library for handling permissions uniformly.
3.  **Native Configuration:**
    *   **iOS:** Update your `Podfile` to include the permission handlers you need (Location, Notifications, PhotoLibrary/MediaLibrary). Run `pod install`.
    *   **iOS:** Add usage description strings to your `Info.plist` (e.g., `NSLocationWhenInUseUsageDescription`).
    *   **Android:** Add the corresponding `<uses-permission>` tags to your `AndroidManifest.xml`.

## 2. The Permission Dashboard

**Challenge 2: UI Structure**
Create a simple dashboard UI.
*   **Requirement:** Create a list or grid layout.
*   **Requirement:** Display three distinct sections or rows:
    1.  **Location**
    2.  **Notifications**
    3.  **File/Photo Access**
*   **Requirement:** Each section should show the current status (e.g., "Unknown", "Denied", "Granted") and a "Request" button.

## 3. Location Permission

**Challenge 3: Handling Location**
Implement the logic for Location permissions.
*   **Check:** On app mount, check the current status of `PERMISSIONS.IOS.LOCATION_WHEN_IN_USE` and `PERMISSIONS.ANDROID.ACCESS_FINE_LOCATION`.
*   **Request:** When the user clicks "Request", trigger the permission dialog.
*   **Update UI:** Reflect the result (Granted/Denied) in your dashboard immediately.
*   **Edge Case:** If the user selects "Allow Once" (iOS) or "While using the app", ensure your app handles it correctly.

## 4. Notification Permission

**Challenge 4: Handling Notifications**
Implement the logic for Push Notification permissions.
*   **Android 13+:** Remember that Android 13 (API 33) introduced a runtime permission for notifications (`POST_NOTIFICATIONS`). Ensure you handle this specifically.
*   **iOS:** Request authorization for alerts, sounds, and badges.
*   **Requirement:** Update the dashboard status based on the user's response.

## 5. File & Media Permission

**Challenge 5: Handling Storage/Photos**
Implement the logic for accessing files or photos.
*   **Android:**
    *   For Android 13+, request `READ_MEDIA_IMAGES`.
    *   For older Android versions, request `READ_EXTERNAL_STORAGE`.
*   **iOS:** Request `PHOTO_LIBRARY` permission.
*   **Requirement:** Handle the platform differences logic in your code so the user just clicks one "Request" button.

## 6. Advanced Handling

**Challenge 6: The "Blocked" State**
Handle the scenario where a user has permanently denied a permission.
*   **Scenario:** If a user selects "Don't ask again" (Android) or denies it multiple times, the permission status becomes "Blocked".
*   **Requirement:** Detect this state.
*   **Requirement:** Instead of requesting permission (which won't work), change the button to "Open Settings".
*   **Requirement:** Use `openSettings()` from the library to redirect the user to the app's system settings page.

## 7. Final Polish

**Challenge 7: Lifecycle Awareness**
Ensure the UI stays in sync.
*   **Scenario:** A user clicks "Open Settings", changes a permission manually, and then switches back to your app.
*   **Requirement:** Listen to the `AppState` change (background -> active).
*   **Requirement:** Re-check all permission statuses when the app becomes active to ensure the dashboard is accurate.
