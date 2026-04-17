---
title: Universitas
---
Direktori lengkap perguruan tinggi Indonesia yang mencakup informasi terstruktur tentang setiap universitas — mulai dari jalur registrasi, pengumuman akademik, hingga kebijakan pemerintah yang mempengaruhi pendidikan. Setiap universitas didokumentasikan dengan alamat resmi, sejarah institusi, dan sumber terpercaya, membantu calon mahasiswa dan orang tua membuat keputusan berdasarkan data yang akurat dan transparan, bukan sekadar marketing universitas.


```base
filters:
  and:
    - file.folder == "02-Universitas"
    - file.basename != "index"
formulas:
  CleanName: '"[" + file.name.replace(".md", "") + "]"'
  $2026 Total: '"Rp. " + (note["Rp BPP 26"] + (note["Rp SPP 26"] * note.Sms))'
  Last Updated: ' if((now().date() - file.mtime.date()).days == 0, "Hari ini", (now().date() - file.mtime.date()).days + " hari lalu")'
  Type: if(Swasta == true, "Swasta", "Negeri")
properties:
  note.name:
    displayName: Name
  formula.$2026 Total:
    displayName: Rp Total 2026
views:
  - type: table
    name: Default
    order:
      - title
      - formula.Type
      - Google Maps URL
      - Mainpage URL
    sort:
      - property: formula.Type
        direction: ASC
      - property: title
        direction: ASC
    columnSize:
      note.Google Maps URL: 96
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
  - type: table
    name: Table Alamat
    order:
      - title
      - Alamat
      - Negara
    sort:
      - property: title
        direction: ASC
    columnSize:
      note.Google Maps URL: 96

```

^930caf

