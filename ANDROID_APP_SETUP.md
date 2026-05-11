# Android App Setup Guide

## সম্পূর্ণ সেটআপ গাইড (Complete Setup)

### ১. প্রয়োজনীয় সফটওয়্যার ইনস্টল করুন

#### **Windows/Linux/Mac এ Flutter ইনস্টল করুন:**

1. **Flutter SDK ডাউনলোড করুন**
   - https://flutter.dev/docs/get-started/install
   - আপনার OS এর জন্য ডাউনলোড করুন

2. **Android Studio ইনস্টল করুন**
   - https://developer.android.com/studio
   - সম্পূর্ণ ইনস্টলেশন করুন

3. **Flutter কনফিগার করুন**
   ```bash
   flutter doctor
   ```

### ২. প্রজেক্ট সেটআপ

```bash
# রিপো ক্লোন করুন
git clone https://github.com/bdtoptrader295-dot/sadiktrader.git
cd sadiktrader/android_app

# ডিপেন্ডেন্সি ইনস্টল করুন
flutter pub get
```

### ৩. Python Backend চালু করুন

অন্য একটি টার্মিনাল খুলুন:

```bash
cd sadiktrader
python main.py
```

আপনার মেশিনের IP অ্যাড্রেস খুঁজুন:

**Windows:**
```bash
ipconfig
```

**Linux/Mac:**
```bash
ifconfig
```

### ৪. API Base URL আপডেট করুন

যদি ফোন এবং কম্পিউটার আলাদা হয়:

`lib/services/api_service.dart` এ সম্পাদনা করুন:

```dart
// localhost থেকে পরিবর্তন করুন এটার মতো:
static const String baseUrl = 'http://192.168.1.X:5000/api'; // আপনার IP দিন
```

### ৫. অ্যাপ চালু করুন

```bash
# Emulator চালু করুন (অথবা ফোন কানেক্ট করুন)
flutter run

# অথবা রিলিজ বিল্ড করুন
flutter build apk --release
```

### ৬. APK বিল্ড করুন (ইনস্টলেশনের জন্য)

```bash
flutter build apk --release
```

APK এখানে থাকবে:
```
build/app/outputs/flutter-apk/app-release.apk
```

এই APK আপনার ফোনে ট্রান্সফার করুন এবং ইনস্টল করুন।

---

## 🔧 ট্রাবলশুটিং

### সমস্যা 1: "Flutter SDK not found"
```bash
flutter config --android-sdk /path/to/android/sdk
```

### সমস্যা 2: "No device found"
```bash
# Android Studio থেকে emulator চালু করুন
# অথবা USB এ ফোন সংযুক্ত করুন
flutter devices
```

### সমস্যা 3: "Server connection error"
- নিশ্চিত করুন Python backend চলছে
- IP অ্যাড্রেস সঠিক কিনা চেক করুন
- Firewall সেটিংস চেক করুন

### সমস্যা 4: "Dependency errors"
```bash
flutter pub get
flutter pub upgrade
flutter clean
flutter pub get
```

---

## 📱 ফোনে ইনস্টল করার উপায়

### ধাপ 1: Developer Mode চালু করুন
- Settings → About Phone
- Build Number এ 7 বার ট্যাপ করুন
- Developer Options দেখা যাবে

### ধাপ 2: USB Debugging চালু করুন
- Settings → Developer Options
- USB Debugging ON করুন

### ধাপ 3: APK ইনস্টল করুন
```bash
flutter install
```

---

## 🚀 উৎপাদনের জন্য

```bash
# Signed Release APK
flutter build apk --release --split-per-abi

# Play Store এর জন্য App Bundle
flutter build appbundle --release
```

---

## ✅ চেকলিস্ট

- [ ] Flutter ইনস্টল করা হয়েছে
- [ ] Android Studio ইনস্টল করা হয়েছে
- [ ] Python Backend চলছে
- [ ] API URL সঠিক
- [ ] Device সংযুক্ত
- [ ] Pub dependencies ডাউনলোড হয়েছে

সব কিছু ঠিক থাকলে `flutter run` করুন! 🚀

---

**Happy Trading!** 📈
