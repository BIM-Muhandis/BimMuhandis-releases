# BIM Muhandis MCP — oxirgi versiya

## 1.21.0 (03.12.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- DaVinci Resolve to'liq fonda — 19 ta yangi dvr_* tool (Resolve 20 skript API'sining deyarli hammasi): dvr_state, bin va kliplar, treklar, timeline elementlari (zoom/pan/crop/opacity, stabilizatsiya, Smart Reframe, Magic Mask, ovozni ajratish), klipni aniq joyga qo'yish, Text+ titrlar, generatorlar, markerlar va YouTube boblari, avtomatik subtitr va SRT, rang (LUT, CDL, node, versiya, guruh), galereya, Fusion, Fairlight, kadrni ko'rish (dvr_preview), tayyor retseptlar (vertikal Reels, ovoz tozalash, subtitr, sahna kesish, YouTube render)
- Resolve paketdan tashqarida, minimallashtirilgan va fokus olmaydigan holda ochiladi; «Software Update» kabi dialoglarni aytadi; bepul versiya uchun Resolve ichidagi ko'prik (Workspace → Scripts → Utility → «BIM Muhandis AI»)
- Photoshop: 1.20.x dagi asosiy xato tuzatildi — ps_status/ps_open/ps_export/ps_resize/ps_adjust/ps_run natija o'rniga «DialogModes.ERROR» qaytarardi (shuning uchun AI ekranni boshqarishga o'tib ketardi); Photoshop yopiq bo'lsa o'zi fonda ochiladi, har amal fokus himoyasi ostida (Photoshop oldinga chiqib olsa — siz ishlayotgan oyna qaytadi), modal oyna bo'lsa osilib qolmaydi, ps_run history — bitta Ctrl+Z
- Ish fayllari C:\ProgramData\BimMuhandisMcp ga (Microsoft Store'dagi Claude'da AppData boshqa dasturlarga ko'rinmasdi)
- Resolve/Photoshop ochiq bo'lsa ularning tool'lari ro'yxatda doim ko'rinadi; AI'ga qoida: bu dasturlarda ekran ishlatilmaydi
- Photoshop: 15 ta yangi ps_* tool — ps_state (to'liq holat), ps_doc, ps_layer_ops, ps_select (obyekt/osmon/rang bo'yicha), ps_mask, ps_adjust_layer (buzmaydigan tuzatish qatlamlari), ps_filter (Camera Raw, smart sharpen, surface blur…), ps_style, ps_place (smart object, mockup), ps_template (PSD shablonni matn/rasm bilan to'ldirish, partiyali), ps_export_as (PNG/JPG/WebP, hajm chegarasi, qatlamlarni alohida), ps_history, ps_actions, ps_pixel (gistogramma — ekspozitsiya bahosi), ps_recipe (YouTube muqovasi, Instagram, karusel, watermark, sifatni oshirish, portret, web) — ko'p bosqichli amallar bitta Ctrl+Z
