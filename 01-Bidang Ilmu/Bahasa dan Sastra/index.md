---
title: Bahasa dan Sastra
---
Kemampuan berkomunikasi adalah skill fundamental:
- **[[Bahasa Indonesia]]** — Bahasa nasional, sastra Indonesia, komunikasi efektif
- **[[English]]** — Bahasa internasional, TOEFL, academic writing
- **[[Mandarin Chinese]]** — Bahasa Tionghoa, cultural literacy
- **[[Jepang]]** — Bahasa Jepang, kanji, budaya
- **[[Jerman]]** — Bahasa Jerman untuk akademik dan karir
- **[[Bahasa Daerah]]** — Jawa, Sunda, Batak -- preservasi bahasa lokal
- **[[Pendidikan Bahasa]]** — Metodologi pembelajaran bahasa
- **[[Sastra]]** — Analisis literatur, creative writing, kritik sastra

Studi mendalam tentang bahasa dan sastra dari berbagai budaya — Arab, China, Indonesia, Inggris, Jepang, Jerman, dan Korea. Folder ini mengeksplorasi tidak hanya grammar dan vocabulary, tetapi juga bagaimana bahasa membentuk cara berpikir, narasi budaya, dan identitas komunitas. Bahasa adalah alat kekuasaan; memahaminya adalah kunci untuk memahami dunia.

```base
filters:
  and:
    - file.folder.contains("Bidang Ilmu/Bahasa dan Sastra")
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
      note.title: 169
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



Linguistik

> Sugiantomas, menyatakan bahwa sastra adalah hasil kegiatan kreatif manusia yang dituangkan ke dalam media bahasa, baik lisan maupun tulisan. Sebuah karya [seni](https://id.wikipedia.org/wiki/Seni "Seni") dapat dikatakan sebagai karya yang bernilai sastra bukan hanya karena bahasa indah, beralun-alun, penuh dengan [irama](https://id.wikipedia.org/wiki/Irama "Irama") dan [perumpamaan](https://id.wikipedia.org/wiki/Perumpamaan "Perumpamaan"), melainkan harus dilihat secara keseluruhan; dari nilai-nilai [estetika](https://id.wikipedia.org/wiki/Estetika "Estetika"), nilai-nilai [moral](https://id.wikipedia.org/wiki/Moral "Moral"), dan nlai-nilai konsepsi yang terdapat dalam karya sastra tersebut.[[1]](https://id.wikipedia.org/wiki/Sastra#cite_note-1).
> 


> **Pendidikan bahasa** adalah [pengajaran](https://id.wikipedia.org/wiki/Pengajaran "Pengajaran") dan [pembelajaran](https://id.wikipedia.org/wiki/Pembelajaran "Pembelajaran") [bahasa asing](https://id.wikipedia.org/wiki/Bahasa_asing "Bahasa asing") atau bahasa kedua. Pendidikan bahasa merupakan cabang [linguistik terapan](https://id.wikipedia.org/wiki/Linguistik_terapan "Linguistik terapan"). Pendidikan bahasa dapat diberikan sebagai salah satu [mata pelajaran](https://id.wikipedia.org/wiki/Mata_pelajaran?action=edit&redlink=1 "Mata pelajaran (halaman belum tersedia)") pada [sekolah](https://id.wikipedia.org/wiki/Sekolah "Sekolah") umum atau melalui suatu [sekolah bahasa](https://id.wikipedia.org/wiki/Sekolah_bahasa?action=edit&redlink=1 "Sekolah bahasa (halaman belum tersedia)") khusus. [Pendekatan](https://id.wikipedia.org/wiki/Pendekatan?action=edit&redlink=1 "Pendekatan (halaman belum tersedia)") yang digunakan untuk pendidikan bahasa antara lain adalah [pemerolehan bahasa kedua](https://id.wikipedia.org/wiki/Pemerolehan_bahasa_kedua "Pemerolehan bahasa kedua").
> 
> https://id.wikipedia.org/wiki/Pendidikan_bahasa