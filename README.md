# Wellness — 2-tur qandli diabet nazorati (beta)

Wellness — 2-tur qandli diabet bilan yashovchilar uchun o'zbek (lotin va kirill) va rus tillaridagi yordamchi sayt.

## Saytda nimalar bor

- Telefon raqami bilan kirish (beta: kod ekranda ko'rsatiladi)
- Profil: dastlabki sog'liq ma'lumotlari (hammasi ixtiyoriy)
- Qand kundaligi, 7 va 30 kunlik grafiklar, past va yuqori qand ogohlantirishlari
- Dori, insulin va qand o'lchash jadvali: 5 daqiqa oldin eslatma, vaqtida budilnik
- "Natijalar": birinchi kun bilan solishtirish, vazn, bosim, HbA1c
- O'zbek taomlari va non birligi hisoblagichi
- Ramazon bo'limi: shaxsiy maslahatlar
- Yaqinlar (Telegram taklif havolasi), shifokor va shifokor kabineti
- Telegram xabarlari oynasi (bot qanday xabar yuborishini ko'rsatadi)
- Kunduzgi va tungi rejim, 4 xil shrift o'lchami, obuna tariflari

Beta versiyada ma'lumotlar foydalanuvchi brauzerida saqlanadi. Telegram bot va server keyingi bosqichda ulanadi.

---

## GitHub Pages'ga joylash (10 daqiqa)

1. **github.com** saytiga kiring va hisob oching (yoki o'z hisobingizga kiring).
2. O'ng yuqoridagi **+** belgisini bosing → **New repository**.
   - Repository name: `wellness`
   - **Public** ni tanlang
   - **Create repository** ni bosing.
3. Ochilgan sahifada **uploading an existing file** havolasini bosing.
4. Shu uchta faylni sudrab tashlang: `index.html`, `robots.txt`, `README.md`.
5. Pastdagi **Commit changes** tugmasini bosing.
6. Yuqoridagi **Settings** → chap menyudan **Pages** ni oching.
7. **Source**: *Deploy from a branch*. **Branch**: `main`, papka: `/ (root)` → **Save**.
8. 1–2 daqiqa kuting va sahifani yangilang. Tepada manzil chiqadi:
   `https://FOYDALANUVCHI-NOMINGIZ.github.io/wellness/`

Shu manzilni do'stlaringizga yuboring yoki QR kod qilib slaydga qo'ying.

Saytni yangilash uchun: repozitoriyada `index.html` ni oching → qalam belgisi yoki **Add file → Upload files** orqali yangi faylni yuklang → **Commit changes**.

---

## Google qidiruviga qo'shish

1. **search.google.com/search-console** ga kiring.
2. **Add property** → **URL prefix** → sayt manzilingizni kiriting (`https://.../wellness/`).
3. Tasdiqlash usuli: **HTML tag**. Google bergan `<meta name="google-site-verification" ...>` qatorini nusxalang.
4. GitHub'da `index.html` ni tahrirlang va shu qatorni `<head>` ichiga, `<title>` qatoridan keyin qo'ying → **Commit changes**.
5. 1–2 daqiqadan keyin Search Console'da **Verify** ni bosing.
6. Yuqoridagi qidiruv qatoriga sayt manzilini yozing → **Request indexing**.

Google saytni qidiruvga qo'shishi uchun odatda bir necha kundan bir necha haftagacha vaqt ketadi. Tezlashtirish uchun sayt havolasini Telegram kanallarida, ijtimoiy tarmoqlarda va boshqa saytlarda ulashing.

Keyinchalik o'z domeningizni (masalan, `wellness.uz`) olsangiz, uni **Settings → Pages → Custom domain** orqali ulash mumkin.

---

## Muhim

Wellness tibbiy maslahat bermaydi va dori dozasini hisoblamaydi. Taomlardagi uglevod raqamlari va Ramazon maslahatlari taxminiy bo'lib, haqiqiy bemorlarga taqdim etishdan oldin shifokor tomonidan tekshirilishi kerak.
