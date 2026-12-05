# BIM Muhandis MCP — oxirgi versiya

## 1.26.1 (05.12.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- Barqaror reliz — 1.23–1.26 beta'dagi hamma yangiliklar (jami ~2200 amal)
- Tejamkor rejim: AI ilovaga faqat ochiq dasturlarning asosiy hub tool'lari boradi (~31 ming → 1–7 ming token), qolgan amallar bm_find_action → bm_run_action orqali
- «Ulash» bir bosishda: Claude, ChatGPT/Codex, Copilot, Cursor, Windsurf, LM Studio, VS Code — sozlaydi va AI ilovani o'zi qayta ochadi
- LIRA-SAPR ↔ Revit 1:1: lira_edit (bikrlik, material, yuklar, РСУ/РСН), lira_rasxod (tayyor armatura va po'lat sarfi Excel), lira_revit (eksport, natijalar, Revit'da haqiqiy armatura)
- Konstruksiya dasturlari fonda, rasmiy API orqali: SCAD, SAP2000/ETABS, Robot, midas Civil/Gen, Мономах; BM-Struct almashinuv formati
- Revit: 9 ta hub (~520 amal bitta chaqiruvda), oilalar muharriri, smeta, o'z buyruqlaringizni saqlash
- Tekla: 7 ta hub va tekla_batch (bitta Ctrl+Z)
- AutoCAD: 15 ta hub, Civil 3D hub'lari; BricsCAD, ZWCAD, GstarCAD, nanoCAD, AutoCAD LT; СПДС
- Genplan: acad_genplan (GeoniCS / Model Studio CS bilan ham) va CAD'siz gp_* — TIN, gorizontallar, kartogramma, ТЭП, razbivka
- Autodesk InfraWorks (iw_*)
- ABC-Смета (abc_*): ВОР Excel, АРПС import fayli, model↔smeta tekshiruvi
- Adobe Acrobat Pro (acro_*): fonda PDF tahrirlash, muhr, varaq raqami, varaqlar to'plami, reviziyalar farqi
- Arxitektura: 3ds Max (V-Ray, Corona), ArchiCAD, Rhino + Grasshopper, Blender, SketchUp LayOut, Renga, KOMPAS-3D
- Vizualizatsiya: Twinmotion, Enscape, Lumion, D5, Unreal Engine (MP4 render), renderlardan video
- Grafika: Illustrator, InDesign, Corel PHOTO-PAINT, AI render
- SOLIDWORKS: 11 ta hub, Simulation, PDM
- Google Earth Pro, onlayn radio
- «Foydali saytlar»: dasturlar bo'yicha yig'iladigan guruhlar, tekin va oson yuklab olinadigan havolalar
