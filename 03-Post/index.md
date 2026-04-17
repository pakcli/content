---
title: Post
---
Publikasi artikel, tulisan panjang, dan esai yang sudah final dan siap dibaca publik — mencakup update daftar universitas, jalur registrasi, pengumuman ulangan, serta manfaat dan dorongan kebijakan pemerintah. Setiap post adalah hasil pemikiran matang, riset mendalam, dan perspektif kritis tentang isu-isu penting yang relevan dengan audiens, memberikan calon mahasiswa dan orang tua informasi yang transparan dan terpercaya untuk membuat keputusan pendidikan.


```base
filters:
  and:
    - file.folder == "03-Post"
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
  - type: cards
    name: Default
    groupBy:
      property: formula.Last Updated
      direction: DESC
    order:
      - file.tags
      - formula.Last Updated
    sort:
      - property: file.mtime
        direction: DESC
    image: note.thumbnail
    imageAspectRatio: 2.5
    cardSize: 560
    markers: bullet
    indentProperties: true
    imageFit: contain

```
