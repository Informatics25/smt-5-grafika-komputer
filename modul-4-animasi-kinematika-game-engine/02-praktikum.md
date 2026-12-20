# Modul 4 — Checklist Praktikum (`code/Module4/`)

## Perintah Utama
```powershell
cd code/Module4
python fk.py
python ik.py
python spline.py
python quaternion.py
python foot_slide_bug.py
python tests.py
# Buka code/Module4/godot_project/project.godot di Godot 4.2+
```

## Informasi Toolchain (Tercatat & Terverifikasi)
- **OS:** `Windows-11-10.0.26300-SP0`
- **Python (stdlib only untuk kinematika):** `Python 3.13.0` (`Matplotlib 3.10.8` untuk pembangkitan figur)
- **Godot 4:** `godot_project/` terverifikasi lengkap (0 missing script, target Godot 4.2+/4.7; biner CLI Godot tidak ada di PATH mesin ini sehingga ekspor Web/Desktop dilakukan lewat GUI Godot Editor)
- **Tanggal Verifikasi:** `2026-12-21`

---

## Lab 1: Pose Rantai + FK Manual + Refleksi Insiden
- [x] Rantai 2-bone acuan `[3.0, 2.0]` (`30°, 60°`) & perluasan 3-bone `[3.0, 2.0, 1.5]` (`30°, 60°, -45°`) dihitung manual dan dicocokkan dengan `fk.py` hingga 4 desimal.
- [x] Referensi Godot `Skeleton3D`/`SkeletonIK3D` serta refleksi kasus Apollo 11 & *foot-sliding* terdokumentasi di `01-studi-pendahuluan.md` & `03-laporan-analisis.md`.

## Lab 2: Kinematika From-Scratch (Python Stdlib) + Diagnosis Bug
- [x] `fk.py` & `ik.py`: E1 (`elbow=(2.598, 1.500)`, `hand=(2.598, 3.500)`), E2 (`target=(4,1) -> theta1=-13.18°, theta2=70.53°`, error FK `4.44e-16`), `UnreachableTarget` dilempar untuk target mustahil, dan rantai 3-bone terverifikasi (`j3=(3.6587, 4.5607)`, global `45.0°`).
- [x] `spline.py`: E3 `q(0.5)=(3.000, 1.000)` & `data/camera_path.json` (5 control points &rarr; 41 sampled points, `(8,3,0) -> (-8,3,0)`).
- [x] `quaternion.py`: E4 `slerp(identity, yaw90, 0.4) = (0.9511, 0, 0.3090, 0)` (sudut `36.00°`), gimbal lock `Rz Ry Rx` di `yaw=90°` (`max|diff| = 1.11e-16` & `1.06e-17`), plus bukti urutan alternatif `Rx Rz Ry` terkunci di **`roll=90°`** (`max|diff| = 1.11e-16`) dan tidak terkunci di `yaw=90°` (`0.084`).
- [x] **STOP Gate:** `PREDICTION.md` di-commit sebelum melihat `foot_slide_bug.py`; perbaikan `scripted_speed = STRIDE_PER_CYCLE * CYCLE_RATE = 1.0 m/s` menutup celah dari `2.50 m` @ 5s menjadi `0.00 m` pada setiap sampel.
- [x] Seluruh suite `python tests.py` menghasilkan **`ALL CHECKS PASSED (40 ok)`**.

## Lab 3: Scene Interaktif Godot 4 + Keputusan + Ekspor
- [x] Proyek `code/Module4/godot_project/` diverifikasi lengkap tanpa *missing script* (`Main.tscn`, `data/camera_path.json`, `arm_kinematics.gd`, `spline_camera.gd`, `foot_slide_demo.gd`, `gimbal_lock_demo.gd`, `temple_blockout.gd`).
- [x] Aset prosedural bawaan Godot (`CapsuleMesh`, `BoxMesh`, `CylinderMesh`, lisensi: prosedural/MIT engine, tanpa aset biner berhak cipta eksternal).
- [x] Bukti visual disimpan di `modul-4-animasi-kinematika-game-engine/figures/` (`fk_ik_arm.png`, `spline_camera_path.png`, `gimbal_lock_slerp.png`, `foot_slide_evidence.png`).
- [ ] **Langkah GUI Manual Mahasiswa:** Buka `code/Module4/godot_project/project.godot` di Godot 4.2+ Editor, jalankan `Main.tscn` (tekan `Space` untuk toggle FK/IK, `C` untuk kamera), lalu ekspor HTML5 (`Project -> Export -> Web`, tambahkan filter `*.json` di tab *Resources*).
