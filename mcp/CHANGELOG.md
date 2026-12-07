# BIM Muhandis MCP — oxirgi versiya

## 1.30.1 (07.12.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- KOMPAS-3D — chala qolgan imkoniyatlar qo'shildi
- kompas_section_view: kesim (разрез), sechenie va chiqarma element (выносной элемент) bitta chaqiruvda — chiziq/doira qo'yiladi, bog'langan ko'rinish yaratiladi va varaqning bo'sh joyiga avtomatik joylanadi; kompas_drawing_auto ichida ham (sections)
- kompas_spec: yig'madan ЕСКД spetsifikatsiyasi (.spw, ГОСТ 2.106) — bo'limlar (Документация, Сборочные единицы, Детали, Стандартные изделия…), pozitsiyalar avtomatik, «Сборочный чертеж» qatori, shtamp, PDF
- listli metall API7 orqali: jism, bukish (sgib), razvertka (unfold/fold) va razvertkani 1:1 DXF ga
- sirtlar (chiqarish, aylantirish) va 3D o'lchamlar
- standart buyumlar: vint ГОСТ 11738-84, prujinali shayba ГОСТ 6402-70, shpilka ГОСТ 22032-76
- teshik markazlari model koordinatasida [x, y, z] — istalgan tekis va qiya yoqda (yoq eskiz tizimi o'zi o'lchanadi)
- chizmada bosh ko'rinishni tanlash (main: auto | front | top …, rotate) — auto eng ko'p ma'lumotli proyeksiyani tanlab, uzun tomonini gorizontal qo'yadi, qolgan ko'rinishlar ЕСКД bo'yicha unga nisbatan
- kompas_cut_line tuzatildi
- kompas_run_csharp tipli rejimda enum'li a'zolar (Kompas6Constants) xatosi tuzatildi
- barcha KOMPAS chaqiruvlari so'rov oynalarisiz (HideMessage) — «Сохранить изменения?» kabi oynalar ishni to'xtatmaydi
- bosh ko'rinish yo'nalishi yaratilishdayoq beriladi (yozuv va gabarit to'g'ri)
- kesim va chiqarma element model nuqtasi bo'yicha (point: [x, y, z])
- 3D chiziqli o'lcham va sirtlar tuzatildi
- vint kalit uyasi kesiladi
- razvertka DXF endi chizma ochmasdan va modelni saqlamasdan, yoyilgan detal qirralaridan yoziladi (kontur va bukish chiziqlari alohida qatlamda) — KOMPAS v19 yiqilishi bartaraf etildi
- ЕСКД yozuvlari: proyeksion ko'rinishlar «(1:1)»siz, kesimda masshtab faqat farq qilsa
- kesim chizig'i geometriya bo'yicha, harflari ramkadan chiqsa ko'rinishlar o'zi suriladi
- chizmada har o'lcham bir marta, kesim chizig'i o'lchamlarga tegmaydi
- 3D chiziqli o'lcham qiymati to'g'ri (o'lcham tekisligi avtomatik)
- truba va kabel trassasi bitta chaqiruvda (nuqtalar, burilish radiusi, flanets, uzunlik/burilishlar jadvali)
- yig'mada komponentni bog'lanishlar bilan siljitish/aylantirish, to'qnashuv tekshiruvi va harakat tahlili (qadamlar, GIF)
- keyin qo'shilgan kesim o'lchamlarni o'zi suradi
- razvertka DXF qiya holatda ham
