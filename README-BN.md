# আমার দৈনিক হিসাব — সংস্করণ ১.০

বাংলা ভাষার ব্যক্তিগত Cash Book অ্যাপ। Android-এ Capacitor দিয়ে APK বানানোর উপযোগী সোর্স প্রজেক্ট।

## এই সংস্করণে যা আছে
- প্রাপ্তি ও প্রদান আলাদা এন্ট্রি
- তারিখ, বিবরণ ও টাকার পরিমাণ
- তারিখ ও এন্ট্রি-ক্রম অনুযায়ী স্বয়ংক্রিয় চলতি জের
- প্রারম্ভিক স্থিতি নির্ধারণ
- সাম্প্রতিক লেনদেন ও পূর্ণ হিসাবের খাতা
- বিবরণ দিয়ে খোঁজা এবং মাস অনুযায়ী ফিল্টার
- দৈনিক/মাসিক লেনদেনের ভিত্তিতে মাসিক সারাংশ
- লেনদেন সংশোধন ও বাতিল; পরবর্তী জের পুনর্গণনা
- JSON ব্যাকআপ/পুনরুদ্ধার এবং CSV এক্সপোর্ট
- Local-first storage; ইন্টারনেট ছাড়াই মূল হিসাব চলে
- PWA service worker cache; HTTPS-এ হোস্ট করলে ইনস্টলযোগ্য ওয়েব অ্যাপ

## গুরুত্বপূর্ণ ডেটা-সংরক্ষণ নোট
এই MVP-তে লেনদেন ডিভাইসের অ্যাপ-স্টোরেজে থাকে। অনলাইন স্বয়ংক্রিয় ক্লাউড Sync এখনো যুক্ত হয়নি। অন্য ডিভাইসে নেওয়া বা নিরাপদ ব্যাকআপের জন্য Settings থেকে JSON Backup নিন এবং পরে Restore করুন। APK uninstall বা অ্যাপের ডেটা clear করলে ব্যাকআপ ছাড়া ডেটা হারাতে পারেন।

## APK তৈরির উপায়

### GitHub Actions দিয়ে (কম্পিউটারে Android SDK লাগবে না)
1. GitHub-এ একটি নতুন repository তৈরি করুন।
2. এই ZIP-এর ভেতরের সব ফাইল repository-তে আপলোড করুন; `.github/workflows/build-android.yml` ফাইলটিও থাকতে হবে।
3. Repository-র `Actions` ট্যাবে যান। `Build Android APK` workflow নির্বাচন করে `Run workflow` চাপুন। অথবা `main` branch-এ push করলেই build শুরু হবে।
4. Build শেষ হলে workflow run-এর নিচের `Artifacts` থেকে `amar-doinik-hisab-debug-apk` ডাউনলোড করুন। ZIP খুলে `app-debug.apk` ইনস্টল করুন।
5. Android-এ প্রয়োজন হলে Settings থেকে ওই উৎসের APK install অনুমতি দিন। শুধু নিজের তৈরি করা APK ইনস্টল করুন।

### Android Studio দিয়ে
Node.js 22, Java 21 এবং Android Studio/SDK ইনস্টল করে:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Android Studio-তে Build > Build Bundle(s) / APK(s) > Build APK(s) নির্বাচন করুন।

## PWA হিসেবে পরীক্ষা
`www` ফোল্ডার HTTPS hosting-এ প্রকাশ করলে Chrome-এ সাইট খুলে Install app / Add to Home screen ব্যবহার করা যাবে। Service worker-এর জন্য HTTPS বা localhost প্রয়োজন।

## হিসাবের নিয়ম
সমাপনী জের = প্রারম্ভিক স্থিতি + মোট প্রাপ্তি − মোট প্রদান। লেনদেনগুলো তারিখ অনুযায়ী, একই তারিখে এন্ট্রি তৈরির ক্রম অনুযায়ী সাজানো হয়।
