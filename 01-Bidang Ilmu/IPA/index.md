---
title: IPA
---
Mencakup pengetahuan tentang dunia fisik dan natural. Di sini Anda akan belajar:
- **[[PakCLI/05-Glossary/Biologi]]** — Organisme hidup, ekosistem, kesehatan, bioteknologi
- **[[Fisika]]** — Gerak, energi, gelombang, optik, mekanika
- **[[Kimia]]** — Reaksi kimia, unsur, molekul, keseimbangan reaksi
- **[[Teknik Mesin]]** — Desain mesin, manufacturing, mekanik
- **[[Elektro]]** — Listrik, elektronik, power systems
- **[[Mechatronic]]** — Integrasi mekanik dan elektronik
- **[[Agriculture]]** — Pertanian, bioteknologi pertanian, sustainability

Pengetahuan tentang alam semesta dan sistem hidup — dari ahli gizi, bioinformatik, kedokteran hewan, elektronika, hingga mechatronic. IPA bukan hanya teori; ini adalah tools untuk memahami dan mengelola realitas fisik, dari kesehatan pribadi hingga teknologi yang mengubah peradaban.


```base
filters:
  and:
    - file.folder.contains("Bidang Ilmu/IPA")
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
