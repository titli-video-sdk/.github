# Titli Video SDK

Video and audio calling SDK and API for mobile and web apps. Free SDK, no monthly fee, billed per participant-minute from a prepaid balance in INR or USD.

- [Quickstart](https://videosdk.titliapp.com/docs/quickstart)
- [Pricing](https://videosdk.titliapp.com/pricing)
- [Guides](https://videosdk.titliapp.com/guides)
- [Chat SDK](https://videosdk.titliapp.com/chat-sdk)
- [Live Hosts API](https://videosdk.titliapp.com/live-hosts-api)
- [Titli Astro API](https://videosdk.titliapp.com/astro-api): Vedic astrology and panchang API (kundli, dasha, manglik, yogas, month panchang) in English and Hindi

**Quick mode:** add your App Key, make a call in 5 minutes. No backend needed.

## SDKs (version 0.2.0)

| Platform | Install | Source |
|---|---|---|
| Flutter | `flutter pub add titli_video_sdk` ([pub.dev](https://pub.dev/packages/titli_video_sdk)) | [titli-video-sdk-flutter](https://github.com/titli-video-sdk/titli-video-sdk-flutter) |
| Web and Node.js | `npm i titli-video-sdk` ([npm](https://www.npmjs.com/package/titli-video-sdk)) | [titli-video-sdk-js](https://github.com/titli-video-sdk/titli-video-sdk-js) |
| Android (Kotlin) | `com.github.titli-video-sdk:titli-video-sdk-android:0.2.0` ([JitPack](https://jitpack.io/#titli-video-sdk/titli-video-sdk-android)) | [titli-video-sdk-android](https://github.com/titli-video-sdk/titli-video-sdk-android) |
| iOS (Swift) | Swift Package Manager or CocoaPods, tag `0.2.0` | [titli-video-sdk-ios](https://github.com/titli-video-sdk/titli-video-sdk-ios) |
| React Native | `npm install titli-video-sdk-react-native` ([npm](https://www.npmjs.com/package/titli-video-sdk-react-native)) | [titli-video-sdk-react-native](https://github.com/titli-video-sdk/titli-video-sdk-react-native) |

Flutter, web and Node.js are generally available; iOS, Android and React Native are in beta.

## Samples

| Repository | What it shows |
|---|---|
| [web-video-call-sample](https://github.com/titli-video-sdk/web-video-call-sample) | Plain JavaScript, Quick mode: a 1:1 video or audio call in the browser with only your App Key |
| [flutter-video-call-sample](https://github.com/titli-video-sdk/flutter-video-call-sample) | Flutter (Android), Quick mode: App Key only, prebuilt call screen |
| [node-server-token-sample](https://github.com/titli-video-sdk/node-server-token-sample) | Optional production hardening: Express server that creates calls, mints join tokens, verifies webhooks and Ed25519-signed receipts |

## Titli Astro API

Vedic astrology and panchang API on the same account, keys and prepaid balance: birth chart (kundli), 12 divisional charts, ashtakavarga, Vimshottari dasha, manglik, natal yogas and month panchang, with names in English and Hindi. Early access.

- [Product page](https://videosdk.titliapp.com/astro-api) · [हिंदी](https://videosdk.titliapp.com/hi/astro-api) · [API reference](https://videosdk.titliapp.com/docs/astro)
- [titli-astro-api](https://github.com/titli-video-sdk/titli-astro-api): OpenAPI file, Postman collection and curl, Node.js and Python examples

## Pricing in one line

Video ₹0.20 and audio ₹0.05 per participant-minute (India), or $2.30 and $0.57 per 1,000 participant-minutes (international), billed per second while two or more people are connected. Current prices are always on the [pricing page](https://videosdk.titliapp.com/pricing).
