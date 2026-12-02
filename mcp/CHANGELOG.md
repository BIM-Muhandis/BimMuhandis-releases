# BIM Muhandis MCP — oxirgi versiya

## 1.20.4 (02.12.2026)

BIM Muhandis MCP — AI ilovalar (Claude, ChatGPT, Gemini, Microsoft Copilot, Grok, Kimi, Qwen, Meta Muse, DeepSeek, Perplexity, Cursor, Windsurf, LM Studio, Cline) uchun Revit, AutoCAD / Civil 3D, Navisworks, Tekla Structures, SketchUp, LIRA-SAPR, SCAD Office, SAP2000 / ETABS, Robot, SOLIDWORKS, Photoshop, CorelDRAW 2022–2027 va Word / Excel / PowerPoint ulagichi.

O'rnatish: ZIP'ni chiqarib oling → «BIM Muhandis MCP - O'rnatish.exe» → Claude va Revit'ni qayta oching. AI ilovalar o'zi ulanadi. To'liq o'chirish: «BIM Muhandis MCP - O'chirish.exe».

- Kod himoyasi endi AMALDA yoqildi (ilgari sozlangan, lekin relizda ishlamayotgan edi) — server EXE kuchli himoyalangan: ichki (private/internal) nom, maydon va satrlar shifrlanadi + ILDASM taqiqi; ulagich DLL'lari (Revit, AutoCAD, Navisworks, SOLIDWORKS, Tekla) satrlari shifrlanadi. Dekompilyatsiya qilinsa ham kod va ma'lumotlarni (armatura/GOST qoidalari, mantiq) o'qib yoki ko'chirib bo'lmaydi. Ochiq API va nom bilan yuklanadigan turlar saqlanadi — C# skript (rvt_/acad_/sw_run_csharp), reflection, tool nomlari, Revit/AutoCAD kirish klasslari va yangilanish avvalgidek ishlaydi. Imzo (strong-name) yo'q, qayta imzolash shart emas.
