---
description: Workflow eksekusi standar 4 tahap untuk setiap modul Praktikum Grafika Komputer
---

# Workflow Eksekusi Standar Modul N

Ikuti 4 tahap ini secara berurutan tanpa melompati gerbang verifikasi:

## Tahap 1: Studi Pendahuluan
1. Baca `modul-N-<slug>/01-studi-pendahuluan.md` dan PDF sumber di `materials/zip/`.
2. Bantu mahasiswa menyusun jawaban orisinal untuk seluruh pertanyaan Q1–Q5, termasuk perhitungan manual langkah-demi-langkah, diagram ASCII/SVG, dan analisis insiden nyata bertanggal beserta sitasi pustaka resmi.
3. Pastikan seluruh placeholder telah terisi lengkap dan rapi.

## Tahap 2: Praktikum (Kode, Prediksi, Verifikasi & Bukti Visual)
1. Periksa starter code di `code/ModuleN/` dan catat toolchain (OS, versi Python/NumPy/Pillow/Node/Three.js/Godot).
2. **GERBANG STOP (`PREDICTION.md`):** Sebelum menjalankan eksperimen perbandingan atau membuka solusi bug, tulis prediksi dan diagnosis pra-perbaikan di `modul-N-<slug>/PREDICTION.md`. **BERHENTI** dan minta pengguna me-review serta melakukan `git commit` manual atas `PREDICTION.md`.
3. Setelah pengguna mengonfirmasi commit `PREDICTION.md`, lanjutkan implementasi primitif *from-scratch*, perbaikan bug, dan eksekusi eksperimen sesuai `modul-N-<slug>/02-praktikum.md`.
4. Jalankan seluruh suite pengujian resmi (`make test` / `node tests.mjs` / `python tests.py`) dan pastikan **100% PASS**.
5. Simpan seluruh screenshot render, citra selisih, dan bukti visual ke `modul-N-<slug>/figures/`.

## Tahap 3: Laporan Analisis & Persiapan Viva
1. Lengkapi `modul-N-<slug>/03-laporan-analisis.md` menggunakan angka pengukuran nyata dari terminal dan referensi gambar di `figures/`.
2. Pastikan mencakup reproduksi manual angka tool, rekonsiliasi prediksi vs hasil nyata, minimal 2 pernyataan keterbatasan, transkrip clone bersih, serta catatan persiapan pertanyaan Viva.

## Tahap 4: Presentasi HTML Interaktif Modul (Anti-404)
1. Buat file `modul-N-<slug>/presentasi-modul-N.html` (single-file HTML+CSS+JS, offline-ready) yang memuat hasil eksperimen nyata, gambar dari `figures/`, dan simulator interaktif khusus modul.
2. **Cermin Anti-404:** Salin file tersebut ke `docs/presentasi-modul-N.html` dan pastikan tautan di `docs/index.html` mengarah ke `./presentasi-modul-N.html`.
3. Jalankan cek `git status` (read-only) dan berikan daftar rekomendasi perintah `git add` & `git commit` kepada pengguna (JANGAN jalankan commit/push otomatis).
