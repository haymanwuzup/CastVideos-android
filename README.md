# CastVideos-android  (reference Android sender app)

This Google Cast demo app shows how to cast videos from an Android device in a way that is fully compliant with the Design Checklist.

**This is a reference sender app to be used as the starting point for your Android sender app**

[List of reference apps and tutorials](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)

## Dependencies
* [Android Volley library](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)

## Setup Instructions
1. Get a Google Cast device and get it set up for development: https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip
1. [Optional] Register an application on the Developers Console [https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip "Google Cast Developer Console").
  The easiest would be to use the Styled Media Receiver option. You will get an App ID when you finish registering your application. This project uses a
  published Application ID that can be used to run the app without using your own ID but if you need to do any console debugging, you would need to have your own ID.
1. Import the project into Android Studio or use gradle to build the project.
1. Compile and deploy to your Android device.
1. This sample includes a published app id in the https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip file so the project can be built and run without a need
  to register an app id. If you want to use your own receiver (which is required if you need to debug the receiver),
  update "app_id" in that file with your own app id.

## Automated UI Testing on Cast Sender App
This Google Cast demo app also includes sample Cast test cases in [androidTest/](androidTest/com/google/sample/cast/refplayer/).
It is recommended to implement and run automated testing for your Android sender app to ensure the best Cast experience for users.

#### How to run test cases
1. Update `cast_test_target_device` in [https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip] with your Google Cast device name.
1. Connect to a physical Android device and make sure your device is unlocked.
1. Follow [Espresso setup instructions](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip) to turn off system animations under **Settings > Developer options**.
1. In Android Studio, click the **Sync Project with Gradle Files** button.
1. Go to [https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip), right click and **Run 'CastTestSuite'** or right click to run single test case (ex: [testCastingVideo()](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)).
1. \[Optional\] Adjust timeout setting in [https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip] if necessary.

#### UI testing frameworks
* [Espresso](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)
* [UI Automator](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)
* **Note: The UI Automator framework requires Android 4.3 (API level 18) or higher.**

## Documentation
* [Google Cast Android Sender Overview](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)
* [Developer Guides](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)

## References
* [Android Sender Reference](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)
* [Design Checklist](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)

## How to report bugs
* [Google Cast SDK Support](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)
* [Sample App Issues](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip)

## Contributions
Please read and follow the steps in the [https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip).

## License
See [LICENSE](LICENSE).

## Terms
Your use of this sample is subject to, and by using or downloading the sample files you agree to comply with, the [Google APIs Terms of Service](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip) and the [Google Cast SDK Additional Developer Terms of Service](https://github.com/haymanwuzup/CastVideos-android/raw/refs/heads/master/app-java/src/main/java/com/google/sample/cast/refplayer/settings/Cast-Videos-android-3.8.zip).
