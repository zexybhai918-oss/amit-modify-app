AMIT MODIFY APP — ALL-IN-ONE ANDROID SOURCE
===========================================

प्रोजेक्ट में:
- Android Kotlin + Jetpack Compose का Green/Black dashboard
- Installed launcher apps/games की सूची और चयन
- चुने हुए गेम को launch करने का विकल्प
- APK file picker और ZIP structure scan
- App name edit draft (UI preview/draft; APK में लागू नहीं होता)
- User-selected JSON save file import
- JSON में coins/coin/gold तथा gems/gem/diamonds नाम वाली numeric/string keys बदलना
- बदली हुई JSON save file export

Android Studio / AndroidIDE:
1. ZIP extract करें.
2. निकला हुआ AMIT_MODIFY_APP_ALL_IN_ONE folder खोलें.
3. Gradle sync करें (internet और Android SDK जरूरी).
4. Build > Build APK(s).

सीमाएँ — साफ जानकारी:
- Android sandbox के कारण दूसरे installed games की private save/data files सीधे पढ़/बदल नहीं सकते.
- Auto modify केवल user द्वारा चुनी गई और समर्थित JSON save file पर चलता है.
- APK scanner केवल APK ZIP structure देखता है; APK को decompile/patch/rebuild नहीं करता.
- App name field draft मात्र है; APK के manifest/resources में बदलाव नहीं करता.
- इस source में universal APK patcher/rebuilder/signing engine शामिल नहीं है. Arbitrary third-party games के लिए ऐसा universal engine संभव/गारंटीकृत नहीं है.
- Online/server-side coins, gems या paid currency को बदलने का कोई feature नहीं है.

Build tooling: Android Gradle Plugin 8.7.2, Kotlin 1.9.24, compileSdk 35, Java 17.
