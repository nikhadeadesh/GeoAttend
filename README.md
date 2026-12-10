# GeoAttend

**Location-verified attendance without proxies.**

GeoAttend is a free, browser-based attendance system built as an EC course project at the Indian Institute of Information Technology Vadodara (International Campus Diu), guided by Dr. Varun Kumar.

**Live demo:** https://geoattend-iiitv.netlify.app (please use a test account)

## How it works

1. Everyone registers first with an email, an ID and a face photo.
2. The lecturer creates a session, captures their own location as the centre of a circular boundary, and shares a 6-character code.
3. A student enters the code, takes a **live camera selfie**, and must stay **inside the boundary for the required time** (default 60 minutes).
4. Attendance is saved automatically. The lecturer compares each selfie with the registered photo, can flag mismatches, and can export a CSV.
5. All sessions and records are deleted automatically **180 days** after creation.

## Features

- Register-first access, with a live selfie before every attendance (camera only, no file upload)
- Geofence distance with the **Haversine formula** on **Kalman-filtered** location readings
- Dwell-time rule with an accuracy limit, a 3-minute grace period and a wake lock
- Counter for suspicious location jumps, shown to the lecturer
- Role-based Firestore security rules
- Radar-style view for students, review and CSV export for lecturers
- Works on phones and laptops, light and dark themes
- Runs on free tiers (Firebase Spark plan and Netlify)

## Tech stack

HTML, CSS and JavaScript (single file, no framework) · Firebase Authentication · Cloud Firestore · Netlify hosting · Geolocation, MediaDevices and Wake Lock browser APIs

## Set it up yourself

1. Create a Firebase project and register a web app. Copy its config into `FIREBASE_CONFIG` near the top of the script in `index.html`.
2. In **Authentication**, enable **Email/Password**. Under Settings, add your hosting domain to **Authorized domains**.
3. Create a **Firestore** database and publish the rules from `firestore.rules`.
4. In Firestore, add **TTL policies** on the field `expireAt` for the collection groups `attendance` and `events` (this gives the 180-day deletion).
5. Host `index.html` over HTTPS (Netlify, GitHub Pages or similar). Camera and location only work on HTTPS.

Optional: set `LECTURER_KEY` in `index.html` so that only people who know the key can register as lecturers. This is checked in the browser, so it is a convenience and not strong security.

## Limitations

- A website cannot reliably detect fake-GPS apps or VPNs. A pre-session prompt and a jump counter only raise the effort needed.
- The face comparison is done by the lecturer. There is no automatic face matching.
- Indoor GPS can be weak, so use a radius of about 75 to 150 m.
- Location and face images are personal data. Get consent and follow your institution's rules.

## Future work

Automatic face matching with liveness detection, Wi-Fi or Bluetooth room checks, attendance dashboards, a progressive web app, and server-enforced lecturer allow-lists.

## Licence

Add a licence of your choice (for example MIT) before others reuse the code.
