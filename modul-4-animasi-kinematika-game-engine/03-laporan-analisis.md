# Modul 4 — Laporan Analisis & Persiapan Viva

> **Struktur Wajib:** Rantai Anda & FK Manual &rarr; Primitif From-Scratch & Cross-Check &rarr; Diagnosis Foot-Slide &rarr; Scene Godot & Keputusan Euler-vs-Quaternion &rarr; Keterbatasan &rarr; Reproducibility (+ Build/Link).

## A1. Rantai Kinematik Sendiri (Lab 1)
- Panjang rantai, sudut lokal pose, dan **reproduksi manual 1 joint (&ge;3 desimal)** yang cocok dengan `fk.py`.

## A2. Primitif From-Scratch & Cross-Check (Lab 2)
- Angka nyata `tests.py` (E1–E4: siku `(2.598, 1.500)`, IK `-13.18°, 70.53°` dengan error `< 1e-9`, spline `(3, 1)`, slerp `36°`).
- Hasil rantai 3-bone Anda + cross-check manual.
- Bukti numerik sumbu penguncian pada urutan Euler alternatif (`max|diff| ~ 0`).

## A3. Diagnosis dan Perbaiki Bug Foot-Sliding (Lab 2)
- Rumus diagnosis pra-perbaikan (`PREDICTION.md`), celah sebelum perbaikan (`2.50 m` @ 5s), 1 perubahan kode, dan bukti celah `0.00 m` pada tiap sampel.

## A4. Scene Godot & Keputusan Euler vs Quaternion (Lab 3)
- Konfirmasi `godot_project/` bebas missing-script + screenshot (`figures/`) yang mereproduksi angka Python.
- Rekonsiliasi prediksi vs pengujian paksa Euler vs Quaternion pada rig.
- **Pernyataan Keterbatasan (&ge;2 kondisi konkret):**
  1. *[Mis. rantai >2 bone yang membutuhkan IK iteratif CCD/FABRIK]*
  2. *[Mis. jalur kamera yang membutuhkan kontinuitas C^2 di luar jaminan Catmull-Rom]*

## A5. Reproducibility & Persiapan Viva
- Transkrip clone bersih (`python tests.py` hijau), versi Godot 4.x, serta link/lokasi build ekspor HTML5/Desktop.
- **Checklist Viva:**
  - [ ] Siap menjalankan `tests.py` langsung & mendemokan toggle FK/IK + gimbal lock di Godot 4.
  - [ ] Siap menjawab: *"Mengapa sudut lokal, bukan global?"* & *"Apa yang berubah jika rantai punya lima bone?"*

---

## Rubrik Penilaian Resmi Modul 4 (Skor 1–4)

| Kriteria | Bobot |
| :--- | :---: |
| Penerapan animasi / kinematika | **25%** |
| Pembangunan game (engine Godot / Unreal) | **30%** |
| Pemanfaatan aset 3D (bebas / AI) | **20%** |
| Kualitas kode / scene & interpretasi | **15%** |
| Ketepatan waktu | **10%** |
