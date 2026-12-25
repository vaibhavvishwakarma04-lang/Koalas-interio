name: Build APK
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.11.1'
      - name: Unzip project
        run: unzip -o KoalasInterio_Connected_Business_App_v0_2.zip
      - name: Build
        working-directory: KoalasInterioAndroid
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: KoalasInterio-APK
          path: KoalasInterioAndroid/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
