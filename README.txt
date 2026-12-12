LifeTrack (installable web app)
================================
Files: index.html (the app), manifest.json, sw.js (offline), icon-192.png, icon-512.png.
Your data (prayers, study hours, routine) is saved on the phone itself. Nothing is sent anywhere.

QUICK TEST (no hosting)
  Copy index.html to your phone and open it with Chrome. It works, but it cannot be installed this way.

INSTALL LIKE A REAL APP (free, about 3 minutes)
  1. Put this whole folder online over https. Easiest ways:
     - Netlify Drop: open app.netlify.com/drop and drag this folder in. You get a link like https://something.netlify.app
     - or GitHub Pages: upload the files to a repository, then Settings > Pages > Deploy from branch (main, root).
  2. Open that link on your phone in Chrome.
  3. Chrome menu (three dots) > "Install app" (or "Add to Home screen"). The LifeTrack icon appears on your home screen.
     iPhone: open the link in Safari > Share > "Add to Home Screen".
  4. Open it from the icon. It runs full screen and works without internet.

WANT A REAL .APK FILE?
  After step 1, open pwabuilder.com, paste your link, and choose Android. It builds an APK you can download and install.
  (The native Android Studio project from earlier is another option.)
