# Modul 5 — Checklist Praktikum (`code/Module5/`)

## Perintah Utama
```bash
cd code/Module5
pip install -r requirements.txt
python ray_generator.py
python volume_render.py
python capture.py
python fit_nerf_toy.py
python nerf_bug.py
python tests.py
python ar_app/make_temple_glb.py
python ar_app/verify_ar_app.py
# Sajikan AR app lokal: cd ar_app && python -m http.server 8743
```

## Informasi Toolchain
- OS / Python / NumPy / pygltflib / Browser / Perangkat AR / Tanggal: `[Isi setelah cek]`

---

## Lab 1: Capture Sendiri (atau Cadangan) + Baca `nerfstudio` + Refleksi Insiden
- [ ] Siapkan 15–30 foto keliling subjek sendiri atau pakai ring 8-view sintetis `python capture.py` (fallback terdokumentasi).
- [ ] Baca dokumentasi `nerfstudio` (*Camera Models* / *Nerfacto*) & catat 1 perbedaan representasi kamera vs `ray_generator.py` (~0.5 halaman).
- [ ] Hitung manual arah ray pinhole untuk 1 piksel pilihan & cocokkan dengan `ray_generator.py`.
- [ ] Tulis refleksi kasus ArtStation (Des 2022) & pindaian Nefertiti (2016) + baris provenans aset untuk `README.md` (~0.5 halaman).

## Lab 2: Renderer Differentiable From-Scratch + Verifikasi Gradien + Diagnosis Bug
- [ ] Reproduksi E1 (`ray_generator.py`: `(0.625, 0, -0.781)`) dan E2 (`volume_render.py`: bobot `(0.5, 0.25, 0.25)`, warna `(0.5, 0.25, 0.25)`).
- [ ] Perluas `nerf_toy.scene_density_color` dengan 1 bentuk orisinal & render ulang capture 8-view.
- [ ] Jalankan verifikasi gradien *central finite differences* di `tests.py` (ketidakcocokan $\sim 10^{-11}$), lalu uji skenario "sengaja merusak backward pass" (mis. hapus suku suffix) untuk membuktikan tes menangkap error.
- [ ] **STOP Gate:** Commit `PREDICTION.md` sebelum membaca angka perbaikan `nerf_bug.py`, lalu jalankan `python nerf_bug.py` (2 view rapat vs 8 view menyebar; buktikan kenaikan novel-view PSNR $> 1\text{ dB}$).
- [ ] Terapkan &ge;1 perbaikan berbasis kesalahan umum (uji inisialisasi `sigma_raw = -5` vs `0`, atau tambah view ke-3 pada set 2-view & ukur pemulihan PSNR).

## Lab 3: Aplikasi Web AR (`<model-viewer>`) + Prediksi Oklusi + Ship
- [ ] Bangkitkan `pusaka_temple.glb` & `hotspots.json` (`make_temple_glb.py`) atau ganti dengan aset CC0/AI berlisensi tercatat & 5 hotspot dwibahasa riset sendiri.
- [ ] **STOP Gate:** Tulis prediksi oklusi hotspot di `PREDICTION.md` sebelum menguji, lalu jalankan `verify_ar_app.py` (10 checks) / uji manual di browser & ponsel.
- [ ] Publikasikan `ar_app/` ke GitHub Pages (HTTPS wajib agar WebXR/Scene Viewer/Quick Look aktif) & simpan bukti visual ke `figures/`.
- [ ] Uji reproduksi dari clone bersih (`pip install -r requirements.txt && python ar_app/make_temple_glb.py && python tests.py`).

## Jebakan Umum (Pitfalls)
1. Inisialisasi `sigma_raw` terlalu negatif (`-5` &rarr; `sigmoid(-5) ≈ 0.0067`, gradien menyusut/macet).
2. Menilai rekonstruksi hanya dari *training view* tanpa *held-out novel view*.
3. Menyamakan jumlah view dengan cakupan sudut pandang (*view coverage*).
4. Lupa *clamp* `(1 - alpha)` sebelum membagi pada backward pass saat $\alpha \approx 1$ (memicu `NaN`).
5. Membuka `ar_app/index.html` lewat `file://` (CORS memblokir `fetch("assets/hotspots.json")`) atau HTTP non-HTTPS di ponsel.
6. Skala `.glb` tidak dalam meter / lupa `ar-scale="fixed"` atau merilis aset AI tanpa provenans & lisensi.
