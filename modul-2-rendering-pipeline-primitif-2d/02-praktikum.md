# Modul 2 — Checklist Praktikum (`code/Module2/`)

## Perintah Utama
```powershell
cd code/Module2
node tests.mjs
node draw_plan.mjs --w 800 --h 600 --fill
node draw_square.mjs --mode fill
node triangle_gap_bug.mjs
node bench.mjs
npx serve .   # buka http://localhost:3000/web/
```

## Informasi Toolchain (Tercatat & Terverifikasi)
- **OS:** `Windows-11-10.0.26300-SP0`
- **Node.js / npm:** `Node v24.19.0` / `npm 12.2.0`
- **Three.js:** `0.160.0` (ESM importmap CDN di `web/index.html`)
- **Tanggal Verifikasi:** `2026-12-21`

---

## Lab 1: Denah Pusaka3D + Pipeline + Refleksi Insiden
- [x] Menggunakan denah deterministik `pusaka_plan.json` (fallback terdokumentasi: 13 polyline, 37 segmen, siluet `24×24 m`, `scale=22 px/m`, `origin=[1,1] m`).
- [x] Walk-through 7 tahap pipeline untuk 1 segmen `outer_wall` ditulis lengkap di `03-laporan-analisis.md` (A1).
- [x] Prediksi forward vs backward pada zoom 1× & 10× ditulis di `PREDICTION.md` sebelum menjalankan `bench.mjs`.
- [x] Refleksi kasus Direct3D 9 half-pixel (Q4) & konvensi pusat `(x+0.5, y+0.5)` terdokumentasi di `01-studi-pendahuluan.md` & `03-laporan-analisis.md`.

## Lab 2: Rasteriser From-Scratch (JS Polos) + Diagnosis-dan-Perbaiki
- [x] `lineDDA` & `lineBresenham` (8 oktan) lulus uji `node tests.mjs` (`(2,1)->(9,5)` identik 8 pixel; 8 oktan simetris).
- [x] `triangle` (edge function + top-left rule) & `barycentric` lulus uji `node tests.mjs` (`edge(A,B,C)=28`, interpolasi `10/20/40 -> 20`, byte-identik `144/144` dengan `ref/square_fill_ref.ppm`, `PSNR: inf dB`, `max |diff|: 0`).
- [x] Diagnosis `triangle_gap_bug.mjs` dari pixel `out/gap_coverage_buggy.ppm` ditulis di `PREDICTION.md` sebelum membaca kode perbaikan; verifikasi membuktikan `naive >=0 -> once=30, twice=6, gaps=0`, `strict >0 -> once=30, twice=0, gaps=6`, dan `top-left rule -> once=36, twice=0, gaps=0` (`figures/shared_edge_coverage.png`).
- [x] Uji sample-centre E1 (`2×2` pada `(1,1)` menyalakan tepat `(1,1),(2,1),(1,2),(2,2)`) lulus di `tests.mjs`.
- [x] Uji kesadaran-oktan asterisk 24-jari-jari (tiap 15°, radius 68 px) dijalankan: `min_px=49` (45°), `max_px=69` (sumbu utama) (`figures/asterisk_24spokes.png`).

## Lab 3: Render Three.js + Keputusan Forward/Backward + Ship
- [x] Viewer Three.js (`code/Module2/web/index.html`, `viewer.mjs`, `cvd.css`) terverifikasi menggunakan `renderer.setPixelRatio(1)`, `OrthographicCamera(0, W, 0, H, -10, 10)`, `THREE.Line` + `ShapeGeometry`, ekspor PPM (`exportPPM`), legenda 5 kategori (`viridis` + marker `■ ◆ ▲ ● ‖` + label), serta toggle filter SVG `deuteranopia` & `protanopia`.
- [x] Denah from-scratch (`out/plan_scratch.ppm`, `800×600`, `1,440,015 B`) disimpan ke `figures/plan_scratch.png` dan verifikasi legenda CVD ke `figures/legend_cvd_check.png`.
- [x] **STOP Gate:** `PREDICTION.md` di-commit sebelum menjalankan `node bench.mjs`: hasil nyata zoom 1× (`forward 0.779 ms` vs `backward 278.540 ms`, rasio `357.7×`) dan zoom 10× (`forward 1.251 ms` vs `backward 113.068 ms`, rasio `90.4×`).
- [x] Seluruh suite `node tests.mjs` menghasilkan **`ALL CHECKS PASSED (10 ok, 0 fail)`**.
