JK BOUTIQUE BILLING APP - MOBILE BUILD GUIDE

This is an Android Studio project. You can prepare/upload it using your Android phone,
then let GitHub Actions build the APK in the cloud for free (subject to GitHub's free usage limits).

APP WEBSITE:
https://majestic-beijinho-a68f26.netlify.app

IMPORTANT:
1. The launcher icon is currently a temporary JK monogram. Replace it with your actual
   logo after uploading the logo image. A square PNG with transparent or solid background works best.
2. Offline use is limited. WebView caches some site resources, but a Netlify-hosted website
   is not guaranteed to work fully offline. For reliable offline billing, the website itself
   must save all required app files and data locally.
3. Printing: the app intercepts window.print() and opens Android's print dialog.
   Test the existing website's print button after installing.
4. WhatsApp: WhatsApp links are handed to Android to open WhatsApp if installed.
5. This is a DEBUG APK for personal testing. A signed release APK is needed for public distribution.

BUILD ON A PHONE:
A. Create/sign in to a GitHub account at https://github.com
B. Create a new public repository named jk-boutique-android.
C. Upload the contents of this ZIP (not the ZIP file itself) to the repository's main branch.
   Keep the .github/workflows/build-apk.yml file and its folder structure.
D. Open the repository -> Actions -> "Build JK Boutique APK" -> Run workflow.
   If Actions are disabled, enable them in the repository's Actions tab.
E. Wait for the workflow to finish successfully.
F. Open the completed workflow run and download the artifact named
   JK-Boutique-Debug-APK. Extract it to get app-debug.apk.
G. Open the APK on your Android phone and allow installation from that browser/file manager
   when Android asks. Only install APKs you built from your own repository.

PROJECT SETTINGS:
Package: com.jkboutique.billing
App label: JK Boutique Billing App
Website host: majestic-beijinho-a68f26.netlify.app

To change the website URL, edit siteUrl in MainActivity.kt.
