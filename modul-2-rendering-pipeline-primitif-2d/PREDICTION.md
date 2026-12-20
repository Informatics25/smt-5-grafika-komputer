# Modul 2 — Prediksi Tertulis & Diagnosis Pra-Perbaikan

> **ATURAN WAJIB:** Lengkapi file ini dan lakukan `git commit` manual **SEBELUM** menjalankan `bench.mjs` atau membaca solusi `triangle_gap_bug.mjs`.

---

## 1. Diagnosis Pra-Perbaikan: `triangle_gap_bug.mjs` (Lab 2 Item 2)

> **Catatan Integritas:** Diagnosis di bawah ini disusun murni dari pemeriksaan nilai pixel citra `code/Module2/out/gap_coverage_buggy.ppm` (`12×12×3`), **tanpa** membaca kode sumber `triangle_gap_bug.mjs`.

- **Pengamatan dari pixel yang dirender (tanpa membaca solusi):**
  - Pada citra coverage `out/gap_coverage_buggy.ppm` berukuran `12×12` (144 pixel total), terukur 3 warna berbeda:
    - Latar belakang `[0, 0, 0]`: **`108` pixel**
    - Terisi tepat sekali (`once`) `[120, 120, 120]`: **`30` pixel**
    - Tergambar ganda (`twice`) `[220, 30, 30]` (merah): **`6` pixel** yang seluruhnya terletak tepat di sepanjang diagonal utama *shared edge* $y = x$, yaitu koordinat **`(2, 2), (3, 3), (4, 4), (5, 5), (6, 6), (7, 7)`**.
  - Total cakupan quad $6 \times 6 = 36$ pixel: `once = 30`, `twice = 6`, `gaps = 0` (6 pixel *shared edge* diklaim oleh kedua segitiga sekaligus).
- **Hipotesis penyebab:**
  - Kedua segitiga pembentuk quad $6 \times 6$ diuji dengan kondisi inklusif naif **`E >= 0` tanpa aturan *top-left*** (*top-left fill rule* tidak diterapkan). Karena pusat sampel 6 pixel diagonal tersebut — `(2.5, 2.5)` hingga `(7.5, 7.5)` — jatuh persis di atas *shared edge* $y = x$ ($E = 0$), kedua segitiga sama-sama meloloskannya sehingga terjadi 6 *double-draw*. (Sebaliknya, mengganti uji menjadi `E > 0` tanpa *top-left* akan membalik masalah menjadi 6 celah/`gaps = 6`). Perbaikannya adalah menambahkan *top-left bias* (`0` untuk edge top/left, `-1` untuk lainnya) agar `once = 36`, `twice = 0`, `gaps = 0`.

---

## 2. Prediksi Forward vs Backward pada Zoom 1x & 10x (Lab 1 Item 4 & Lab 3 Item 3)

> **Catatan Integritas:** Prediksi di bawah ini ditulis **sebelum** menjalankan `node bench.mjs`.

- **Zoom 1× (denah penuh `800×600` = `480,000` pixel):**
  - **Prediksi metode lebih cepat:** ***Forward* rasterisation** (Bresenham/edge-function per primitif) akan **jauh lebih cepat** dibandingkan *backward* per-pixel distance test.
  - **Alasan & perkiraan rasio waktu:** Pada zoom 1×, garis dan poligon denah hanya menutupi sebagian kecil dari total 480,000 pixel layar, dan tiap segmen/segitiga hanya menyentuh pixel di sepanjang garis atau *bounding box* kecilnya. Sebaliknya, metode *backward* wajib mengunjungi seluruh 480,000 pixel dan pada tiap pixel menguji jarak/perpotongan terhadap seluruh segmen denah ($O(W \cdot H \cdot N_{\text{segmen}})$). Diperkirakan *forward* akan unggul dengan rasio **~10× hingga 50× lebih cepat** daripada *backward*.

- **Zoom 10× (diperbesar 10× pada jendela `800×600` yang sama):**
  - **Prediksi metode lebih cepat:** ***Forward* rasterisation** diprediksi **masih lebih cepat** (atau keunggulannya menyempit signifikan) dibandingkan *backward*, **kecuali** jika *forward* tidak melakukan *clipping* terhadap primitif yang membesar jauh di luar layar.
  - **Pengaruh perubahan luas pixel terhadap rasio waktu:** Saat zoom naik 10×, panjang segmen dalam satuan pixel naik ~10× dan luas *bounding box* segitiga naik hingga ~100× (meskipun terpotong batas framebuffer `800×600`), sehingga kerja *forward* meningkat tajam karena banyak pixel layar kini tertutup oleh primitif besar (overdraw & *bounding box* memenuhi layar). Sementara itu, kerja *backward* pada `800×600` relatif konstan (tetap 480,000 pixel $\times$ jumlah segmen). Akibatnya, **rasio keunggulan *forward* terhadap *backward* akan menyusut drastis** pada zoom 10× (misalnya turun dari puluhan kali menjadi hanya beberapa kali lipat, atau mendekati seimbang).
