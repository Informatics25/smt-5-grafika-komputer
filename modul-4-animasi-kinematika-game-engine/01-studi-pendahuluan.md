# Modul 4 — Studi Pendahuluan (Pra-Modul)

> **Ketentuan:** Minimum 4 halaman, spasi 1.5, kata-kata sendiri, diagram, dan contoh kecil yang dikerjakan manual.
> **Pustaka Wajib:**
> - Marschner & Shirley, *Fundamentals of Computer Graphics* (5e), Bab 13 (Animation) & representasi rotasi.
> - Hughes & van Dam dkk. (3e), bab animasi & kinematika.
> - Dokumentasi Godot 4: `Skeleton3D`, `SkeletonIK3D`, `Curve3D`, `Quaternion`.

---

## Q1. Forward Kinematics
- **Q1.(a)** Definisikan rantai planar 2-bone sebagai pasangan `(panjang, sudut lokal)` dan jelaskan mengapa sudut global bone $i$ adalah jumlah sudut lokal dari root ke $i$.
- **Q1.(b)** Hitung manual posisi siku dan tangan untuk panjang `3` dan `2`, sudut lokal `30°` dan `60°`.
- **Q1.(c)** Mengapa rig menyimpan transformasi lokal, bukan global, per bone?
  - *[Ruang hitungan & jawaban Anda]*

## Q2. Inverse Kinematics
- **Q2.(a)** Nyatakan kondisi reachability $|l_1 - l_2| \le d \le l_1 + l_2$ dan makna fisiknya pada tiap batas.
- **Q2.(b)** Turunkan rumus aturan cosinus untuk sudut siku $	heta_2$ diberikan $l_1, l_2, d$.
- **Q2.(c)** Mengapa solusi closed-form sulit untuk >2 bone? Jelaskan 1 solver iteratif (CCD atau FABRIK) dalam 3 kalimat.
  - *[Ruang jawaban Anda]*

## Q3. Spline, Euler Angle, dan Quaternion
- **Q3.(a)** Apa yang dijamin spline Catmull-Rom dibanding jalur piecewise-linear biasa?
- **Q3.(b)** Tuliskan $R_x(	ext{pitch}), R_y(	ext{yaw}), R_z(	ext{roll})$ dengan urutan $R_z R_y R_x$. Sudut mana pada `90°` yang memicu gimbal lock dan mengapa?
- **Q3.(c)** Berapa seharusnya norm sebuah quaternion dan apa akibatnya jika melenceng dari `1` setelah perkalian berulang?
- **Q3.(d)** Jelaskan mengapa slerp berkecepatan sudut konstan sementara blend linear Euler/matriks tidak.
  - *[Ruang jawaban Anda]*

## Q4. Insiden Nyata & Bertanggal (Gimbal Lock & Foot-Sliding)
Baca & ringkas:
- *Gimbal lock:* David A. Mindell, *Digital Apollo* (MIT Press, 2008) & Michael Collins, *Carrying the Fire* (1974) mengenai Apollo 11 (Juli 1969).
- *Foot-sliding:* Laporan bertanggal glitch animasi/penempatan kaki (mis. peluncuran *Cyberpunk 2077* Des 2020 & permintaan maaf CD Projekt Red Jan 2021).
- **Q4.(a)** Apa yang terjadi secara fisik di platform 3-gimbal saat lock & mengapa kru Apollo tak bisa sekadar berotasi sedikit lagi?
- **Q4.(b)** Mengapa engine menyimpan orientasi sebagai quaternion secara internal walau inspector menampilkan Euler?
- **Q4.(c)** Usulkan 1 pengecekan kuantitatif konkret untuk membuktikan kaki karakter sedang sliding sebelum peluncuran.
- **Q4.(d)** Cantumkan tanggal dan sumber lengkap.
  - *[Ruang analisis & sitasi Anda]*

## Q5. Loop Game Engine
- Sketsakan alur data game loop real-time (`input -> update [fisika, animasi, AI] -> render -> present`) dan tandai lokasi FK serta renderer Modul 3.
  - *[Ruang diagram Anda]*

---
**Kriteria Penilaian Studi Pendahuluan:** Kebenaran hitungan FK manual (Q1b); penalaran reachability & aturan cosinus (Q2a–b); identifikasi sumbu gimbal lock (Q3b); penjelasan slerp vs blend linear (Q3d).
