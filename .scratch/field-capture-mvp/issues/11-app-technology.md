# App technology

Type: grilling
Status: open
Blocked by: 02, 06

## Question

Build the Operator app as a PWA, native Kotlin, Flutter or React Native? Criteria: reliable background upload, access to the Job guess signals, camera control, and keeping a later iPhone/iPad version cheap.

## Context

- [What signals the Job guess can use](03-job-guess-signals.md): the Android 17 location-button rule (Play, possibly from 2027-01-27, apps targeting API 37) affects target SDK and capture flow.
- [Offline capture and upload](06-offline-capture-upload.md): reliable upload depends on Android WorkManager and a tus client; a PWA can't upload in the background on iOS and is weak on Android. Check how well Flutter and React Native reach WorkManager and tus.
- [How the app should take pictures](02-how-app-takes-pictures.md): needs a custom in-app camera screen, voice recording, a lock-screen shortcut and a quick-settings tile, so compare how each option handles CameraX and these Android entry points.
