# Firebase Configuration Setup

## Important Security Notice

The Firebase configuration file (`firebase-config.js`) is **NOT** committed to git because it contains sensitive API keys.

## Setup Instructions

1. Copy the example file:
   ```bash
   cp firebase-config.js.example firebase-config.js
   ```

2. Edit `firebase-config.js` and add your Firebase configuration:
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Select your project: `avto-tracker`
   - Go to Project Settings > General
   - Under "Your apps", find your web app
   - Copy the configuration object values into `firebase-config.js`

3. **Never commit `firebase-config.js` to git!**

The `.gitignore` file already excludes this file from version control.

## If You Need to Rotate Your API Key

If your API key was exposed and you need to rotate it:

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Navigate to APIs & Services > Credentials
3. Find your Firebase API key
4. Delete the old key and create a new one
5. Update `firebase-config.js` with the new key

## Note

Even though the API key is hidden from git, it will still be visible in the browser's client-side code. This is normal for Firebase web apps. The security comes from:
- Firebase Authentication
- Firestore Security Rules
- Firebase App Check (recommended to enable)

