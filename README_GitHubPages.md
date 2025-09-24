MiMoCare — GitHub Pages deployment package
========================================

এই প্যাকেজটিতে আছে:
- index.html  (আপনার ওয়েবপেজ)
- .nojekyll    (GitHub Pages-এ Jekyll প্রক্রিয়া বন্ধ রাখতে ব্যবহৃত ফাইল)

নিচে ধাপে ধাপে নির্দেশাবলী (বেগে সুন্দরভাবে অনুশীলন করুন):

A) GitHub-এ নতুন একটি Repository বানানো (ওয়েব ব্রাউজার ব্যবহার করে)
1. https://github.com এ যান এবং আপনার GitHub অ্যাকাউন্টে লগইন করুন। (অ্যাকাউন্ট না থাকলে "Sign up" করে নিন।)
2. ডান উপরে + আইকনে ক্লিক করে "New repository" নির্বাচন করুন।
3. Repository name দিন, যেমন: `mimocare-site`
4. Description (ঐচ্ছিক) লিখুন।
5. Public নির্বাচন রাখুন।
6. “Add a README file” চেক করা দরকার নেই (আমরা README আলাদাভাবে আপলোড করব)।
7. Create repository ক্লিক করুন।

B) ফাইলগুলো GitHub ওয়েব UI থেকে আপলোড করা (সহজ পদ্ধতি)
1. আপনার তৈরি করা Repository খুলুন।
2. "Add file" বোতামে ক্লিক করে "Upload files" নির্বাচন করুন।
3. এখানে এই প্যাকেজ থেকে `index.html` এবং `.nojekyll` (এবং চাইলে README_GitHubPages.md) ড্র্যাগ করে আনুন।
4. নিচের Commit changes বক্সে Commit message লিখুন (ডিফল্টই চলবে) — তারপর "Commit changes" ক্লিক করুন।

C) GitHub Pages এনাবল করা
1. রিপোজিটরি পেইজে যান → উপরের ট্যাব থেকে "Settings" এ ঢুকুন।
2. বাম সাইডবারে "Pages" খুঁজুন (একেবারে নিচের দিকে হতে পারে)।
3. "Build and deployment" সেকশনে Source নির্বাচন করুন: Branch = `main` (অথবা `master` যেখানে আপনি commit করেছেন), Folder = `/ (root)`
4. Save করুন।
5. কয়েক মিনিট অপেক্ষা করুন — GitHub আপনার সাইট ডিপ্লয় করবে এবং একটি লিংক দেখাবে, উদাহরণ: `https://your-username.github.io/mimocare-site/`

D) বিকল্প — Git (কম্যান্ড লাইন) পদ্ধতি (যদি টেকি হন)
উদাহরণ ধরা হলো আপনার লোকাল কম্পিউটারে `index.html` এবং `.nojekyll` আছে:
```bash
git init
git branch -M main
git add index.html .nojekyll
git commit -m "Initial commit for GitHub Pages"
git remote add origin https://github.com/your-username/mimocare-site.git
git push -u origin main
```
তারপর Settings → Pages এ গিয়ে Source নির্বাচন করুন (main / root) — তারপর সাইট লাইভ হবে।

E) পরিক্ষা ও Troubleshooting
- যদি পেজে স্টাইল/চিত্র নাও দেখায়, চেক করুন আপনার HTML ফাইল অন্য সার্ভার থেকে CSS/JS লোড করছে কি না (আপনার ফাইলটি FlexiFunnels CDN ব্যবহার করে — সেগুলো যদি পাবলিক থাকে তবে GitHub পেজে ঠিক আসবে)।
- যদি কোনো CSS/JS বন্ধ থাকে → SingleFile এক্সটেনশন ব্যবহার করে একক HTML তৈরি করে আপলোড করুন অথবা সব assets (images/css/js) রিপোজিটরির মধ্যে রাখুন এবং path ঠিক করুন।

F) আমি সাহায্য করব
- আপনি চাইলে আমি আপনার হয়ে GitHub Repo তৈরি করে ফাইলগুলো আপলোড করে দিতে পারি — কিন্তু এর জন্য আপনাকে GitHub-এ collaborator invite দিতে হবে বা আমাকে temporary access link দিতে হবে (আমি সাধারণত এখানে করে দেব না)।
- সহজ পন্থা: আপনি ZIP ডাউনলোড করে GitHub-এ Upload files করুন — যদি কোন ধাপে আটকে যান আমি স্টেপ বাই স্টেপ নির্দেশ দিয়ে সহায়তা করবো।

**Download files (already included in the package):**
- index.html
- .nojekyll

শুভকামনা — আপনি যদি বলেন, আমি পরবর্তী ধাপে আপনাকে দেখাবো কিভাবে "Pages" সেটিংস ঠিক করতে হয় এবং কিভাবে লাইভ URL চেক করবেন।
