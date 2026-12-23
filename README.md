# Pro Tracker (Android APK)

Pickup & Drop Dispatch APK for **Professional Laundrywala**, styled to match the ProLaundrywala Billing app with **IndexedDB Persistent Local Cache** (avoids re-reading unchanged customers/tasks from Firestore on every open).

## How to Build & Download ProTracker.apk

1. Create a new GitHub repository (e.g. `pro-tracker`).
2. Upload all files from this folder (**including the hidden `.github/workflows/build-apk.yml` folder**).
   - Tip: Upload via GitHub web or `git push origin main`.
3. Open the **Actions** tab on GitHub → wait ~2–3 minutes for **Build Pro Tracker APK** to turn green.
4. Click the completed run → scroll to **Artifacts** → download **ProTracker-APK** → unzip and install `ProTracker.apk` on your phone.

### Optional: Permanent Signed Updates
Add the same 4 repository secrets you used for ProLaundrywala (`ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`) in **Settings → Secrets and variables → Actions** and re-run the workflow. The workflow automatically detects them and outputs a signed release APK.
