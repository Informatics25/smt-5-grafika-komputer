# Modul 5 — Laporan Analisis & Persiapan Viva

> **Struktur Wajib:** Capture & Ray Manual &rarr; Renderer From-Scratch, Verifikasi Gradien & Perluasan Scene &rarr; Diagnosis-Perbaikan (`nerf_bug.py`) &rarr; Aplikasi AR, Keputusan Oklusi & Integrasi &rarr; Keterbatasan &rarr; Reproducibility (+ URL AR & Uji Perangkat).

## A1. Capture & Pembangkitan Ray Pinhole (Lab 1)
- Ringkasan capture (`data/pusaka_capture/` atau foto sendiri) & perbedaan kamera `nerfstudio` vs `ray_generator.py`.
- **Reproduksi Manual 1 Piksel (&ge;3 desimal):** *[Hitung arah ray belum & sudah dinormalisasi untuk 1 piksel, cocokkan dengan `ray_generator.py`]*.

## A2. Renderer From-Scratch & Verifikasi Gradien (Lab 2)
- Angka nyata E1–E2 dari `tests.py` (`(0.625, 0, -0.781)` & bobot `(0.5, 0.25, 0.25)`).
- Ketidakcocokan terburuk *central finite-difference* ($\sim 10^{-11}$) + bukti saat backward pass sengaja dirusak.
- Hasil pelatihan `fit_nerf_toy.py` (kurva training MSE, train PSNR, held-out novel-view PSNR) & bentuk scene tambahan.

## A3. Diagnosis dan Perbaikan Cakupan View (`nerf_bug.py`, Lab 2)
- Penalaran pra-perbaikan (`PREDICTION.md`), tabel perbandingan 2 view rapat (`[0, 20]°`) vs 8 view menyebar (PSNR training vs held-out novel view), serta hasil eksperimen inisialisasi `sigma_raw` / view tambahan.

## A4. Aplikasi AR (`<model-viewer>`), Keputusan Oklusi & Integrasi (Lab 3)
- Hasil `verify_ar_app.py` (10/10 checks) / uji perangkat nyata (perangkat, browser, skala meter & hotspot).
- Rekonsiliasi prediksi vs uji oklusi hotspot & catatan provenans/lisensi aset.
- **Integrasi Capstone (1 paragraf):** Cara memasukkan model bertekstur Modul 3 atau rig animasi Modul 4 ke halaman AR yang sama.
- **Pernyataan Keterbatasan (&ge;2 kondisi konkret):**
  1. *[Kondisi 1: mis. model terlalu kompleks untuk GPU ponsel]*
  2. *[Kondisi 2: mis. browser tanpa dukungan WebXR atau bagian interior model]*

## A5. Reproducibility & Persiapan Viva
- Transkrip clone bersih (`pip install -> make_temple_glb -> tests.py`) & URL aplikasi AR ter-hosting (HTTPS).
- **Checklist Viva:**
  - [ ] Siap menjalankan `python tests.py` langsung & membuka aplikasi AR di ponsel.
  - [ ] Siap menjawab: *"Mengapa fungsi aktivasi softplus/sigmoid ini di sini?"* & *"Apa yang terjadi jika model berlubang sehingga ray menembusnya?"*

---

## Rubrik Penilaian Resmi Modul 5 (Skor 1–4)

| Kriteria | Bobot |
| :--- | :---: |
| Pemahaman & pipeline (NeRF / world model) | **25%** |
| Kualitas hasil rekonstruksi / pembangkitan | **25%** |
| Aplikasi AR / integrasi | **25%** |
| Pemanfaatan aset & interpretasi | **15%** |
| Ketepatan waktu | **10%** |
