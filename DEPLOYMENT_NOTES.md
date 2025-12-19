# GitHub Pages Deployment Notes

## Firebase Config File

The `firebase-config.js` file **MUST** be committed to the repository for GitHub Pages to work, because GitHub Pages serves static files directly from your repo.

**Note about Security:**
- Firebase web API keys are **meant to be public** in client-side code
- Security comes from **Firestore Security Rules**, not hiding the key
- You can restrict API key usage in Google Cloud Console if needed
- Consider enabling Firebase App Check for additional security

## To Deploy:

1. Make sure `firebase-config.js` is committed:
   ```bash
   git add firebase-config.js
   git commit -m "Add Firebase config for GitHub Pages"
   git push
   ```

2. The file should be accessible at: `https://yourusername.github.io/avto-tracker/firebase-config.js`

3. If you see 404 errors, check:
   - Is the file committed to git?
   - Is it in the root directory?
   - Have you pushed the changes?

## Security Best Practices:

1. **Restrict your API key in Google Cloud Console:**
   - Go to APIs & Services > Credentials
   - Click on your API key
   - Under "Application restrictions", add HTTP referrer restrictions:
     - `https://yourusername.github.io/*`
     - `https://yourusername.github.io`

2. **Set up Firestore Security Rules:**
   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```

3. **Enable Firebase App Check** (recommended):
   - Go to Firebase Console > App Check
   - Register your domain
   - This adds an additional layer of security

