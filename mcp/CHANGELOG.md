# BIM Muhandis MCP — oxirgi versiya

## 1.21.2 (03.12.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- Blackmagic'ning rasmiy Resolve MCP'si (Studio 21) bilan solishtirilib kamchiliklar tuzatildi — istalgan dvr_* Resolve yopiq bo'lsa uni fonda o'zi ochadi
- dvr_trim — klip boshini/oxirini kadrgacha aniq kesish (API'da trim yo'q: zaxira timeline, klip va audiosi qayta qo'yiladi, natija o'lchanib 1 kadrlik farq o'zi tuzatiladi; ripple | keep_start | keep_end)
- dvr_item mute — klip ovozini o'chirish/qaytarish
- dvr_color bw (oq-qora, Color sahifasida tahrirlanadi) va luts (o'rnatilgan LUT'lar)
- dvr_api_docs — Resolve'ning o'z skript API hujjatidan qidirish
- dvr_project list — saqlanmagan (faqat xotiradagi) loyihani aytadi
- papkadan import tabiiy tartibda (1, 2, … 10)
- dvr_items — kadr va soniya
- render oldidan loyiha saqlanadi, folder: source — kliplar yoniga eksport
- Resolve ochilishidagi «Software Update» oynasi API'ni to'sib qo'yardi — endi «×» bilan o'zi yopiladi (Skip/Download tanlanmaydi, yangilanish borligi aytiladi)
- loyiha yuklanmagan (Project Manager turgan) holatda import/timeline amallari jim ishlamay qolardi — endi aniq xato va loyihalar ro'yxati qaytadi
- dvr_trim: bog'langan audio ham to'g'ri qayta qo'yiladi, xatoda zaxira timeline'ga o'tiladi (jonli sinovda: 69→45 kadr, keyingi klip surildi, 500→452 kadr keep_start)
