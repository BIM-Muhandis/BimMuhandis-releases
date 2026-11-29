# BIM Muhandis MCP — oxirgi versiya

## 1.16.0 (29.11.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- SOLIDWORKS ulagichi (lenta paneli) yuklanmasligi tuzatildi: ulagich yo'li endi to'g'ri yoziladi va bo'sh joysiz papkadan yuklanadi, «Запуск» belgisi o'zi yoqiladi
- Claude Desktop Microsoft Store'dan o'rnatilgan kompyuterlarda ulagichlar ro'yxati endi haqiqiy reyestrga yoziladi (ilgari faqat Claude ichida ko'rinar edi — SOLIDWORKS va boshqa dasturlarga yetib bormasdi)
- lentada «BIM Muhandis» yorlig'ida «BIM Muhandis» tugmasi va MCP holati: yashil «MCP: yoniq» va qizil «MCP: o'chiq» tugmalari — joriy holat tugmasi bosilgan ko'rinadi; SOLIDWORKS ochilganda MCP doim yoniq («Jurnal» va «Saqlash nuqtasi» tugmalari olib tashlandi — ular BIM Muhandis oynasi ichida)
- yangilangach SOLIDWORKS'ni qayta oching
- SOLIDWORKS — tez va aniq ishlash: sw_quick_part (tayyor shakllar bitta chaqiruvda — plastina, flanes, pog'onali val, vtulka, quti, L-burchak; hajm formula bilan tekshiriladi), sw_analyze (modelning to'liq tahlili bitta chaqiruvda: massa, gabarit, xatolar, aniqlanmagan eskizlar, geometriya), sw_part_to_drawing (detal → GOST chizma → o'lchamlar → PDF/DWG bitta chaqiruvda); tayyor buyruqlar (bm_scripts): sw_detal, sw_chizma, sw_tahlil; skriptlar: bm_mx_sw_holat, bm_mx_sw_chizma_pdf, bm_mx_sw_step_pdf
- sw_sketch_fully_define — eskizni to'liq aniqlash (boshqaruvchi o'lchamlar avtomatik, chizmaga o'tadi)
- sw_new / sw_open / sw_activate dan keyin TARGET_CHANGED chiqmaydi
- SOLIDWORKS Simulation — mustahkamlik hisobi bitta chaqiruvda (sw_sim_static): mahkamlash, bosim (MPa) va kuch (N), to'r, hisob; natija — eng katta kuchlanish (MPa), ko'chish (mm), zaxira koeffitsiyenti va rangli epyura rasmi; sw_sim_results (kuchlanish / ko'chish / deformatsiya epyuralari), sw_sim_list
