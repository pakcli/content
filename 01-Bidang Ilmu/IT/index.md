---
title: IT
---
Bidang yang paling dynamic — mengikuti perkembangan teknologi terkini:
 - [[Computer hardware]] - [[Processor]], [[Storage]], [[Networking Devices]]
- [[Software]] — [[Programming]], [[Sistem Operasi]], [[Aplikasi]]
- [[Network]] — [[Jaringan Komputer]], [[Cybersecurity]], [[Cloud Systems]]
- [[Data]] — [[Big Data]], [[Data Science]], [[Analytics]]
- [[Frontend]] — [[UIUX Design]], [[Web Development]]
- [[Backend]] — [[Server]], [[Database]], [[API]], [[Cloud Engineering]]
- [[Cloud Engineer]] — [[Infrastructure]], [[AWS]], [[Azure]], [[GCP]]
- [[Artificial Intelligence]] — [[Machine Learning]], [[Neural Networks]], [[AI Ethics]]
- [[Cyber Security]] — [[Keamanan Digital]], [[Hacking]], [[Proteksi Data]]
- [[IoT (Internet of Things)]] — [[Sensor]], [[Embedded Systems]], [[Smart Devices]]
- [[PIC - Microcontroller programming]] — [[Motherboard]], [[Programming]]


Program rekayasa digital dan teknologi — dari rekayasa perangkat lunak hingga multimedia. IT adalah bahasa masa depan; menguasainya berarti menguasai tools yang akan membentuk peradaban digital selanjutnya.


```base
filters:
  and:
    - file.folder.contains("Bidang Ilmu/IT")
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
