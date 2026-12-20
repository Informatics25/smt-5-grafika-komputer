# Modul 4 — Laporan Analisis & Persiapan Viva

> **Toolchain Terverifikasi:** `Windows-11-10.0.26300-SP0` | `Python 3.13.0` (stdlib only untuk kinematika) | `Godot 4.2+/4.7` (`code/Module4/godot_project/`, 0 missing script) | Tanggal: `2026-12-21`.

---

## A1. Rantai Kinematik & FK Manual (Lab 1)

Menggunakan rantai planar 2-bone acuan modul (`l1 = 3.0`, `l2 = 2.0`, sudut lokal `30.0°`, `60.0°`) yang diperluas menjadi **rantai 3-bone** dengan tambahan bone pergelangan (`l3 = 1.5`, sudut lokal `-45.0°`):

- **Reproduksi Manual Joint 1–3 (&ge;3 Desimal):**
  1. **Joint 1 (Siku):** $\theta_1^{\text{global}} = 30.0^\circ \implies (3\cos 30^\circ,\; 3\sin 30^\circ) = (3 \times 0.866025,\; 3 \times 0.500000) = \mathbf{(2.598,\; 1.500)}$.
  2. **Joint 2 (Pergelangan):** $\theta_2^{\text{global}} = 30.0^\circ + 60.0^\circ = 90.0^\circ \implies (2.5981 + 2\cos 90^\circ,\; 1.5000 + 2\sin 90^\circ) = \mathbf{(2.598,\; 3.500)}$.
  3. **Joint 3 (Ujung Tangan 3-Bone):** $\theta_3^{\text{global}} = 90.0^\circ + (-45.0^\circ) = 45.0^\circ \implies (2.5981 + 1.5\cos 45^\circ,\; 3.5000 + 1.5\sin 45^\circ) = (2.5981 + 1.0607,\; 3.5000 + 1.0607) = \mathbf{(3.659,\; 4.561)}$.
- **Verifikasi `fk.py`:** `j1 = (2.5981, 1.5000)`, `j2 = (2.5981, 3.5000)`, `j3 = (3.6587, 4.5607)` — cocok eksak hingga 4 desimal!

---

## A2. Primitif From-Scratch & Cross-Check (Lab 2)

### 1. Hasil Nyata `python tests.py` (**`ALL CHECKS PASSED (40 ok)`**)
- **E1 (FK):** `elbow = (2.598, 1.500)` (`30.0°`), `hand = (2.598, 3.500)` (`90.0°`).
- **E2 (IK Analitik):** Target `(4.000, 1.000)` &rarr; `theta1 = -13.18°`, `theta2 = 70.53°`; verifikasi balik lewat `FK(theta1, theta2) = (4.000, 1.000)` dengan **`position error = 4.44e-16`**. Target di luar jangkauan `[1, 5]` melempar `UnreachableTarget` (tidak di-clamp diam-diam).
- **E3 (Catmull–Rom Spline):** `q(0.5) = (3.000, 1.000)`; `data/camera_path.json` (5 titik kontrol) disampel menjadi `41` titik mulus dari `(8.000, 3.000, 0.000)` hingga `(-8.000, 3.000, 0.000)`.
- **E4 (Quaternion Slerp):** `slerp(identity, yaw90, t=0.4) = (0.9511, 0.0000, 0.3090, 0.0000)` &rarr; sumbu `(0, 1, 0)`, sudut **`36.00°`** (persis `0.4 × 90°`).

![FK 2-Bone, 3-Bone & Analytic 2-Bone IK](./figures/fk_ik_arm.png)
![Jalur Kamera Catmull-Rom](./figures/spline_camera_path.png)

### 2. Bukti Numerik Gimbal Lock: Urutan Utama vs Urutan Alternatif
- **Urutan Utama (`Rz(roll) @ Ry(yaw) @ Rx(pitch)` di `quaternion.py`):**
  - Sumbu tengah **`yaw = 90°`** terkunci: `max|M(20,90,10) - M(15,90,5)| = 1.11e-16`, `max|M(20,90,10) - M(10,90,0)| = 1.06e-17` (seluruh pasangan dengan `pitch - roll = 10°` identik secara bit).
- **Urutan Alternatif (`Rx(pitch) @ Rz(roll) @ Ry(yaw)`):**
  - Sumbu tengah kini adalah **`roll = 90°`** (bukan `yaw`!): `max|M(20,90,10) - M(15,90,5)|` (menjaga `pitch - yaw = 10°`) = **`1.11e-16`** (terkunci penuh).
  - Sebaliknya, pada `yaw = 90°` dengan `roll = 30°`, `max|diff| = 0.084` (bebas, tidak terkunci). Ini membuktikan sumbu gimbal lock selalu bergantung pada **sumbu tengah** urutan komposisi engine.

![Slerp & Bukti Gimbal Lock](./figures/gimbal_lock_slerp.png)

---

## A3. Diagnosis dan Perbaiki Bug Foot-Sliding (Lab 2)

- **Diagnosis Pra-Perbaikan ([PREDICTION.md](./PREDICTION.md)):** `scripted_speed = 1.5 m/s` terpisah dari laju langkah animasi (`1.0 m/s`), menghasilkan celah linear `0.00 m -> +0.50 m -> +2.50 m` pada `t = 0, 1, 5 s`.
- **1 Perubahan Perbaikan (`foot_slide_bug.py`):** Menetapkan `FIXED_SPEED = STRIDE_PER_CYCLE * CYCLE_RATE` (`= 1.0 * 1.0 = 1.0 m/s`).
- **Bukti Kuantitatif (`python foot_slide_bug.py`):**

| Waktu $t$ | Buggy Root (`1.5 m/s`) | Animation (`1.0 m/s`) | Celah Buggy | Fixed Root (`1.0 m/s`) | Celah Fixed |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `0 s` | `0.00 m` | `0.00 m` | `+0.00 m` | `0.00 m` | **`+0.00 m`** |
| `1 s` | `1.50 m` | `1.00 m` | `+0.50 m` | `1.00 m` | **`+0.00 m`** |
| `3 s` | `4.50 m` | `3.00 m` | `+1.50 m` | `3.00 m` | **`+0.00 m`** |
| `5 s` | `7.50 m` | `5.00 m` | **`+2.50 m`** | `5.00 m` | **`+0.00 m`** |

![Bukti Foot-Slide Bug vs Fixed](./figures/foot_slide_evidence.png)

---

## A4. Scene Godot & Keputusan Euler vs Quaternion (Lab 3)

### 1. Verifikasi Proyek Godot 4 (`code/Module4/godot_project/`)
- Struktur `project.godot`, `scenes/Main.tscn`, `data/camera_path.json`, dan seluruh 5 skrip GDScript (`arm_kinematics.gd`, `spline_camera.gd`, `foot_slide_demo.gd`, `gimbal_lock_demo.gd`, `temple_blockout.gd`) terverifikasi utuh (**0 missing script**).
- Seluruh geometri dibangun secara prosedural dengan primitif bawaan Godot (`CapsuleMesh`, `BoxMesh`, `CylinderMesh`, lisensi MIT engine) sehingga bebas ketergantungan aset biner eksternal.
- **Rekonsiliasi Euler vs Quaternion:** Prediksi di `PREDICTION.md` terkonfirmasi 100% — Euler `Rz Ry Rx` kehilangan 1 DOF tepat pada `yaw = 90°` (`max|diff| = 1.11e-16`), sedangkan Quaternion + Slerp berputar melintasi `yaw = 90°` dengan kecepatan sudut konstan (`36.00°` di `t=0.4`) tanpa singularitas. **Keputusan:** Gunakan **Quaternion + Slerp** untuk penyimpanan & interpolasi rotasi internal bone/kamera, dan hanya tampilkan Euler di UI Inspector.

### 2. Pernyataan Keterbatasan (&ge;2 Kondisi Konkret)
1. **Rantai $>2$ Bone Membutuhkan IK Iteratif (CCD/FABRIK):** Solusi analitik aturan cosinus di `ik.py` hanya berlaku untuk rantai planar 2-bone; untuk lengan/kaki humanoid 3D dengan $\ge 3$ bone atau *joint constraints* (batas tekukan lutut/siku), wajib beralih ke solver iteratif seperti `SkeletonIK3D` (FABRIK) di Godot 4.
2. **Kontinuitas Kurva Kamera ($C^1$ vs $C^2$):** Spline Catmull–Rom hanya menjamin kontinuitas kecepatan ($C^1$), bukan percepatan ($C^2$), sehingga transisi antar segmen pada lintasan sinematik kecepatan tinggi dapat menimbulkan sentakan percepatan (*jerk*); selain itu parameter $t$ bukan *arc-length* seragam sehingga kecepatan kamera perlu *arc-length reparameterization* (`PathFollow3D` di Godot).

---

## A5. Reproducibility & Persiapan Viva

### Transkrip Eksekusi Bersih (Nyata dari Terminal)
```text
$ cd code/Module4
$ python tests.py
...
[ok] gimbal lock: pitch/roll trade-off invisible (pair 1): got=1.1102230246251565e-16 want=0.0
[ok] foot-slide bug, buggy speed, t=5s: got=2.5 want=2.5
[ok] foot-slide bug, fixed speed, t=5s: got=0.0 want=0.0
[ok] foot-slide gap grows monotonically in the buggy case

ALL CHECKS PASSED (40 ok)
```

### Checklist & Catatan Persiapan Viva
- [x] `python tests.py` siap dijalankan langsung (`ALL CHECKS PASSED (40 ok)`).
- [x] **Lokasi Proyek Godot & Petunjuk Ekspor:** `code/Module4/godot_project/project.godot` (buka di Godot 4.2+, jalankan `Main.tscn`; untuk ekspor HTML5 Web tambahkan `*.json` pada *Export &rarr; Resources &rarr; Filters to export non-resource files*).
- [x] **Jawaban Skenario Viva:**
  - *"Mengapa sudut lokal, bukan global?"* Agar memutar/menggeser bone induk otomatis membawa seluruh anak di bawahnya dan klip animasi tetap valid di orientasi dunia mana pun (*retargeting*).
  - *"Apa yang berubah jika rantai punya lima bone?"* Untuk **FK**, tidak ada yang berubah (`fk.py` sudah mendukung $n$-bone via akumulasi sudut/matriks dari root ke leaf). Untuk **IK**, sistem menjadi *under-constrained* (tak hingga solusi) sehingga solusi *closed-form* aturan cosinus gagal dan harus diganti solver iteratif (**FABRIK / CCD**) dengan *pole vector* serta batas sudut sendi.
