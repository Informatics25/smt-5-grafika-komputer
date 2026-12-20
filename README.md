# Praktikum Grafika Komputer — Pusaka3D Workspace

Repositori kerja, dokumentasi praktikum, kode *from-scratch*, dan portal presentasi interaktif untuk mata kuliah **Praktikum Grafika Komputer** (S1 Informatika, Fakultas Teknik, Universitas Muhammadiyah Surabaya).

## Ringkasan Mata Kuliah & Proyek Pusaka3D

Mata kuliah ini membawa satu subjek warisan budaya pilihan Anda (fallback resmi: candi bergaya Prambanan) melewati seluruh lapisan grafika komputer modern:
1. **Modul 1:** Representasi Digital, Warna & Memori (`Python + NumPy + Pillow`)
2. **Modul 2:** Rendering Pipeline & Primitif 2D (`Node.js + Three.js`)
3. **Modul 3 (UTS):** Transformasi 3D, Proyeksi, Texture & Real-Time Rendering (`NumPy + WebGL/Three.js`)
4. **Modul 4:** Animasi, Kinematika & Game Engine (`Python Stdlib + Godot 4`)

## Struktur Folder Repositori

```text
grafika-komputer/
├── .github/profile/README.md                       # Profil depan GitHub Organization
├── .agent/
│   ├── rules/grafika-guardrails.md                 # Always-on guardrails Antigravity
│   └── workflows/run-module.md                     # Workflow standar 4 tahap per modul
├── .gitignore                                      # Anti-secret, anti-build, anti-zip
├── AGENTS.md                                       # Aturan global workspace & standar kode
├── PROMPT.md                                       # Playbook prompt Fase 0..Finalisasi
├── README.md                                       # Dokumentasi ini
├── materials/zip/                                  # Taruh PDF modul & starter code ZIP di sini
├── code/                                           # Hasil ekstrak Module1..Module4 (tanpa folder ganda)
├── modul-1-representasi-digital-warna-memori/      # Dokumentasi, PREDICTION.md, figures/
├── modul-2-rendering-pipeline-primitif-2d/         # Dokumentasi, PREDICTION.md, figures/
├── modul-3-transformasi-3d-proyeksi-realtime/      # Dokumentasi, PREDICTION.md, figures/
├── modul-4-animasi-kinematika-game-engine/         # Dokumentasi, PREDICTION.md, figures/
└── docs/
    └── index.html                                  # Portal PPT HTML Interaktif (GitHub Pages: main /docs)
```

## Panduan Ekstrak & Mulai Bekerja dengan Antigravity

1. Ekstrak `grafika-komputer-github-org-kit.zip` sehingga menghasilkan folder root `grafika-komputer/`.
2. Salin seluruh file PDF modul (`Module1_ID.pdf` s.d. `Module4_ID.pdf`) dan arsip starter code ZIP (jika disediakan dosen) ke `materials/zip/`.
3. Buka folder `grafika-komputer/` di workspace **Antigravity**.
4. Buka `PROMPT.md`, lalu salin-tempel prompt **Fase 0** untuk mengecek struktur, mengekstrak starter code ke `code/Module1..4/`, dan membuat tabel inventaris. Lanjutkan berurutan ke **Fase 1** hingga **Fase Finalisasi**.

## Panduan Push ke GitHub Organization & Aktivasi GitHub Pages

### Opsi A: Monorepo (Direkomendasikan)
```bash
cd grafika-komputer
git init
git branch -M main
git add .
git commit -m "chore: inisialisasi struktur workspace grafika komputer"
git remote add origin https://github.com/<NAMA-ORG>/grafika-komputer.git
git push -u origin main
```
**Aktivasi GitHub Pages:**
1. Buka **Settings &rarr; Pages** pada repositori GitHub.
2. Pada **Build and deployment**, pilih **Source: Deploy from a branch**.
3. Pilih Branch **`main`** dan folder **`/docs`**, lalu klik **Save**.
4. Portal interaktif akan aktif di `https://<NAMA-ORG>.github.io/grafika-komputer/`.

### Opsi B: Multi-Repo (Profil Org + Repo Terpisah per Modul)
1. Buat repositori khusus `.github` di GitHub Organization, lalu salin isi `.github/profile/README.md` ke `profile/README.md` di repo `.github` tersebut agar tampil otomatis di halaman depan Organization.
2. Buat repo terpisah (mis. `modul-1-warna-memori`, dst.) atau tetap gunakan satu repo utama untuk portal `docs/`.

## Konvensi Commit Rapi (Manual oleh Pengguna)

Gunakan pola Conventional Commits agar riwayat pengerjaan siap diaudit saat Viva:
- `docs(m1): tambah studi pendahuluan dan prediksi format`
- `feat(m1): implementasi histogram, box blur, luma, dan fix gamma_resize_bug`
- `docs(m1): lengkapi laporan analisis, figures, dan cermin presentasi docs/`
- (Ulangi pola `feat(mN)` & `docs(mN)` untuk Modul 2, 3, dan 4)
