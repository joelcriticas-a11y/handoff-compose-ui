# Courier handoff (Android, Kotlin)

_Working notes for a small project. Work in progress. Things move around between releases._

## Where it is at

A small Compose app that walks a courier through pick, check and result, with the state held in one ViewModel. The use case I had in mind: a courier confirms who they are when collecting a high-value parcel from a pickup point.

FaceOnLive provides the engine ([Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android), [liveness](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android)); this project is the use-case code on top of it.

## What I learned

- State is the only thing the UI reads, so tests can drive the ViewModel without a device.
- The photo picker returns a content Uri. Decode it with the SDK's EXIF-aware helper or faces come out sideways.
- Compose compiler version has to match your Kotlin version. The Gradle file pins a pair that works together.
- Outdoor light and moving vehicles are the norm. Use a longer cooldown so one slow capture does not count as three attempts.

## Rough edges

- No instrumented tests that need a licence, so the SDK calls are only exercised by hand.
- The UI is deliberately plain.
- Thresholds (0.82 match, 0.55 liveness) are a first guess, not a measurement.

## Next

- [x] Jetpack Compose UI
- [ ] Navigation to a history screen
- [ ] Dark theme tuned for the pickup point
- [ ] Animated result states
- [ ] Screenshot tests

## Running it

The SDK is not in this repo. Get it from FaceOnLive (https://github.com/FaceOnLive/Face-Recognition-SDK-Android) and put the aar in `app/libs/`. Licence: ask FaceOnLive for a key for your machine code, then set `face.license=` in `local.properties`. Android Studio Hedgehog or newer with JDK 17. Open the project and wait for the sync. Plug in an arm64 phone and run the `app` configuration. Pick a photo of someone already enrolled (enrol with the gallery project first, or add records another way).

## See also

Need the document step as well? See [idv-agent](https://github.com/faceonlive/idv-agent), an identity-verification agent from FaceOnLive that runs document, liveness and face match as one flow.
