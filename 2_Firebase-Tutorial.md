# Firebase Tutorial

This tutorial challenges you to build a comprehensive app using Firebase. You will implement Authentication, Firestore CRUD (for tasks), Storage (for images), and Real-time Chat.

**Goal:** Build a fully functional app by researching the official Firebase documentation and implementing the features below.

## 1. Project Setup & Initialization

**Challenge 1: Environment Setup**
1.  **Initialize Project:** Create a new React Native project.
2.  **Firebase Console:** Create a new project in the [Firebase Console](https://console.firebase.google.com/).
3.  **Add Apps:** Add an Android and iOS app to your Firebase project.
4.  **Configuration Files:**
    *   **Android:** Download `google-services.json` and place it in `android/app/`.
    *   **iOS:** Download `GoogleService-Info.plist` and place it in the `ios/` folder (ensure it's added to the Xcode project).
5.  **Install Packages:** Install the following required packages:
    *   `@react-native-firebase/app` (Core)
    *   `@react-native-firebase/auth` (Authentication)
    *   `@react-native-firebase/firestore` (Database)
    *   `@react-native-firebase/storage` (File Storage)
6.  **Native Configuration:** Follow the official documentation to configure `android/build.gradle`, `android/app/build.gradle`, and `ios/AppDelegate.mm` to initialize Firebase.
7.  **Verify:** Ensure your app builds and runs successfully.

## 2. Authentication

**Challenge 2: Email & Password Authentication**
Implement a full authentication flow using Email and Password.
*   **Requirement:** Create a "Sign Up" screen with Email and Password inputs.
*   **Requirement:** Create a "Sign In" screen for existing users.
*   **Requirement:** Implement `createUserWithEmailAndPassword` for registration.
*   **Requirement:** Implement `signInWithEmailAndPassword` for logging in.
*   **Requirement:** Handle authentication errors (e.g., "email already in use", "wrong password") and display user-friendly alerts.
*   **Requirement:** Add a "Sign Out" button accessible only when logged in.
*   **Requirement:** Persist the login state (user should remain logged in after restarting the app).

## 3. Firestore CRUD (Tasks)

**Challenge 3: Task Management System**
Build a Task Manager feature using Cloud Firestore.
*   **Data Structure:** Each task should have a `title` (string), `isComplete` (boolean), and `createdAt` (timestamp).
*   **Create:** Allow users to add a new task.
*   **Read:** Display a list of tasks in real-time. Changes made in the Firebase Console should instantly appear in the app.
*   **Update:** Allow users to toggle the completion status of a task.
*   **Delete:** Allow users to remove a task from the list.

## 4. Image Upload (Storage)

**Challenge 4: Profile Picture Upload**
Implement a feature to upload and display a profile picture using Firebase Storage.
*   **Requirement:** Integrate an image picker library to select a photo from the device gallery.
*   **Requirement:** Upload the selected image to a specific path in Firebase Storage (e.g., `images/<userId>/profile.jpg`).
*   **Requirement:** Retrieve the download URL of the uploaded image.
*   **Requirement:** Display the uploaded image in the app.

## 5. Real-time Chat

**Challenge 5: Global Chat Room**
Create a real-time chat interface shared by all users.
*   **Data Structure:** Messages should contain `text`, `userId`, and `createdAt`.
*   **Send:** Allow users to post a message to the chat room.
*   **Receive:** Display messages from all users in real-time, ordered by time (newest at the bottom).
*   **Requirement:** Use a server-side timestamp for the `createdAt` field to ensure consistency.

## 6. Final Assembly

**Challenge 6: Application Structure**
Combine all the above features into a single, cohesive application.
*   **Navigation:** Use a navigation library (e.g., React Navigation) or conditional rendering to switch between the Task Manager, Profile (Image Upload), and Chat sections.
*   **Polish:** Ensure the UI is user-friendly and handles loading states (e.g., while uploading an image or signing in).
