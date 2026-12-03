মুহাসাবা Android Project

এই ZIP-এ আপনার দেওয়া muhasaba.html ফাইলটি Android WebView অ্যাপের মধ্যে যুক্ত করা হয়েছে।

APK বানানোর নিয়ম:
1. কম্পিউটারে Android Studio ইনস্টল করুন।
2. Android Studio থেকে এই ZIP Extract করে MuhasabaAndroid ফোল্ডারটি Open করুন।
3. Gradle Sync শেষ হতে দিন (প্রথমবার ইন্টারনেট লাগবে)।
4. Build > Build Bundle(s) / APK(s) > Build APK(s) চাপুন।
5. APK তৈরি হলে Android Studio-র notification থেকে 'locate' চাপুন।
   সাধারণত ফাইলটি থাকবে: app/build/outputs/apk/debug/app-debug.apk

গুরুত্বপূর্ণ:
- অ্যাপের ডেটা WebView-এর localStorage-এ ডিভাইসেই সংরক্ষিত হবে।
- HTML-এ Tailwind CSS, Google Fonts এবং Phosphor Icons CDN থেকে লোড হয়; তাই প্রথমবার এবং ওই অংশগুলোর জন্য ইন্টারনেট প্রয়োজন।
- HTML-এর Notification API / alarm ফিচার Android WebView-এ সরাসরি পূর্ণ native notification নিশ্চিত করে না। অ্যাপ খোলা থাকা অবস্থার JS ফিচারগুলোই মূলত চলবে।
- এটি Android Studio project; এই পরিবেশে Android SDK/Gradle build system নেই, তাই এখানে সরাসরি APK compile করা সম্ভব হয়নি।
