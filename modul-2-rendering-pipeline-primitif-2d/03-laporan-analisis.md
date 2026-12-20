# Modul 2 — Laporan Analisis & Persiapan Viva

> **Toolchain Terverifikasi:** `Windows-11-10.0.26300-SP0` | `Node.js v24.19.0` | `npm 12.2.0` | `Three.js 0.160.0` (CDN ESM) | Tanggal: `2026-12-21`.

---

## A1. Pipeline dan Input (Lab 1)

### 1. Ringkasan `pusaka_plan.json` & Walk-Through 7 Tahap Pipeline
Input menggunakan denah deterministik **`code/Module2/pusaka_plan.json`** (*Prambanan-style candi — schematic floor plan*, 13 polyline, 37 segmen, siluet $24 \times 24\text{ m}$, `scale = 22.0 px/m`, `origin = [1.0, 1.0] m`, framebuffer `800 × 600` y-down).

**Walk-through 1 segmen `outer_wall` bawah dari `(0, 0) m` ke `(24, 0) m`:**
1. **Application (`plan.mjs`):** Membaca JSON segmen `outer_wall` `[[0, 0], [24, 0]]` dengan kategori `wall` (`RGB = (68, 1, 84)`).
2. **Vertex Processing (`worldToScreen`):** Mengalikan skala `22 px/m`, menambah origin `1 m`, dan membalik sumbu-$y$ sekali (`y_scr = 600 - 1 - (y + 1)*22`): `(0, 0) -> (22, 577)` dan `(24, 0) -> (550, 577)`.
3. **Primitive Assembly & Clipping:** Kedua vertex dirakit menjadi 1 segmen garis horizontal dan dicek terhadap batas framebuffer `[0, 800) × [0, 600)` (seluruhnya di dalam layar).
4. **Rasterisation (`lineBresenham`):** Menghasilkan `529` kandidat fragment integer sepanjang baris `y = 577` dari `x = 22` hingga `x = 550`.
5. **Fragment Shading:** Menetapkan warna datar `viridis` kategori `wall` (`#440154` / `(68, 1, 84)`) pada setiap fragment.
6. **Per-Fragment Operations:** Mengecek batas framebuffer (`0 <= x < W && 0 <= y < H`) dan menulis menimpa warna siluet di bawahnya.
7. **Framebuffer (`out/plan_scratch.ppm`):** Menyimpan `800 × 600 × 3 = 1,440,000 B` + 15 B header PPM P6 = `1,440,015 B`.

### 2. Analisis Kegagalan Jika 1 Tahap Pipeline Dilewatkan
- Jika **Tahap 3 (Clipping)** dilewatkan pada zoom 10×, segmen yang melampaui koordinat layar akan mengeksekusi iterasi Bresenham jutaan pixel di luar layar (atau menulis keluar indeks array memori / *out-of-bounds*).
- Jika **Tahap 2 (Vertex Processing / y-flip)** dilewatkan, denah 24×24 m akan tergambar mungil di sudut kiri-atas (24×24 pixel) dan terbalik vertikal karena konflik sumbu $y$-up (survei) vs $y$-down (layar).

---

## A2. Primitif From-Scratch & Kecocokan Referensi (Lab 2)

### 1. Reproduksi Manual 1 Pixel pada Shared Edge (`triangle()` di `raster.mjs`)
Diambil pixel **`(4, 4)`** pada quad $6 \times 6$ yang dibelah dua segitiga sepanjang diagonal $y = x$:
- Pusat sampel: $P = (4 + 0.5,\; 4 + 0.5) = \mathbf{(4.5,\; 4.5)}$.
- **Segitiga 1:** $A(2,2),\; B(8,2),\; C(8,8)$ (total $E_{AB}(C) = 36 > 0$):
  - Edge $B \to C$: $(8,2) \to (8,8)$ ($\Delta x=0, \Delta y=6 > 0 \implies$ **left edge**, bias `bBC = 0`): $E_{BC}(P) = 0(2.5) - 6(-3.5) = +21 \implies 21 + 0 = 21 \ge 0$.
  - Edge $C \to A$ (shared edge): $(8,8) \to (2,2)$ ($\Delta x=-6, \Delta y=-6 < 0 \implies$ **bukan top/left**, bias **`bCA = -1`**): $E_{CA}(P) = (-6)(-3.5) - (-6)(-3.5) = 0 \implies 0 + (-1) = \mathbf{-1 < 0}$ &rarr; **DITOLAK oleh T1**.
  - Edge $A \to B$: $(2,2) \to (8,2)$ ($\Delta x=6, \Delta y=0 \implies$ bukan top karena $\Delta x > 0$, bias `-1`): $E_{AB}(P) = 6(2.5) - 0 = 15 \implies 14 \ge 0$.
- **Segitiga 2:** $A(2,2),\; B(8,8),\; C(2,8)$ (total $E_{AB}(C) = 36 > 0$):
  - Edge $A \to B$ (shared edge): $(2,2) \to (8,8)$ ($\Delta x=6, \Delta y=6 > 0 \implies$ **left edge**, bias **`bAB = 0`**): $E_{AB}(P) = 6(2.5) - 6(2.5) = 0 \implies 0 + 0 = \mathbf{0 \ge 0}$.
  - Edge $B \to C$: $(8,8) \to (2,8)$ ($\Delta x=-6, \Delta y=0 \implies$ top edge, bias `0`): $E_{BC}(P) = (-6)(-3.5) - 0 = +21 \ge 0$.
  - Edge $C \to A$: $(2,8) \to (2,2)$ ($\Delta x=0, \Delta y=-6 < 0$, bias `-1`): $E_{CA}(P) = 0 - (-6)(2.5) = +15 \implies 14 \ge 0$.
  - Ketiganya $\ge 0$ &rarr; **DIKLAIM TEPAT SEKALI oleh T2**, cocok 100% dengan `raster.mjs`.

### 2. Bukti Uji Primitif & Referensi (`node tests.mjs` & `compare.mjs`)
- `lineDDA` & `lineBresenham` `(2,1) -> (9,5)`: identik 8 pixel `[(2,1),(3,2),(4,2),(5,3),(6,3),(7,4),(8,4),(9,5)]`.
- Asterisk 24 jari-jari (tiap 15°, radius 68 px): seluruh 8 oktan simetris (`min_px = 49` pada 45°, `max_px = 69` pada sumbu utama) — lihat `figures/asterisk_24spokes.png`.
- Kecocokan terhadap referensi: `node compare.mjs out/square_fill.ppm ref/square_fill_ref.ppm` &rarr; **`144/144 identical pixels, PSNR: inf dB, SSIM: 1.000, max |diff|: 0`**.

![Asterisk 24 Jari-Jari](./figures/asterisk_24spokes.png)

---

## A3. Diagnosis dan Perbaiki Shared-Edge (Lab 2)

- **Diagnosis Pra-Perbaikan ([PREDICTION.md](./PREDICTION.md)):** Dari citra `out/gap_coverage_buggy.ppm` saja, ditemukan tepat `6` pixel merah `[220, 30, 30]` sepanjang diagonal `(2,2)..(7,7)` (`once=30, twice=6, gaps=0`), dengan hipotesis hilangnya *top-left fill rule* pada uji `E >= 0`.
- **Verifikasi `node triangle_gap_bug.mjs`:**

| Mode Uji | `once` | `twice` | `gaps` | Keterangan |
| :--- | :---: | :---: | :---: | :--- |
| `naive >=0 (no rule)` | `30` | **`6`** | `0` | 6 pixel diagonal tergambar ganda (merusak blending/stencil) |
| `strict >0 (no rule)` | `30` | `0` | **`6`** | 6 pixel diagonal hilang (celah retak 1-pixel) |
| **`top-left rule`** | **`36`** | **`0`** | **`0`** | **Watertight sempurna** (bias `0` pada T2 `A->B`, `-1` pada T1 `C->A`) |

![Shared Edge Coverage](./figures/shared_edge_coverage.png)

---

## A4. Pustaka vs From-Scratch & Keputusan Forward/Backward (Lab 3)

### 1. From-Scratch vs Three.js (`web/index.html`, `web/viewer.mjs`)
- Denah `pusaka_plan.json` dirender from-scratch ke `out/plan_scratch.ppm` (`800×600`, `1,440,015 B`, `figures/plan_scratch.png`) dan disiapkan identik pada viewer Three.js (`code/Module2/web/index.html` + `viewer.mjs`) dengan `renderer.setPixelRatio(1)`, `OrthographicCamera(0, 800, 0, 600, -10, 10)`, `THREE.Line`, `ShapeGeometry`, serta tombol `Export PPM`.
- Perbedaan yang diharapkan saat membandingkan ekspor Three.js (`plan_three.ppm`) dengan `out/plan_scratch.ppm` via `compare.mjs` adalah residual tipis hanya di sepanjang tepi garis/siluet (PSNR tinggi tapi terbatas, ~30–40 dB) karena WebGL mengaktifkan *anti-aliasing* (`antialias: true`) sedangkan rasteriser Bresenham integer menghasilkan tepi tajam 1-pixel (*hard aliased*).

![Denah Pusaka3D From-Scratch](./figures/plan_scratch.png)

### 2. Prediksi vs Pengukuran Nyata `node bench.mjs` (`37` segmen, `800×600`, `20` iterasi)

| Zoom | Forward Rasterisation (ms) | Backward Per-Pixel (ms) | Rasio (`bwd / fwd`) | Prediksi Awal |
| :---: | :---: | :---: | :---: | :--- |
| **1×** | **`0.779 ms`** | `278.540 ms` | **`357.7×`** | Forward unggul ~10–50× (aktual jauh lebih besar!) |
| **10×** | **`1.251 ms`** | `113.068 ms` | **`90.4×`** | Forward masih unggul & rasio menyusut tajam (**terkonfirmasi**) |

- **Rekonsiliasi & Keputusan Arsitektur:** Prediksi bahwa *forward* menang pada kedua zoom dan rasio keunggulannya menyusut tajam saat zoom 10× **terbukti nyata** (`357.7× -> 90.4×`). Di zoom 10×, biaya *forward* naik +60.6% (`0.779 -> 1.251 ms`) karena panjang segmen dalam pixel bertambah, sedangkan waktu *backward* turun karena *early reject* & optimasi JIT V8 saat banyak segmen keluar batas. **Keputusan:** Viewer pan/zoom 2D interaktif wajib memakai ***forward* rasterisation** (WebGL/Three.js + clipping viewport) agar tetap jauh di bawah budget 60 fps (`16.67 ms/frame`).

### 3. Pernyataan Keterbatasan (&ge;2 Kondisi Konkret di Mana Pilihan Berbalik)
1. **Scene dengan Jutaan Primitif Mikro/Overdraw Ekstrem Tanpa Culling:** Jika sebuah denah/peta memuat jutaan segmen atau poligon yang saling bertumpuk pada zoom jauh (*zoom out*), *forward* rasterisation tanpa *spatial culling* / LOD harus memproses seluruh jutaan primitif meskipun hanya menyentuh beberapa ratus pixel; sebaliknya *backward* dengan struktur indeks spasial (BVH/Quadtree) hanya menanyakan pixel layar yang terlihat ($O(W \cdot H \cdot \log N)$).
2. **Primitif Analitik Lengkung / Efek Global (SDF, Refleksi, Bayangan):** Untuk kurva implisit (*Signed Distance Fields*), lingkaran presisi tinggi tanpa teselasi, atau refleksi/bayangan *multi-bounce*, pendekatan *backward* (*ray casting / per-pixel evaluation*) memberikan akurasi geometris eksak pada segala tingkat zoom tanpa artefak poligonisasi.

---

## A5. Aksesibilitas Legenda CVD (Lab 1/3)

Legenda 5 kategori pada `web/viewer.mjs` dan `web/cvd.css` menerapkan 3 kanal redundan: ramp **`viridis`** (`wall #440154`, `cella #3b528b`, `stair #21918c`, `shrine #5ec962`, `axis #fde725`), **marker bentuk berbeda** (`■ ◆ ▲ ● ‖`), dan **label teks langsung**, dilengkapi *toggle* filter SVG `<feColorMatrix>` untuk deuteranopia & protanopia. Bukti simulasi 4 kondisi (`Normal`, `Deuteranopia`, `Protanopia`, `Grayscale`) menunjukkan kelima kategori tetap terbedakan tegas:

![Verifikasi Legenda CVD](./figures/legend_cvd_check.png)

---

## A6. Reproducibility & Persiapan Viva

### Transkrip Eksekusi Bersih (Nyata dari Terminal)
```text
$ cd code/Module2
$ node tests.mjs
OK   E2 -- lineDDA (2,1)->(9,5) gives the 8-pixel staircase
OK   E3 -- lineBresenham (2,1)->(9,5) matches DDA, integers only
OK   lines -- all 8 octants: the reflected segment has the same length
OK   E4 -- edge-function signs for A(1,1) B(6,2) C(3,7)
OK   E5 -- barycentric interpolation 10/20/40 at (.5,.25,.25) = 20
OK   top-left rule -- 6x6 square split on y=x: every pixel covered once
OK   no top-left rule -- same square shows the seam (>=0: doubles; >0: gaps)
OK   E1 -- sample-centre: a 2x2 rect at (1,1) lights exactly (1,1),(2,1),(1,2),(2,2)
OK   plan -- worldToScreen flips y once and is invertible on a known point
OK   reference raster -- draw_square fill is byte-identical to ref/square_fill_ref.ppm

ALL CHECKS PASSED  (10 ok, 0 fail)

$ node triangle_gap_bug.mjs
naive >=0 (no rule)        once=30  twice=6  gaps=0
strict >0 (no rule)        once=30  twice=0  gaps=6
top-left rule              once=36  twice=0  gaps=0

$ node bench.mjs
zoom    forward (ms)    backward (ms)   ratio (bwd/fwd)
1x      0.779           278.540         357.7x
10x     1.251           113.068         90.4x
```

### Checklist & Catatan Persiapan Viva
- [x] `node tests.mjs` siap dijalankan langsung (`10 ok, 0 fail`) & `code/Module2/web/index.html` siap dijalankan via `npx serve .` (`/web/`).
- [x] **Jawaban Skenario Lanjutan (*"Bagaimana jika target-nya WebGPU / sebuah canvas 4K?"*):**
  1. **Canvas 4K (`3840×2160` = `8.29 juta pixel`, 17.3× lebih banyak dari `800×600`):** Biaya *backward* per-pixel akan membengkak ~17× lipat (`278.5 ms -> ~4.8 detik/frame` di CPU!), sedangkan *forward* rasterisation di GPU hanya menambah beban fragment shader pada pixel yang tertutup primitif.
  2. **Migrasi ke WebGPU:** Pipeline 7-tahap tetap sama, tetapi API berubah menjadi eksplisit (`GPURenderPipeline`, shader **WGSL** menggantikan GLSL, *command encoder* & *render pass* terpisah) dengan overhead CPU draw-call jauh lebih rendah dan dukungan *compute shader* untuk *culling* atau rasterisasi software paralel di GPU.
  3. **HiDPI / 4K:** Tetap kendalikan `devicePixelRatio` secara sadar saat mencocokkan piksel referensi vs ketajaman layar Retina.
