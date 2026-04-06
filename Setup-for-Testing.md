The test file uses firestore.useEmulator("10.0.2.2", 8080). You must start the Firebase emulator on your computer so the Android app has a backend to talk to.
1. Install Firebase CLI: Open your terminal/command prompt and run:
npm install -g firebase-tools

2. Login to Firebase:
firebase login

3. Start the Firestore Emulator:
firebase emulators:start --only firestore

Keep this terminal window open while running tests.