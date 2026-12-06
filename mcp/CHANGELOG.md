# BIM Muhandis MCP — oxirgi versiya

## 1.28.0 (06.12.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- Revit: fonda hujjat tool'lari — new_project, open_document, save_as, close_document (rvt_project hub; activate sukut true, Revit yig'ilgan bo'lsa ekran egallanmaydi)
- create_section yo'nalishi standartga keltirildi (kesim chapdan o'ngga, pastdan yuqoriga; flip:true — eski)
- smeta: Вр-I / Вр-II sim armatura sinfi tan olinadi (ilgari A500C ga ketardi)
- analitik eksport: g'isht/kladka → «masonry» (B25 emas), shisha/витраж → «glass», витраж (curtain wall) panel sifatida chiqarilmaydi
- bm_status: Tekla/Revit — dasturning O'ZI o'rnatilganini tekshiradi (soxta «o'rnatilgan» yo'q)
- AutoCAD: blok qo'yishda qatlam berilmasa va joriy «0» bo'lsa «Bloklar» qatlamiga (firma qoidasi)
- Civil COGO import: fayl sarlavhasidan (N,X,Y,Z,Kod) format aniqlanadi — X/Y almashmaydi, format_used qaytadi
- Photoshop: ps_adjust guruh/tuzatish qatlamida eng yaqin piksel qatlamini tanlaydi («layer» param)
- ps_generative Firefly natija bermasa endi ok:false (yolg'on «bajarildi» yo'q)
- yangi ps_fonts — o'rnatilgan shriftlar ro'yxati va «check» bilan shrift borligini tekshirish
