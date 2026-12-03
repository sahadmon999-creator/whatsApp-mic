# WHATSAPP Mic — MGA

A starter Android Studio source project for a WhatsApp Web wrapper with Android microphone permission handling.

## App details
- App label: WHATSAPP Mic
- Developer/profile label in project documentation: MGA
- Application ID: `com.mga.whatsappmic`
- Minimum Android: 6.0 (API 23)

## Open and build
1. Extract this ZIP.
2. Open the `WHATSAPP_Mic_MGA_Source` folder in Android Studio.
3. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
4. Build > Build Bundle(s) / APK(s) > Build APK(s).
5. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

## Important limitations
This is a new starter project, not a recovered copy of the original Fiona/Discord source.
It opens `https://web.whatsapp.com/` in an Android WebView and handles Android's microphone permission request if the page asks for it. WhatsApp may block or limit WebView access and may require a supported browser. WhatsApp voice/video calling is not guaranteed to work in this wrapper; granting microphone permission does not create call integration or inject audio into WhatsApp.
The official WhatsApp app remains the supported option for WhatsApp calls. Do not use this app to collect or record other people's audio without their knowledge and consent.

## Developer name
`MGA` is included as the project/developer profile label in this README. Android APK metadata does not have a universal Play-Store-style developer-name field; a store listing developer name is configured in the store account.
