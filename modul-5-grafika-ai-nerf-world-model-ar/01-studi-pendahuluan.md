# Modul 5 — Studi Pendahuluan (Pra-Modul)

> **Ketentuan:** Minimal 4 halaman, spasi 1.5, dengan kata-kata sendiri, diagram, dan contoh hitungan kecil.
> **Pustaka Wajib:**
> - Mildenhall, B., et al. (2020). *"NeRF: Representing Scenes as Neural Radiance Fields for View Synthesis"*, ECCV 2020.
> - Marschner & Shirley, *Fundamentals of Computer Graphics* (5e), Bab 4 (Ray Tracing) & Bab 13 (Kamera).
> - Dokumentasi `<model-viewer>` dan WebXR Device API.

---

## Q1. Pembangkitan Ray (Pinhole Dibalik)
- **Q1.(a)** Modul 3 memproyeksikan $(x, y, z) \to (dx/z,\; dy/z)$. Jelaskan mengapa membangkitkan ray untuk sebuah piksel adalah kebalikan operasi tersebut, dan mengapa hasilnya berupa **arah**, bukan titik.
- **Q1.(b)** Hitung manual: focal length $f = 100\text{ px}$, principal point $(320, 240)$, piksel $(400, 240)$. Hitung arah ray di ruang kamera sebelum dan sesudah dinormalisasi.
- **Q1.(c)** Mengapa komponen $y$ pada rumus piksel-ke-ray biasanya dinegasikan terhadap baris piksel mentah?
  - *[Ruang jawaban & hitungan manual Anda]*

## Q2. Volume Rendering
- **Q2.(a)** Jelaskan $\alpha = 1 - e^{-\sigma \delta}$ dengan kata-kata sendiri: apa arti fisis $\sigma \to 0$ dan $\sigma \to \infty$?
- **Q2.(b)** Definisikan *transmittance* $T_i$ dalam satu kalimat, dan jelaskan mengapa bobot compositing sampel $i$ adalah $T_i \alpha_i$, bukan $\alpha_i$ saja.
- **Q2.(c)** Hitung manual: tiga sampel sepanjang ray dengan $\alpha = (0.5,\; 0.5,\; 1.0)$ dan warna merah, hijau, biru berurutan. Hitung $T_i$, bobot $w_i = T_i \alpha_i$, bobot latar belakang, dan warna piksel akhir.
  - *[Ruang hitungan manual Anda]*

## Q3. Differentiable Rendering dan Gradient Descent
- **Q3.(a)** Apa artinya renderer bersifat *differentiable*, dan mengapa hal itu memungkinkan kita mempelajari scene 3D dari foto 2D?
- **Q3.(b)** Mengapa density harus dipaksa non-negatif (`softplus`) dan warna dibatasi ke $[0, 1]$ (`sigmoid`)? Apa yang terjadi pada $\alpha = 1 - e^{-\sigma\delta}$ jika $\sigma$ dibiarkan negatif?
- **Q3.(c)** Bagaimana cara memverifikasi bahwa rumus gradien hasil penurunan manual benar tanpa mempercayainya secara buta (*central finite differences*)?
  - *[Ruang jawaban Anda]*

## Q4. Insiden Nyata & Bertanggal (Provenans Aset AI & Pemindaian Warisan Budaya)
Baca dan ringkas:
- *Provenans aset AI:* Protes *"No AI Art"* di ArtStation & kebijakan opt-out (Desember 2022; The Verge, Kotaku).
- *Persetujuan pemindaian warisan budaya:* Perilisan pindaian 3D patung dada Nefertiti oleh Nora Al-Badri & Jan Nikolai Nelles (2016, Neues Museum Berlin; The Guardian, Hyperallergic).
- **Q4.(a)** Apa yang membuat tiap kasus kontroversial — teknologinya atau absennya persetujuan & atribusi?
- **Q4.(b)** Satu praktik konkret yang dituju komunitas pada masing-masing insiden.
- **Q4.(c)** Usulkan satu baris provenans yang wajib dimuat di `README.md` Studi Kasus Anda.
- **Q4.(d)** Cantumkan tanggal dan sumber lengkap.
  - *[Ruang analisis & sitasi Anda]*

## Q5. Dasar-Dasar Augmented Reality
- Dalam 3–4 kalimat, jelaskan perbedaan anchoring AR berbasis *marker* vs tanpa *marker* (berbasis SLAM: ARCore/ARKit), serta mengapa skala dunia nyata (satuan meter & `ar-scale="fixed"`) penting agar model meyakinkan di meja atau lantai.
  - *[Ruang jawaban Anda]*

---
**Kriteria Penilaian Studi Pendahuluan:** Ketepatan arah ray (Q1b) & compositing (Q2c) manual; penalaran differentiability/aktivasi (Q3b); praktik provenans (Q4c).
