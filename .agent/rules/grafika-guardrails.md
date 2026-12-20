---
trigger: always_on
---

# Guardrails Praktikum Grafika Komputer (Always-On)

1. **Sequential Gate:** Jangan pernah melompat ke Modul `N+1` sebelum Modul `N` menyelesaikan seluruh 4 tahap (Studi Pendahuluan, Praktikum + Test PASS + Figures, Laporan Analisis, PPT HTML Interaktif + Mirror `docs/`).
2. **No Test Tampering:** Dilarang menghapus atau memodifikasi test bawaan (`tests.py`, `tests.mjs`, `Makefile` target `test`) untuk memalsukan kelulusan.
3. **No Fabricated Metrics:** Dilarang mengarang angka PSNR, SSIM, byte, ms/frame, FPS, atau error numerik. Selalu jalankan perintah di terminal dan laporkan output aslinya.
4. **PREDICTION.md STOP Gate:** Sebelum menjalankan benchmark (`format_compare.py`, `bench.mjs`, perbandingan `raster3d.py` vs `raytrace.py`, uji Euler vs Quaternion) atau membaca solusi bug (`gamma_resize_bug.py`, `triangle_gap_bug.mjs`, `broken_scene.py`, `foot_slide_bug.py`), WAJIB lengkapi `modul-N/PREDICTION.md` lalu **STOP** dan minta pengguna melakukan review serta `git commit` manual.
5. **Anti-404 GitHub Pages:** Setiap `modul-N-<slug>/presentasi-modul-N.html` WAJIB disalin ke `docs/presentasi-modul-N.html` dan ditautkan dari `docs/index.html` sebagai `./presentasi-modul-N.html` (JANGAN gunakan `../`).
6. **Manual Git Control:** DILARANG menjalankan `git commit` atau `git push`. Hanya tampilkan rekomendasi pesan commit (pola `feat(mN): ...` atau `docs(mN): ...`) dan biarkan pengguna mengeksekusinya.
7. **From-Scratch Discipline:** Di Modul 1 & 3, kode inti wajib menggunakan NumPy mentah (tanpa fungsi pengolahan citra Pillow/OpenCV untuk operasi inti). Di Modul 2, rasteriser inti wajib JS polos tanpa framework. Di Modul 4, kinematika inti wajib Python standard library saja.
