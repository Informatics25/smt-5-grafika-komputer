# Modul 4 — Prediksi Tertulis & Diagnosis Pra-Perbaikan

> **ATURAN WAJIB:** Lengkapi file ini dan lakukan `git commit` manual **SEBELUM** membaca solusi `foot_slide_bug.py` atau menjalankan pengujian paksa Euler vs Quaternion di Godot 4.

---

## 1. Diagnosis Pra-Perbaikan: `foot_slide_bug.py` (Lab 2 Item 2)

> **Catatan Integritas:** Diagnosis dan rumus di bawah ini disusun sebelum membaca kode sumber `foot_slide_bug.py` maupun menjalankan perbaikannya.

- **Pengamatan celah root-vs-animasi (pada $t = 0\text{ s},\; 1\text{ s},\; 5\text{ s}$):**
  - Berdasarkan spesifikasi studi kasus, animasi berjalan dirancang dengan laju perpindahan kaki sebesar `1.0 m/s`, sedangkan kecepatan *root motion* yang di-script (`scripted_speed`) dipasang terpisah pada `1.5 m/s`.
  - Karena kedua perpindahan bertambah secara linear terhadap waktu namun dengan kemiringan berbeda (`1.5 m/s` vs `1.0 m/s`), celah *foot-slide* ($\Delta x(t) = x_{\text{root}}(t) - x_{\text{anim}}(t)$) diprediksi menyimpang secara linear:
    - $t = 0\text{ s}$: `root = 0.00 m`, `animation = 0.00 m`, **`foot-slide = +0.00 m`**
    - $t = 1\text{ s}$: `root = 1.50 m`, `animation = 1.00 m`, **`foot-slide = +0.50 m`**
    - $t = 5\text{ s}$: `root = 7.50 m`, `animation = 5.00 m`, **`foot-slide = +2.50 m`** (kaki tampak meluncur maju di atas tanah sejauh 2.5 meter!).
- **Rumus kecepatan yang benar (bukan angka tebakan):**
  $$\text{scripted\_speed} = \text{stride\_per\_cycle} \times \text{cycle\_rate}$$
  Dengan menyamakan kecepatan translasi *root* tepat dengan hasil kali panjang satu siklus langkah (`stride_per_cycle`, dalam meter/siklus) dan frekuensi siklus animasi (`cycle_rate`, dalam siklus/detik), maka untuk setiap waktu $t \ge 0$ dijamin $\text{foot-slide}(t) = \mathbf{0.00\text{ m}}$.

---

## 2. Prediksi Kegagalan Euler Angle vs Quaternion pada Rig (Lab 3 Item 3)

> **Catatan Integritas:** Prediksi di bawah ini ditulis **sebelum** menjalankan `quaternion.py` atau pengujian Euler vs Quaternion di Godot 4.

- **Urutan rotasi rig yang diuji:**
  - Urutan utama modul: **$R = R_z(\text{roll}) \cdot R_y(\text{yaw}) \cdot R_x(\text{pitch})$** (serta uji urutan alternatif, mis. $R_x R_z R_y$ yang mengunci pada sumbu tengah `roll = ±90°`).
- **Prediksi kombinasi sudut yang gagal dicapai Euler dengan bersih:**
  - Pada urutan $R_z R_y R_x$, ketika sumbu tengah dikunci pada **`yaw = 90°`** (atau `-90°`), sumbu `pitch` ($x$) dan `roll` ($z$) menjadi sejajar.
  - Segala kombinasi `(pitch, 90°, roll)` yang memiliki selisih **`pitch - roll = konstan`** — misalnya `(20°, 90°, 10°)`, `(15°, 90°, 5°)`, dan `(10°, 90°, 0°)` — diprediksi menghasilkan **matriks rotasi yang identik** (selisih numerik $\approx 10^{-16}$, hilang 1 DOF).
  - Akibatnya, saat rig mencoba berotasi keluar atau menginterpolasi secara linear melewati `yaw ≈ 90°`, Euler gagal mencapai sumbu rotasi ketiga secara independen dan memicu sentakan/*flip* lintasan yang tidak wajar.
- **Prediksi perilaku versi Quaternion / Slerp pada konfigurasi yang sama:**
  - Representasi **Quaternion** ($q = (\cos\frac{\alpha}{2},\; \hat{a}\sin\frac{\alpha}{2})$ dengan $\|q\| = 1$) tidak memiliki singularitas koordinat pada `yaw = 90°` maupun orientasi 3D mana pun.
  - Saat diinterpolasi dengan **Slerp** (dengan normalisasi & *shortest-path check* $q_0 \cdot q_1 < 0$), rig dan kamera akan berputar melintasi orientasi `yaw = 90°` dengan **kecepatan sudut konstan**, jalur busur terpendek (*great-circle*), dan tanpa pernah kehilangan 1 derajat kebebasan (mis. `slerp(identity, yaw90, t=0.4)` tepat menghasilkan sudut `36.00°` pada sumbu `(0, 1, 0)`).
