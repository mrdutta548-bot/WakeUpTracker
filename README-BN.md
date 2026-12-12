# Wake Up Tracker — Android Project

এটি একটি native Android project। APK এই ZIP-এর মধ্যে আগে থেকে নেই; GitHub Actions দিয়ে APK build হবে।

## কী কী আছে
- প্রতিদিনের YES / NO check-in
- মাসভিত্তিক calendar (YES সবুজ, NO লাল)
- ভবিষ্যতের তারিখ lock; আগের তারিখ শুধু দেখা যাবে
- ফোনে local data save
- প্রতিদিনের notification reminder; সময় Change বাটন দিয়ে বদলানো যাবে
- মাসিক YES/NO count এবং on-time rate

## APK বানানোর নিয়ম (ফোন থেকেও করা যায়)
1. GitHub-এ একটি নতুন repository তৈরি করো।
2. এই project-এর সব ফাইল repository-তে upload করো (ZIP extract করে)।
3. `Actions` tab-এ গিয়ে **Build Wake Up Tracker APK** workflow খুলো।
4. `Run workflow` চাপো।
5. Build শেষ হলে নিচের **Artifacts** থেকে `Wake-Up-Tracker-debug-APK` download করো।
6. Artifact ZIP extract করলে `app-debug.apk` পাবে। Android-এ সেটি install করো।

## Android Studio
Project folder-টি Android Studio-তে Open করে Gradle sync করলেও build করা যাবে।

## গুরুত্বপূর্ণ
- প্রথমবার চালুর সময় notification permission Allow করতে হবে।
- Reminder-এর default time 7:00 AM; Change বাটন দিয়ে নিজের সময় সেট করা যাবে।
- Android-এর battery optimization / device-specific background restrictions reminder দেরি করাতে পারে।
- GitHub Actions যে APK তৈরি করবে সেটি debug-signed APK; নিজের ব্যক্তিগত ব্যবহারের জন্য। Public distribution-এর আগে release signing ও app privacy review দরকার।
- Data ফোনের app storage-এ থাকে। App uninstall করলে data মুছে যেতে পারে; এখন cloud sync নেই.
