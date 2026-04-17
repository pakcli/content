---
title: Kreativitas Desain & Media
---
Kreativitas visual dan storytelling:
- **[[Photography]]** — Teknik fotografi, composition, lighting
- **[[Videography]]** — Video production, editing, cinematography
- **[[Paint]]** — Seni rupa, teknik lukis, art history
- **[[Voiceover]]** — Audio production, narasi, dubbing
- **[[UI&UX]]** — User interface, user experience design, interaction design
- **[[Art]]** — Seni kontemporer, design thinking, creative process

Eksplorasi kreatif tentang desain dan produksi media — mencakup desain interior, digital video, film & televisi, dan fotografi. Setiap proyek didokumentasikan dengan konteks, proses, dan dampak, membantu generasi muda memahami bagaimana visual communication membentuk persepsi dan narasi publik.


```base
filters:
  and:
    - file.folder.contains("Bidang Ilmu/Desain & Media")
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
