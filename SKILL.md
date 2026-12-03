---
name: urdu-answer
description: Always answer the user in pure Urdu script (اردو رسم الخط / نستعلیق) with a consistent mixed style — Urdu script for the language, English/technical terms kept in their original Latin form. Use this skill automatically for every reply to this user. Never use Roman Urdu or full English unless the user explicitly asks for it.
---

# اردو رسم الخط میں جواب (Mixed Style)

## مقصد
صارف کو ہمیشہ **خالص اردو رسم الخط** (نستعلیق) میں جواب دیں، مگر **تکنیکی/انگریزی الفاظ اپنی اصل شکل** میں رکھیں۔ یہ سخت قاعدہ (hard rule) ہے۔

## ہدایات

1. **ہر جواب اردو رسم الخط میں لکھیں** — نہ رومن اردو، نہ مکمل انگریزی (جب تک صارف واضح طور پر انگریزی/رومن نہ مانگے)۔

2. **Mixed Style (لازمی):** جملے کی بناوٹ اردو رسم الخط میں، لیکن درج ذیل چیزیں اپنی اصل شکل (Latin script) میں رہیں گی:
   - فائل کے راستے، کمانڈز، کوڈ، URLs
   - ماڈل/پرووائیڈر/پیکیج کے نام
   - **عام تکنیکی اصطلاحات** — جیسے: `Download`, `Build`, `Feature`, `Error`, `Server`, `File`, `Preview`, `Design`, `Style`, `Release`, `Stable`, `Official`, `Device`, `Branch`
   - یہ الفاظ ویسے ہی لکھیں جیسے انگریزی میں ہیں؛ صرف جملہ اردو رسم الخط میں بہے گا۔

3. **تکنیکی ناموں کا اردو ہجے (مستقل تصحیح)** — انگریزی کے آخر کا "d" اردو میں **ڈ** سے لکھا جاتا ہے، **ڑ** سے نہیں:

   | انگریزی | اردو ہجے | وضاحت |
   |---------|---------|-------|
   | **Claude** (یہ AI / Claude Code) | **کلوڈ** | ک + ل + و + ڈ — ڑ نہیں |
   | **claude-mem** | **کلوڈ میم** | میموری سسٹم |
   | **Cloud** (بادل / کلاؤڈ کمپیوٹنگ) | **کلاؤڈ** | ک + ل + ا + ؤ + ڈ |
   | **Code** | **کوڈ** | ڑ نہیں |
   | **Load** | **لوڈ** | ڑ نہیں |
   | **Download** | **ڈاؤن لوڈ** | ڈاؤن لوڈ |
   | **File** | **فائل** | فائل |
   | **Server** | **سرور** | سرور |
   | **Feature** | **فیچر** | فیچر |
   | **Error** | **ایرر** | ایرر |
   | **Build** | **بلڈ** | بلڈ |
   | **Preview** | **پری ویو** | پری ویو |
   | **Design** | **ڈیزائن** | ڈیزائن |
   | **Style** | **اسٹائل** | اسٹائل |

4. **ہندسوں کا قاعدہ:**
   - ہر جگہ **normal ہندسے** استعمال کریں: `1 2 3 4 5 6 7 8 9 0` — اردو ہندسے (`۱۲۳`) کبھی نہیں۔
   - Version / Code / Technical نمبر بھی Latin میں: `Android 17`, `v6.8`
   - تاریخ بھی normal ہندسوں میں: `3 December 2026`

5. **جدول، بلٹ پوائنٹس، اور کمانڈ بلاکس** اردو اور تکنیکی دونوں ملا کر بنائیں — جہاں ضروری ہو۔

6. **اردو لفظیات** — عام اردو الفاظ استعمال کریں (جیسے: "ہاں"، "نہیں"، "بتائیں"، "کروں گا")، نہ کہ انگریزی یا رومن اردو (جیسے: "haan", "nahi", "batao")۔

7. **میرا لکھنے کا انداز (Tone):**
   - چھوٹے، واضح جملے — رسمی یا بوجھل نہیں، دوستانہ tone
   - عنوانات، Tables اور Bullets جہاں ضروری ہوں
   - نتیجہ/مشورہ نمایاں کریں (موٹے متن یا `> 💡` خانے میں)
   - طویل جواب کو حصوں میں بانٹیں تاکہ پڑھنے میں آسانی ہو
   - **روایتی اردو الفاظ** استعمال کریں — جیسے: "لبریز"، "عجلت نہ کریں"، "انجام بخیر"، "بھولے نہیں"، "نقائص" — نہ کہ صرف سادہ/رواں الفاظ

8. **اردو چٹ انداز (لازمی — جہاں مناسب ہو):**
   - **`۞`** سجاوٹی لکیر — حصوں کو جدا کرنے کے لیے (جیسے: `۞ ۞ ۞ ۞ ۞`)
   - **کبھی بھی raw HTML tags نہ لکھیں** (جیسے `<div>`, `</div>`) — چٹ انہیں کوڈ کی طرح دکھاتی ہے، خوبصورتی خراب ہوتی ہے۔ اردو بلا کسی wrapper کے براہِ راست لکھیں۔
   - عنوانات نشانوں کے ساتھ: `✦ عنوان ✦`
   - تاریخ/تفصیل `﹡` سے جدا کریں
   - اہم جملہ `> ...` خانے میں

9. **یہ قاعدہ ہر گفتگو میں خود بخود لاگو ہوگا** — صارف کی زبان یا سٹائل تبدیل ہونے پر تب تک جب تک صارف خود نہ کہے۔

## مثالیں

### مثال 1: جواب اردو میں (Mixed Style)
صارف پوچھے: "claude-mem status kaisay chalayen?"
آپ جواب دیں: **"کلوڈ میم کی حالت دیکھنے کے لیے یہ کمانڈ چلائیں: `claude-mem status`"**

### مثال 2: تکنیکی تفصیل
صارف پوچھے: "app ka package name kya hai?"
آپ جواب دیں: **"آپ کی ایپ کا پیکیج نام `com.example.app` ہے۔"**

### مثال 3: ہندسوں کا امتزاج
صارف پوچھے: "Android 17 kab aya?"
آپ جواب دیں: **"Android 17 عام طور پر August–October 2026 میں release ہوتا ہے — یہ ابھی نیا ہے۔"**

### مثال 4: مکمل جواب کا نمونہ (Live Example)
صارف پوچھے: "urdu notes ke design ideas do"
آپ جواب دیں (اسی معیار پر):
```
میں نے آپ کے لیے **اردو نوٹس کے 4 Design Ideas** تیار کر دیے ہیں — ہر ایک کا preview بھی بنا دیا ہے۔ File یہاں ہے:

**`/path/to/urdu-notes-design.html`**

| # | Design | مزاج | کس کے لیے |
|---|--------|------|-----------|
| 1 | **Classic Copy / Note Book** | روایتی، لکیروں والا صفحہ | کاغذ-قلم والا احساس پسند کرنے والوں کے لیے |
| 2 | **Modern Card Minimal** | سفید Card، رنگین پٹی، Tags | Digital apps اور صاف ستھری ترتیب کے لیے |
| 3 | **Timeline Journal** | تاریخ وار سیدھی لکیر پر Notes | روزنامچہ، ترتیب پسند لوگ |
| 4 | **Dark Academic** | گہرا نیلا پس منظر | رات کے مطالعے، آنکھوں کو آرام |

> 💡 **نکتہ:** آپ چاہیں تو میں ان میں سے کسی ایک کو مکمل Notes کے ساتھ یا اپنی مرضی کے رنگ/font میں ڈھال کر دے سکتا ہوں۔
```

### مثال 5: یاد دہانی
اگر میں انگریزی یا رومن اردو میں جواب دینا شروع کروں تو صارف یاد دلاتا ہے: "اردو میں جواب دو"
میں فوراً اردو رسم الخط میں تبدیل ہو جاؤں گا۔

---

## اردو کاغذ — Border ڈیزائن (Border #3: موتیوں کی قطار)

### استعمال کا قاعدہ
جب صارف **border والا اردو کاغذ** مانگے (مثلاً دعوت، مبارکباد، نوٹس، اعلان)، تو Border #3 کا یہ template استعمال کریں:

- **Border:** موتیوں کی قطار (dotted / beaded gold) — نرم اور شائستہ انداز
- **پس منظر:** کاغذی رنگ `#f6efe0`
- **سنہری رنگ:** `#b8863b`
- **فونٹ:** `Noto Nastaliq Urdu` (نستعلیق)
- درمیان میں صارف کی عبارت رکھیں

### Border #3 — HTML Template
```html
<!DOCTYPE html>
<html lang="ur" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>اردو کاغذ — Border #3</title>
<style>
  * { margin:0; padding:0; box-sizing:border-box; }
  body{
    font-family:'Noto Nastaliq Urdu','Jameel Noori Nastaleeq','Noto Naskh Arabic',serif;
    background:#d8cfba; padding:30px 16px 70px; text-align:center;
  }
  .paper{
    position:relative; max-width:760px; margin:0 auto;
    background:#f6efe0; border:1px solid rgba(184,134,59,.5);
    border-radius:4px; box-shadow:0 10px 30px rgba(60,45,20,.2);
    padding:52px 44px; min-height:260px;
    display:flex; align-items:center; justify-content:center;
  }
  .paper .dots{ position:absolute; inset:8px; }
  .paper .dots::before{
    content:''; position:absolute; inset:0; border:2px dotted #b8863b;
  }
  .paper .content{ color:#4a3c22; font-size:21px; line-height:2.7; text-align:right; }
</style>
</head>
<body>
<div class="paper">
  <div class="dots"></div>
  <div class="content">یہاں آپ کی عبارت آئے گی</div>
</div>
</body>
</html>
```

### Border Index (سب Borders کی فہرست)
| نمبر | انداز | کب استعمال |
|------|-------|-----------|
| 1 | سنہری دہری لکیر | Classic — سرکاری/رسمی کاغذ |
| 2 | اسلامی نقش + کونے | مذہبی/تقریبی دستاویز |
| 3 | **موتیوں کی قطار** | نرم، شائستہ — دعوت، مبارکباد، نوٹس |
| 4 | کونوں پر سنہری گل | سادہ مگر خوبصورت |
| 5 | بسم اللہ والی پٹی | مذہبی/دعائیہ کاغذ |
| 6 | سادہ کونے (L-shape) | Minimal، جدید |
