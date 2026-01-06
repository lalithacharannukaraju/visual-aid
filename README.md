# Visual Aid for Visually Impaired (G36-PS24)

This project aims to provide visual assistance for visually impaired individuals using Flutter and Firebase.

## Getting Started

Follow these steps to set up and run the project on your local machine.

### Prerequisites

- Flutter SDK (latest stable version)
- Python 3.8 or higher
- Git
- Firebase account
- Android Studio or VS Code (with Flutter and Dart plugins)
- Android emulator or physical Android device

### Installation

1. Clone the repository:
   ```
   git clone https://github.com/iAm-Abhiram7/VisualAidForVisuallyImpaired-G36-PS24.git
   ```

2. Navigate to the project directory:
   ```
   cd VisualAidForVisuallyImpaired-G36-PS24
   ```

3. Navigate to the Flutter app directory:
   ```
   cd flutter_application_1
   ```

4. Install Flutter dependencies:
   ```
   flutter pub get
   ```

### Firebase Setup

1. Create a new Firebase project at [Firebase Console](https://console.firebase.google.com/).

2. Add a new app to your Firebase project:
   - For web, follow the instructions on the Firebase Console.
   - For Android, follow the [Flutter setup guide for Firebase](https://firebase.google.com/docs/flutter/setup?platform=android).

3. Set up SHA and SHA-1 fingerprints for your Android app:
   - Follow the guide at [Google Developers](https://developers.google.com/android/guides/client-auth).

4. Enable Cloud Firestore API:
   - Visit [Google Cloud Console](https://console.cloud.google.com/apis/library/firestore.googleapis.com?project=your-project-name) and enable the API for your project.

5. Create a Firestore database:
   - In the Firebase Console, select your project.
   - In the left-hand navigation pane, click on "Firestore Database".
   - Click on "Create database".
   - Set up the database rules as follows:

     ```
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /{document=**} {
           allow read, write: if request.time < timestamp.date(2024, 7, 18);
         }
       }
     }
     ```

   Note: These rules are set to expire on July 18, 2024. Make sure to update them before that date.

### Setup the Flask Server

The Flask server handles image question-answering using a BLIP model. Follow these steps:

1. Install Python dependencies:
   ```bash
   # Navigate back to the project root
   cd ..
   
   # Install required Python packages using requirements.txt
   pip install -r requirements.txt
   
   # Or install manually:
   # pip install flask pillow transformers torch torchvision
   ```
   
   **Note:** The first time you run the server, it will download the BLIP model (~1.5GB), which may take several minutes.

2. Run the Flask server:
   ```bash
   # Make sure you're in the project root directory
   python image_model.py
   ```
   
   The server will start on `http://localhost:5000` (or `http://127.0.0.1:5000`).

3. Verify the server is running:
   - You should see output like: `Running on http://127.0.0.1:5000`
   - Keep this terminal window open while using the app

**Important Notes:**
- The Flask server must be running before you start the Flutter app
- For Android emulator: The app connects to `http://10.0.2.2:5000/vqa` (this is the emulator's way of accessing localhost)
- For physical device: You may need to change the server URL in `flutter_application_1/lib/components/chat_screen.dart` line 154 to use your computer's local IP address instead of `10.0.2.2`

### Running the App

1. **Start the Flask server first** (see "Setup the Flask Server" section above)
   - Make sure the server is running on port 5000
   - Keep the server terminal open

2. Navigate to the Flutter app directory:
   ```bash
   cd flutter_application_1
   ```

3. Start an Android emulator or connect a physical device:
   - **For emulator:** Open Android Studio → Tools → Device Manager → Start an emulator
   - **For physical device:** Enable USB debugging on your Android device and connect it via USB

4. Verify your device is connected:
   ```bash
   flutter devices
   ```
   You should see your emulator or device listed.

5. Run the Flutter app:
   ```bash
   flutter run
   ```
   
   Or specify a device:
   ```bash
   flutter run -d <device-id>
   ```

6. The app will build and launch on your device/emulator.

### Troubleshooting

**Flask server connection issues:**
- If using a physical device, find your computer's local IP address:
  - Windows: Run `ipconfig` in Command Prompt and look for IPv4 Address
  - Mac/Linux: Run `ifconfig` or `ip addr`
- Update the server URL in `flutter_application_1/lib/components/chat_screen.dart` line 154:
  ```dart
  // Change from:
  Uri.parse('http://10.0.2.2:5000/vqa')
  // To (example):
  Uri.parse('http://192.168.1.100:5000/vqa')  // Use your computer's IP
  ```

**Firebase issues:**
- Ensure `google-services.json` (Android) and `GoogleService-Info.plist` (iOS) are properly configured
- Verify Firebase project settings match your app's package name

**Model download issues:**
- The BLIP model download requires a stable internet connection
- First run may take 10-20 minutes depending on your connection speed

