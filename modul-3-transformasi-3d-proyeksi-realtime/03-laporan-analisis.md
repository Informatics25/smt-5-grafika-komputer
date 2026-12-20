# Modul 3 — Laporan Analisis & Persiapan Viva

> **Toolchain Terverifikasi:** `Windows-11-10.0.26300-SP0` | `Python 3.13.0` | `NumPy 2.4.4` | `Pillow 12.1.1` | `Node v24.19.0` | `Three.js 0.160.0` | Tanggal: `2026-12-21`.

---

## A1. Transformasi dan 6 Coordinate Space (Lab 1)

### 1. Telusuran 1 Vertex Acuan `p = (2.0, 3.0, 4.0, 1.0)` (`worked_example.py`)
Matriks: $M = R_y(90^\circ)\,T(1, 0, -1)$, $V = \text{lookAt}(\text{eye}=[0,0,8],\; \text{center}=[0,0,0])$, $P = \text{perspective}(60^\circ, 1.0, 1.0, 50.0)$, viewport `800 × 600`.

| Space | Operasi | Nilai Terukur (`worked_example.py`) | Keterangan |
| :--- | :--- | :--- | :--- |
| **1. Object** | Input | `[2.000, 3.000, 4.000, 1.000]` | Koordinat lokal model |
| **2. World** | `M @ p` | `[3.000, 3.000, -3.000, 1.000]` | Translasi dulu `(3,3,3)`, lalu `Ry(90°)` |
| **3. View (Eye)** | `V @ world` | `[3.000, 3.000, -11.000, 1.000]` | Di depan kamera (`z = -11`, jarak `11`) |
| **4. Clip** | `P @ eye` | `[5.196, 5.196, 9.408, 11.000]` | `w = -z_eye = 11.000`; lolos `-w <= x,y,z <= w` |
| **5. NDC** | `clip / w` | `[0.472, 0.472, 0.855]` | Sudah `0.855` padahal baru ~20% menuju `far=50`! |
| **6. Screen** | `viewport` | `[589, 158]`, depth `0.928` | Pixel layar `800×600` (`y`-down) |

### 2. Reproduksi Manual `Mp` dan `V(Mp)` (&ge;3 Desimal) & Interpretasi Kolom
- **Hitung manual `Mp`:**
  - $T(1,0,-1)\,(2,3,4,1)^T = (2+1,\; 3+0,\; 4-1,\; 1)^T = (3.000,\; 3.000,\; 3.000,\; 1.000)^T$.
  - $R_y(90^\circ)\,(3,3,3,1)^T = (0\cdot 3 + 1\cdot 3,\; 3,\; -1\cdot 3 + 0\cdot 3,\; 1)^T = \mathbf{(3.000,\; 3.000,\; -3.000,\; 1.000)^T}$.
  - *Interpretasi kolom `M`:* Kolom 1 `(0, 0, -1, 0)` (sumbu `+x` model kini menghadap `-z`), Kolom 2 `(0, 1, 0, 0)` (`+y` tetap), Kolom 3 `(1, 0, 0, 0)` (`+z` model kini ke `+x`), Kolom 4 `(-1, 0, -1, 1)` (origin model berpindah ke `(-1, 0, -1)`).
- **Hitung manual `V(Mp)`:** Kamera di `(0, 0, 8)` menghadap `(0, 0, 0)` tanpa rotasi ($R_c = I$), maka $V = T(0, 0, -8)$:
  $$V(Mp) = (3.000,\; 3.000,\; -3.000 - 8.000,\; 1.000)^T = \mathbf{(3.000,\; 3.000,\; -11.000,\; 1.000)^T}$$
  Cocok eksak hingga 3 desimal dengan output `worked_example.py`!

---

## A2. Pipeline From-Scratch & Referensi (Lab 2)

- **Suite `python tests.py`:** **`ALL CHECKS PASSED`** (8/8):
  - `E1`: `(2,3,4) -> (3,3,-3)`, divide `d=2 -> (2,2)`, urutan terbalik `(5,3,-3)`.
  - `E2`: dualitas kamera `+x == model -x` identik.
  - `E3`: `perspective` memetakan `z=-n -> -1`, `z=-f -> +1`, `z=-3 -> 0.5`.
  - `E4`: `u` perspective-correct di titik tengah layar = `0.1` (naif `0.5`).
  - `E5`: depth barycentric `0.20/0.50/0.90` pada `(0.25, 0.25, 0.50)` = `0.625`.
  - Demo segitiga (`--demo-triangle`): `1,199` fragments, centroid perspective-correct UV `(0.410, 0.337)` vs naif `(0.500, 0.333)`.
  - Demo overlap (`--demo-overlap`): `0` pixel di mana segitiga belakang menang z-test (oklusi sempurna).
  - Frame referensi: `ref/temple_ref.ppm` **byte-identical** pada re-render.
- **Perbandingan 2 Renderer Independen (`raster3d.py` vs `raytrace.py` pada `256×256`):**
  - `python compare.py out/temple_raster.ppm out/temple_rt.ppm` &rarr; **`PSNR: 76.9 dB`**, **`SSIM: 1.000`**, **`mean |diff|: 0.0`**, **`max |diff|: 10`** (hanya segelintir pixel batas tepi).

![Raster3D vs Raytrace vs Depth vs Diff x6](./figures/raster_vs_raytrace.png)

---

## A3. Diagnosis dan Perbaiki 3 Bug (`broken_scene.py`, Lab 2)

| Bug | Diagnosis Pra-Perbaikan (`PREDICTION.md`) | Akar Masalah Terkonfirmasi & 1 Perubahan Perbaikan | Bukti Kuantitatif (Bad vs Fixed) |
| :--- | :--- | :--- | :--- |
| **`inside-out`** | Winding/handedness terbalik + backface culling membuang sisi depan | Seluruh segitiga dibalik urutannya (`faces[:, ::-1]`) dengan `cull_back=True` sehingga dinding luar dibuang & interior terlihat. **Fix:** pulihkan winding CCW asli. | **`SSIM = 0.790`**, **`PSNR = 14.3 dB`**, beda depth rata-rata `0.082 NDC`, `31,059` vs `33,546` fragments |
| **`zfight`** | `near` terlalu kecil meremukkan presisi depth buffer | `near = 1e-3` dengan depth buffer 16-bit membuat dua quad bersilangan kolaps ke kode depth yang sama. **Fix:** naikkan `near` dari `1e-3` ke `1.0`. | **`2,852` px salah** (`near=1e-3`) turun drastis menjadi **`184` px** (`near=1.0`); **`SSIM = 0.779`**, **`PSNR = 16.7 dB`** |
| **`stretched`** | Rasio/skala non-uniform atau urutan transformasi keliru | Skala non-uniform `[2.2, 0.5, 1.0]` dan urutan perkalian matriks model keliru setelah rotasi (`[[2.52, 0, 0.8], [0, 0.7, 0], [-1.77, 0, 1.15]]`). **Fix:** gunakan `GOOD_MODEL = T @ Ry(35) @ S(1.4)`. | **`SSIM = 0.594`**, **`PSNR = 11.5 dB`** (distorsi geometris paling ekstrem) |

![Perbandingan 3 Bug Bad vs Fixed](./figures/broken_scenes_3bugs.png)
![Histogram Depth Z-Fighting](./figures/zfight_depth_hist.png)

---

## A4. Keputusan Rasterisation vs Ray Tracing (Lab 3)

### 1. Prediksi vs Pengukuran Nyata (`data/pusaka_model.obj`, 180 segitiga, `256×256`)

| Renderer | Pure Render Time (In-Process) | Total CLI Time (Incl. Startup) | Output Agreement (`compare.py`) | Shadow & Reflection |
| :--- | :---: | :---: | :---: | :--- |
| **`raster3d.py` (Forward Z-Buffer)** | **`128.8 ms`** | `737.3 ms` | Baseline (`68,916` frags) | Butuh trik (*shadow map*, SSR) |
| **`raytrace.py` (Pinhole + Möller–Trumbore)** | **`1044.1 ms`** | `1780.0 ms` | **`PSNR 76.9 dB`, `SSIM 1.000`** (`33,842` hits) | Akurat fisik via *secondary rays* |
| **Rasio (`raytrace / raster3d`)** | **`8.11×` lebih cepat** | `2.41×` lebih cepat | Hampir identik secara fisis | Ray tracing unggul jauh |

- **Rekonsiliasi & Keputusan:** Rasio murni **`8.11×`** jatuh tepat di dalam rentang prediksi awal (`5×–30×`) di `PREDICTION.md`! **Keputusan:**
  - **Viewer Interaktif Real-Time (Browser):** **Rasterisation (WebGL / Three.js)** — `code/Module3/web/index.html` & `viewer.js` (`OrbitControls`, `THREE.SRGBColorSpace`, `setPixelRatio(1)`) berjalan mulus pada 60 fps ($\le 16.67\text{ ms}$).
  - **Beauty Shot Marketing / Dokumentasi Offline:** **Ray Tracing / Path Tracing** untuk kualitas bayangan lembut, pantulan, dan *global illumination*.

### 2. Pernyataan Keterbatasan (&ge;2 Kondisi Konkret)
1. **Skalabilitas Ray Tracing dengan BVH / Hardware RT Core:** Keunggulan `8.11×` rasteriser di sini diukur melawan ray tracer *brute-force* $O(W \cdot H \cdot N)$ tanpa akselerasi spasial. Pada scene dengan jutaan segitiga kecil, ray tracer berbasis **BVH + GPU RT Core (DXR/OptiX)** ($O(W \cdot H \cdot \log N)$) dapat menyamai atau menyalip rasteriser untuk efek refleksi & bayangan kompleks.
2. **Ketiadaan MSAA & Post-Processing di `raster3d.py`:** Rasteriser NumPy hanya melakukan 1 sampel per pixel (*hard aliased*) sehingga perbandingan terhadap WebGL Three.js (`antialias: true`) akan selalu memiliki residual tepi siluet (~30 dB PSNR) meskipun transformasi dan tekstur interiornya identik.

---

## A5. Texture & Sampling (Lab 2)

- **UV Perspective-Correct vs Naif (Contoh E4, `wL=1, wR=9`):** Di titik tengah layar ($t=0.5$), interpolasi linear naif memberi `u = 0.50`, sedangkan interpolasi `u/w` & `1/w` memberi **`u = 0.10`** (sesuai dengan *foreshortening* lantai menjauh).
- **Piramida Mipmap 4-Level:** Dibangun dari `data/relief.ppm` menggunakan *box downscale* 2× di ruang *linear light* (`256×256 -> 128×128 -> 64×64 -> 32×32`), mencegah aliasing/kelap-kelip saat permukaan candi dilihat dari kejauhan.

![UV Perspective-Correct & Mipmap 4-Level](./figures/uv_and_mipmap.png)

---

## A6. Reproducibility & Persiapan Viva

### Transkrip Eksekusi Bersih (Nyata dari Terminal)
```text
$ cd code/Module3
$ python make_model.py
wrote data/pusaka_model.obj  (120 verts, 180 triangles)
wrote data/relief.ppm  (256x256, 196623 bytes)

$ python tests.py
OK   E1  running point (2,3,4) -> (3,3,-3); divide d=2 -> (2,2); order matters
OK   E2  camera +x == model -x (identical points)
OK   E3  perspective: z=-n -> ndc -1 ; z=-f -> ndc +1 ; z=-3 -> 0.5
OK   E4  perspective-correct u at screen centre = 0.1 (naive 0.5)
OK   E5  barycentric depth 0.20/0.50/0.90 at (.25,.25,.5) = 0.625
OK   projection pipeline shapes + viewport
OK   one-triangle z-buffer render fills a plausible region, flat depth
OK   temple frame matches ref/temple_ref.ppm (byte-identical on re-render)

ALL CHECKS PASSED

$ python compare.py out/temple_raster.ppm out/temple_rt.ppm
same size 256x256   PSNR: 76.9 dB   SSIM: 1.000   mean |diff|: 0.0   max |diff|: 10
```

### Checklist & Catatan Persiapan Viva
- [x] `python tests.py` siap dijalankan langsung (`ALL CHECKS PASSED`) & `code/Module3/web/index.html` siap dijalankan via `npx serve .` (`/web/`).
- [x] **Jawaban Skenario Viva (*"Bagaimana jika targetnya Direct3D / canvas 4K?"*):**
  1. **Direct3D (D3D11/12):** Ubah 4 konvensi secara serentak: (a) *left-handed* (`+z` masuk layar) atau sesuaikan `look_at`, (b) rentang NDC `z` dari `[-1, 1]` menjadi **`[0, 1]`** (sangat cocok langsung dikombinasikan dengan **Reverse-Z** `near->1, far->0` pada `D32F`), (c) origin UV kiri-atas (`flipY = false`), dan (d) perhatikan urutan perkalian *row-vector* vs *column-vector* agar matriks tidak ter-transpose.
  2. **Canvas 4K (`3840×2160`):** Jumlah pixel naik `31.6×` dibanding `512×512` (atau `126.6×` dibanding `256×256`), sehingga ray tracing CPU/NumPy menjadi tidak praktis (~2 menit/frame), sedangkan rasteriser GPU WebGL/Three.js + mipmap + kompresi tekstur GPU (BC7/ASTC) tetap mampu mempertahankan 60 fps.
