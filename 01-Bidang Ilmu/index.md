---
title: Bidang Ilmu
---
```base
filters:
  and:
    - file.folder.contains("Bidang Ilmu")
    - file.basename != "index"
    - file.name.contains("-")
formulas:
  CleanName: '"[" + file.name.replace(".md", "") + "]"'
  $2026 Total: '"Rp. " + (note["Rp BPP 26"] + (note["Rp SPP 26"] * note.Sms))'
  Last Updated: ' if((now().date() - file.mtime.date()).days == 0, "Hari ini", (now().date() - file.mtime.date()).days + " hari lalu")'
  Ceking: |-
    (
      "[[" +
      if(file.name.contains("ITB - Jatinangor"),
        "Institut Teknologi Bandung - ITB - Jatinangor",

      if(file.name.contains("ITB - Ganesa"),
        "Institut Teknologi Bandung - ITB - Ganesa",

      if(file.name.contains("IPB - Dramaga"),
        "Institut Pertanian Bogor - IPB - Dramaga",

      if(file.name.contains("IPB - Depok"),
        "Institut Pertanian Bogor - IPB - Depok",
        
        if(file.name.contains("IPB"),
        "Institut Pertanian Bogor - IPB - Dramaga",

      if(file.name.contains("Polimedia Kreatif Jakarta Selatan"),
        "Polimedia Kreatif Jakarta Selatan",

      if(file.name.containsAny("TelU", "Telkom University"),
        "Telkom University - TelU",

      if(file.name.contains("ITS"),
        "Institut Teknologi Sepuluh Nopember - ITS",
      "-"
      ))))))))
      +
      "]]"
    ).replace("[[-]]", "")
  University: ""
  shorter title renamed: |
    "[[" + file.name + "|" + file.name.split(" - ")[0] + "]]"
properties:
  note.name:
    displayName: Name
  formula.$2026 Total:
    displayName: Rp Total 2026
  formula.Untitled 2:
    displayName: Univ
  formula.Untitled 3:
    displayName: Universitas
  formula.shorter title renamed:
    displayName: Jurusan
  formula.Ceking:
    displayName: Universitas
views:
  - type: table
    name: Default
    order:
      - formula.shorter title renamed
      - formula.Ceking
    sort:
      - property: title
        direction: ASC
    columnSize:
      formula.shorter title renamed: 470
  - type: table
    name: Table Harga 2026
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
    name: Gallery View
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




