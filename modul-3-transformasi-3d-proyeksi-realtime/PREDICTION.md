# Modul 3 — Prediksi Tertulis & Diagnosis Pra-Perbaikan

> **ATURAN WAJIB:** Lengkapi file ini dan lakukan `git commit` manual **SEBELUM** menjalankan benchmark `raster3d.py` vs `raytrace.py` atau melihat perbaikan `broken_scene.py`.

---

## 1. Diagnosis Pra-Perbaikan: 3 Bug `broken_scene.py` (Lab 2 Item 2)

> **Catatan Integritas:** Hipotesis diagnosis di bawah ini disusun sebelum membaca kode sumber `broken_scene.py` maupun menjalankan perbaikannya.

- **`--bug inside-out`:**
  - *Gejala yang diharapkan:* Bagian luar candi tampak hilang/tembus pandang sehingga dinding bagian dalam yang terlihat, atau pencahayaan Lambert tampak terbalik gelap-terang.
  - *Hipotesis akar masalah:* **Pembalikan *winding* / *handedness*** (misalnya skala negatif pada satu sumbu `scale(-1, 1, 1)` atau urutan vertex segitiga terbalik CW vs CCW) yang membuat arah normal terbalik ke dalam dan *backface culling* membuang sisi depan (*front faces*) alih-alih sisi belakang.
- **`--bug zfight`:**
  - *Gejala yang diharapkan:* Permukaan yang berdekatan/coplanar (seperti dasar atau dinding bertumpuk pada jarak sedang–jauh) menunjukkan pola belang/berkelap-kelip acak antar dua warna/segitiga, serta histogram citra depth menumpuk ekstrem di dekat nilai maksimum (`+1.0`).
  - *Hipotesis akar masalah:* Nilai **`near` plane yang dipasang terlalu kecil** (misalnya `near = 0.0001` atau `0.001` dengan `far` besar) pada depth buffer berpresisi terbatas, sehingga $>99\%$ resolusi depth habis di depan kamera dan dua permukaan berjarak dekat terkuantisasi ke nilai depth yang sama. Perbaikannya adalah memperbesar `near` (atau menggunakan *Reverse-Z* + depth *float*).
- **`--bug stretched`:**
  - *Gejala yang diharapkan:* Proporsi candi tampak melebar atau menyempit secara tidak proporsional (distorsi rasio aspek), atau tekstur/geometri tertarik ke satu sumbu.
  - *Hipotesis akar masalah:* **Ketidakcocokan `aspect` ratio** pada matriks proyeksi `perspective(fovy, aspect, near, far)` terhadap rasio `width / height` viewport (atau skala non-uniform / FOV dalam radian vs derajat yang keliru). Perbaikannya adalah menyamakan `aspect = width / height` (dan memastikan sudut dalam derajat dikonversi benar ke radian).

---

## 2. Prediksi Rasterisation vs Ray Tracing (Lab 3 Item 3)

> **Catatan Integritas:** Prediksi di bawah ini ditulis **sebelum** menjalankan benchmark `raster3d.py` vs `raytrace.py`.

- **Prediksi Frame Time & Rasio (`raster3d.py` vs `raytrace.py`):**
  - Untuk model candi Pusaka3D (`~180` segitiga pada resolusi `256×256` atau `512×512`) di Python/NumPy:
    - **`raster3d.py` (forward z-buffer)** diprediksi **jauh lebih cepat** dibandingkan `raytrace.py` (pinhole + Möller–Trumbore per pixel terhadap seluruh 180 segitiga tanpa BVH).
    - Pada `256×256` (`65,536` pixel) atau `512×512` (`262,144` pixel), `raytrace.py` harus menguji jutaan pasangan ray-segitiga ($W \cdot H \cdot N_{\text{tri}}$), sementara `raster3d.py` hanya memproses pixel di dalam *bounding box* layar tiap segitiga. Diprediksi **`raster3d.py` lebih cepat ~5× hingga 30×** (bergantung tingkat vektorisasi NumPy di masing-masing skrip), namun keduanya menghasilkan citra *primary-visibility* yang hampir identik (**PSNR sangat tinggi, $\gtrsim 60\text{–}75\text{ dB}$**, SSIM $\approx 1.000$).
- **Prediksi Kualitas Shadow & Reflection:**
  - **Ray Tracing (`raytrace.py`) unggul jauh** untuk bayangan tajam/lembut fisik (*shadow rays*), refleksi cermin akurat, refraksi, dan pencahayaan tidak langsung (*global illumination / multi-bounce*) karena cukup menembakkan sinar sekunder dari titik *hit*.
  - **Rasterisation (`raster3d.py`)** membutuhkan trik tambahan (*shadow maps* yang rentan *shadow acne* & resolusi terbatas, *screen-space reflections* yang kehilangan objek di luar layar) untuk mendekati efek tersebut.
- **Prediksi Pilihan Penggunaan (Viewer Real-Time vs Beauty Shot Marketing):**
  - **Viewer 3D Interaktif Real-Time (orbit/fly di browser):** Pilih **Rasterisation (WebGL / Three.js)** karena menjamin $\le 16.67\text{ ms/frame}$ (60 fps) secara konsisten di GPU standar.
  - **Beauty Shot Marketing / Dokumentasi Kualitas Tinggi Offline:** Pilih **Ray Tracing / Path Tracing** karena waktu render per frame (beberapa detik–menit) tidak dibatasi 60 fps, sedangkan akurasi bayangan, pantulan, dan pencahayaan global jauh lebih realistis.
