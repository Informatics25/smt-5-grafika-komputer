# PROMPT.md — Playbook Prompt Berurutan untuk Antigravity

Salin dan tempel prompt di bawah ini satu per satu secara berurutan di workspace **Antigravity**. Jangan melompat ke fase berikutnya sebelum fase aktif lulus 100%.

---

## Fase 0: Audit Struktur, Ekstrak Starter Code & Inventaris (Read-Only Analisis)

```text
Baca AGENTS.md dan .agent/rules/grafika-guardrails.md terlebih dahulu.
Lakukan Fase 0 dengan langkah berikut:
1. Periksa kelengkapan struktur folder grafika-komputer/ (modul-1 s.d. modul-4, docs/index.html, materials/zip/, code/).
2. Jika ada file starter code .zip di materials/zip/, ekstrak ke code/Module1/, code/Module2/, code/Module3/, dan code/Module4/ tanpa membuat folder ganda (mis. hindari code/Module1/Module1/). Jika starter code belum ada, laporkan daftar file yang ada di materials/zip/.
3. Buat tabel inventaris read-only yang memetakan seluruh file starter code, perintah test/build, dan dependensi (Python/NumPy/Pillow, Node/Three.js, Godot 4) yang terdeteksi di lingkungan saya.
4. JANGAN mengubah kode praktikum dan JANGAN menjalankan git commit/push.
```

---

## Fase 1: Modul 1 — Representasi Digital, Warna & Memori

```text
Jalankan workflow 4 tahap (.agent/workflows/run-module.md) untuk Modul 1 (modul-1-representasi-digital-warna-memori/ & code/Module1/).
Ikuti urutan ketat:
1. Tahap 1 (Studi Pendahuluan): Bantu lengkapi modul-1-representasi-digital-warna-memori/01-studi-pendahuluan.md untuk Q1–Q5 (sampling Nyquist, bit depth 8-bit vs 5-bit, konversi manual RGB(200,100,50)->HSV, kurva sRGB vs linear, budget 1080p & atlas 4K mip 4/3, tabel format, insiden GPU Gems 3/CSS Color 4 & jet->viridis).
2. Tahap 2A (GERBANG STOP PREDICTION.md): Sebelum menjalankan format_compare.py atau melihat solusi gamma_resize_bug.py, lengkapi modul-1-representasi-digital-warna-memori/PREDICTION.md dengan prediksi format terkecil & artefak JPEG (crop halus vs relief) serta diagnosis awal downscale pucat. BERHENTI di sini agar saya bisa me-review dan meng-commit PREDICTION.md secara manual.
3. Tahap 2B (Setelah saya konfirmasi commit): Catat toolchain, jalankan/implementasikan primitif from-scratch NumPy (histogram, box blur, resample nearest/bilinear, luma Rec.709, simulasi CVD), perbaiki gamma_resize_bug.py, buat demo banding & aliasing, jalankan make data && make test && make report sampai ALL CHECKS PASSED, dan simpan screenshot/bukti visual ke modul-1-representasi-digital-warna-memori/figures/.
4. Tahap 3 (Laporan Analisis): Lengkapi 03-laporan-analisis.md (A1–A6, reproduksi manual byte & blok 2x2, rekonsiliasi format + >=2 keterbatasan, persiapan Viva) hanya dengan angka nyata dari eksekusi.
5. Tahap 4 (PPT HTML Interaktif): Buat modul-1-representasi-digital-warna-memori/presentasi-modul-1.html (sertakan simulator sRGB-vs-Linear & kalkulator VRAM + bukti visual figures/) lalu cerminkan ke docs/presentasi-modul-1.html (Anti-404).
Jangan jalankan git commit/push otomatis.
```

---

## Fase 2: Modul 2 — Rendering Pipeline & Primitif 2D

```text
Jalankan workflow 4 tahap (.agent/workflows/run-module.md) untuk Modul 2 (modul-2-rendering-pipeline-primitif-2d/ & code/Module2/).
Ikuti urutan ketat:
1. Tahap 1 (Studi Pendahuluan): Lengkapi 01-studi-pendahuluan.md untuk Q1–Q5 (pipeline 7-tahap, forward vs backward, DDA & Bresenham manual (2,1)->(9,5), edge function & barycentric A(1,1) B(6,2) C(3,7), aturan top-left, insiden half-pixel Direct3D 9 vs D3D10, Three.js & legenda CVD).
2. Tahap 2A (GERBANG STOP PREDICTION.md): Sebelum menjalankan bench.mjs atau melihat solusi triangle_gap_bug.mjs, lengkapi modul-2-rendering-pipeline-primitif-2d/PREDICTION.md (prediksi forward vs backward pada zoom 1x & 10x, serta diagnosis awal shared-edge). BERHENTI agar saya bisa me-review dan meng-commit PREDICTION.md secara manual.
3. Tahap 2B (Setelah konfirmasi commit): Implementasikan rasteriser JS polos (lineDDA, lineBresenham 8 oktan, triangle + top-left rule, barycentric), perbaiki triangle_gap_bug.mjs (buktikan once=36, twice=0, gaps=0), uji asterisk 24-jari-jari, jalankan npm test / node tests.mjs sampai ALL CHECKS PASSED, bangun viewer Three.js dengan setPixelRatio(1) + legenda 5 kategori (viridis + bentuk + label + toggle filter SVG deuteranopia), jalankan compare.mjs & bench.mjs, dan simpan bukti ke figures/.
4. Tahap 3 (Laporan Analisis): Lengkapi 03-laporan-analisis.md (A1–A6, hitung manual edge function 1 pixel, rekonsiliasi bench.mjs + >=2 keterbatasan, persiapan Viva).
5. Tahap 4 (PPT HTML Interaktif): Buat modul-2-rendering-pipeline-primitif-2d/presentasi-modul-2.html (sertakan simulator Bresenham & Top-Left Rule interaktif + bukti visual) lalu cerminkan ke docs/presentasi-modul-2.html (Anti-404).
Jangan jalankan git commit/push otomatis.
```

---

## Fase 3: Modul 3 — Transformasi 3D, Proyeksi, Texture & Real-Time Rendering

```text
Jalankan workflow 4 tahap (.agent/workflows/run-module.md) untuk Modul 3 (modul-3-transformasi-3d-proyeksi-realtime/ & code/Module3/).
Ikuti urutan ketat:
1. Tahap 1 (Studi Pendahuluan): Lengkapi 01-studi-pendahuluan.md untuk Q1–Q5 (koordinat homogen 4x4, hitung manual T*Ry(90) vs urutan terbalik pada (2,3,4,1), dualitas view matrix, turunan perspektif segitiga sebangun, clipping sebelum bagi w, z-buffer & presisi 24-bit near=0.01 far=1000, UV perspective-correct, mipmap, insiden Nathan Reed Depth Precision & OpenGL vs Direct3D, alur draw call WebGL).
2. Tahap 2A (GERBANG STOP PREDICTION.md): Sebelum menjalankan benchmark raster3d.py vs raytrace.py atau melihat perbaikan broken_scene.py, lengkapi modul-3-transformasi-3d-proyeksi-realtime/PREDICTION.md (prediksi rasio frame-time & kualitas shadow/reflection, serta diagnosis awal 3 bug: inside-out, zfight, stretched). BERHENTI agar saya bisa me-review dan meng-commit PREDICTION.md secara manual.
3. Tahap 2B (Setelah konfirmasi commit): Implementasikan pipeline NumPy (transforms.py, raster3d.py dengan z-buffer + UV perspective-correct + Lambert, raytrace.py pinhole + Moller-Trumbore), perbaiki 3 bug broken_scene.py, bangun piramida mipmap 4-level, jalankan python make_model.py && python tests.py sampai ALL CHECKS PASSED, bangun viewer WebGL Three.js (OrbitControls, sRGB, setPixelRatio(1)), bandingkan dengan compare.py, dan simpan bukti ke figures/.
4. Tahap 3 (Laporan Analisis): Lengkapi 03-laporan-analisis.md (A1–A6, hitung manual Mp & V(Mp) >=3 desimal, bukti SSIM & histogram depth 3 bug, rekonsiliasi raster vs raytrace + >=2 keterbatasan, persiapan Viva).
5. Tahap 4 (PPT HTML Interaktif): Buat modul-3-transformasi-3d-proyeksi-realtime/presentasi-modul-3.html (sertakan simulator MVP 3D & presisi depth 1/z interaktif + bukti visual) lalu cerminkan ke docs/presentasi-modul-3.html (Anti-404).
Jangan jalankan git commit/push otomatis.
```

---

## Fase 4: Modul 4 — Animasi, Kinematika & Game Engine

```text
Jalankan workflow 4 tahap (.agent/workflows/run-module.md) untuk Modul 4 (modul-4-animasi-kinematika-game-engine/ & code/Module4/).
Ikuti urutan ketat:
1. Tahap 1 (Studi Pendahuluan): Lengkapi 01-studi-pendahuluan.md untuk Q1–Q5 (FK 2-bone manual panjang 3 & 2 sudut 30 & 60 deg, IK reachability & aturan cosinus, CCD/FABRIK, Catmull-Rom, Euler Rz Ry Rx & gimbal lock, norm quaternion & slerp, insiden Apollo 11 & foot-sliding Cyberpunk 2077, game loop real-time).
2. Tahap 2A (GERBANG STOP PREDICTION.md): Sebelum menguji gimbal lock pada rig Godot atau melihat solusi foot_slide_bug.py, lengkapi modul-4-animasi-kinematika-game-engine/PREDICTION.md (prediksi kombinasi sudut Euler yang gagal dicapai rig vs quaternion, serta rumus diagnosis awal foot-sliding). BERHENTI agar saya bisa me-review dan meng-commit PREDICTION.md secara manual.
3. Tahap 2B (Setelah konfirmasi commit): Implementasikan primitif Python stdlib (fk.py termasuk 3-bone, ik.py dengan UnreachableTarget, spline.py, quaternion.py termasuk sumbu lock urutan alternatif), perbaiki foot_slide_bug.py (celah = 0.00 m), jalankan python tests.py sampai ALL CHECKS PASSED, verifikasi & rakit scene di godot_project/ (Godot 4.2+, catat lisensi aset), siapkan ekspor HTML5/Desktop, dan simpan screenshot bukti ke figures/.
4. Tahap 3 (Laporan Analisis): Lengkapi 03-laporan-analisis.md (A1–A5, FK manual >=3 desimal, bukti gimbal lock urutan alternatif, rumus foot-slide, rekonsiliasi Euler vs quaternion + >=2 keterbatasan, persiapan Viva).
5. Tahap 4 (PPT HTML Interaktif): Buat modul-4-animasi-kinematika-game-engine/presentasi-modul-4.html (sertakan simulator 2-Bone FK/IK interaktif + bukti visual) lalu cerminkan ke docs/presentasi-modul-4.html (Anti-404).
Jangan jalankan git commit/push otomatis.
```

---

## Fase 5: Modul 5 — Grafika AI: NeRF, World Model & Augmented Reality

```text
Jalankan workflow 4 tahap (.agent/workflows/run-module.md) untuk Modul 5 (modul-5-grafika-ai-nerf-world-model-ar/ & code/Module5/).
Ikuti urutan ketat:
1. Tahap 1 (Studi Pendahuluan): Lengkapi 01-studi-pendahuluan.md untuk Q1–Q5 (pembangkitan ray pinhole dibalik & hitung manual f=100, (320,240), piksel (400,240); volume rendering alpha/transmittance & hitung manual 3 sampel (0.5, 0.5, 1.0); differentiable renderer, softplus/sigmoid & verifikasi central finite differences; insiden ArtStation Des 2022 & pindaian Nefertiti 2016 + provenans; AR marker vs SLAM & skala meter).
2. Tahap 2A (GERBANG STOP PREDICTION.md): Sebelum membaca angka perbaikan nerf_bug.py atau menguji oklusi hotspot di <model-viewer>, lengkapi modul-5-grafika-ai-nerf-world-model-ar/PREDICTION.md (alasan training PSNR saja tidak cukup pada 2 view rapat [0,20] deg vs held-out 190 deg, serta prediksi hotspot paling sulit di-occlusion-cull). BERHENTI agar saya bisa me-review dan meng-commit PREDICTION.md secara manual.
3. Tahap 2B (Setelah konfirmasi commit): Jalankan & verifikasi primitif from-scratch NumPy (ray_generator.py, volume_render.py, capture.py, fit_nerf_toy.py, cek gradien finite-difference + uji rusak sengaja, perbaikan nerf_bug.py >1 dB novel-view, eksperimen inisialisasi sigma_raw / view tambahan), jalankan python tests.py sampai ALL CHECKS PASSED, bangun & verifikasi ar_app/ (make_temple_glb.py, verify_ar_app.py 10/10, 5 hotspot dwibahasa + mode kuis + ar-scale="fixed"), dan simpan bukti visual ke figures/.
4. Tahap 3 (Laporan Analisis): Lengkapi 03-laporan-analisis.md (A1–A5, reproduksi manual arah ray >=3 desimal, bukti finite-difference, diagnosis nerf_bug.py, rekonsiliasi oklusi AR + >=2 keterbatasan + integrasi capstone M3/M4, persiapan Viva).
5. Tahap 4 (PPT HTML Interaktif): Buat modul-5-grafika-ai-nerf-world-model-ar/presentasi-modul-5.html (sertakan simulator Volume Rendering & Transmittance interaktif + bukti visual) lalu cerminkan ke docs/presentasi-modul-5.html (Anti-404).
Jangan jalankan git commit/push otomatis.
```

---

## Fase Audit Cross-Check (Read-Only)

```text
Lakukan audit cross-check READ-ONLY pada seluruh repositori grafika-komputer/:
1. Periksa kelengkapan seluruh file dokumentasi Modul 1 s.d. Modul 5 (README.md, 01-studi-pendahuluan.md, 02-praktikum.md, 03-laporan-analisis.md, PREDICTION.md, dan isi figures/) — pastikan tidak ada placeholder kosong atau angka fiktif.
2. Validasi aturan Anti-404 di docs/: pastikan docs/index.html dan docs/presentasi-modul-1..5.html semua ada, tidak ada tautan relatif '../modul-...', dan seluruh referensi gambar valid.
3. Jalankan uji regresi untuk seluruh modul (Modul 1: tests.py, Modul 2: node tests.mjs, Modul 3: python tests.py, Modul 4: python tests.py, Modul 5: python tests.py) dan tampilkan ringkasan PASS/FAIL.
4. Jalankan git status untuk memastikan tidak ada file build/cache/zip/secret yang bocor dari .gitignore.
Laporkan temuan dalam bentuk tabel checklist. Jangan ubah file atau commit.
```

---

## Fase Finalisasi & Publikasi GitHub Pages

```text
Lakukan finalisasi repositori grafika-komputer/ sebelum push akhir:
1. Sinkronkan ringkasan hasil pengukuran nyata & tautan bukti visual terbaru dari Modul 1–5 ke docs/index.html dan README.md root.
2. Audit seluruh tautan Markdown di README.md, .github/profile/README.md, dan tiap folder modul agar bebas broken link.
3. Jalankan verifikasi regresi penuh terakhir untuk Modul 1–5.
4. Berikan panduan langkah-demi-langkah (perintah git add, git commit, git push) yang siap saya jalankan secara manual untuk mempublikasikan ke GitHub Organization dan mengaktifkan GitHub Pages (branch main, folder /docs).
```
