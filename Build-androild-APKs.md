cd build/android/project/build/outputs/apk/

Create a key if it doesn't exist (only once)

keytool -genkey -alias PROJECTNAME -keyalg RSA -keysize 2048 -validity 10000

Build APK for both unsigned apk
Crosswalk generates 2 apk's (arm & x86)

##### Sign Packages
- jarsigner -digestalg SHA1 android-armv7-release-unsigned.apk getspeed
- jarsigner -digestalg SHA1 android-x86-release-unsigned.apk getspeed

##### Align packages
- ~/Library/Android/sdk/build-tools/23.0.1/zipalign 4 android-armv7-release-unsigned.apk getspeed-arm.apk
- ~/Library/Android/sdk/build-tools/23.0.1/zipalign 4 android-x86-release-unsigned.apk getspeed-x86.apk