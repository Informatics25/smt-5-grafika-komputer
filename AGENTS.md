# AGENTS.md — Aturan Global Workspace Grafika Komputer (Antigravity)

Dokumen ini adalah kontrak kerja wajib bagi agent AI (Antigravity) saat bekerja di repositori **Praktikum Grafika Komputer (Pusaka3D)**.

---

## 1. Peta Struktur Folder Baku

```text
grafika-komputer/
├── .github/profile/README.md
├── .agent/
│   ├── rules/grafika-guardrails.md
│   └── workflows/run-module.md
├── .gitignore
├── AGENTS.md
├── PROMPT.md
├── README.md
├── materials/zip/                          # PDF modul & arsip starter code ZIP
├── code/                                   # Hasil ekstrak starter code: Module1..Module5
├── modul-1-representasi-digital-warna-memori/
├── modul-2-rendering-pipeline-primitif-2d/
├── modul-3-transformasi-3d-proyeksi-realtime/
├── modul-4-animasi-kinematika-game-engine/
├── modul-5-grafika-ai-nerf-world-model-ar/
└── docs/
    ├── index.html                          # Portal utama GitHub Pages (main /docs)
    └── presentasi-modul-1..5.html          # Cermin wajib presentasi tiap modul
```

---

## 2. Tech Stack & Perintah Build/Test Resmi per Modul

| Modul | Direktori Kode | Tech Stack | Perintah Build & Verifikasi Utama |
| :---: | :--- | :--- | :--- |
| **1** | `code/Module1/` | Python 3.12, NumPy (from-scratch), Pillow (referensi/encoder), Make | `pip install -r requirements.txt` &rarr; `make data` &rarr; `make test` &rarr; `make report` |
| **2** | `code/Module2/` | Node.js (JS ESM `.mjs` polos), Three.js (WebGL) | `npm install` &rarr; `node tests.mjs` (atau `npm test`) &rarr; `node draw_plan.mjs -w 800 -h 600` &rarr; `node bench.mjs` &rarr; `npx serve web` |
| **3** | `code/Module3/` | Python, NumPy, Pillow, Three.js (WebGL) | `pip install -r requirements.txt` &rarr; `python make_model.py` &rarr; `python tests.py` &rarr; `python worked_example.py` &rarr; `npx serve web` |
| **4** | `code/Module4/` | Python (stdlib only untuk kinematika), Godot 4.2+ (GDScript) | `python tests.py` &rarr; `python fk.py` / `ik.py` / `spline.py` / `quaternion.py` / `foot_slide_bug.py` &rarr; buka `godot_project/project.godot` |
| **5** | `code/Module5/` | Python, NumPy (from-scratch differentiable volume renderer), `pygltflib`, `<model-viewer>` / WebXR (HTML/JS), Playwright (opsional) | `pip install -r requirements.txt` &rarr; `python tests.py` &rarr; `python capture.py` &rarr; `python fit_nerf_toy.py` &rarr; `python nerf_bug.py` &rarr; `python ar_app/make_temple_glb.py` &rarr; `python ar_app/verify_ar_app.py` |

---

## 3. Aturan Integritas Akademik & Teknis (Guardrails)

1. **Dilarang Menghapus atau Melemahkan Test Bawaan:** Jangan pernah menghapus, mengomentari, atau mengubah ekspektasi asersi pada `make test`, `tests.mjs`, atau `tests.py` agar tampak hijau.
2. **Dilarang Mengarang Angka (No Fabrication):** Jangan pernah mengarang angka PSNR, SSIM, jumlah pixel coverage, ukuran byte, waktu benchmark (ms), FPS, atau hasil render. Seluruh angka di laporan wajib berasal dari eksekusi nyata di mesin pengguna.
3. **Alur Berurutan 4 Tahap per Modul:** Kerjakan satu modul sampai **100% PASS** sebelum melompat ke modul berikutnya:
   1. **Studi Pendahuluan** (`modul-N/01-studi-pendahuluan.md`)
   2. **Praktikum** (`modul-N/02-praktikum.md` + kode di `code/ModuleN/` + verifikasi test + bukti render/screenshot di `modul-N/figures/`)
   3. **Laporan Analisis & Viva** (`modul-N/03-laporan-analisis.md`)
   4. **PPT HTML Interaktif Modul** (`modul-N/presentasi-modul-N.html` + cermin ke `docs/presentasi-modul-N.html`)
4. **Aturan Anti-404 GitHub Pages:**
   - Setiap file `modul-N-<slug>/presentasi-modul-N.html` **WAJIB** dicerminkan (disalin) ke `docs/presentasi-modul-N.html`.
   - Di `docs/index.html`, tautan ke presentasi modul **WAJIB** menggunakan path relatif `./presentasi-modul-N.html`. **DILARANG** menggunakan `../modul-...` karena GitHub Pages hanya melayani direktori `/docs`.
5. **Kontrol Git Manual & Gerbang STOP `PREDICTION.md`:**
   - Agent **DILARANG** menjalankan `git commit` atau `git push` secara otomatis. Serahkan eksekusi commit/push sepenuhnya kepada pengguna.
   - Karena Modul 1, 2, 3, 4, dan 5 semuanya memiliki `PREDICTION.md` (prediksi format/benchmark/Euler-vs-Quaternion/oklusi AR & diagnosis pra-perbaikan), agent **WAJIB BERHENTI (STOP)** tepat setelah menulis `PREDICTION.md` dan **sebelum** menjalankan eksperimen/benchmark/perbaikan bug, agar pengguna dapat me-review dan meng-commit `PREDICTION.md` terlebih dahulu sebagai bukti integritas ilmiah.
