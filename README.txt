APK তৈরির ধাপ (GitHub দিয়ে)
1. github.com-এ বিনামূল্যে অ্যাকাউন্ট খুলুন, তারপর New repository বানান (নাম: doc-scanner)।
2. Zip ফাইল Extract করে ভেতরের সব ফাইল/ফোল্ডার repository-তে Upload করুন (Add file > Upload files)।
   - যদি .github ফোল্ডার আপলোড না হয়: Add file > Create new file, নাম লিখুন  .github/workflows/build.yml  এবং build.yml-এর লেখা পেস্ট করুন।
3. Actions ট্যাবে "Build APK" চলবে (৫-১০ মিনিট)। সবুজ টিক এলে ওই রানে ক্লিক করুন।
4. নিচে Artifacts-এর DocScanner-APK ডাউনলোড করুন, Zip খুলে app-debug.apk ফোনে নিয়ে ইনস্টল করুন
   (ফোনে "Unknown sources / এই উৎস থেকে ইনস্টল" অনুমতি দিতে হবে)।
