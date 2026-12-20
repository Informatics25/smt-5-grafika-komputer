# Modul 2 — Checklist Praktikum (`code/Module2/`)

## Perintah Utama
```bash
cd code/Module2
npm install
node tests.mjs
node draw_plan.mjs -w 800 -h 600
node draw_square.mjs --mode fill
node triangle_gap_bug.mjs
node bench.mjs
npx serve web
```

## Informasi Toolchain
- OS / Node.js / Browser / Three.js / Tanggal: `[Isi setelah cek]`

---

## Lab 1: Telusuri Denah Sendiri + Pipeline + Refleksi Insiden
- [ ] Telusuri denah bangunan warisan budaya sendiri ke `myplan.json` (atau pakai `pusaka_plan.json` sebagai fallback terdokumentasi).
- [ ] Tulis walk-through 1 baris per tahap pipeline (7 tahap) untuk 1 segmen dinding dari JSON hingga pixel menyala.
- [ ] Tulis prediksi forward vs backward untuk zoom 10x di `PREDICTION.md`.
- [ ] Baca 1 referensi (OpenGL wiki / WebGL Fundamentals / source `Line` Three.js) & catat 1 perbedaan dari `raster.mjs` (~0.5 halaman).
- [ ] Tulis refleksi kasus Direct3D 9 half-pixel (Q4), baris konvensi pusat di `raster.mjs`, citra uji, & usulan pencegahan (~0.5 halaman).

## Lab 2: Rasteriser From-Scratch (JS Polos) + Diagnosis-dan-Perbaiki
- [ ] Implementasikan `lineDDA(A, B)` & `lineBresenham(A, B)` untuk seluruh 8 oktan (reproduksi 8 pixel `(2,1)->(9,5)`).
- [ ] Implementasikan `triangle(fb, A, B, C, rgb)` (edge function + top-left rule; cocokkan `ref/tri_ref.ppm` dengan `max |diff| = 0`) dan `barycentric(A, B, C, P)`.
- [ ] Diagnosis `triangle_gap_bug.mjs` dari pixel saja (commit `PREDICTION.md` dulu!), ganti ke `triangle`, buktikan `once=36, twice=0, gaps=0`.
- [ ] Uji konvensi sample-centre pada rectangle 2x2 di `(1,1)`: pusat (`2x2`) vs sudut (`3x3`).
- [ ] Terapkan &ge;1 perbaikan berbasis pitfall (clamp bounding box + ukur percepatan, anti-aliasing Wu + linear blend, atau auto-flip winding).
- [ ] Jalankan uji kesadaran-oktan asterisk 24-jari-jari (tiap 15&deg;, panjang &plusmn;1 pixel).

## Lab 3: Render Three.js + Keputusan Forward/Backward + Ship
- [ ] Render `myplan.json` di `web/` dengan Three.js (`Line` + `ShapeGeometry`, `setPixelRatio(1)`), ekspor ke `plan_three.png`.
- [ ] Bandingkan `out/plan_scratch.ppm` vs `plan_three.png` lewat `compare.mjs`; jelaskan residual edge (anti-aliasing).
- [ ] **STOP Gate:** Pastikan `PREDICTION.md` sudah di-commit, lalu jalankan `node bench.mjs` (zoom 1x & 10x), tabulasikan ms, & rekonsiliasikan.
- [ ] Bangun legenda aksesibel 5 kategori (ramp `viridis`, bentuk marker berbeda, label teks, & toggle filter SVG deuteranopia); simpan screenshot ON/OFF ke `figures/`.
- [ ] Publikasikan `web/` ke GitHub Pages & uji reproduksi dari clone bersih (`npm install && npm test && npx serve web`).

## Jebakan Umum (Pitfalls)
1. Sampling pada sudut pixel `(x, y)` alih-alih pusat `(x+0.5, y+0.5)`.
2. Tidak menerapkan aturan top-left (seam double-draw atau celah 1-pixel).
3. Membandingkan edge function floating-point dengan `== 0`.
4. Winding segitiga tidak konsisten (CW vs CCW) & drift sumbu-Y (JSON y-up vs layar y-down).
5. Tidak memaksa `renderer.setPixelRatio(1)` saat ekspor canvas di layar Retina/HiDPI.
