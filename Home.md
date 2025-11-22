Welcome to the React Native tutorial wiki! 

# React Native Installation Guide (macOS)

This guide covers the complete setup for React Native development on macOS, targeting both Android and iOS.

## 1. Environment Setup

### Homebrew
If you haven't installed Homebrew yet, run this command in your terminal:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### Node.js & Watchman
Install Node.js and Watchman using Homebrew. Watchman is a tool by Facebook for watching changes in the filesystem.

```bash
brew install node
brew install watchman
```

### Java Development Kit (JDK)
React Native requires a specific version of the JDK (currently JDK 17 is recommended).

```bash
brew install --cask zulu@17

# Get path to where cask was installed to find the JDK installer
brew info --cask zulu@17

# Navigate to the folder
open /opt/homebrew/Caskroom/zulu@17/<version number> # or /usr/local/Caskroom/zulu@17/<version number>
```
After opening Finder, double click the Double-Click to Install Azul Zulu JDK 17.pkg package to install the JDK.

After the JDK installation, add or update your JAVA_HOME environment variable in ~/.zshrc (or in ~/.bash_profile).

If you used above steps, JDK will likely be located at /Library/Java/JavaVirtualMachines/zulu-17.jdk/Contents/Home

```bash
export JAVA_HOME=/Library/Java/JavaVirtualMachines/zulu-17.jdk/Contents/Home
```

After installing, verify the Java version:
```bash
javac -version
```

---

## 2. Android Development Environment

### Android Studio
1. Download and install [Android Studio](https://developer.android.com/studio).
2. During installation, ensure the following boxes are checked:
   - `Android SDK`
   - `Android SDK Platform`
   - `Android Virtual Device`

### Android SDK
1. Open Android Studio.
2. Go to **Settings** (or **Preferences** on macOS) -> **Languages & Frameworks** -> **Android SDK**.
3. In the **SDK Platforms** tab, check **Android 14.0 (UpsideDownCake)** (or the latest stable version).
4. In the **SDK Tools** tab, check **Android SDK Build-Tools** (ensure version 34.0.0 or higher is selected via "Show Package Details").
5. Click **Apply** and **OK** to install.

### Configure Environment Variables
Add the Android SDK environment variables to your shell configuration file (e.g., `~/.zshrc` or `~/.bash_profile`).

1. Open your config file:
   ```bash
   nano ~/.zshrc
   ```
2. Add the following lines:
   ```bash
   export ANDROID_HOME=$HOME/Library/Android/sdk
   export PATH=$PATH:$ANDROID_HOME/emulator
   export PATH=$PATH:$ANDROID_HOME/platform-tools
   ```
3. Save and exit (Ctrl+O, Enter, Ctrl+X).
4. Apply changes:
   ```bash
   source ~/.zshrc
   ```

---

## 3. iOS Development Environment

### Xcode
1. Install **Xcode** via the Mac App Store.
2. Open Xcode and install any required components.

### Command Line Tools
Open Xcode, go to **Settings** -> **Locations**, and ensure the **Command Line Tools** dropdown has the latest Xcode version selected.

### CocoaPods
CocoaPods is a dependency manager for Swift and Objective-C Cocoa projects.

```bash
sudo gem install cocoapods
```

---

## 4. Creating a New Application

Use the built-in React Native CLI to initialize a new project. **Do not** install `react-native-cli` globally; it is deprecated.

```bash
npx @react-native-community/cli@latest init AwesomeProject
```
*(Replace `AwesomeProject` with your desired project name)*

---

## 5. Running the Application

### Start Metro Bundler
First, start the Metro bundler (the JavaScript bundler that ships with React Native).

```bash
cd AwesomeProject
npm start
```

### Run on Android
In a new terminal window:
```bash
npm run android
```
*Note: Ensure you have an Android Emulator running or a physical device connected.*

### Run on iOS
In a new terminal window:
```bash
npm run ios
```
*Note: This will automatically launch the iOS Simulator.*

---

## 6. Troubleshooting

- **Ruby Version**: If you encounter issues with CocoaPods, you might need a Ruby version manager like `rbenv` or `rvm` to install a newer version of Ruby.
- **Gradle Issues**: If the Android build fails, try cleaning the build:
  ```bash
  cd android
  ./gradlew clean
  cd ..
  ```
- **Pod Install**: If iOS dependencies are out of sync:
  ```bash
  cd ios
  pod install
  cd ..
  ```

