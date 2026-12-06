---
type: atlas
created: 2026-12-02
---
# MoC Hukum Sumber Daya Alam

Bagian dari [[Home Atlas]]

## Konsep inti
- 

## Sumber dan bahan
- [[Catatan S1 - Natural Resources Law]]

## Semua catatan yang menautkan ke MoC ini
```base
filters:
  and:
    - file.hasLink(this.file)
    - 'type != "atlas"'
views:
  - type: table
    name: Tertaut
    groupBy:
      property: type
      direction: ASC
    order:
      - file.name
      - status
      - file.mtime
```
