Jungle Coin Rush - Android Studio Project

यह प्रोजेक्ट HTML5 गेम को Android ऐप (WebView wrapper) में चलाता है।

APK/AAB बनाने के लिए:
1. Android Studio इंस्टॉल करें।
2. इस ZIP को Extract करें।
3. Android Studio में "Open" चुनकर JungleCoinRush फ़ोल्डर खोलें।
4. Gradle Sync पूरा होने दें और Android SDK Platform 35 इंस्टॉल करें।
5. टेस्ट के लिए: Build > Build Bundle(s) / APK(s) > Build APK(s)
6. Play Store के लिए: Build > Generate Signed Bundle / APK > Android App Bundle चुनें।
7. अपना नया upload key बनाकर AAB sign करें और Play Console में अपलोड करें।

Package name: com.example.junglecoinrush
Version: 1.0 (versionCode 1)

ध्यान दें:
- यह Android Studio source project है, तैयार APK/AAB नहीं।
- Play Store पर डालने से पहले अपने नाम/ब्रांड का package name, app icon,
  screenshots, privacy policy और store listing तैयार करें।
- Google Play की वर्तमान target API और policy requirements अपलोड के समय जांचें।
- यह WebView आधारित wrapper है; गेम का मूल HTML5 gameplay वही रखा गया है।
