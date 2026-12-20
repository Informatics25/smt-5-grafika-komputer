# Modul 3 — Studi Pendahuluan (Pra-Modul)

> **Ketentuan:** Minimum 4 halaman, spasi 1.5, kata-kata sendiri, diagram, dan matriks kecil yang dikerjakan manual.
> **Pustaka Wajib:**
> - Marschner, S., & Shirley, P. (2021). *Fundamentals of Computer Graphics* (5th ed.). CRC Press — Bab 6–8 (*Transformation Matrices*, *Viewing*, *The Graphics Pipeline*) & Bab 11 (*Texture Mapping*).
> - Hughes, J. F., van Dam, A., et al. (2014). *Computer Graphics: Principles and Practice* (3rd ed.). Addison-Wesley — Bab 6–7 & Bab 11 (*Projection*, *Rasterization*).

---

## Q1. Koordinat Homogen dan Matriks 4×4

### Q1.(a) Mengapa Matriks 3×3 Tidak Bisa Translasi, Peran `w = 1`, dan Arti `w = 0`
- **Keterbatasan 3×3:** Setiap transformasi linear $M_{3\times3} \mathbf{v}$ selalu memetakan titik asal $(0,0,0)^T$ ke $(0,0,0)^T$ ($M\mathbf{0} = \mathbf{0}$). Translasi $\mathbf{p}' = \mathbf{p} + \mathbf{t}$ bersifat *affine* (bukan linear) karena menggeser titik asal ke $\mathbf{t} \ne \mathbf{0}$, sehingga tidak dapat dinyatakan sebagai satu perkalian matriks $3\times3$.
- **Bagaimana `w = 1` memperbaikinya:** Dengan menambahkan komponen keempat $w = 1$ (koordinat homogen $(x, y, z, 1)^T$) dan memperluas matriks menjadi $4\times4$, kolom keempat $(t_x, t_y, t_z, 1)^T$ dikalikan dengan $w=1$ dan dijumlahkan ke $(x,y,z)$—sehingga rotasi, skala, *shear*, dan translasi dapat digabungkan menjadi **satu perkalian matriks $4\times4$**.
- **Arti `w = 0`:** Vektor $(x, y, z, 0)^T$ merepresentasikan **arah (*direction vector*)** atau vektor selisih dua titik $(\mathbf{p}_2 - \mathbf{p}_1)$, bukan lokasi titik. Karena $w=0$, perkalian dengan matriks translasi $T$ tidak mengubah komponennya (menggeser arah sinar atau normal tidak mengubah arahnya), sementara rotasi dan skala tetap bekerja padanya.

### Q1.(b) Matriks 4×4 Translasi, Skala, dan Rotasi $R_y(\theta)$ (Membaca Kolom 1)
Konvensi dipatok: *column-vector*, *pre-multiplication* ($\mathbf{p}' = M\mathbf{p}$), *right-handed*.

$$T(t_x, t_y, t_z) = \begin{bmatrix} 1 & 0 & 0 & t_x \\ 0 & 1 & 0 & t_y \\ 0 & 0 & 1 & t_z \\ 0 & 0 & 0 & 1 \end{bmatrix}, \quad S(s_x, s_y, s_z) = \begin{bmatrix} s_x & 0 & 0 & 0 \\ 0 & s_y & 0 & 0 \\ 0 & 0 & s_z & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}, \quad R_y(\theta) = \begin{bmatrix} \cos\theta & 0 & \sin\theta & 0 \\ 0 & 1 & 0 & 0 \\ -\sin\theta & 0 & \cos\theta & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

**Membaca kolom 1 (ke mana sumbu `+x` model $(1,0,0,0)^T$ diarahkan):**
- **Translasi $T$:** Kolom 1 adalah $(1, 0, 0, 0)^T$ &rarr; arah sumbu `+x` model **tidak berubah** (hanya origin di kolom 4 bergeser ke $(t_x, t_y, t_z, 1)$).
- **Skala $S$:** Kolom 1 adalah $(s_x, 0, 0, 0)^T$ &rarr; sumbu `+x` tetap mengarah ke `+x`, namun panjangnya diregangkan sebesar faktor $s_x$.
- **Rotasi $R_y(\theta)$:** Kolom 1 adalah $(\cos\theta,\; 0,\; -\sin\theta,\; 0)^T$ &rarr; sumbu `+x` model berputar di bidang horizontal $xz$ sebesar sudut $\theta$ menjauhi $+z$ ke arah $-z$ (mengikuti aturan tangan kanan mengelilingi $+y$).

### Q1.(c) Hitungan Manual $T(1,0,-1) \cdot R_y(90^\circ)$ vs Urutan Sebaliknya pada $(2, 3, 4, 1)^T$
Diketahui $\cos 90^\circ = 0,\; \sin 90^\circ = 1$, sehingga:
$$R_y(90^\circ) = \begin{bmatrix} 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 \\ -1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}, \qquad T(1,0,-1) = \begin{bmatrix} 1 & 0 & 0 & 1 \\ 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & -1 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

1. **Urutan 1: $T(1,0,-1) \cdot R_y(90^\circ) \cdot p$ (rotasi dulu, lalu translasi):**
   - Langkah 1 ($R_y(90^\circ)\,p$): $(0\cdot 2 + 1\cdot 4,\; 3,\; -1\cdot 2 + 0\cdot 4,\; 1)^T = (4,\; 3,\; -2,\; 1)^T$.
   - Langkah 2 ($T\,(4,3,-2,1)^T$): $(4 + 1,\; 3 + 0,\; -2 - 1,\; 1)^T = \mathbf{(5,\; 3,\; -3,\; 1)^T}$.
2. **Urutan 2: $R_y(90^\circ) \cdot T(1,0,-1) \cdot p$ (translasi dulu, lalu rotasi):**
   - Langkah 1 ($T\,p$): $(2 + 1,\; 3 + 0,\; 4 - 1,\; 1)^T = (3,\; 3,\; 3,\; 1)^T$.
   - Langkah 2 ($R_y(90^\circ)\,(3,3,3,1)^T$): $(0\cdot 3 + 1\cdot 3,\; 3,\; -1\cdot 3 + 0\cdot 3,\; 1)^T = \mathbf{(3,\; 3,\; -3,\; 1)^T}$.

**Kesimpulan:** $(5, 3, -3, 1)^T \ne (3, 3, -3, 1)^T$. Komposisi transformasi 3D bersifat **tidak komutatif** — menukar urutan mengubah posisi akhir model.

---

## Q2. Kamera dan Proyeksi

### Q2.(a) Mengapa View Matrix $V = \text{pose}^{-1}$ & Dualitas Kamera vs Model
Pose kamera di *world space* adalah $\text{pose} = T(\mathbf{c})\,R_c$. Untuk membawa seluruh dunia ke *camera/eye space* (kamera berada di origin menghadap $-z$), kita menerapkan transformasi kebalikannya:
$$V = \text{pose}^{-1} = \bigl(T(\mathbf{c})\,R_c\bigr)^{-1} = R_c^{-1}\,T(\mathbf{c})^{-1} = R_c^T\,T(-\mathbf{c})$$
(karena $R_c$ ortonormal maka $R_c^{-1} = R_c^T$).
- **Dualitas numerik:** Misalkan titik world $\mathbf{p} = (5, 0, 0, 1)^T$.
  - Menggerakkan kamera sebesar $+\mathbf{d} = (+1, 0, 0)$ (tanpa rotasi): $V = T(-1,0,0) \implies V\mathbf{p} = (4, 0, 0, 1)^T$.
  - Menggerakkan model sebesar $-\mathbf{d} = (-1, 0, 0)$ (kamera diam di origin): $M = T(-1,0,0) \implies M\mathbf{p} = (4, 0, 0, 1)^T$.
  - Hasilnya **identik** — menggerakkan kamera $+\mathbf{d}$ ekuivalen matematis dengan menggerakkan seluruh dunia $-\mathbf{d}$.

### Q2.(b) Penurunan Perspektif dari Segitiga Sebangun
Letakkan *pinhole* di origin $(0,0,0)$, kamera menghadap $-z$, dan bidang citra pada $z = -d$ ($d > 0$). Titik $P(x, y, z)$ di depan kamera ($z < 0$, jarak $|z| = -z$) dihubungkan dengan garis lurus ke origin, memotong bidang citra di $(x', y', -d)$:

```text
      y ^
        |                          * P(x, y, z)
        |                       .' |
        |             * (x',y').'  | y
        |          .' |     .'     |
        |       .'    | y'.'       |
 origin +------+------+------------+-----> -z (jarak |z|)
        |<---- d ---->|
        |<--------- |z| ---------->|
```

Dari kesebangunan dua segitiga siku-siku:
$$\frac{y'}{d} = \frac{y}{|z|} \implies y' = \frac{d\,y}{|z|}, \qquad \frac{x'}{d} = \frac{x}{|z|} \implies x' = \frac{d\,x}{|z|}$$
(Atau dengan konvensi sumbu $+z$ ke depan: $(x', y') = (dx/z,\; dy/z)$). Besaran objek menyusut berbanding terbalik dengan jarak ($1/|z|$) — efek *foreshortening*.

### Q2.(c) Matriks Proyeksi Perspektif $P(\text{fovy}, \text{aspect}, n, f)$
Dengan $s = 1 / \tan(\text{fovy}/2)$ (konvensi OpenGL, kamera menghadap $-z$, $0 < n < f$):
$$P = \begin{bmatrix} s/\text{aspect} & 0 & 0 & 0 \\ 0 & s & 0 & 0 \\ 0 & 0 & \dfrac{f + n}{n - f} & \dfrac{2 f n}{n - f} \\ 0 & 0 & -1 & 0 \end{bmatrix}$$
- **Peran baris 4 (`[0, 0, -1, 0]`):** Menghasilkan komponen homogen $w_{\text{clip}} = -z_{\text{eye}}$ (positif untuk objek di depan kamera). Karena matriks linear tidak bisa membagi, baris 4 menaruh jarak $-z$ ke dalam $w$ agar tahap *perspective divide* ($\div w$) menghasilkan $(x/w, y/w)$ yang persis sama dengan rumus segitiga sebangun.
- **Pemetaan near & far ke NDC $z$:**
  - Pada *near plane* ($z_{\text{eye}} = -n \implies w = n$): $z_{\text{ndc}} = \frac{1}{n}\left(\frac{f+n}{n-f}(-n) + \frac{2fn}{n-f}\right) = \frac{fn - n^2}{n(n-f)} = \mathbf{-1}$.
  - Pada *far plane* ($z_{\text{eye}} = -f \implies w = f$): $z_{\text{ndc}} = \frac{1}{f}\left(\frac{f+n}{n-f}(-f) + \frac{2fn}{n-f}\right) = \frac{fn - f^2}{f(n-f)} = \mathbf{+1}$.

### Q2.(d) Mengapa Clipping Near Plane Wajib di Clip Space Sebelum Bagi `w`
Sebuah vertex yang berada di bidang kamera ($z_{\text{eye}} = 0$) memiliki $w = 0$ sehingga pembagian $x/w$ memicu **pembagian dengan nol ($\pm\infty$)**. Lebih buruk lagi, vertex yang berada di belakang kamera ($z_{\text{eye}} > 0$) memiliki **$w < 0$**; membagi $(x, y)$ dengan $w$ negatif akan **membalik tanda koordinat** ke sisi layar berlawanan (*mirroring*) sehingga segitiga yang melintasi bidang kamera tampak terbalik dan mencoreng seluruh layar. Dengan memotong segitiga di *clip space* terhadap bidang $-w \le z_{\text{clip}}$ (di mana semuanya masih linear dan $w$ belum dibagi), semua vertex yang bertahan dijamin memiliki $w \ge n > 0$.

---

## Q3. Depth, Texture, dan Sampling

### Q3.(a) Algoritma Z-Buffer (4 Baris) & Mengapa Menyimpan NDC `z`
```text
1. Inisialisasi depth[y, x] = +inf (atau 1.0) untuk seluruh pixel.
2. Untuk setiap fragment (x, y) hasil rasterisasi dengan depth terinterpolasi z:
3.     Jika z < depth[y, x]:
4.         depth[y, x] = z;  color[y, x] = shade(fragment)
```
- **Mengapa NDC `z` terinterpolasi yang disimpan:** Karena NDC `z` merupakan fungsi afin dari $1/z_{\text{eye}}$, nilainya **linear di *screen space*** (dapat diinterpolasi langsung menggunakan bobot barycentric 2D tanpa koreksi perspektif per pixel), terikat rapi dalam $[-1, 1]$ (atau $[0, 1]$), dan monoton naik terhadap jarak sehingga urutan "lebih dekat" terjaga sempurna.

### Q3.(b) Presisi Depth 24-Bit (`near = 0.01`, `far = 1000`) & Reverse-Z
Pemetaan ke depth buffer $[0, 1]$ standar adalah $d(|z|) = \frac{f}{f - n}\left(1 - \frac{n}{|z|}\right)$. Pada $|z| = 1.0\text{ m}$:
$$d(1.0) = \frac{1000}{1000 - 0.01}\left(1 - \frac{0.01}{1.0}\right) = 1.00001 \times 0.99 \approx \mathbf{0.99001} \;\;(\mathbf{99.0\%})$$
- **Artinya:** Sekitar **99.0%** dari seluruh $2^{24} = 16{,}777{,}216$ kode depth habis hanya untuk meter pertama ($0.01\text{–}1.0\text{ m}$), menyisakan hanya **~1.0%** kode untuk $999\text{ m}$ sisanya—memicu *z-fighting* parah pada permukaan jauh.
- **Yang diubah Reverse-Z:** (1) Membalik pemetaan menjadi **`near -> 1.0`, `far -> 0.0`**, dan (2) memakai **depth buffer *floating-point* (`float32`)**. Kepadatan eksponen IEEE-754 yang sangat rapat di sekitar `0.0` (kini `far`) hampir saling meniadakan kurva non-linear $1/z$, menghasilkan presisi depth yang jauh lebih merata hingga jauh sekali.

### Q3.(c) Interpolasi UV Linear vs *Perspective-Correct*
Koordinat tekstur $(u, v)$ bersifat linear di ruang 3D (*world/eye space*), tetapi setelah pembagian perspektif ($\div w$), hubungan antara posisi layar dan jarak menjadi non-linear ($1/w$). Menginterpolasi $(u, v)$ secara linear di layar membuat tekstur tampak melengkung/"berenang" (*texture swimming*, artefak khas PlayStation 1). Perbaikannya: interpolasikan besaran yang memang linear di layar yaitu **`u/w`**, **`v/w`**, dan **`1/w`** dengan bobot barycentric, lalu pulihkan per pixel:
$$u = \frac{(u/w)_{\text{interp}}}{(1/w)_{\text{interp}}}, \qquad v = \frac{(v/w)_{\text{interp}}}{(1/w)_{\text{interp}}}$$

### Q3.(d) Mipmap, Batas Nyquist Modul 1, & Artefak Tanpanya
- **Mipmap** adalah piramida tekstur beresolusi menurun ($N\times N,\; \frac{N}{2}\times\frac{N}{2},\; \dots,\; 1\times 1$) yang sudah di-*pre-filter* (*box downscale* di ruang *linear light*).
- **Kaitannya dengan batas Nyquist Modul 1:** Saat tekstur dilihat dari jauh (*minification*), banyak texel jatuh ke dalam 1 pixel layar sehingga laju sampel layar jauh di bawah frekuensi tekstur ($> 0.5\text{ cycles/pixel}$). Mipmap membuang frekuensi tinggi tersebut terlebih dahulu (*low-pass filter*) dan memilih level di mana $\approx 1\text{ texel} / \text{pixel}$.
- **Artefak tanpa mipmap:** Muncul *aliasing minification* berupa **pola Moiré** pada gambar diam dan **kerlipan tajam (*shimmering / sparkling*)** saat kamera bergerak.

---

## Q4. Insiden Nyata & Bertanggal (Presisi Depth & Handedness)

### Ringkasan Kasus
1. **Presisi Depth & Reverse-Z (Outerra, 2012; Nathan Reed, NVIDIA, 2015):** Dalam artikel *"Depth Precision Visualized"* (2015), Nathan Reed memvisualisasikan distribusi bit depth buffer 24-bit integer vs 32-bit *float* dan menunjukkan bahwa kombinasi proyeksi standar (`near->0, far->1`) dengan *float* justru membuang presisi ganda karena keduanya menumpuk resolusi di dekat `near`. Dengan mengadopsi **Reverse-Z** (dipopulerkan antara lain oleh Brano Kemen di blog Outerra, 2012), presisi di jarak jauh meningkat ribuan kali lipat tanpa biaya shader tambahan.
2. **Perpecahan Konvensi OpenGL vs Direct3D:** Perbedaan historis antara OpenGL dan Direct3D pada sistem koordinat, urutan matriks, rentang NDC $z$, dan titik asal UV berulang kali menyebabkan bug *porting* klasik: model tampil terbalik cermin (*mirrored*), normal menghadap ke dalam (*inside-out*), atau tekstur terbalik atas-bawah.

### Jawaban Q4.(a)–Q4.(d)
- **Q4.(a)** Karena proyeksi perspektif memetakan depth sebagai $a + b/z$, turunan $|dd/dz| \propto 1/z^2$ sangat curam saat $z$ kecil (dekat `near`) dan nyaris datar saat $z$ besar (dekat `far`), sehingga hampir seluruh kode terkuras di dekat kamera. **Reverse-Z** membuat 2 perubahan: (1) membalik rentang menjadi `near -> 1, far -> 0`, dan (2) menggunakan depth buffer `float32` sehingga eksponen IEEE-754 yang sangat rapat dekat `0` mengimbangi kemiringan $1/z^2$ di jarak jauh.
- **Q4.(b) Tabel 4 Konvensi OpenGL vs Direct3D:**

| Konvensi | OpenGL / WebGL | Direct3D (D3D11/12) |
| :--- | :--- | :--- |
| **Handedness** | *Right-handed* (kamera menghadap `-z`) | *Left-handed* (kamera menghadap `+z`, konvensi klasik) |
| **Urutan Mayor Matriks** | *Column-major* (column-vector: `P * V * M * p`) | *Row-major* secara historis (row-vector: `p * M * V * P`) |
| **Rentang NDC `z`** | `[-1, +1]` (near `-1`, far `+1`) | `[0, +1]` (near `0`, far `+1`; ideal untuk Reverse-Z) |
| **Origin UV Tekstur** | Kiri-bawah `(0, 0)` | Kiri-atas `(0, 0)` |

- **Q4.(c) Konten uji yang langsung mengungkap bug:**
  - *Bug presisi depth (`z-fighting`):* **Dua quad coplanar besar yang ditempatkan berdekatan di jarak jauh** (mis. berjarak $\Delta z = 0.01\text{ m}$ pada $z = -50\text{ m}$).
  - *Bug handedness / UV flip:* **Model asimetris bertuliskan teks/huruf** (mis. huruf `"F"` atau `"R"` pada tekstur) — pembalikan handedness langsung membalik tulisan secara cermin dan membuat *backface culling* memakan sisi depan (*inside-out*).
- **Q4.(d) Tanggal & Sumber Lengkap:**
  1. Reed, N. (Juli 2015). *Depth Precision Visualized*. NVIDIA Developer Technical Blog.
  2. Kemen, B. (Juli 2012). *Maximizing Depth Buffer Range and Precision*. Outerra Engineering Blog.
  3. Khronos Group. *OpenGL Wiki — Coordinate Transformations & Clip Space*.
  4. Microsoft Corporation. *DirectXMath & Coordinate Systems (Direct3D 11/12)*. Microsoft Learn.
  5. Marschner & Shirley (5e, 2021), Bab 6–8 & 11; Hughes & van Dam (3e, 2014), Bab 6–7 & 11.

---

## Q5. Alur Data Draw Call WebGL

```text
[CPU: Vertex Buffer (VBO/VAO) + Uniforms (M, V, P) + Texture]
                            |
                            v
       +-----------------------------------------+
       | 1. VERTEX SHADER  [PROGRAMMABLE - GLSL] |  gl_Position = P * V * M * vec4(pos,1)
       +-----------------------------------------+  pass v_uv, v_normal
                            |
                            v
       +-----------------------------------------+
       | 2. PRIMITIVE ASSEMBLY & CLIPPING [FIXED]|  rakit segitiga, clip -w<=x,y,z<=w,
       +-----------------------------------------+  bagi w (NDC), viewport, backface cull
                            |
                            v
       +-----------------------------------------+
       | 3. RASTERISATION          [FIXED]       |  edge function + top-left rule,
       +-----------------------------------------+  interpolasi depth & UV perspective-correct
                            |
                            v
       +-----------------------------------------+
       | 4. FRAGMENT SHADER [PROGRAMMABLE - GLSL]|  texture2D(u_tex, v_uv) * Lambert
       +-----------------------------------------+
                            |
                            v
       +-----------------------------------------+
       | 5. DEPTH TEST & BLENDING  [FIXED]       |  gl.DEPTH_TEST (z < depth[y,x]), blend
       +-----------------------------------------+
                            |
                            v
                [6. FRAMEBUFFER (Canvas)]
```
