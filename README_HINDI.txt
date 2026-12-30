AMIT MODIFY APP - ANDROID SOURCE
================================

यह Android/Kotlin ऐप समर्थित Offline JSON save files के लिए AUTO MODIFY + EXPORT देता है।

AUTO उपयोग:
1. ऐप खोलें और IMPORT OFFLINE SAVE JSON दबाएँ।
2. अपने गेम की JSON save file चुनें (केवल अपनी/अनुमति वाली फाइल)।
3. Coins और Gems की वैल्यू लिखें।
4. AUTO MODIFY + EXPORT दबाएँ।
5. Android का Save dialog आएगा; जगह चुनकर फाइल सेव करें।

यह ऐप JSON में coins/coin/gold और gems/gem/diamonds नाम की keys खोजता है।
अगर ऐसी keys न हों, या गेम का डेटा encrypted/binary/proprietary हो, तो यह ऐप उसे नहीं बदल पाएगा।
बदली हुई save file तभी کام کرے گی جب متعلقہ گیم اسی JSON فائل کو استعمال کرتا ہو۔ پہلے backup ضرور بنائیں۔

APK Import फिलहाल APK की ZIP structure की जानकारी दिखाता है। यह APK को decompile या patch नहीं करता।
हर गेम में Unlimited Coins संभव नहीं; online/server-side currency को बदलने की सुविधा नहीं है।

Build:
AndroidIDE में इस folder को project के रूप में खोलें, Gradle Sync करें और assembleDebug चलाएँ।
