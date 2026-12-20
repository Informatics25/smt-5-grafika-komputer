# Modul 1 — Laporan Analisis & Persiapan Viva

> **Struktur Wajib:** Input & Manifest &rarr; Budget (Manual + Tool, label MB/MiB) &rarr; Primitif From-Scratch & Referensi &rarr; Diagnosis-dan-Perbaiki &rarr; Persepsi (CVD, Banding, Aliasing) &rarr; Keputusan Format &rarr; Keterbatasan &rarr; Reproducibility.

## A1. Representasi dan Budget (Lab 1)
- Ringkasan `data/manifest.csv` dan tabel budget manual vs `budget.py` (nyatakan jelas basis `10^6` vs `2^20`).
- **Reproduksi Manual 1 Citra:** *[Pilih 1 citra, hitung byte ter-decode & rasio kompresi efektif hingga ke byte yang sama dengan `budget.py`]*.
- **Implikasi Atlas 4K Capstone:** *[Hitung kapasitas 2K/4K dalam VRAM 8 GiB dengan mip 4/3 & strategi mitigasi Anda]*.

## A2. Primitif From-Scratch & Kecocokan Referensi (Lab 2)
- Tabel angka verifikasi nyata (`histogram max err`, `box_blur` mean/patch, `bilinear` 25/50/75, `luma` datar vs jenuh).
- **Reproduksi Manual 1 Blok 2x2:** *[Ambil 1 blok 2x2 dari citra Anda, decode keempat kode sRGB ke linear, rata-ratakan, encode ulang, dan cocokkan dengan `resample.py`]*.

## A3. Diagnosis dan Perbaiki dengan Bukti (Lab 2)
- Ringkasan diagnosis pra-perbaikan (`PREDICTION.md`), akar masalah, perubahan 1 baris, serta bukti kuantitatif (mean/max abs diff, PSNR, SSIM, dan gambar `figures/relief_diff.png`).
- Hasil demo aliasing: frekuensi munculnya alias, prediksi `|f - fs|`, dan hasil terukur.

## A4. Keputusan Format Secara Kuantitatif (Lab 3)
- Tabel perbandingan prediksi vs hasil terukur `format_compare.py` (byte, rasio, PSNR) untuk crop halus & crop relief.
- Tabel kebijakan format final (arsip, web, thumbnail, sumber texture Modul 3, flythrough) dan alasan mengapa arsip berbeda dari opsi termurah.
- **Pernyataan Keterbatasan (&ge;2 kondisi konkret):**
  1. *[Kondisi 1 di mana kebijakan format atau keunggulan gamma-correct runtuh]*
  2. *[Kondisi 2]*

## A5. Persepsi: CVD & Banding (Lab 1/2)
- Bukti legenda CVD sebelum/sesudah simulasi deuteranopia, protanopia, dan uji grayscale (simpan di `figures/`).
- Pengukuran lebar pita banding 8-bit vs 5-bit dan efek dithering.

## A6. Reproducibility & Persiapan Viva
- **Transkrip Clone Bersih:**
  ```text
  [Tempel output nyata pip install -> make data -> make test -> make report]
  ```
- **Checklist Viva:**
  - [ ] Siap membuka `report/report.html` di browser dan menjalankan `make test` secara langsung.
  - [ ] Siap menjelaskan 1 commit/diff pribadi ("mengapa ini dan bukan itu?").
  - [ ] Siap menjawab skenario lanjutan: *"Bagaimana jika target-nya sebuah display HDR 10-bit?"*

---

## Rubrik Penilaian Resmi Modul 1 (Skor 1–4, Nilai = &Sigma; Bobot% &times; Skor/4)

| Kriteria | Bobot | Target Skor 4 |
| :--- | :---: | :--- |
| Pemahaman & perhitungan fundamental (representasi, model warna, memori/waktu) | **30%** | Seluruh hitungan manual & konsep tepat |
| Manipulasi citra dari nol (Python + NumPy, tanpa pustaka pencitraan) | **30%** | Seluruh primitif lulus uji referensi & orisinal |
| Analisis persepsi (CVD, banding, aliasing) & pemilihan format | **20%** | Prediksi, rekonsiliasi kuantitatif, & bukti visual lengkap |
| Interpretasi & laporan | **10%** | Laporan terstruktur, keterbatasan jelas, siap Viva |
| Ketepatan waktu | **10%** | Dikumpulkan tepat waktu |
