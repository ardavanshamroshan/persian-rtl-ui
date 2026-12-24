<div align="center">
  <img src=".github/readme/banner.png" alt="Persian RTL UI" width="100%">
</div>

<p align="center"><a href="README.md" lang="en" dir="ltr">English guide</a></p>

<h1 dir="rtl" lang="fa">ویرایش محتوای فارسی و اصلاح رابط کاربری راست‌به‌چپ</h1>

<p dir="rtl" lang="fa">با یک بار نصب <a href="persian-rtl-ui/SKILL.md">این مهارت</a> می‌توانید متن فارسی را ویرایش کنید، چیدمان صفحه را اصلاح کنید یا هر دو کار را با هم انجام دهید. نام مهارت همچنان <code dir="ltr">$persian-rtl-ui</code> است.</p>

<h2 dir="rtl" lang="fa">نصب</h2>

<p dir="rtl" lang="fa">اگر <bdi dir="ltr">Node.js</bdi> نصب است، دستور زیر را یک بار در پوشهٔ پروژه اجرا کنید. سپس در کدکس گفت‌وگوی تازه‌ای باز کنید. اگر قبلاً مهارت را دستی نصب کرده‌اید، همان نسخه را به‌روز کنید.</p>

```sh
npx skills add ardavanshamroshan/persian-rtl-ui --skill persian-rtl-ui --agent codex
```

<details>
<summary dir="rtl" lang="fa">نصب دستی یا به‌روزرسانی کدکس</summary>

<p dir="rtl" lang="fa">اگر تغییری در نسخهٔ قبلی داده‌اید، ابتدا نسخهٔ پشتیبان بگیرید. دستورها را در پوشه‌ای تازه اجرا کنید تا هر دو راهنما همراه مهارت کپی شوند.</p>

```sh
git clone https://github.com/ardavanshamroshan/persian-rtl-ui.git
cd persian-rtl-ui
mkdir -p "$HOME/.codex/skills"
cp -R persian-rtl-ui "$HOME/.codex/skills/"
```

</details>

<details>
<summary dir="rtl" lang="fa">کرسر</summary>

<p dir="rtl" lang="fa"><a href="rules/persian-rtl-ui.mdc">فایل قاعده</a> را در پوشهٔ <code dir="ltr">.cursor/rules/</code> پروژه قرار دهید. این فایل هر دو راهنما را در بر دارد. هنگام استفاده، نام <code dir="ltr">@persian-rtl-ui</code> و حالت دلخواه را بنویسید.</p>

</details>

<h2 dir="rtl" lang="fa">روش استفاده</h2>

<p dir="rtl" lang="fa">حالت دلخواه را بعد از نام مهارت بنویسید. می‌توانید درخواستتان را به فارسی هم بنویسید. اگر فقط نام حالت را وارد کنید، مهارت بخش انتخاب‌شده را بررسی می‌کند. اگر بخشی انتخاب نشده باشد، می‌پرسد چه چیزی را بررسی کند.</p>

<h3 dir="rtl" lang="fa">محتوای فارسی</h3>

```text
$persian-rtl-ui persian content
```

<p dir="rtl" lang="fa">طبق <a href="persian-rtl-ui/references/persian-content.md">شیوه‌نامهٔ نگارش</a>، دستور زبان، املا، نیم‌فاصله و نشانه‌گذاری درس‌ها را اصلاح کن. اصطلاحات را یکدست کن و چیدمان و کدها را تغییر نده.</p>

<h3 dir="rtl" lang="fa">رابط کاربری راست‌به‌چپ</h3>

```text
$persian-rtl-ui persian rtl ui
```

<p dir="rtl" lang="fa">طبق <a href="persian-rtl-ui/references/rtl-ui.md">راهنمای رابط کاربری</a>، جای نماد جست‌وجو و شماره‌های فهرست را در نمایش موبایل اصلاح کن. متن درس‌ها را تغییر نده.</p>

<h3 dir="rtl" lang="fa">هر دو</h3>

```text
$persian-rtl-ui both
```

<p dir="rtl" lang="fa">متن و چیدمان درس‌های فارسی را بررسی کن. ایرادهای نگارشی و مشکلات رابط کاربری را جداگانه گزارش کن. فعلاً فایلی را تغییر نده.</p>

<h2 dir="rtl" lang="fa">نمونهٔ ویرایش متن</h2>

<p dir="rtl" lang="fa"><strong>پیش از ویرایش</strong> — در صورتی که درخواست ها معتبر نباشند، پیام خطا نمایش داده می شود.</p>
<p dir="rtl" lang="fa"><strong>پس از ویرایش</strong> — اگر درخواست‌ها معتبر نباشند، پیام خطا نمایش داده می‌شود.</p>

<h2 dir="rtl" lang="fa">نمونهٔ چیدمان در موبایل</h2>

<p dir="rtl" lang="fa">این دو تصویر از <a href="https://ardavanshamroshan.github.io/system-design/fa/fundamentals/big-o">درس طراحی سیستم</a> در عرض ۳۷۵ پیکسل گرفته شده‌اند. نماد جست‌وجو حالا وسط دکمه است و خط نقل‌قول در سمت راست دیده می‌شود. شماره‌های فارسی هم از لبهٔ صفحه فاصله دارند.</p>

<table dir="rtl" lang="fa">
<tr><th>پیش از اصلاح</th><th>پس از اصلاح</th></tr>
<tr><td><img src="assets/before.png" width="300" alt="شماره‌های فهرست به لبهٔ صفحه چسبیده‌اند."></td><td><img src="assets/after.png" width="300" alt="شماره‌های فارسی و خط نقل‌قول در حاشیهٔ سمت راست قرار دارند."></td></tr>
</table>

<h2 dir="rtl" lang="fa">ترکیب فارسی و انگلیسی</h2>

<p dir="rtl" lang="fa">برای نصب <bdi dir="ltr">FastAPI &gt;= 0.100</bdi>، دستور زیر را اجرا کنید.</p>

```sh
pip install "fastapi>=0.100"
```

<p dir="rtl" lang="fa">در جملهٔ بالا، نام بسته، عملگر و شمارهٔ نسخه با هم از چپ به راست خوانده می‌شوند. ویرگول فارسی بیرون از این عبارت قرار می‌گیرد.</p>

<p dir="rtl" lang="fa">این مهارت با <a href="LICENSE">مجوز <bdi dir="ltr">MIT</bdi></a> منتشر شده است.</p>
