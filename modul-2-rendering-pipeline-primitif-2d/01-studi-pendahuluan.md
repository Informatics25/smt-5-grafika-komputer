# Modul 2 — Studi Pendahuluan (Pra-Modul)

> **Ketentuan:** Minimum 4 halaman, satu kolom, spasi baris 1.5. Gunakan kata, diagram, dan contoh kecil integer sendiri.
> **Pustaka Wajib:**
> - Marschner, S., & Shirley, P. (2021). *Fundamentals of Computer Graphics* (5th ed.). CRC Press — Bab 3 (*Raster Images*) & Bab 8–9 (*The Graphics Pipeline*, *Rasterization*).
> - Hughes, J. F., van Dam, A., et al. (2014). *Computer Graphics: Principles and Practice* (3rd ed.). Addison-Wesley — Bab 3 & Bab 18 (*Pipeline*, *Rasterization*).

---

## Q1. Pipeline dan Light Transport

### Q1.(a) Rendering Pipeline 7-Tahap

```text
[1. Application] ---> [2. Vertex Processing] ---> [3. Primitive Assembly & Clipping]
   (CPU / kode)        (Programmable: Shader)       (Fixed-Function Hardware)
                                                               |
                                                               v
[7. Framebuffer] <--- [6. Per-Fragment Ops]  <--- [5. Fragment Shading] <--- [4. Rasterisation]
 (Output Pixel)        (Fixed: Depth/Blend)        (Programmable: Shader)     (Fixed: Scan Conv.)
```

| Tahap | Nama Tahap | Input | Output | Sifat (Programmable / Fixed) |
| :---: | :--- | :--- | :--- | :---: |
| **1** | **Application** | Geometri scene, posisi vertex, warna/atribut, transformasi | Stream vertex & perintah gambar (*draw calls*) | Programmable (CPU) |
| **2** | **Vertex Processing** | Vertex dalam *object space* + matriks transformasi | Vertex dalam *clip / screen space* + atribut per-vertex | **Programmable** (*Vertex Shader*) |
| **3** | **Primitive Assembly & Clipping** | Aliran vertex tertransformasi | Primitif (garis/segitiga) yang terpotong di dalam layar (*frustum*) | **Fixed-Function** |
| **4** | **Rasterisation (Scan Conversion)** | Primitif 2D dalam koordinat layar | *Fragments* (kandidat pixel beserta atribut hasil interpolasi) | **Fixed-Function** |
| **5** | **Fragment Shading** | *Fragments* + atribut terinterpolasi + tekstur/lampu | Warna & opasitas per-fragment | **Programmable** (*Fragment Shader*) |
| **6** | **Per-Fragment Operations** | Warna & depth per-fragment | Keputusan lulus/tolak (*depth/stencil test*) & *alpha blending* linear | **Fixed-Function** (dapat dikonfigurasi) |
| **7** | **Framebuffer** | Pixel final yang lolos tahap 6 | Grid citra akhir `W × H × C` siap tampil atau diekspor | Memori GPU |

### Q1.(b) Definisi *Light Transport* & Dua Arah Penelusuran
- ***Light transport*** adalah proses fisis perambatan energi cahaya yang dipancarkan oleh sumber cahaya, memantul atau berpencar pada permukaan objek di dalam scene (sebagian diserap, sebagian dipantulkan/dibiaskan), hingga akhirnya tiba di sensor kamera atau retina mata.
- **Arah berlawanan:**
  - **Rasterisation (*forward / object-order*):** Menelusuri dari sisi **objek ke layar** (*loop* atas tiap primitif/segitiga, memproyeksikannya ke layar, lalu mengisi pixel yang tertutupinya).
  - **Ray Tracing / Ray Casting (*backward / image-order*):** Menelusuri dari sisi **kamera ke objek** (*loop* atas tiap pixel di layar, menembakkan sinar balik dari kamera melewati pusat pixel, lalu mencari perpotongan permukaan terdekat).

### Q1.(c) *Forward* vs *Backward*: Beban Kerja Unggulan Masing-Masing
1. **Rasterisation (*forward*) menang pada:** **Scene game/arsitektur *real-time* dengan jutaan segitiga kecil** (misalnya candi low/high-poly yang dilihat dari jarak sedang). Biaya rasterisasi berskala dengan $\text{jumlah segitiga} \times \text{luas pixel tiap segitiga}$; saat banyak segitiga berukuran kecil, setiap segitiga hanya menguji sedikit pixel dalam *bounding box*-nya dan dapat diproses paralel secara masif oleh hardware *fixed-function* GPU.
2. **Ray Casting / Ray Tracing (*backward*) menang pada:** **Scene dengan sedikit objek namun memiliki permukaan lengkung analitik (bola/silinder), refleksi cermin, refraksi kaca, atau bayangan akurat** (rendering offline / efek sekunder). Biaya ray casting berskala dengan $\text{jumlah pixel} \times \text{biaya intersection}$ (dengan struktur percepatan seperti BVH, biaya intersection hanya $O(\log N)$) dan secara alami menangani pantulan berulang (*multi-bounce*) yang sulit dilakukan rasterisasi murni.

---

## Q2. Garis (DDA dan Bresenham)

### Q2.(a) DDA Manual untuk Segmen `(2, 1) -> (9, 5)`
- $\Delta x = 9 - 2 = 7$, $\Delta y = 5 - 1 = 4$.
- $\text{step} = \max(|\Delta x|, |\Delta y|) = \max(7, 4) = 7$.
- $\text{inc}_x = \Delta x / \text{step} = 7/7 = 1.0$, $\text{inc}_y = \Delta y / \text{step} = 4/7 \approx 0.5714$.

| Step $k$ | $x_k$ | $y_k$ (eksak) | $\text{round}(y_k)$ | Pixel $(x, y)$ |
| :---: | :---: | :---: | :---: | :---: |
| 0 | 2 | 1.000 | 1 | **(2, 1)** |
| 1 | 3 | 1.571 | 2 | **(3, 2)** |
| 2 | 4 | 2.143 | 2 | **(4, 2)** |
| 3 | 5 | 2.714 | 3 | **(5, 3)** |
| 4 | 6 | 3.286 | 3 | **(6, 3)** |
| 5 | 7 | 3.857 | 4 | **(7, 4)** |
| 6 | 8 | 4.429 | 4 | **(8, 4)** |
| 7 | 9 | 5.000 | 5 | **(9, 5)** |

Total: **8 pixel** = `(2,1), (3,2), (4,2), (5,3), (6,3), (7,4), (8,4), (9,5)`.

### Q2.(b) Bresenham Manual untuk Segmen `(2, 1) -> (9, 5)`
- $\Delta x = 7$, $\Delta y = 4$ (oktan landai menanjak $0 \le \Delta y \le \Delta x$).
- Variabel keputusan awal: $D_0 = 2\Delta y - \Delta x = 2(4) - 7 = \mathbf{1}$.
- Konstanta update: jika $D > 0$ maka $y \leftarrow y + 1$ dan $D \leftarrow D + 2(\Delta y - \Delta x) = D - 6$; jika $D \le 0$ maka $y$ tetap dan $D \leftarrow D + 2\Delta y = D + 8$.

| $x$ | $y$ | Pixel Di-plot | Nilai $D$ Saat Uji | Keputusan & Update |
| :---: | :---: | :---: | :---: | :--- |
| 2 | 1 | **(2, 1)** | $D = 1 > 0$ | $y \to 2$, $D \to 1 - 6 = -5$ |
| 3 | 2 | **(3, 2)** | $D = -5 \le 0$ | $y$ tetap $2$, $D \to -5 + 8 = 3$ |
| 4 | 2 | **(4, 2)** | $D = 3 > 0$ | $y \to 3$, $D \to 3 - 6 = -3$ |
| 5 | 3 | **(5, 3)** | $D = -3 \le 0$ | $y$ tetap $3$, $D \to -3 + 8 = 5$ |
| 6 | 3 | **(6, 3)** | $D = 5 > 0$ | $y \to 4$, $D \to 5 - 6 = -1$ |
| 7 | 4 | **(7, 4)** | $D = -1 \le 0$ | $y$ tetap $4$, $D \to -1 + 8 = 7$ |
| 8 | 4 | **(8, 4)** | $D = 7 > 0$ | $y \to 5$, $D \to 7 - 6 = 1$ |
| 9 | 5 | **(9, 5)** | — | Selesai |

Daftar pixel **identik 100%** dengan DDA: `(2,1), (3,2), (4,2), (5,3), (6,3), (7,4), (8,4), (9,5)`.

### Q2.(c) Mengapa Bresenham Hanya Memakai Integer (1962 vs GPU Modern)
- Bresenham mengalikan persamaan jarak titik-tengah garis dengan $2\Delta x$ sehingga seluruh faktor pecahan hilang dan tersisa hanya penjumlahan, pengurangan, serta perbandingan tanda integer (*bit-shift* untuk perkalian 2).
- **Penting pada 1962:** Komputer dan *plotter* digital IBM era 1960-an tidak memiliki unit *floating-point* (FPU) perangkat keras; pembagian dan *float* sangat lambat atau tidak tersedia sama sekali.
- **Tetap relevan di GPU modern:** Operasi integer eksak bebas dari akumulasi galat pembulatan *floating-point* (*determinism* bit-eksak lintas pixel), membutuhkan sirkuit silikon *fixed-function* jauh lebih kecil dan hemat daya dibandingkan ALU *floating-point*, serta memudahkan verifikasi aturan *watertight* pada rasteriser hardware.

---

## Q3. Segitiga (Edge Function, Barycentric, Top-Left Rule)

### Q3.(a) Definisi, Tanda, dan Besaran *Edge Function*
$$E_{AB}(P) = (B_x - A_x)(P_y - A_y) - (B_y - A_y)(P_x - A_x)$$
- **Arti tanda:** $E_{AB}(P)$ adalah komponen-$z$ dari hasil silang 2D $(B - A) \times (P - A)$. Nilainya **positif** bila $P$ berada di sisi dalam (kiri $A \to B$ pada y-up / sisi dalam pada konvensi total $> 0$), **nol** bila $P$ tepat pada garis $AB$, dan **negatif** bila $P$ di sisi luar.
- **Arti besaran:** $|E_{AB}(P)|$ tepat sama dengan **dua kali luas segitiga** $\triangle ABP$ (yaitu luas jajar genjang yang dibentuk vektor $B-A$ dan $P-A$).

### Q3.(b) Evaluasi Manual Segitiga $A(1,1),\; B(6,2),\; C(3,7)$
1. **Luas bertanda & *winding*:**
   $$2 \cdot \text{Area} = E_{AB}(C) = (6 - 1)(7 - 1) - (2 - 1)(3 - 1) = (5)(6) - (1)(2) = 30 - 2 = \mathbf{28} > 0$$
   Luas segitiga $= 14$. Karena $E_{AB}(C) > 0$, urutan $A \to B \to C$ adalah ***counter-clockwise* (CCW)** pada sistem koordinat Kartesius $y$-up (atau **CW** pada layar $y$-down; rumusnya tetap identik).
2. **Ekspansi ketiga *edge function*:**
   - $E_{AB}(P) = 5(P_y - 1) - 1(P_x - 1)$
   - $E_{BC}(P) = (3 - 6)(P_y - 2) - (7 - 2)(P_x - 6) = -3(P_y - 2) - 5(P_x - 6)$
   - $E_{CA}(P) = (1 - 3)(P_y - 7) - (1 - 7)(P_x - 3) = -2(P_y - 7) + 6(P_x - 3)$
3. **Evaluasi pada $P_1(3,3)$, $P_2(5,5)$, dan $P_3(1,4)$:**

| Titik $P$ | $E_{AB}(P)$ | $E_{BC}(P)$ | $E_{CA}(P)$ | Status |
| :---: | :---: | :---: | :---: | :--- |
| **$P_1(3, 3)$** | $5(2) - 1(2) = \mathbf{8}$ | $-3(1) - 5(-3) = \mathbf{12}$ | $-2(-4) + 6(0) = \mathbf{8}$ | Semua $\ge 0$ &rarr; **DI DALAM** |
| **$P_2(5, 5)$** | $5(4) - 1(4) = \mathbf{16}$ | $-3(3) - 5(-1) = \mathbf{-4}$ | $-2(-2) + 6(2) = \mathbf{16}$ | $E_{BC} < 0$ &rarr; **DI LUAR** |
| **$P_3(1, 4)$** | $5(3) - 1(0) = \mathbf{15}$ | $-3(2) - 5(-5) = \mathbf{19}$ | $-2(-3) + 6(-2) = \mathbf{-6}$ | $E_{CA} < 0$ &rarr; **DI LUAR** |

### Q3.(c) Koordinat *Barycentric* $(\lambda_A, \lambda_B, \lambda_C)$
$$\lambda_A = \frac{E_{BC}(P)}{E_{AB}(C)}, \qquad \lambda_B = \frac{E_{CA}(P)}{E_{AB}(C)}, \qquad \lambda_C = \frac{E_{AB}(P)}{E_{AB}(C)}, \qquad \lambda_A + \lambda_B + \lambda_C = 1$$
Untuk $P_1(3,3)$: $\lambda_A = \frac{12}{28} = \frac{3}{7}$, $\lambda_B = \frac{8}{28} = \frac{2}{7}$, $\lambda_C = \frac{8}{28} = \frac{2}{7}$ (cek: $\frac{3}{7}(1,1) + \frac{2}{7}(6,2) + \frac{2}{7}(3,7) = (3,3)$).
- **Mengapa tepat untuk interpolasi warna/depth:** Karena $E_{XY}(P)$ bersifat **linear (afin)** terhadap $(P_x, P_y)$, setiap $\lambda_i$ bernilai $1$ tepat di vertex $i$, $0$ di sisi seberangnya, dan berjumlah $1$ di mana pun. Dengan demikian, kombinasi $\lambda_A v_A + \lambda_B v_B + \lambda_C v_C$ menghasilkan interpolasi linear yang mulus, unik, dan kontinu melintasi tepi bersama (*shared edge*) antar segitiga.

### Q3.(d) Aturan *Top-Left* (*Watertight Shared Edge*)
- **Masalah `E >= 0`:** Setiap pixel yang pusat sampelnya $(x+0.5, y+0.5)$ jatuh tepat di *shared edge* $BC$ ($E_{BC}(P) = 0$) akan dianggap "di dalam" oleh **kedua segitiga sekaligus**, sehingga **tergambar dua kali** (*double-drawn* — merusak *alpha blending* dan *stencil buffer*).
- **Masalah `E > 0`:** Pixel tepat di *shared edge* ditolak oleh kedua segitiga, meninggalkan **celah retak 1-pixel** (*cracks / gaps*) berwarna latar.
- **Aturan *Top-Left*:** Pixel yang jatuh tepat di sebuah edge ($E = 0$) hanya diklaim oleh suatu segitiga jika edge tersebut merupakan ***top edge*** (horizontal dengan interior segitiga berada di bawahnya; pada $y$-down/total$>0$: $\Delta y = 0 \land \Delta x < 0$) atau ***left edge*** (berjalan menurun di sisi kiri segitiga; $\Delta y > 0$). Karena dua segitiga bertetangga melewati *shared edge* dengan arah vektor berlawanan, tepat satu segitiga memilikinya sebagai *top/left* (bias `0`) dan yang lain sebagai *bottom/right* (bias `-1`), sehingga setiap pixel *shared edge* digambar **tepat sekali** (`twice = 0`, `gaps = 0`).

---

## Q4. Konvensi Sample-Centre & Insiden Nyata (Direct3D 9 Half-Pixel)

### Q4.(a) Penempatan Pusat Pixel di Direct3D 9 & Offset Blit 2D
- Pada **Direct3D 9** (2002–2009), koordinat layar integer `(0, 0)` ditempatkan tepat pada **pusat pixel** pertama (bukan sudut kiri-atas), sedangkan koordinat tekstur (*texel*) `(0.0, 0.0)` ditempatkan pada **sudut kiri-atas** texel pertama (pusat texel berada di `(0.5, 0.5)`).
- Akibat ketidakcocokan ini, setiap operasi *blit* 2D / quad UI sejajar layar di Direct3D 9 wajib menggeser posisi vertex sebesar **`-0.5` pixel** pada sumbu $x$ dan $y$ (atau menambahkan $+0.5/\text{width}, +0.5/\text{height}$ pada koordinat UV) agar pusat pixel berimpit tepat dengan pusat texel.

### Q4.(b) Tampilan Citra Saat Offset Hilang
- Tanpa offset `-0.5`, setiap pusat pixel layar mendarat tepat di **perbatasan sudut antara 4 texel** sumber. Ketika *bilinear filtering* aktif, GPU merata-ratakan keempat texel tetangga dengan bobot sama ($\frac{1}{4}$ masing-masing), sehingga seluruh sprite, teks UI, dan ikon 2D tampak **kabur/lembek (*soft/blurry*)** secara seragam serta bergeser setengah pixel.

### Q4.(c) Konvensi Modern Sejak Direct3D 10 (`x + 0.5`)
- Mulai **Direct3D 10** (dirilis bersama Windows Vista, 2006–2007, sejajar dengan OpenGL/WebGL/Vulkan modern), koordinat integer `(x, y)` ditetapkan pada **sudut kiri-atas pixel**, sementara **pusat sampel pixel berada di `(x + 0.5, y + 0.5)`**—identik dengan konvensi pusat texel. Dengan menyatukan sistem koordinat pixel dan texel, quad 2D pada koordinat integer `[x0, x1) × [y0, y1)` dengan UV `[0, 1]` otomatis memetakan pusat pixel 1:1 ke pusat texel tanpa offset manual `-0.5`, menghilangkan jebakan blur sepenuhnya.

### Q4.(d) Tanggal & Sumber Referensi
1. Microsoft Corporation. (2002–2009, diperbarui di Microsoft Learn). *Directly Mapping Texels to Pixels (Direct3D 9)*. DirectX 9 SDK Documentation.
2. Microsoft Corporation. (2006–2007). *Coordinate Systems (Direct3D 10)* — perubahan konvensi pusat pixel ke `(x + 0.5, y + 0.5)`.
3. Khronos Group / OpenGL Wiki. *Pixel Coordinate Conventions & Half-Pixel Offset*.
4. Marschner, S., & Shirley, P. (2021). *Fundamentals of Computer Graphics* (5th ed.), Bab 3 & 8–9. CRC Press.
5. Hughes, J. F., van Dam, A., et al. (2014). *Computer Graphics: Principles and Practice* (3rd ed.), Bab 3 & 18. Addison-Wesley.

---

## Q5. Menggambar dengan Pustaka Grafika (Three.js & Aksesibilitas)

### Q5.(a) Perbedaan `Line`, `Shape`/`ShapeGeometry`, dan `Mesh` di Three.js
- **`THREE.Line` (dan `LineLoop` / `LineSegments`):** Merender rangkaian segmen garis tipis yang menghubungkan titik-titik `BufferGeometry` menggunakan `LineBasicMaterial`. &rarr; **Pilihan tepat untuk *outline* denah lantai** (dinding, tangga, batas ruang).
- **`THREE.Shape` & `THREE.ShapeGeometry`:** `Shape` mendefinisikan kontur poligon 2D tertutup (termasuk lubang/*holes*), lalu `ShapeGeometry` melakukan triangulasi (*earcut*) menjadi kumpulan segitiga 2D.
- **`THREE.Mesh`:** Objek render yang menggabungkan `Geometry` (seperti `ShapeGeometry` atau `PlaneGeometry`) dengan `Material` (`MeshBasicMaterial`) agar dapat diisi warna/tekstur oleh GPU. &rarr; **Pilihan tepat untuk siluet bangunan terisi** (`Mesh(ShapeGeometry, MeshBasicMaterial)`) dan **swatch legenda** (kotak/ikon kategori, atau elemen DOM/SVG terpisah yang disinkronkan warnanya).

### Q5.(b) Tiga Syarat Konkret Legenda Aksesibel CVD (dari Modul 1)
1. **Jangan mengodekan makna dengan *hue* saja (redundansi kanal visual):** Setiap kategori pada legenda wajib menyertakan **bentuk/marker berbeda** (mis. lingkaran, persegi, segitiga, belah ketupat, bintang) dan **label teks langsung** selain warna.
2. **Gunakan palet dengan variasi luminansi monoton (aman CVD & *grayscale*):** Pilih *ramp* perseptual seperti **`viridis`** (bukan pasangan merah–hijau) sehingga setiap kategori memiliki tingkat kecerahan berbeda yang tetap dapat dibedakan di bawah deuteranopia, protanopia, maupun cetakan hitam-putih.
3. **Verifikasi otomatis/interaktif dengan simulasi CVD:** Sediakan *toggle* simulasi filter matriks $3\times3$ (SVG `<feColorMatrix>` untuk deuteranopia & protanopia) pada halaman viewer untuk memastikan tidak ada dua kategori legenda yang runtuh menjadi warna yang sama.
