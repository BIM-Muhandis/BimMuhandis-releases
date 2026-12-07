# BIM Muhandis MCP — oxirgi versiya

## 1.29.3 (07.12.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- KOMPAS-3D — jonli sinovdan keyin mukammallashtirildi
- yangi kompas_build: butun detal BITTA chaqiruvda (eskiz, chiqarish, kesish, teshik, faska, massiv, qobiq, o'zgaruvchilar) — har qadam o'lchanadi, oxirida saqlash, STEP/STL eksport va rasm
- yangi kompas_drawing_auto: modeldan ЕСКД chizma BITTA chaqiruvda — format (A4…A0) va masshtab avtomatik, ko'rinishlar haqiqiy gabarit bo'yicha joylanadi (izometriya bo'sh joyga, shtamp va ramkaga tegmaydi), gabarit o'lchamlari, shtamp, texnik talablar, .cdw + PDF/DWG
- bog'langan ko'rinishlar tuzatildi: varaqdan chiqib ketmaydi, masshtab to'g'ri tanlanadi, KOMPAS v19 da izometriya (proyeksiya nomlari modeldan o'qiladi), masshtab shtampga yoziladi
- parametrik model: kompas_variables add (yangi o'zgaruvchi), kompas_feature_edit vars — operatsiyani o'zgaruvchiga bog'lash (H → chuqurlik), o'zgaruvchilar ro'yxati API7 dan
- operatsiya chuqurligini o'zgartirish (DISP_E_TYPEMISMATCH) tuzatildi; bostirilgan operatsiyalar daraxtda ko'rinadi va qayta yoqiladi; kompas_features — daraxt tartibda
- zenkovka (counterbore/countersink) endi kesiladi — chiqarish/kesish yo'nalishi xato bo'lsa model o'lchanib o'zi tuzatiladi
- qobiq yo'nalishi tuzatildi (ichkariga/tashqariga)
- topologiya: pastki yoq normali to'g'ri (tashqariga), eskiz chiziqlari qirralar ro'yxatiga aralashmaydi, silindr/aylana/yoy markazi va o'qi; tanlash mezoni axis (masalan barcha vertikal qirralar)
- extrude/cut/revolve/fillet natijasida o'lchov (check)
- 3D rasm aniqroq va tekislik/o'q/eskizlarsiz
- PDF/DWG eksportdan oldin saqlanmagan o'zgarishlar o'zi saqlanadi
- bog'langan ko'rinishlarda KOMPAS so'rov oynalari ishni to'xtatmaydi (ochiq model avval saqlanadi)
- XOZ/YOZ eskizlarida model koordinatalari (model_coords: true; KOMPAS o'qlari: XOZ — x = X, y = −Z; YOZ — x = −Z, y = −Y)
- KOMPAS v19 da DWG eksport (Libs\ImpExp konverteri)
- standart buyum (bolt, gayka, shayba) endi faqat yangi detalga quriladi — faol modelga tegmaydi
- chizmada gabarit o'lchamlari ramkaga tegmaydi
