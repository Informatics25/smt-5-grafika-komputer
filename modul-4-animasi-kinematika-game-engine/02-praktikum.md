# Modul 4 — Checklist Praktikum (`code/Module4/`)

## Perintah Utama
```bash
cd code/Module4
python fk.py
python ik.py
python spline.py
python quaternion.py
python foot_slide_bug.py
python tests.py
# Buka godot_project/project.godot di Godot 4.2+
```

## Informasi Toolchain
- OS / Python / Godot 4.x / Tanggal: `[Isi setelah cek]`

---

## Lab 1: Pose Rantai Sendiri + FK Manual + Refleksi Insiden
- [ ] Ukur/rancang rantai &ge;2 bone nyata sendiri (atau pakai lengan modul sebagai fallback terdokumentasi); catat panjang & sudut pose.
- [ ] Hitung FK manual lalu konfirmasi dengan `fk.py`.
- [ ] Baca dokumentasi Godot `Skeleton3D`/`SkeletonIK3D` atau catatan 2-link manipulator; tulis 1 hal yang ditangani di luar `fk.py`/`ik.py` (~0.5 halaman).
- [ ] Tulis refleksi kasus Apollo 11 & foot-sliding (Q4) serta usulan cek otomatis (~0.5 halaman).

## Lab 2: Kinematika From-Scratch (Python Stdlib) + Diagnosis Bug
- [ ] Implementasikan `fk.py` & `ik.py` (reproduksi E1–E2, error verifikasi FK `< 1e-9`, perluas `fk.py` ke rantai 3-bone sendiri + cross-check manual).
- [ ] Implementasikan `spline.py` (reproduksi E3 `q(0.5)=(3,1)` + sampling 4+ titik kontrol sendiri).
- [ ] Implementasikan `quaternion.py` (slerp 36&deg; E4 + bukti gimbal lock `max|diff| ~ 0` + uji urutan komposisi alternatif mis. `Rx Rz Ry` dan tunjukkan sumbu lock-nya bukan yaw).
- [ ] **STOP Gate:** Commit `PREDICTION.md` dulu, lalu perbaiki `foot_slide_bug.py` dengan rumus dan buktikan celah `0.00 m` pada setiap sampel.
- [ ] Buka `godot_project/` di Godot 4.2+; konfirmasi toggle FK/IK (`arm_kinematics.gd`), penanda footfall (`foot_slide_demo.gd`), dan demo kubus Euler vs Quaternion (`gimbal_lock_demo.gd`).
- [ ] Terapkan &ge;1 perbaikan pitfall (solusi siku-bawah di `ik.py`, renormalisasi quaternion berkala + ukur drift norm, atau kecepatan walker adaptif terhadap kurva stride).

## Lab 3: Scene Interaktif Godot 4 + Keputusan + Ekspor
- [ ] Rig model artikulasi sederhana atau impor aset bebas/CC0/AI (catat sumber & lisensi lengkap).
- [ ] Rakit scene tur candi Pusaka3D dengan kamera spline & karakter berjalan/berpose.
- [ ] Uji prediksi Euler vs Quaternion dari `PREDICTION.md` pada tulang belakang/joint rig dan rekam buktinya ke `figures/`.
- [ ] Ekspor build HTML5 (`Project -> Export -> Web`) atau build desktop.
- [ ] Uji reproduksi dari clone bersih (`python tests.py` hijau + buka `godot_project/` tanpa error missing-script).

## Jebakan Umum (Pitfalls)
1. Mencampur sudut lokal dan global saat menyambungkan output IK ke FK.
2. Mengasumsikan gimbal lock selalu terjadi pada "pitch" (bergantung urutan komposisi!).
3. Mem-blend Euler angle atau matriks rotasi secara linear alih-alih quaternion slerp.
4. Slerp mengambil "jalan jauh" karena lupa menegasikan saat dot product `q0 . q1 < 0`.
5. Kecepatan root motion tidak disinkronkan dengan `stride_per_cycle * cycle_rate`.
6. Meng-clamp `cos(theta2)` tanpa mengecek reachability (harus lempar `UnreachableTarget`).
7. Mencampur derajat dan radian pada fungsi trigonometri.
