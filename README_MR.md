# VANGA LOVE – Android Starter Project

हा पहिला Android prototype आहे. यात Black/Pink UI, Discover, sample profile cards, Like/Pass buttons, Matches, Chat आणि Profile tabs आहेत.

## महत्त्वाची सूचना
हा production dating app नाही. सध्या profiles हे sample/demo data आहेत. OTP, Google Sign-In, Firebase, real matching, chat, calls, moderation, admin panel आणि payments अजून जोडलेले नाहीत. Play Store वर प्रकाशित करण्यापूर्वी हे सर्व पूर्ण करून security आणि policy testing आवश्यक आहे.

## मोबाईलवरून पुढे कसे जायचे
1. ZIP डाउनलोड करून extract करा.
2. GitHub account मध्ये नवीन private repository तयार करा.
3. या प्रोजेक्टमधील सर्व files repository मध्ये upload करा.
4. GitHub Actions किंवा cloud Android build service वापरून build करा. Android Studio नसल्यास build configuration सेटअपसाठी मदत घ्या.
5. Firebase project तयार करून Authentication, Firestore, Storage आणि FCM configure करा.
6. Play Console मध्ये app listing, privacy policy, data safety, age rating, content rating आणि testing requirements पूर्ण करा.

## Local build (Android Studio असलेल्या संगणकावर)
- JDK 17
- Android SDK 35
- Gradle wrapper generate/commit करा
- `./gradlew assembleDebug`
- Release साठी signing config आणि `./gradlew bundleRelease`

## App identity
- Name: VANGA LOVE
- Application ID: com.vanga.love
- Version: 0.1.0
- Theme: Black / Pink / White
