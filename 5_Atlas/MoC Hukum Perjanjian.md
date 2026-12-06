---
type: atlas
created: 2026-12-02
---
# MoC Hukum Perjanjian

Bagian dari [[Home Atlas]]

## Konsep inti
- [[Pembatalan PPJB]]

## Sumber dan bahan
- [[Catatan S1 - Contract Law]]
- [[Jual Beli dengan Hak Membeli Kembali]]
- [[putusan_2491_k_pdt_2025_20261003190713.pdf]]
- [[putusan_49_pdt.g_2024_pn_rap_20261007171645.pdf]]
- [[putusan_631_pdt_2024_pt_mdn_20261007171658.pdf]]

## Semua catatan yang menautkan ke MoC ini
```base
filters:
  and:
    - file.hasLink(this.file)
    - type != "atlas"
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
    sort:
      - property: status
        direction: DESC

```
