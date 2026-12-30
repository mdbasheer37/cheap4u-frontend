# Push notifications - one-time setup

Without these steps nothing is sent and the app behaves exactly as before.
Android package name for Firebase: **com.cheap4u**

## 1. Firebase project (free)
1. https://console.firebase.google.com -> Add project.
2. Project settings (gear) -> General -> Your apps -> Add app -> Android.
   Package name: `com.cheap4u`. Register it. You can skip the "add SDK / google-services" steps.
3. Download `google-services.json` from that page and open it in a text editor. Copy these 4 values into
   `firebase_config.json` (in the app project root):

   | firebase_config.json | where it is in google-services.json            |
   |----------------------|--------------------------------------------------|
   | `project_id`         | `project_info` -> `project_id`                   |
   | `sender_id`          | `project_info` -> `project_number`               |
   | `app_id`             | `client[0]` -> `client_info` -> `mobilesdk_app_id` |
   | `api_key`            | `client[0]` -> `api_key[0]` -> `current_key`     |

   These are Firebase's public app settings (not secrets).

## 2. Server key (secret - only on Render)
Firebase Console -> Project settings -> Service accounts -> Generate new private key -> a .json file downloads.
Render -> your backend service -> Environment -> add `FIREBASE_SERVICE_ACCOUNT_JSON` = the **entire contents**
of that file. Never put this file in the app or in GitHub. Redeploy the backend.

## 3. Build and test
1. Commit `firebase_config.json`, build the APK/AAB, install it.
2. Log in as admin, tap Allow when Android asks about notifications.
3. Admin dashboard -> SEND PUSH NOTIFICATION -> **TEST ON MY PHONE**. Close the app first to see it in the notification bar.
4. When the test works, use NEXT to send to all users.

## Things to know
- A user only gets notifications after they have updated to the new app version, logged in once and allowed notifications.
- Unverified users cannot log in, so they have no registered phone: reach them with the SMS button instead.
- Notifications that arrive while the app is open are not shown in the bar (Android/Firebase behaviour).
- The status-bar icon is the app's launcher icon. Some phones (Tecno/Infinix/Xiaomi) with aggressive battery saving
  may delay notifications unless the app is allowed to run in the background.
- If the GitHub build fails on the new Firebase dependency, remove `, com.google.firebase:firebase-messaging:23.4.1`
  from `android.gradle_dependencies` in buildozer.spec and send me the error from the build log.
