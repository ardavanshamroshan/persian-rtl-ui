<div align="center">
  <img src=".github/readme/banner.png" alt="Persian RTL UI" width="100%">
</div>

<p align="center"><a href="README.md" lang="en" dir="ltr">English guide</a></p>

<h1 dir="rtl" lang="fa">راهنمای رابط کاربری فارسی</h1>

<p dir="rtl" lang="fa">با این <a href="persian-rtl-ui/SKILL.md">مهارت کدکس</a> یا <a href="rules/persian-rtl-ui.mdc">قاعدهٔ اختیاری کرسر</a> می‌توانید چیدمان صفحات فارسی و مستندات دوزبانه را بررسی و اصلاح کنید. متن فارسی راست‌به‌چپ خوانده می‌شود و ترتیب نویسه‌های کد، مسیر فایل‌ها و شمارهٔ نسخه‌ها هنگام نمایش و کپی حفظ می‌شود.</p>

<h2 dir="rtl" lang="fa">نمونهٔ واقعی</h2>

<p dir="rtl" lang="fa">این دو تصویر از <a href="https://ardavanshamroshan.github.io/system-design/fa/fundamentals/big-o">درس طراحی سیستم</a> در عرض ۳۷۵ پیکسل گرفته شده‌اند. پس از اصلاح، خط نقل‌قول در سمت راست قرار دارد، شماره‌های فارسی از لبهٔ صفحه فاصله دارند و فاصلهٔ بین سطرها بیشتر شده است.</p>

<table dir="rtl" lang="fa">
<tr><th>پیش از اصلاح</th><th>پس از اصلاح</th></tr>
<tr><td><img src="assets/before.png" width="300" alt="شماره‌های فهرست به لبهٔ صفحه چسبیده‌اند."></td><td><img src="assets/after.png" width="300" alt="شماره‌های فارسی و خط نقل‌قول در حاشیهٔ سمت راست قرار دارند."></td></tr>
</table>

<h2 dir="rtl" lang="fa">نصب</h2>

<p dir="rtl" lang="fa">ابتدا مخزن را دریافت کنید. اگر نسخهٔ قبلی را تغییر داده‌اید، پیش از نصب از آن نسخهٔ پشتیبان بگیرید.</p>

```sh
git clone https://github.com/ardavanshamroshan/persian-rtl-ui.git
cd persian-rtl-ui
```

<h3 dir="rtl" lang="fa">کدکس</h3>

<p dir="rtl" lang="fa">پوشهٔ مهارت را کپی کنید و در پروژهٔ موردنظر گفت‌وگوی تازه‌ای باز کنید.</p>

```sh
mkdir -p "$HOME/.codex/skills"
cp -R persian-rtl-ui "$HOME/.codex/skills/"
```

<h3 dir="rtl" lang="fa">کرسر</h3>

<p dir="rtl" lang="fa">مسیر پروژهٔ خود را جایگزین مسیر نمونه کنید و دستورهای زیر را از داخل مخزن اجرا کنید.</p>

```sh
project="/path/to/your/project"
mkdir -p "$project/.cursor/rules"
cp rules/persian-rtl-ui.mdc "$project/.cursor/rules/"
```

<p dir="rtl" lang="fa">این قاعده همیشه فعال نیست. برای استفاده از آن، در گفت‌وگو به <code dir="ltr">@persian-rtl-ui</code> اشاره کنید.</p>

<h2 dir="rtl" lang="fa">نمونهٔ درخواست در کدکس</h2>

<p dir="rtl" lang="fa"><code dir="ltr">$persian-rtl-ui</code> همهٔ صفحات فارسی را در عرض‌های ۳۲۰ و ۳۷۵ پیکسل و روی دسکتاپ بررسی کن. چیدمان منو، جست‌وجو، فهرست‌ها و متن‌های ترکیبی را در قالب‌های مشترک اصلاح کن. نشانی صفحات، کدها و چیدمان انگلیسی را حفظ کن. مستندات را دوباره بساز و بگو کدام صفحه‌ها را در هر دو زبان آزمودی و چه چیزهایی را نتوانستی بررسی کنی.</p>

<h2 dir="rtl" lang="fa">ترکیب فارسی و انگلیسی</h2>

<p dir="rtl" lang="fa">برای نصب <bdi dir="ltr">FastAPI &gt;= 0.100</bdi>، دستور زیر را اجرا کنید.</p>

```sh
pip install "fastapi>=0.100"
```

<p dir="rtl" lang="fa">در جملهٔ بالا، نام بسته، عملگر و شمارهٔ نسخه با هم از چپ به راست خوانده می‌شوند. ویرگول فارسی بیرون از این عبارت قرار می‌گیرد.</p>

<p dir="rtl" lang="fa">این مهارت با <a href="LICENSE">مجوز <bdi dir="ltr">MIT</bdi></a> منتشر شده است.</p>
