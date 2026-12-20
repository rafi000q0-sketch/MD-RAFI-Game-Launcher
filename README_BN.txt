MD RAFI GAME LAUNCHER — Android Studio project

যা আছে:
- ফোনের CATEGORY_GAME হিসেবে চিহ্নিত ইনস্টল করা গেমগুলোর তালিকা
- গেম সিলেক্ট করে MODERN GAME LAUNCH চাপলে গেম চালু হয়
- প্রথমবার Android-এর “Display over other apps” অনুমতি চাইবে
- আপনার পাঠানো ছবি গোলাকার ভাসমান লোগো হিসেবে গেমের ওপর দেখাবে
- লোগো টেনে স্ক্রিনে সরানো যায়
- লোগো চাপলে Session Timer, Pause/Reset এবং Hide controls পাওয়া যায়

গুরুত্বপূর্ণ:
- এটি Android Studio source project; এখানে APK build করা হয়নি।
- Aimbot/ESP বা অন্য গেমে অন্যায্য সুবিধা দেয় এমন cheat যোগ করা হয়নি।
- Android-এর game category দিয়ে শনাক্তকরণ হয়। কিছু গেম নির্মাতা CATEGORY_GAME tag না দিলে তালিকায় নাও আসতে পারে।

Build:
1. কম্পিউটারে Android Studio (JDK 17 সহ) ইনস্টল করুন।
2. Android Studio > Open > এই ফোল্ডার নির্বাচন করুন।
3. Gradle sync শেষ হলে Build > Build APK(s) চাপুন।
4. app/build/outputs/apk/debug/app-debug.apk ফোনে ইনস্টল করুন।
5. প্রথমবার overlay permission Allow করুন।

Package: com.mdrafi.gamelauncher
Minimum Android: 6.0; Android 9-এ চলার জন্য উপযোগী।
