# BIM Muhandis MCP — oxirgi versiya

## 1.27.2 (05.12.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- Barqaror reliz — 1.27.0 va 1.27.1 beta'dagi hamma o'zgarishlar, Revit 2024/2026, AutoCAD 2024, Photoshop, DaVinci Resolve va LIRA bilan birga jonli sinovdan keyin
- Bildirishnomalar Telegram uslubida: faqat ekranning o'ng tomonida, ko'pi bilan 5 ta, ish tugagach o'zi yo'qoladi
- AI ochgan dastur ekranni egallamaydi: bm_launch_app sukut bo'yicha fonda ochadi, fonda ochilgan DaVinci / Photoshop oynasi o'zi yig'iladi, yig'ilgan bo'sh oynalar ish stolida qolmaydi
- AutoCAD / Civil 3D: alohida vkladka yo'q — «BIM Muhandis MCP» paneli «Надстройки», bo'lmasa «Управление», bo'lmasa «Вставка» ichida; blok qo'yishda har nuqtaga alohida atribut; mleader xatosi aniq
- Revit: xato bo'lsa modal oyna chiqmaydi (tranzaksiya dialogsiz qaytadi, sababi javobda); boshqa oyna Revit'ni to'sib tursa 20 s da REVIT_MODAL xabari; rvt_query Claude'da yuklanadi; filtr parametri aniq nom bo'yicha; screenshot view_id
- DaVinci Resolve: titr V1'ni kesmaydi (ustki trekka aniq vaqtga), foto-timeline ffmpeg'siz, kadr 768 px
- Photoshop: shrift zaxirasi (font_fallback), tuzatish qatlamida niqob, guruh nomi, curves; ko'rinish rasmi faqat preview: true bo'lganda
- sxemada yo'q parametrlar indamay tashlanmaydi (ignored_params, did_you_mean)
- bir nechta Revit/AutoCAD: _target_changed, TARGET_BUSY
- arzonroq ish: bm_status va bm_find_action ixcham, rasmlar kichikroq
- LIRA COM xabari, standart brauzer (Yandex), bm_batch {tool, args}
