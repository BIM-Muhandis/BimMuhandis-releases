# BIM Muhandis MCP — oxirgi versiya

## 1.49.0 (24.12.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- BIM Muhandis plaginining yangi versiyasi bilan birga ishlashga tayyorlandi — plagindagi «AI yordamchi» MCP alohida o'rnatilmagan kompyuterda ham shu ochiq Revit bilan ishlay oladi
- MCP o'rnatilgan bo'lsa, avvalgidek uning o'zi ishlatiladi: bitta Revit'da ikki ulagich bir vaqtda ochilib, buyruqlar adashib ketmaydi
- plagin orqali ochilganda litsenziya bir marta — plaginniki so'raladi
- juda chuqur yoki buzilgan JSON matni Revit'ni yopib yubormaydi — aniq xato chiqadi
- kolonna va rigel armaturasini AI oynasiz, bitta amalda to'liq quradi: bo'ylama sterjenlar, nahlyost, xomut va vypusklar — plagin oynasidagi qoidalar bilan
- kolonna nahlyosti beton sinfi bo'yicha: В20 — 52d, В25 — 45d, В30 — 40d; tekshiruvlar ham har kolonnani o'z betoni bo'yicha baholaydi
- armaturani almashtirishda yangisi qurilmasa eskisi joyida qoladi, eskisining ustiga ikkinchi marta qo'yilmaydi; o'chirishdan oldin model saqlab olinadi
- AI plagin buyrug'ining natijasini ko'radi — nima qurildi, nima qolib ketdi — va plagin oynasidagi tugmalarni o'zi bosa oladi
- LIRA: kuch va armatura birliklari aniq o'qiladi va aytiladi, seysmik birikmalar va o'z og'irligi to'g'rilandi, Revit'dagi armatura LIRA talabi bilan burchak sterjenlari va nahlyostni hisobga olib solishtiriladi
- uzun ro'yxatlar indamay qirqilmaydi: jami nechtaligi va davomi aytiladi
- buyruqda noto'g'ri yozilgan parametr bajarishdan oldin rad etiladi va to'g'ri nomi taklif qilinadi
- poydevor himoya qatlami ostidagi tayyorlovga qarab 35 yoki 70 mm, peremichka tayanishi 350 mm
- qulflangan kompyuterni saytdan boshqarish tuzatildi — ikki monitorli kompyuterda sayt endi Windows PIN maydoni chiqadigan asosiy monitorni ko'rsatadi va boshqaradi (ilgari 2-monitor ochiq bo'lsa, bo'sh qora ekran ko'rinar, bosishlar ham o'sha yoqqa ketardi)
- saytda «Qulfni ochish» maydoni: PIN yoki parolni telefon, planshet yoki boshqa kompyuterdan bitta joyga yozasiz, kompyuter qulf ekranini o'zi uyg'otib kiritadi (matn hech qayerda saqlanmaydi)
- qulf paytida monitor o'chib tasvir qoraymaydi, aloqa jim qolsa o'zi qayta ulanadi
- «Qulflangan ekran» xizmatini yangilash endi faqat xizmat haqiqatan o'zgarganda so'raladi
- «Maxfiy» rejimda ikki tanlov: «Ish davomida» (saytda 5 daqiqa ish bo'lmasa yoki aloqa uzilsa, ekran o'zi ochiladi, 30 soniya oldin ogohlantiradi) va «Ruxsat bermaguncha» (siz ochmaguningizcha yopiq turadi, sayt yopilsa ham); kompyuter oldida Windows'ni bloklab, PIN bilan kirsangiz ham ochiladi
- qulf ekranining tasviri uzilib qolsa, yordamchi qayta ulanaveradi (ilgari bir marta urinardi)
- YouTube kanal postlari — yangi yt_posts: kanal postlari ro'yxati (layklar, izohlar va 2026-12-21 dan ko'rsatilishlar soni), postni ko'rish, matnli yoki 1–10 rasmli post e'lon qilish, matnini tahrirlash va o'chirish (har biri tasdiq bilan; YouTube Data API posts — hozircha Google tasdiqlagan loyihalarda ochiq, hammaga 2027-yilda)
- Threads trendlari — yangi threads_trends: AQSH, Yaponiya, Braziliya, Tayvan va Vyetnamdagi trend mavzulari hamda ularning eng yaxshi va eng yangi postlari
- Threads'ga «AI info» belgisi bilan e'lon qilish (threads_publish ai_label); link sifatida Threads post havolasi berilsa iqtibos post bo'lib chiqadi; threads_auth holatida 2027-03-22 dagi o'zgarish (Threads API faqat ochiq va 18 yoshdan katta profillar uchun) eslatiladi
- Telegram — tgu_history since: belgilangan vaqtdan keyingi hamma xabarlar bir chaqiruvda («kechadan beri nima yozishdi?»)
