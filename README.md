# Sistem Agihan Tugas dan Pemberat Jawatan Guru — SMKBBKH

Dashboard agihan tugas dan pemberat jawatan guru SMK Bandar Bukit Kayu Hitam.

**Laman langsung:** https://kjjkmk.github.io/agihan-tugas-smkbbkh/

## Ciri utama
- Ringkasan KPI: bilangan guru, purata beban, tertinggi/terendah, beban tinggi
- Agihan markah mengikut bidang (Pentadbiran, Kurikulum, HEM, Kokurikulum)
- Status keseimbangan beban (±20% dari purata)
- Jadual ranking dengan carian nama/jawatan, penapis dan susunan
- Panel butiran guru dengan edit terus (admin)
- Import salin-tampal Excel / CSV, eksport CSV dan sandaran JSON
- Semakan data: pendua, bidang bercanggah, pemberat tidak seragam, ejaan
- Sandaran automatik sebelum tindakan berisiko, butang Batal
- Tema terang/gelap, mesra telefon, cetak

## Nota
- Satu fail HTML sahaja (`index.html`), tiada pelayan diperlukan.
- Data disimpan dalam `localStorage` pelayar setiap pengguna — tidak dikongsi antara peranti. Guna Eksport/Pulih JSON untuk pindah data.
- Log masuk admin lalai: `admin` / `admin123`. Tukar di tab **Tetapan** selepas log masuk. Ini halangan asas sahaja, bukan keselamatan sebenar.

BUKSES Moving Forward © 2027. All rights reserved
