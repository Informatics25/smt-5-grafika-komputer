# Modul 2 — Studi Pendahuluan (Pra-Modul)

> **Ketentuan:** Minimum 4 halaman, satu kolom, spasi baris 1.5. Gunakan kata, diagram, dan contoh kecil integer sendiri.
> **Pustaka Wajib:**
> - Marschner & Shirley, *Fundamentals of Computer Graphics* (5e), Bab 3 (Raster Images) & Bab 8–9 (The Graphics Pipeline, Rasterization).
> - Hughes & van Dam et al., *Computer Graphics: Principles and Practice* (3e), Bab 3 & Bab 18 (Pipeline, Rasterization).

---

## Q1. Pipeline dan Light Transport
- **Q1.(a)** Gambar rendering pipeline 7-tahap (Application &rarr; Vertex Processing &rarr; Primitive Assembly &amp; Clipping &rarr; Rasterisation &rarr; Fragment Shading &rarr; Per-Fragment Ops &rarr; Framebuffer). Tulis 1 baris per tahap: input, output, dan programmable/fixed.
  - *[Ruang diagram & tabel Anda]*
- **Q1.(b)** Definisikan *light transport* dalam satu kalimat dan jelaskan bagaimana rasterisation dan ray tracing menelusuri jalur cahaya dalam arah berlawanan.
  - *[Ruang jawaban Anda]*
- **Q1.(c)** Forward vs backward: berikan satu beban kerja tempat masing-masing menang dan alasannya.
  - *[Ruang jawaban Anda]*

## Q2. Garis (DDA dan Bresenham)
- **Q2.(a)** DDA manual untuk segmen `(2, 1) -> (9, 5)`: hitung $\Delta x$, $\Delta y$, jumlah step, increment x/y, dan daftar ke-8 pixel-nya.
  - *[Ruang tabel hitungan Anda]*
- **Q2.(b)** Bresenham manual untuk segmen yang sama: tunjukkan variabel keputusan $D = 2\Delta y - \Delta x$ dan update tiap x; konfirmasi identik dengan DDA.
  - *[Ruang tabel hitungan Anda]*
- **Q2.(c)** Mengapa Bresenham hanya memakai integer add/sub/compare, mengapa itu penting di tahun 1962, dan mengapa tetap relevan di GPU modern?
  - *[Ruang jawaban Anda]*

## Q3. Segitiga (Edge Function, Barycentric, Top-Left Rule)
- **Q3.(a)** Definisikan edge function $E_{AB}(P) = (B_x - A_x)(P_y - A_y) - (B_y - A_y)(P_x - A_x)$. Apa arti tanda dan besarnya?
  - *[Ruang jawaban Anda]*
- **Q3.(b)** Untuk segitiga $A(1,1), B(6,2), C(3,7)$: hitung $2 \cdot 	ext{Area} = E_{AB}(C)$, nyatakan winding (CW/CCW), lalu evaluasi ketiga edge function pada $P_1(3,3)$, $P_2(5,5)$, $P_3(1,4)$.
  - *[Ruang hitungan manual Anda]*
- **Q3.(c)** Definisikan koordinat barycentric $(\lambda_A, \lambda_B, \lambda_C)$ dan mengapa ia bobot tepat untuk menginterpolasi warna/depth.
  - *[Ruang jawaban Anda]*
- **Q3.(d)** Aturan top-left: apa masalah jika memakai `E >= 0` vs `E > 0` pada shared edge, dan bagaimana aturan top-left memperbaikinya?
  - *[Ruang jawaban Anda]*

## Q4. Konvensi Sample-Centre & Insiden Nyata (Direct3D 9 Half-Pixel)
Baca dokumentasi Microsoft Direct3D 9 *"Directly Mapping Texels to Pixels"* (2002–2009) dan 1 diskusi independen:
- **Q4.(a)** Di mana Direct3D 9 menempatkan pusat pixel & koordinat integer-nya? Berapa offset yang dibutuhkan blit 2D?
- **Q4.(b)** Seperti apa tampilan citra saat offset hilang (kaitkan dengan sampling bilinear 4 texel)?
- **Q4.(c)** Apa konvensi modern sejak Direct3D 10 (`x + 0.5`) dan bagaimana ia menghilangkan jebakan tersebut?
- **Q4.(d)** Cantumkan tanggal perkiraan dan sumber lengkap.
  - *[Ruang analisis & sitasi Anda]*

## Q5. Menggambar dengan Pustaka Grafika
- **Q5.(a)** Di Three.js, jelaskan beda `Line`, `Shape`/`ShapeGeometry`, dan `Mesh`, serta pilihan untuk outline denah, siluet terisi, dan swatch legenda.
- **Q5.(b)** Sebutkan 3 syarat konkret legenda aksesibel (dari aturan CVD Modul 1) dan cara memenuhinya.
  - *[Ruang jawaban Anda]*

---
**Kriteria Penilaian Studi Pendahuluan:** Ketepatan pipeline; kebenaran aritmetika garis & segitiga manual (Q2, Q3); kedalaman analisis insiden half-pixel (Q4); kejelasan diagram.
