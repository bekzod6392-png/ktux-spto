# КТУХ

Ko'tarma transport uskunalarining ta'miri va texnik ko'riklarini yuritish ilovasi (o'zbek tilida). Ilova `index.html` faylida, `fayl.html` Telegram ichidan fayl saqlash uchun, o'rnatish yoki yig'ish shart emas.

## Imkoniyatlari
- Yillik va oylik ROT, ta'mir holati, Forma 5 (Excel)
- Nuqsonlar ro'yxati va dalolatnoma (Word)
- TMB me'yorlari, ehtiyot qismlar va chizmalar
- QTK/TTK ko'riklari, himoya vositalari, bilimlar sinovi
- Eslatmalar, smena va ish grafigi

## Saytni yoqish (GitHub Pages)
1. **Settings → Pages** ni oching.
2. **Source**: *Deploy from a branch*, **Branch**: `main`, `/ (root)`, keyin **Save**.
3. Bir necha daqiqadan so'ng shu sahifada sayt havolasi chiqadi.

## Ma'lumotlar
- Repozitoriyda faqat kod bor, ma'lumot yo'q.
- GitHub Pages'da ma'lumot shu brauzerning o'zida saqlanadi: boshqa qurilma yoki hamkasb uni ko'rmaydi.
- Sahifa pastidagi **«Nusxadan tiklash»** ma'lumot faylini yuklaydi, **«Nusxani yuklab olish»** zaxira nusxa beradi.
- Umumiy baza (Google Apps Script) manzili kiritilgan bo'lsa, Telegram ichida ochilganda ma'lumot hamkasblar o'rtasida umumiy bo'ladi. Kirish Telegram imzosi va ilova egasi bergan rol bo'yicha tekshiriladi.
- Oddiy brauzerda (umumiy bazasiz) kirish huquqi tekshirilmaydi, unda faqat shu brauzerga yuklangan ma'lumot ko'rinadi. Telefonga kunlik xabar ham kelmaydi.
- Telegram ichida (Mini App) ochilganda ma'lumot Telegram'ning o'z xotirasida turadi. Excel va Word fayllar `fayl.html` orqali telefon brauzerida saqlanadi, fayl serverga yuborilmaydi.
- `KTUX_malumotlar*.json` fayllarini bu yerga **yuklamang**: ularda xodimlarning shaxsiy ma'lumotlari bor.

Claude artifact ichida ochilsa, ilova umumiy bazadan foydalanadi.
