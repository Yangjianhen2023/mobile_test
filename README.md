
# Mobile Test
Test Rails web application use hotwired to quickly package it into a usable mobile application (Android and iOS).

# Version
- ruby 3.4.8
- Rails 8.1.2

# Make Sure You Have
- Visual Studio Code
- Android Studio (latest version)
- Xcode

# Ensure the web code is used
- Make sure the application.html.erb header has the viewport enabled.

`
<meta name="viewport" content="width=device-width,initial-scale=1.0">
`

- CSS adjustments to UI.

`
@media (max-width: 600px) {}
`

# Create Android Environment
It only needs to be run the first time.

`
npx cap init
npm install --save @capacitor/android
npx cap add android
`

Each code update must run

`
npx cap copy
`

Enable android testing

`
npx cap open android
`

# Create IOS Environment

- null

# Packaging Android APK
A key store must be prepared.

`
keytool -genkey -v -keystore my-release-key.keystore -alias my-app-key -keyalg RSA -keysize 2048 -validity 10000
`

Go to Android Studio
Menu -> Build -> Generate Signed App Bundle or APK...

Check key alias command (PowerShell)

`
keytool -list -v -keystore "C:\Users\<path>\my-release-key.keystore"
`