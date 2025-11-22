# Geolocation & Map Tutorial

This tutorial challenges you to build an application that tracks the user's location and displays it on an interactive map.

**Goal:** Master location services and map integration by solving the challenges below.

## 1. Project Setup & Dependencies

**Challenge 1: Environment Setup**
1.  **Initialize Project:** Create a new React Native project.
2.  **Install Packages:**
    *   `react-native-geolocation-service` (Recommended for location)
    *   `react-native-maps` (Standard for maps)
3.  **Configuration:**
    *   **iOS:** Run `pod install` in the `ios` directory.
    *   **Android:** Configure your `AndroidManifest.xml` to include location permissions (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`).
    *   **Google Maps API (Android):** Go to the Google Cloud Console, create a project, enable the "Maps SDK for Android", create an API Key, and add it to your `AndroidManifest.xml`.
        *   *Note: Even if you don't have a billing account active, you should know where to place this key (`com.google.android.geo.API_KEY`).*

## 2. Location Services

**Challenge 2: Permission Handling**
Before accessing location, you must ask for permission.
*   **Requirement:** Check if location permission is already granted.
*   **Requirement:** If not, request permission from the user.
    *   *Hint: Use `PermissionsAndroid` for Android and the library's `requestAuthorization` method for iOS.*
*   **Requirement:** Handle the case where the user denies permission (show an alert or fallback UI).

**Challenge 3: Get Current Location**
Retrieve the user's current coordinates one time.
*   **Requirement:** Create a "Get Location" button.
*   **Requirement:** When clicked, fetch the current position (latitude, longitude).
*   **Requirement:** Display the coordinates on the screen.
*   **Requirement:** Handle errors (e.g., location services disabled, timeout).

**Challenge 4: Real-time Tracking**
Continuously track the user's movement.
*   **Requirement:** Use `watchPosition` to listen for location updates.
*   **Requirement:** Update the displayed coordinates in real-time as the simulated location changes (use the Simulator/Emulator features to simulate movement).
*   **Requirement:** Add a "Stop Tracking" button to clear the watch listener (`clearWatch`).

## 3. Map Integration

**Challenge 5: Displaying the Map**
Integrate a map view into your application.
*   **Requirement:** Render a `<MapView>` component that fills the screen.
*   **Requirement:** Set the initial region to a specific location (e.g., your city).
*   **Requirement:** Ensure the map works on both iOS (Apple Maps) and Android (Google Maps).

**Challenge 6: User Location on Map**
Combine the location logic with the map.
*   **Requirement:** Automatically center the map on the user's current location when the app starts.
*   **Requirement:** Show the system's default "blue dot" user location indicator (`showsUserLocation` prop).
*   **Requirement:** Add a button to "Re-center" the map on the user if they pan away.

## 4. Advanced Map Features

**Challenge 7: Custom Markers**
Place markers on the map to represent points of interest.
*   **Requirement:** Create an array of coordinate objects (e.g., favorite places).
*   **Requirement:** Render a `<Marker>` for each coordinate.
*   **Requirement:** Customize the marker color or use a custom image icon.
*   **Requirement:** Show a "Callout" (tooltip) with the place name when a marker is tapped.

**Challenge 8: Map Interaction**
Interact with the map events.
*   **Requirement:** Detect a "Long Press" on the map.
*   **Requirement:** When the user long-presses a spot, drop a new pin (Marker) at that exact coordinate.
*   **Requirement:** Animate the camera to the new marker's position.

