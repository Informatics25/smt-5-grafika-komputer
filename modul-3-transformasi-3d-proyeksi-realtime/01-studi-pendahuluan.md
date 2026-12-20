# Modul 3 — Studi Pendahuluan (Pra-Modul)

> **Ketentuan:** Minimum 4 halaman, spasi 1.5, kata-kata sendiri, diagram, dan matriks kecil yang dikerjakan manual.
> **Pustaka Wajib:**
> - Marschner & Shirley, *Fundamentals of Computer Graphics* (5e), Bab 6–8 (Transformation Matrices, Viewing, The Graphics Pipeline) & Bab 11 (Texture Mapping).
> - Hughes & van Dam dkk. (3e), Bab 6–7 & Bab 11 (Projection, Rasterization).

---

## Q1. Koordinat Homogen dan Matriks 4x4
- **Q1.(a)** Mengapa matriks 3x3 tidak bisa merepresentasikan translasi, bagaimana `w=1` memperbaikinya, dan apa arti `w=0`?
- **Q1.(b)** Tuliskan matriks 4x4 untuk translasi, skala, dan rotasi $R_y(	heta)$; jelaskan arah sumbu `+x` model dengan membaca kolom 1.
- **Q1.(c)** Hitung manual $T(1,0,-1) \cdot R_y(90^\circ)$ pada titik `(2, 3, 4, 1)` dan bandingkan dengan urutan sebaliknya.
  - *[Ruang hitungan manual Anda]*

## Q2. Kamera dan Proyeksi
- **Q2.(a)** Mengapa view matrix $V = 	ext{pose}^{-1}$? Tunjukkan dualitas menggerakkan kamera `+d` vs menggerakkan model `-d`.
- **Q2.(b)** Turunkan perspektif dari segitiga sebangun: $(x, y, z) 	o (dx/z, dy/z)$.
- **Q2.(c)** Tuliskan matriks proyeksi perspektif $P(	ext{fovy}, 	ext{aspect}, n, f)$. Apa peran baris 4 (`w = -z`), dan ke mana near/far plane dipetakan di NDC `z`?
- **Q2.(d)** Mengapa clipping terhadap near plane wajib dilakukan di clip space sebelum membagi dengan `w`?
  - *[Ruang jawaban & penurunan Anda]*

## Q3. Depth, Texture, dan Sampling
- **Q3.(a)** Jelaskan algoritma z-buffer dalam 4 baris & mengapa NDC `z` terinterpolasi yang disimpan.
- **Q3.(b)** Presisi depth: dengan `near=0.01`, `far=1000`, depth buffer integer 24-bit, berapa fraksi kode yang habis di meter pertama? Apa yang diubah Reverse-Z?
- **Q3.(c)** Mengapa interpolasi UV linear di screen space salah dalam perspektif, dan bagaimana interpolasi `u/w` & `1/w` memperbaikinya?
- **Q3.(d)** Apa itu mipmap, bagaimana ia menerapkan batas Nyquist Modul 1, dan artefak apa yang muncul tanpanya?
  - *[Ruang jawaban Anda]*

## Q4. Insiden Nyata & Bertanggal (Presisi Depth & Handedness)
Baca & ringkas:
- Nathan Reed, *"Depth Precision Visualized"* (NVIDIA Developer Blog, 2015) + sumber Reverse-Z (Outerra, 2012).
- Perpecahan konvensi OpenGL (right-handed, column-major) vs Direct3D (left-handed, row-major).
- **Q4.(a)** Mengapa proyeksi perspektif menaruh hampir semua presisi depth dekat kamera & dua perubahan Reverse-Z.
- **Q4.(b)** Tabel 4 konvensi (handedness, urutan mayor matriks, rentang NDC z, origin UV) untuk OpenGL vs Direct3D.
- **Q4.(c)** Konten uji apa yang mengungkap masing-masing bug secara langsung?
- **Q4.(d)** Cantumkan tanggal dan sumber lengkap.
  - *[Ruang analisis & tabel Anda]*

## Q5. Real-Time WebGL Draw Call
- Sketsakan alur data draw call WebGL (vertex buffer &rarr; vertex shader &rarr; primitive assembly &rarr; rasteriser &rarr; fragment shader &rarr; depth/blend &rarr; framebuffer); tandai tahap programmable vs fixed.
  - *[Ruang diagram Anda]*

---
**Kriteria Penilaian Studi Pendahuluan:** Kebenaran hasil kali matriks manual (Q1c, Q2a); penurunan perspektif (Q2b); penalaran presisi depth (Q3b, Q4a); tabel konvensi (Q4b).
