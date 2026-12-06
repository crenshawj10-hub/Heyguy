# Hey Guys! Road Trip

A calm open-world driving game for kids, packaged as a Fire tablet (Android) app.

- The game itself lives in `app/src/main/assets/` and runs offline.
- Every push builds the app on GitHub (Actions tab). Download **HeyGuysRoadTrip-apk** from the finished run.
- The first build also produces **SIGNING-KEY-save-this**: keep it safe and add it as repository secrets
  `HG_KEYSTORE_B64` (contents of HG_KEYSTORE_B64.txt) and `HG_STORE_PASSWORD` (contents of PASSWORD.txt)
  so every later build is signed with the same key.
