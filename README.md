# counter-scan-check

Watches the live camera at the pickup counter and reports one decision per customer per cooldown window.

Sample-quality code written against the SDK's Kotlin reference. Pin the aar build you use.

## Recipes

### 1. Run it

- [ ] Download the Android SDK from the FaceOnLive repo (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and copy the aar files into `app/libs/`.
- [ ] Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`.
- [ ] Sync Gradle in Android Studio (JDK 17).
- [ ] Use a physical device; liveness needs a real camera.
- [ ] Grant the camera permission and stand in front of the phone. The banner changes when someone is recognised.

### 2. Change the threshold

Edit `Policy.kt`. The match limit is 0.85 and liveness is 0.60. Move them in small steps and re-test with the same photos each time.

### 3. Adapt it to your own customer flow

Counter staff confirm the person collecting a controlled prescription matches the one on file. Change the strings and the decision callback; the engine calls stay the same. Match the legal requirement first. In many places a face match supports a pharmacist's check and does not replace it.

### 4. Hook it up to something

The decision comes back as plain Kotlin, so wiring it to a door, a server or another screen is a few lines. For a complete verification service with documents, see https://github.com/faceonlive/idv-agent.

## Credit

Face matching and liveness come from the FaceOnLive Android SDK, so the images never leave the phone: [Face-Recognition-SDK-Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android).
