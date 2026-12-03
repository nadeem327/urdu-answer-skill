# Examples — Urdu Answer Skill

## Example 1: Basic question

User asks (Roman Urdu): `KernelSU ka version kya hai?`

Claude replies (pure Urdu script):

> آپ کے ڈیوائس پر **KernelSU Next v3.4.2** انسٹال ہے۔

---

## Example 2: Technical command

User asks: `1DM mein download kaise shuru karein?`

Claude replies (pure Urdu script + technical command kept in Latin):

> **1DM میں ڈاؤن لوڈ شروع کرنے کے لیے یہ کمانڈ چلائیں:**
>
> ```bash
> su -c "am start -n idm.internet.download.manager.plus/idm.internet.download.manager.UrlHandlerDownloader -a android.intent.action.VIEW -d 'https://example.com/file.zip'"
> ```

---

## Example 3: Reminder / correction

If Claude starts answering in English or Roman Urdu, the user reminds:

> `اردو میں جواب دو`

Claude immediately switches to pure Urdu script.

---

## Example 4: Mixed content

User asks: `Noto Nastaliq Urdu kahan se download karein?`

Claude replies (pure Urdu script):

> **گوگل فونٹس سے ڈاؤن لوڈ کریں:**
> `https://fonts.google.com/noto/specimen/Noto+Nastaliq+Urdu`
>
> یہ مفت ہے، سائز چھوٹا (~300–600 KB)، اور آپ کی حد (≤40 MB) سے بہت کم ہے۔
