---
title: IPS
---
Memahami masyarakat, sistem, dan struktur:
- **[[Politik]]** — Sistem pemerintahan, ideologi, geopolitik
- **[[Ekonomi]]** — Makroekonomi, mikroekonomi, bisnis, investasi
- **[[Ekonomi Sumberdaya Alam]]** — Sustainability, natural resource management
- **[[Sosiologi]]** — Struktur sosial, budaya, perubahan sosial
- **[[Anthropology]]** — Antropologi budaya, etnografi
- **[[Psikologi]]** — Perilaku manusia, cognitive science, mental health
- **[[Social Issues]]** — Isu sosial kontemporer, pemberdayaan masyarakat
- **[[Komunikasi dan Pengembangan Masyarakat]]** — Public relations, community development

Analisis kritis tentang masyarakat, budaya, dan kekuatan — mencakup antropologi, ekonomi, geologi, hukum, komunikasi, manajemen, psikologi, sejarah, dan sosiologi. IPS adalah playground untuk memahami mengapa dunia bergerak seperti itu, siapa yang punya kekuasaan, dan bagaimana perubahan terjadi.

```base
filters:
  and:
    - file.folder.contains("Bidang Ilmu/IPS")
    - file.basename != "index"
    - file.name.contains("-")
formulas:
  CleanName: '"[" + file.name.replace(".md", "") + "]"'
  $2026 Total: '"Rp. " + (note["Rp BPP 26"] + (note["Rp SPP 26"] * note.Sms))'
  Last Updated: ' if((now().date() - file.mtime.date()).days == 0, "Hari ini", (now().date() - file.mtime.date()).days + " hari lalu")'
properties:
  note.name:
    displayName: Name
  formula.$2026 Total:
    displayName: Rp Total 2026
views:
  - type: table
    name: Table
    order:
      - title
      - Sms
      - Rp BPP 26
      - Rp SPP 26
      - formula.$2026 Total
    sort:
      - property: title
        direction: ASC
    columnSize:
      note.Title: 46
      note.Sms: 46
      note.Rp BPP 26: 92
      note.Rp SPP 26: 104
  - type: cards
    name: Card
    order:
      - Univ
      - Semester
    sort:
      - property: formula.Untitled
        direction: DESC
      - property: prerequisite
        direction: ASC
      - property: formula.Prerequisite
        direction: DESC
    image: note.a
    imageAspectRatio: 1.9
    cardSize: 150
    markers: bullet
    indentProperties: true
  - type: list
    name: Update Terakhir
    order:
      - file.name
      - formula.Last Updated
    sort:
      - property: file.mtime
        direction: DESC
    columnOrders:
    cardOrders:
      file.file: {}
    columnColors:
      file.file: {}
    markers: none
    indentProperties: false

```
