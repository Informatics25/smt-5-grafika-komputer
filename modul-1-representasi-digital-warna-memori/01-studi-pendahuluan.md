# Modul 1 — Studi Pendahuluan (Pra-Modul)

> **Ketentuan:** Minimum 4 halaman, satu kolom, spasi baris 1.5. Gunakan kata-kata, diagram, dan persamaan sendiri.
> **Pustaka Wajib:**
> - Marschner, S., & Shirley, P. (2021). *Fundamentals of Computer Graphics* (5th ed.). CRC Press — Bab 3 (*Raster Images*) & Bab 19–20 (*Color*, *Visual Perception* / *Light*).
> - Hughes, J. F., van Dam, A., McGuire, M., Sklar, D. F., Foley, J. D., Feiner, S. K., & Akeley, K. (2014). *Computer Graphics: Principles and Practice* (3rd ed.). Addison-Wesley — Bab 17 (*Image Representation*) & Bab 28 (*Color*).

---

## Q1. Sampel, Bit Depth, dan Aliasing

### Q1.(a) Definisi *Sampling* & *Kuantisasi* serta Diagram Sinyal 1D

Pada citra digital 2D, sinyal dunia nyata berupa medan intensitas cahaya kontinu $f(x, y)$ diubah menjadi data diskret melalui dua tahap terpisah (Marschner & Shirley, 5e, Bab 3; Hughes & van Dam, 3e, Bab 17):

1. ***Sampling* (Pencuplikan Spasial):** Proses mengukur intensitas cahaya kontinu hanya pada titik-titik diskret yang tersusun teratur pada sebuah *grid* dua dimensi dengan jarak antar-sampel $\Delta$ (pusat-pusat *pixel* di koordinat $(c + 0.5,\; r + 0.5)$). Sebuah *pixel* secara matematis adalah **sampel titik** (*point sample*), bukan kotak kecil berwarna seragam. Informasi di antara titik sampel tidak tersimpan dan harus direkonstruksi ulang saat citra ditampilkan atau di-*resample*.
2. ***Kuantisasi* (Diskretisasi Amplitudo):** Proses membulatkan nilai intensitas kontinu $v \in [0, 1]$ pada setiap titik sampel ke salah satu dari $L = 2^b$ tingkat bilangan bulat tetap yang ditentukan oleh *bit depth* $b$. Pada 8-bit per kanal, nilai direpresentasikan sebagai bilangan bulat tak bertanda (`uint8`) dari $0$ hingga $255$.

```text
Intensitas
  ^
1 |        .---*---.                     Legenda:
  |      .'         '.                   .---. : Sinyal kontinu f(x)
  |    .'  +-------+  '.                 *     : Titik sampel diskret f(n*Delta)
  |   *    |       |    *                +---+ : Rekonstruksi stair-step (nearest)
  |  +-----+       +-----+               <---> : Jarak sampel (Delta)
  | .'                   '.       .---*
  |*                       '.   .'  +----
0 +----+-------+-------+-----+*-----+----> x
       |<Delta>|<Delta>|<Delta>|
       x0      x1      x2      x3      x4
```

### Q1.(b) Teorema Sampling Nyquist–Shannon dan Frekuensi Spasial

- **Teorema Nyquist–Shannon:** Sebuah sinyal kontinu yang memiliki batas frekuensi maksimum (*band-limited*) sebesar $f_{\max}$ dapat direkonstruksi secara eksak tanpa kehilangan informasi apabila dicuplik dengan laju pencuplikan $f_s > 2 f_{\max}$ (Marschner & Shirley, 5e, Bab 9/3; Hughes & van Dam, 3e, Bab 17).
- **Frekuensi Spasial Tertinggi pada Grid 1 Sampel/Pixel:** Dengan $f_s = 1\text{ sampel/pixel}$, batas Nyquist adalah:
  $$f_{\text{Nyquist}} = \frac{f_s}{2} = 0.5\text{ cycles/pixel}$$
  (setara dengan pola papan catur 1 pixel terang–1 pixel gelap yang berulang tiap 2 pixel).
- **Apa yang terjadi pada pola $0.7\text{ cycles/pixel}$:** Karena $0.7 > 0.5\text{ cycles/pixel}$, pola tersebut melampaui batas Nyquist (*undersampled*). Pola itu tidak hilang begitu saja, melainkan mengalami **aliasing** (pelipatan frekuensi) dan muncul kembali sebagai pola palsu (Moiré) berfrekuensi rendah pada:
  $$f_{\text{alias}} = |f - f_s| = |0.7 - 1.0| = 0.3\text{ cycles/pixel}$$
  (berulang kira-kira setiap $1/0.3 \approx 3.33\text{ pixel}$). Solusi mencegahnya adalah menerapkan *low-pass filter* (blur/anti-aliasing) sebelum pencuplikan atau *downscaling*.

### Q1.(c) Kuantisasi & Lebar Pita pada Gradien 512 Pixel (8-bit vs 5-bit)

Rumus kuantisasi untuk *bit depth* $b$:
$$L = 2^b, \qquad q = \frac{1}{L - 1}, \qquad \text{lebar pita} = \frac{W}{L}$$

1. **Bit depth $b = 8\text{-bit}$ pada lebar $W = 512\text{ pixel}$:**
   - Jumlah level abu-abu: $L = 2^8 = 256\text{ level}$ (kode $0$ hingga $255$).
   - *Quantisation step*:
     $$q = \frac{1}{256 - 1} = \frac{1}{255} \approx 0.003922$$
   - Lebar tiap pita datar:
     $$\frac{512\text{ pixel}}{256\text{ level}} = 2\text{ pixel/pita}$$
   - *Dampak visual:* Perubahan intensitas sangat halus ($0.39\%$ per langkah) dan pita selebar 2 px umumnya tampak kontinu bagi mata manusia.

2. **Bit depth $b = 5\text{-bit}$ pada lebar $W = 512\text{ pixel}$:**
   - Jumlah level abu-abu: $L = 2^5 = 32\text{ level}$ (kode $0$ hingga $31$).
   - *Quantisation step*:
     $$q = \frac{1}{32 - 1} = \frac{1}{31} \approx 0.032258$$
   - Lebar tiap pita datar:
     $$\frac{512\text{ pixel}}{32\text{ level}} = 16\text{ pixel/pita}$$
   - *Dampak visual:* Undakan datar selebar 16 pixel dengan lonjakan kecerahan $\sim 3.2\%$ menghasilkan **banding** (kontur palsu / *posterisation*) yang sangat jelas. Untuk menyamarkannya tanpa menambah bit depth, ditambahkan sedikit derau terkontrol (*dithering*) sebelum kuantisasi.

### Q1.(d) Dua Contoh Aliasing Sehari-hari

1. **Aliasing Spasial (Pola Moiré pada Kemeja Bergaris / Dinding Bata):** Saat memotret kemeja bermotif garis tipis atau susunan bata/pagar yang jauh, frekuensi garis pada bidang sensor melebihi batas Nyquist $0.5\text{ cycles/pixel}$ dari grid fotositus kamera. Karena pola tersebut **undersampled** secara spasial, muncul gelombang pita warna/terang-gelap bergelombang (*Moiré*) berfrekuensi rendah yang sesungguhnya tidak ada pada kain atau dinding asli.
2. **Aliasing Temporal (Efek *Wagon-Wheel* pada Roda Mobil / Rotor Helikopter):** Saat kamera merekam roda berjeruji pada 30 fps dan kecepatan putar roda mendekati kelipatan laju bingkai (misalnya 29 putaran/detik), gerakan rotasi roda tersebut **undersampled** dalam domain waktu ($f_{\text{rotasi}} > f_s/2 = 15\text{ Hz}$). Akibatnya, roda tampak berputar lambat ke arah mundur ($|29 - 30| = 1\text{ putaran/detik}$ mundur) atau bahkan tampak diam.

---

## Q2. Model Warna dan Pertanyaan Gamma

### Q2.(a) Diagram Kubus RGB dan Silinder/Kerucut HSV

**1. Kubus Warna Aditif RGB** ($R, G, B \in [0, 1]$):
- **Hitam:** $(0,0,0)$ | **Putih:** $(1,1,1)$
- **3 Primary:** Merah $(1,0,0)$, Hijau $(0,1,0)$, Biru $(0,0,1)$
- **3 Secondary:** Kuning $(1,1,0)$, Cyan $(0,1,1)$, Magenta $(1,0,1)$
- **Diagonal Abu-abu:** Garis $R = G = B$ dari Hitam $(0,0,0)$ menuju Putih $(1,1,1)$.

```text
         G (0,1,0)                    Kuning (1,1,0)
           +----------------------------+
          /|                           /|
         / |                          / |
  Cyan  +----------------------------+ Putih (1,1,1)
 (0,1,1)|  |       .                 |  |
        |  |     .'  Diagonal Abu-abu|  |
        |  |   .'    (R = G = B)     |  |
        |  +.-'----------------------+--+ R (1,0,0)
        | / Hitam (0,0,0)            | /
        |/                           |/
        +----------------------------+
     B (0,0,1)                   Magenta (1,0,1)
```

**2. Kerucut / Silinder HSV** (*Hue* $H \in [0^\circ, 360^\circ)$, *Saturation* $S \in [0,1]$, *Value* $V \in [0,1]$):

```text
                    Putih (V=1, S=0)
                 .-------*-------.        <-- S = 0 (pusat) -> S = 1 (tepi)
               .'  120°(G)  60°(Y)'.          Hue (H) mengelilingi sudut 0°-360°
              | 180°(C)  +------> 0°(R)       Saturation (S) = jarak radial dari sumbu
               '.  240°(B) 300°(M).'
                 '-------+-------'
                   \     |     /
                    \    | V  /           <-- Value (V) = sumbu vertikal:
                     \   |   /                V = 1 (terang/atas) -> V = 0 (hitam/bawah)
                      \  |  /
                       \ | /
                        \|/
                         * Hitam (V=0)
```

### Q2.(b) Konversi Manual `RGB = (200, 100, 50)` ke HSV

1. **Normalisasi ke $[0, 1]$:**
   $$R = \frac{200}{255} \approx 0.7843, \qquad G = \frac{100}{255} \approx 0.3922, \qquad B = \frac{50}{255} \approx 0.1961$$
2. **Cari nilai maksimum ($M$), minimum ($m$), dan *chroma* ($C$):**
   $$M = \max(R, G, B) = \frac{200}{255} \approx 0.7843$$
   $$m = \min(R, G, B) = \frac{50}{255} \approx 0.1961$$
   $$C = M - m = \frac{200 - 50}{255} = \frac{150}{255} \approx 0.5882$$
3. **Hitung *Value* ($V$) dan *Saturation* ($S$):**
   $$V = M = \frac{200}{255} \approx 0.7843 \;\;(78.4\%)$$
   $$S = \frac{C}{M} = \frac{150/255}{200/255} = \frac{150}{200} = 0.7500 \;\;(75.0\%)$$
4. **Hitung *Hue* ($H$):** Karena $M = R$, gunakan rumus busur merah:
   $$H = 60^\circ \times \left(\frac{G - B}{C} \bmod 6\right) = 60^\circ \times \left(\frac{100/255 - 50/255}{150/255} \bmod 6\right) = 60^\circ \times \frac{50}{150} = 60^\circ \times \frac{1}{3} = 20^\circ$$
5. **Hasil akhir:** $\text{HSV} \approx (20^\circ,\; 0.75,\; 0.784)$ — warna oranye hangat yang cukup jenuh.

### Q2.(c) Nilai sRGB-Encoded vs Linear-Light & Kurva Transfer sRGB

- **Perbedaan:** Nilai **linear-light** ($\ell \in [0,1]$) berbanding lurus secara fisis dengan jumlah foton / energi cahaya (menggandakan $\ell$ berarti menggandakan intensitas cahaya fisik). Sebaliknya, nilai **sRGB-encoded** ($c \in [0,1]$) telah dilewatkan melalui fungsi transfer non-linear (*gamma encoding*, kira-kira $c \approx \ell^{1/2.2}$).
- **Mengapa berkas menyimpan nilai sRGB-encoded:** Persepsi kecerahan mata manusia bersifat non-linear (hukum Weber–Fechner / pangkat $\sim 1/2.2$): mata jauh lebih peka membedakan gradasi halus pada bayangan gelap daripada pada sorotan terang. Dengan 8 bit (256 kode), penyimpanan dalam sRGB mengalokasikan jauh lebih banyak kode pada nada gelap sehingga mencegah *banding* di area gelap (Marschner & Shirley, 5e, Bab 3 & 19).
- **Fungsi decode sRGB eksak:**
  $$\ell(c) = \begin{cases} c / 12.92, & c \le 0.04045 \\ \left(\dfrac{c + 0.055}{1.055}\right)^{2.4}, & c > 0.04045 \end{cases}$$
- **Posisi kode 50% abu-abu tengah ($c = 0.50$, atau kode $128/255$):**
  - Kurva sRGB eksak: $\ell(0.50) = \left(\frac{0.555}{1.055}\right)^{2.4} \approx \mathbf{0.2140}$ (untuk kode $128/255 \approx 0.5020$, $\ell \approx \mathbf{0.2159}$ — hanya ~21% dari cahaya putih maksimum!).
  - Aproksimasi gamma-2: $\ell \approx 0.5^2 = 0.25$.

```text
Linear Light (l)
1.0 +                                  * (1.0, 1.0)
    |                              . '
0.75+                          . '  /  <-- Garis linear l = c (identitas)
    |                      . '    /
0.50+                  . '      .'
    |              . '        .'   <-- Kurva decode sRGB l(c) ~ c^2.2
0.25+          . '         .-'
0.21+ - - - - - - - - - - *  <-- Kode 50% (c=0.50) mendarat di l ≈ 0.214
    |      . '        .-' |
0.0 +----*----------'-----+-------------> Kode sRGB (c)
   0.0  0.25      0.50   0.75          1.0
```

### Q2.(d) Tiga Operasi Citra yang Salah Jika Dilakukan di Ruang sRGB

| Operasi | Kesalahan Matematis di Ruang sRGB | Arah Error & Gejala Visual |
| :--- | :--- | :--- |
| **(i) Merata-ratakan / *Downscaling*** | $\frac{c_1 + c_2}{2}$ merata-ratakan kode terkompresi, bukan foton. Karena kurva decode cembung (ketidaksetaraan Jensen), rata-rata kode selalu lebih kecil dari hasil encode rata-rata cahaya. | **Terlalu gelap / keruh (*muddy*):** contoh 50% putih (255) + 50% hitam (0) memberi kode `128`, padahal secara fisis seharusnya `188` (−60 kode). Detail terang tipis ikut lenyap. |
| **(ii) *Alpha Blending* / Compositing** | $C_s \alpha + C_d (1 - \alpha)$ dihitung pada kode sRGB, bukan energi cahaya linear. | **Halo / pinggiran gelap (*dark fringe*):** tepi transisi antar warna komplementer (mis. merah–hijau) atau teks putih semi-transparan di atas hitam tampak terlalu gelap/abu-abu kusam. |
| **(iii) *Lighting* / Penskalaan Kecerahan** | Mengalikan kode $k \cdot c$ (mis. $2c$) tidak menghasilkan cahaya $2\times$ lipat, melainkan $2^{2.2} \approx 4.6\times$ cahaya; sementara $0.5c$ menjadi $0.5^{2.2} \approx 0.22\times$ cahaya. | **Pergeseran *falloff* & warna (*oversaturated / crushed shadows*):** bayangan jatuh terlalu gelap, sorotan terlalu cepat jenuh, dan campuran lampu berwarna mengalami pergeseran rona (*hue shift*). |

---

## Q3. Memori, Waktu, dan Mata

### Q3.(a) Perhitungan Manual Frame 1080p RGB888, Klip 10 Detik, & Bandwidth

Diketahui: $W = 1920$, $H = 1080$, format RGB888 = $3\text{ kanal} \times 8\text{ bit} = 24\text{ bit/pixel} = 3\text{ byte/pixel}$.

1. **Jumlah pixel per frame:**
   $$1920 \times 1080 = 2{,}073{,}600\text{ pixel}$$
2. **Ukuran 1 frame tanpa kompresi:**
   - **Byte:** $2{,}073{,}600 \times 3 = \mathbf{6{,}220{,}800\text{ B}}$
   - **MB ($/10^6$):** $6{,}220{,}800 / 1{,}000{,}000 = \mathbf{6.2208\text{ MB}} \approx 6.22\text{ MB}$
   - **MiB ($/2^{20} = 1{,}048{,}576$):** $6{,}220{,}800 / 1{,}048{,}576 \approx \mathbf{5.9326\text{ MiB}} \approx 5.93\text{ MiB}$
3. **Klip 10 detik pada 30 fps ($10 \times 30 = 300\text{ frame}$):**
   - **Byte:** $6{,}220{,}800 \times 300 = \mathbf{1{,}866{,}240{,}000\text{ B}}$
   - **MB / GB ($10^6 / 10^9$):** $\mathbf{1{,}866.24\text{ MB}} = \mathbf{1.866\text{ GB}} \approx 1.87\text{ GB}$
   - **MiB / GiB ($2^{20} / 2^{30}$):** $1{,}866{,}240{,}000 / 1{,}048{,}576 \approx \mathbf{1{,}779.79\text{ MiB}} \approx \mathbf{1.738\text{ GiB}} \approx 1.74\text{ GiB}$
4. **Bandwidth pada 30 fps:**
   - **Byte/detik:** $6{,}220{,}800 \times 30 = \mathbf{186{,}624{,}000\text{ B/s}} = 186.62\text{ MB/s} \approx 177.98\text{ MiB/s}$
   - **Bit/detik:** $186{,}624{,}000 \times 8 = \mathbf{1{,}492{,}992{,}000\text{ bit/s}} \approx \mathbf{1.493\text{ Gbit/s}}$ ($1{,}492.99\text{ Mbit/s}$)

### Q3.(b) Atlas Texture 4096×4096 RGBA8, Mip Chain 4/3, & Batas VRAM 8 GiB

Diketahui: $W = H = 4096$, RGBA8 = $4\text{ kanal} \times 8\text{ bit} = 32\text{ bit/pixel} = 4\text{ byte/pixel}$.

1. **Ukuran tanpa mipmap:**
   $$4096 \times 4096 \times 4 = 16{,}777{,}216 \times 4 = 67{,}108{,}864\text{ B} = \frac{67{,}108{,}864}{1{,}048{,}576} = \mathbf{64.00\text{ MiB}} \;\;(67.11\text{ MB})$$
2. **Ukuran dengan mip chain penuh (deret geometri $1 + \frac{1}{4} + \frac{1}{16} + \dots = \frac{4}{3}$):**
   $$64\text{ MiB} \times \frac{4}{3} = \mathbf{85.33\text{ MiB}} \;\;(89{,}478{,}485\text{ B} \approx 89.48\text{ MB})$$
3. **Kapasitas pada VRAM $8\text{ GiB} = 8 \times 1024 = 8{,}192\text{ MiB}$ (mengabaikan aset lain):**
   - Tanpa mip: $8{,}192 / 64 = 128\text{ atlas}$.
   - Dengan mip: $8{,}192 / 85.333\ldots = \mathbf{96\text{ atlas}}$.
   - Dalam praktik nyata, VRAM harus berbagi tempat dengan *framebuffer*, *depth/shadow buffer*, *vertex/index buffer*, dan OS/driver, sehingga ruang efektif untuk tekstur jauh di bawah 96 atlas.
4. **Artinya bagi capstone dengan 200 texture 4K RGBA8 + mip:**
   $$200 \times 85.333\text{ MiB} \approx 17{,}066.7\text{ MiB} \approx \mathbf{16.67\text{ GiB}}$$
   Ini lebih dari **2× lipat** kapasitas total GPU 8 GiB—aplikasi akan langsung *out-of-memory* atau mengalami *stuttering* berat akibat *swapping* ke RAM sistem. Solusi rekayasa wajibnya adalah menggunakan **kompresi tekstur GPU** (BCn / ASTC / Basis Universal dengan rasio 4–8×), menyesuaikan resolusi atlas (tidak semua permukaan butuh 4K), serta **texture streaming / virtual texturing** yang hanya memuat *mip level* yang terlihat kamera.

### Q3.(c) *Flicker Fusion* & Budget Waktu per Frame

- **Definisi *Flicker Fusion* (Critical Flicker Frequency / CFF):** Frekuensi ambang di atas mana sumber cahaya yang berkedip tidak lagi dipersepsikan sebagai kedipan terpisah oleh sistem visual manusia, melainkan menyatu menjadi cahaya yang stabil. Rentang praktisnya berada di sekitar **50–90 Hz** (bergantung pada kecerahan, ukuran bidang pandang, dan penglihatan tepi/periferal yang lebih peka terhadap kedipan).
- **Konversi *refresh rate* ke budget waktu per frame** ($\text{ms/frame} = \frac{1000\text{ ms}}{f}$):

| Refresh Rate | Perhitungan | Budget Waktu per Frame |
| :---: | :--- | :---: |
| **24 Hz** | $1000 / 24$ | **41.67 ms** |
| **60 Hz** | $1000 / 60$ | **16.67 ms** |
| **120 Hz** | $1000 / 120$ | **8.33 ms** |
| **144 Hz** | $1000 / 144$ | **6.94 ms** |

### Q3.(d) Bioskop 24 fps & Shutter Multi-Bilah

- **Mengapa 24 fps tidak tampak seperti *slideshow*:** Sistem visual manusia memiliki *persistence of vision* (~40 ms) dan mekanisme *apparent motion* yang menafsirkan rangkaian gambar diam yang berubah sedikit demi sedikit pada laju $\ge 16\text{–}24\text{ fps}$ sebagai gerakan kontinu—ditambah lagi *motion blur* alami dari waktu bukaan rana kamera film (biasanya $1/48\text{ s}$) yang menjembatani perpindahan antar-bingkai.
- **Mengapa proyektor memakai *shutter* dua atau tiga bilah:** Meskipun 24 gambar berbeda per detik cukup untuk ilusi gerak, laju kedipan 24 Hz berada jauh di bawah ambang *flicker fusion* (50–90 Hz), sehingga layar akan berkedip sangat menyakitkan mata. *Shutter* 2-bilah atau 3-bilah memproyeksikan setiap frame film sebanyak **2 atau 3 kali** berturut-turut, menaikkan laju kedipan layar menjadi **48 Hz atau 72 Hz** (melampaui/mendekati *flicker fusion*) tanpa mengubah jumlah frame unik 24 fps.

---

## Q4. Format Berkas

### Q4.(a) Tabel Perbandingan Format Citra & Video

| Format | Kompresi (Lossy / Lossless) | Alpha Channel | Animasi | Kegunaan Tipikal |
| :--- | :--- | :---: | :---: | :--- |
| **JPG / JPEG** | Lossy (DCT blok $8\times8$, *chroma subsampling*) | Tidak | Tidak | Foto alami, gradien halus, dokumentasi web berukuran kecil |
| **PNG** | Lossless (DEFLATE + filter prediktif) | Ya (8/16-bit) | Tidak (resmi; APNG ekstensi) | *Screenshot* UI/teks, diagram, logo, *mask*, arsip master eksak |
| **GIF** | Lossless pada palet terkuantisasi **256 warna** (secara efektif lossy untuk foto) | Ya (1-bit biner) | Ya | Klip pendek/ikon lawas (kini digantikan WebP/MP4) |
| **MP4 / H.264** | Lossy (kompresi temporal antar-frame + spasial) | Tidak (standar) | Ya | Video *flythrough*, *screen recording*, *streaming* |
| **WebP** | Mendukung **keduanya** (Lossy & Lossless) | Ya | Ya | Pengiriman web modern: lebih kecil dari JPG & PNG pada kualitas setara |
| **AVIF** | Mendukung **keduanya** (berbasis AV1) | Ya (hingga 12-bit/HDR) | Ya | Pengiriman web generasi baru dengan rasio kompresi tertinggi (encode lebih lambat) |

### Q4.(b) Prediksi Efek JPG vs PNG pada Foto Relief Batu Berukir

- **Efek kompresi JPG kuat pada relief batu:** Bekas pahat halus yang berulang merupakan komponen berfrekuensi spasial tinggi dengan tepi tajam. Kuantisasi koefisien DCT tinggi pada JPG kualitas rendah akan membuang detail pahat tersebut dan menimbulkan dua artefak khas: ***ringing* (efek nyamuk / *mosquito noise*)** berupa gema bayangan di sepanjang tepi pahatan, serta ***blocking*** berupa batas ubin persegi $8 \times 8$ pixel yang memutus kontur batu.
- **Efek PNG pada ukuran berkas:** Karena tekstur pori batu dan bekas pahat memiliki entropi spasial tinggi (sedikit area warna datar yang berulang), kompresi lossless PNG hanya mampu mencapai rasio kompresi kecil sehingga ukuran berkasnya akan sangat besar.
- **Pilihan format per kegunaan:**
  - **Untuk arsip master:** Gunakan **PNG** (atau **WebP lossless** / TIFF lossless) agar seluruh informasi bekas pahat tidak pernah hilang permanen.
  - **Untuk pengiriman ke ponsel / web:** Turunkan salinan dari master menggunakan **WebP lossy** (atau **JPG kualitas menengah–tinggi**, mis. $q=80\text{–}90$) agar ukuran ringan namun artefak *blocking* belum merusak detail utama.

### Q4.(c) *Screenshot* Teks vs Foto Wajah (PNG vs JPG)

- ***Screenshot* teks tajam di PNG, buram di JPG:** *Screenshot* terdiri dari latar warna datar luas dengan transisi tepi huruf yang sangat tajam (diskontinuitas tangga). Filter prediktif + DEFLATE pada PNG mengompresi area datar tersebut hingga sangat mungil sekaligus mempertahankan tepi 100% eksak. Sebaliknya, DCT berbasis fungsi kosinus pada JPG kesulitan merepresentasikan tepi tajam tanpa koefisien frekuensi tinggi, sehingga pemotongan koefisien memunculkan *ringing* dan kabur di sekeliling huruf.
- **Foto wajah berlaku sebaliknya:** Foto wajah didominasi gradien warna kulit yang halus dan derau sensor halus pada setiap pixel. PNG harus menyimpan variasi derau kecil di setiap pixel secara eksak sehingga berkas membengkak, sedangkan JPG memanfaatkan keterbatasan persepsi mata (membuang frekuensi tinggi halus dan melakukan *chroma subsampling*) sehingga ukuran turun 10–20× dengan penurunan kualitas visual yang nyaris tidak terlihat.

---

## Q5. Insiden Nyata & Bertanggal (Gamma Space & Chart Tidak Aksesibel)

### Ringkasan Kasus

1. **Kasus Linear Workflow (GPU Gems 3 Bab 24, 2007 & CSS Color 4, 2016–2022):** Dalam *GPU Gems 3* Bab 24 *"The Importance of Being Linear"* (2007), Larry Gritz dan Eugene d'Eon mendokumentasikan bagaimana banyak mesin render game dan pipeline grafika saat itu melakukan perhitungan pencahayaan, *mipmapping*, dan *blending* langsung pada tekstur sRGB 8-bit tanpa mengubahnya ke ruang linear terlebih dahulu—menghasilkan bayangan yang terlalu gelap, *falloff* cahaya yang tidak realistis, dan pinggiran gelap saat *resampling*. Masalah kelas yang sama bertahan lebih dari satu dekade di web hingga spesifikasi **W3C CSS Color Module Level 4** (2016–2022) memperkenalkan interpolasi gradien di ruang warna yang lebih baik (`oklab` / `srgb-linear`) untuk menggantikan interpolasi default sRGB yang membuat bagian tengah gradien (mis. merah ke hijau) tampak gelap dan keruh (*muddy*).
2. **Kasus Pensiunnya Colormap `jet` ke `viridis` (SciPy 2015 & matplotlib 2.0, Januari 2017):** Selama bertahun-tahun, *colormap* pelangi `jet` menjadi standar bawaan berbagai perangkat ilmiah termasuk `matplotlib`. Pada konferensi SciPy 2015 (*"A Better Default Colormap for Matplotlib"*), Nathaniel Smith dan Stéfan van der Walt menunjukkan bukti kuantitatif bahwa `jet` menyesatkan pembacaan data karena laju perubahan kecerahan yang tidak seragam serta gagal total bagi penyandang *colour-vision deficiency* (CVD) dan cetakan hitam-putih. Sebagai perbaikan sistemik, `matplotlib 2.0` (dirilis **Januari 2017**) resmi mengganti *colormap* default dari `jet` menjadi **`viridis`**, yang dirancang seragam secara perseptual, monoton dalam luminansi, dan aman untuk CVD maupun *grayscale*.

### Jawaban Q5.(a)–Q5.(d)

- **Q5.(a) Cacat visual kasus gamma, operasi penyebab, & mengapa decode ke linear memperbaikinya:**
  - *Cacat visual:* Munculnya **pinggiran/halo gelap (*dark fringe*)**, midtone yang keruh/terlalu gelap saat *downscaling* atau gradien, dan *falloff* cahaya/bayangan yang terlalu kontras serta pergeseran warna.
  - *Operasi penyebab:* ***Filtering* / *resampling* (*mipmapping* & *downscaling*)**, ***alpha blending* / interpolasi gradien**, dan ***lighting* / *shading***.
  - *Mengapa decode ke linear memperbaikinya:* Operasi penjumlahan, rata-rata berbobot, dan perkalian cahaya bersifat linear terhadap energi foton fisik. Melakukan *decode* sRGB $\to$ linear memindahkan nilai ke sumbu energi cahaya sejati sehingga hukum superposisi fisis berlaku benar, lalu hasil akhir di-*encode* kembali ke sRGB untuk ditampilkan secara tepat oleh monitor.

- **Q5.(b) Dua masalah berbeda pada `jet`:**
  1. **Masalah Persepsi (*Perceptual Non-Uniformity*):** Luminansi `jet` naik-turun secara tidak monoton (puncak terang di kuning dan cyan, gelap di biru dan merah). Langkah perubahan nilai data yang sama tampak seperti lompatan tajam di beberapa rentang dan datar di rentang lain, sehingga **menciptakan batas/fitur visual palsu** yang tidak ada pada data asli.
  2. **Masalah Aksesibilitas (*CVD & Grayscale Failure*):** Bagi ~8% pria penyandang CVD merah–hijau (deuteranopia/protanopia), rentang warna merah–kuning–hijau di `jet` runtuh menjadi warna kecokelatan serupa; selain itu saat dicetak ke *grayscale*, nilai rendah (biru gelap) dan nilai tinggi (merah gelap) memetakan ke tingkat abu-abu yang sama sehingga skala data menjadi ambigu.

- **Q5.(c) Pemeriksaan awal sebelum rilis untuk menangkap masing-masing bug:**
  - *Untuk bug gamma:* Menjalankan **uji citra sintetis papan catur 1-pixel hitam–putih** (*checkerboard*) atau *zone plate* yang di-*downscale* $2\times$: hasil yang benar secara fisis harus memiliki kode rata-rata sekitar `188` ($\approx 0.5$ linear), bukan `128`; ketidaksesuaian dapat langsung ditangkap otomatis lewat uji unit (*unit test*) selisih kode / PSNR terhadap referensi linear.
  - *Untuk bug colormap (`jet`):* Menjalankan **simulasi matriks CVD $3\times3$** (deuteranopia/protanopia) dan **konversi luminansi Rec. 709 (*grayscale*)** secara otomatis pada *swatch* palet/legenda, serta memplot kurva turunan luminansi perseptual ($dL^*/dt$) untuk memverifikasi bahwa kecerahan berubah monoton dan jarak antar kategori tetap di atas ambang keterbacaan.

- **Q5.(d) Tanggal dan Sumber Referensi Lengkap:**
  1. Gritz, L., & d'Eon, E. (2007). *Chapter 24: The Importance of Being Linear*. Dalam H. Nguyen (Ed.), *GPU Gems 3*. NVIDIA / Addison-Wesley.
  2. W3C CSS Working Group. (2016–2022). *CSS Color Module Level 4* (bagian *Color Interpolation* & *Perceptually Uniform Color Spaces*). World Wide Web Consortium.
  3. Smith, N., & van der Walt, S. (Juli 2015). *A Better Default Colormap for Matplotlib*. SciPy 2015 Conference.
  4. Matplotlib Development Team. (Januari 2017). *Matplotlib 2.0.0 Release Notes — Default Colormap Change (`jet` $\to$ `viridis`)*.
  5. Marschner, S., & Shirley, P. (2021). *Fundamentals of Computer Graphics* (5th ed.), Bab 3, 19–20. CRC Press.
  6. Hughes, J. F., van Dam, A., et al. (2014). *Computer Graphics: Principles and Practice* (3rd ed.), Bab 17 & 28. Addison-Wesley.
