# Technical Notes | ملاحظات تقنية

## 1. Docker Problem | المشكلة اللي واجهتني مع Docker

**Problem:**

When I tried to build my Docker Image for the first time, I got this error:

`The Dockerfile cannot be empty`

أول مشكلة واجهتني كانت لما حاولت أعمل Docker Build، وطلع عندي خطأ إنه ملف Dockerfile فاضي، وعشان هيك ما اكتمل البناء.

**Solution:**

I checked the Dockerfile and found that it was empty. I added the required instructions, saved the file, and tried again.

`docker build -t tasktrack-java .`

After that, the image was built successfully.

رجعت فتحت ملف Dockerfile، وضفت الأوامر المطلوبة وحفظته، وبعدها جربت أعمل Build مرة ثانية ونجح معي.

**What I Learned:**

I learned that I should check and save the Dockerfile before building the image.

تعلمت إنه لازم أتأكد من محتوى Dockerfile وأحفظ أي تعديل بعمله قبل ما أبدأ الـBuild.

## 2. Git & GitHub | تجربتي مع Git وGitHub

**Problem:**

When I tried to push the project to GitHub, I got this error:

`src refspec main does not match any`

واجهتني كمان مشكلة لما حاولت أرفع المشروع على GitHub، لأنه ظهر خطأ وما قدرت أعمل Push.

**Solution:**

I found that I was using Git commands in the wrong folder. I moved to the correct project folder, created my first commit, and pushed the project to GitHub.

اكتشفت إني كنت بكتب أوامر Git من مجلد غير مجلد المشروع الصحيح. بعد ما دخلت على المجلد الصحيح وعملت أول Commit، قدرت أرفع المشروع على GitHub.

**What I Learned:**

I learned that it is important to work in the correct Git repository and use clear commit messages.

تعلمت إنه لازم أنتبه للمجلد اللي بشتغل فيه، وكمان أكتب رسالة واضحة لكل Commit عشان أعرف شو التعديلات اللي عملتها.

## 3. Conclusion | الخلاصة

This assignment helped me understand how to run a Java application using Docker and how to manage my project using Git and GitHub.

من خلال هاد الواجب، فهمت بشكل عملي كيف أحوّل مشروع Java إلى Docker Image وأشغّله داخل Container، وكيف أستخدم Git وGitHub لحفظ المشروع وتنظيم التعديلات عليه.

## 3. VPS Deployment | تجربتي مع نشر المشروع على VPS

**Problem:**

Most VPS providers needed a credit card. AWS asked for a card and more setup, and in Oracle Cloud the card country had to match the account country, so I could not finish the verification.

أول مشكلة واجهتني كانت باختيار مزود VPS. AWS بيطلب بطاقة بنكية وإعدادات أكثر، وOracle Cloud ما قدرت أكمل التحقق فيه لأنه لازم يكون بلد البطاقة نفس البلد المحدد بالحساب.

**Solution:**

I used Killercoda because it is free, does not need a card, and gives root access from the browser. Git and Docker were already installed.

استخدمت Killercoda لأنه مجاني وما بيحتاج بطاقة، وبيعطي صلاحيات Root من المتصفح، وكان فيه Git وDocker جاهزين.

**Problem:**

Killercoda does not give a normal public IP, so I could not open the application using IP:8080.

ما في IP عام بـ Killercoda، فما قدرت أفتح التطبيق مباشرة عن طريق IP:8080.

**Solution:**

I tested the application inside the server with curl and got 200 OK. Then I opened port 8080 from Traffic / Ports and got a public URL.

فحصت التطبيق من داخل السيرفر بأمر curl ورجعلي 200 OK، وبعدها فتحت البورت 8080 من Traffic / Ports وأخذت رابط عام.

**Problem:**

The session lasts about one hour, then the server and the URL are deleted.

الجلسة مدتها تقريباً ساعة، وبعدها السيرفر والرابط بيروحوا.

**Solution:**

I wrote the deployment steps in README.md, so I can run the project again quickly in a new session.

كتبت خطوات النشر بالـ README، وهيك بقدر أرجع أشغّل المشروع بسرعة بجلسة جديدة.

**What I Learned:**

I learned the difference between normal hosting and a VPS. With a VPS I have root access and can install and control everything from the terminal. Docker made the deployment easy because the project worked on the server the same way it worked on my computer.

تعلمت الفرق بين الاستضافة العادية والـ VPS. بالـ VPS عندي صلاحيات كاملة وبقدر أثبت وأتحكم بكل شي من التيرمنال. وDocker سهّل النشر لأن المشروع اشتغل على السيرفر بنفس الطريقة اللي اشتغل فيها على جهازي.