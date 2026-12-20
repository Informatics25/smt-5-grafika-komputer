# Modul 4 — Studi Pendahuluan (Pra-Modul)

> **Ketentuan:** Minimum 4 halaman, spasi 1.5, kata-kata sendiri, diagram, dan contoh kecil yang dikerjakan manual.
> **Pustaka Wajib:**
> - Marschner, S., & Shirley, P. (2021). *Fundamentals of Computer Graphics* (5th ed.). CRC Press — Bab 13 (*Animation*) & representasi rotasi.
> - Hughes, J. F., van Dam, A., et al. (2014). *Computer Graphics: Principles and Practice* (3rd ed.) — bab animasi & kinematika.
> - Dokumentasi Resmi Godot 4: `Skeleton3D`, `SkeletonIK3D`, `Curve3D`, `Quaternion`.

---

## Q1. Forward Kinematics

### Q1.(a) Rantai Planar 2-Bone & Akumulasi Sudut Global
Sebuah rantai planar 2-bone direpresentasikan sebagai daftar pasangan $(l_i,\; \theta_i^{\text{local}})$ untuk $i = 1, 2$, di mana $l_i > 0$ adalah panjang segmen kaku (*link*) ke-$i$ dan $\theta_i^{\text{local}}$ adalah sudut rotasi relatif bone ke-$i$ terhadap arah bone induknya ($i-1$).
- **Mengapa sudut global bone $i$ adalah jumlah sudut lokal dari root ke $i$:** Karena setiap bone terpasang secara hierarkis pada ujung bone induknya (matriks world $M_i = M_{i-1} \cdot M_i^{\text{local}}$), dalam 2D komposisi rotasi planar bersifat aditif: $R(\alpha)\,R(\beta) = R(\alpha + \beta)$. Oleh karena itu:
  $$\theta_i^{\text{global}} = \sum_{k=1}^{i} \theta_k^{\text{local}}, \qquad \mathbf{j}_i = \mathbf{j}_{i-1} + l_i\bigl(\cos\theta_i^{\text{global}},\; \sin\theta_i^{\text{global}}\bigr)$$

### Q1.(b) Hitungan Manual FK: Panjang $l_1 = 3,\; l_2 = 2$ dan Sudut Lokal $30^\circ,\; 60^\circ$
Diketahui root (bahu) $\mathbf{j}_0 = (0.000,\; 0.000)$:
1. **Bone 1 (Bahu &rarr; Siku):**
   - $\theta_1^{\text{global}} = 30^\circ$ ($\cos 30^\circ = \frac{\sqrt{3}}{2} \approx 0.866025$, $\sin 30^\circ = 0.500000$).
   - $\mathbf{j}_1 = (0, 0) + 3\,(0.866025,\; 0.500000) = \mathbf{(2.598,\; 1.500)}$.
2. **Bone 2 (Siku &rarr; Tangan):**
   - $\theta_2^{\text{global}} = \theta_1^{\text{global}} + \theta_2^{\text{local}} = 30^\circ + 60^\circ = \mathbf{90^\circ}$ ($\cos 90^\circ = 0$, $\sin 90^\circ = 1$).
   - $\mathbf{j}_2 = (2.598,\; 1.500) + 2\,(0,\; 1) = \mathbf{(2.598,\; 3.500)}$.
- *Sanity check:* Karena $\theta_2^{\text{global}} = 90^\circ$, lengan bawah mengarah lurus ke atas sehingga koordinat $x$ tangan identik dengan $x$ siku (`2.598`).

### Q1.(c) Mengapa Rig Menyimpan Transformasi Lokal (Bukan Global) per Bone
1. **Propagasi otomatis hierarki:** Jika bahu/root digeser, diputar, atau seluruh rig diskalakan, cukup ubah satu transformasi root dan seluruh bone anak (siku, pergelangan, jari) ikut berpindah secara konsisten tanpa harus menghitung ulang keyframe setiap bone.
2. **Makna anatomis & *retargeting*:** Animator menganimasikan gerak sendi alami (*"tekuk siku 60°"*) terlepas dari arah karakter menghadap di dunia, sehingga klip animasi yang sama dapat dipakai ulang di lokasi/orientasi mana pun.

---

## Q2. Inverse Kinematics

### Q2.(a) Kondisi *Reachability* $|l_1 - l_2| \le d \le l_1 + l_2$
Untuk target $\mathbf{t}$ pada jarak $d = \|\mathbf{t}\|$ dari bahu, solusi eksak hanya ada apabila:
$$|l_1 - l_2| \le d \le l_1 + l_2$$
- **Batas atas ($d = l_1 + l_2$):** Lengan terentang lurus penuh ($\theta_2 = 0^\circ$); untuk $d > l_1 + l_2$ target berada di luar jangkauan maksimum lengan.
- **Batas bawah ($d = |l_1 - l_2|$):** Lengan terlipat penuh kembali ke arah bahu ($\theta_2 = \pm 180^\circ$); untuk $d < |l_1 - l_2|$ target jatuh di "lubang mati" (*inner annulus*) yang terlalu dekat untuk dijangkau ujung tangan tanpa memendekkan tulang.

### Q2.(b) Penurunan Rumus Aturan Cosinus untuk Sudut Siku $\theta_2$
Bahu, siku, dan target membentuk segitiga dengan panjang sisi $l_1$, $l_2$, dan $d$. Sudut dalam di siku adalah $\pi - \theta_2$ (karena $\theta_2 = 0$ berarti lurus). Berdasarkan hukum cosinus:
$$d^2 = l_1^2 + l_2^2 - 2 l_1 l_2 \cos(\pi - \theta_2)$$
Karena $\cos(\pi - \theta_2) = -\cos\theta_2$, diperoleh:
$$d^2 = l_1^2 + l_2^2 + 2 l_1 l_2 \cos\theta_2 \implies \cos\theta_2 = \frac{d^2 - l_1^2 - l_2^2}{2 l_1 l_2}$$
Solusi $+\arccos(\cdot)$ adalah konfigurasi *elbow-up* dan $-\arccos(\cdot)$ adalah cermin *elbow-down*. Selanjutnya sudut bahu dihitung dengan:
$$\theta_1 = \operatorname{atan2}(t_y, t_x) - \operatorname{atan2}\bigl(l_2 \sin\theta_2,\; l_1 + l_2 \cos\theta_2\bigr)$$

### Q2.(c) Kesulitan *Closed-Form* pada $>2$ Bone & Solver Iteratif (FABRIK)
Untuk rantai $>2$ bone, jumlah derajat kebebasan (*DOF*) melebihi jumlah persamaan posisi target (*redundant manipulator*), sehingga terdapat **tak hingga banyak solusi** dan persamaan trigonometri non-linearnya umumnya tidak memiliki solusi *closed-form* analitik.
- **FABRIK (*Forward And Backward Reaching Inverse Kinematics*):** (1) Dimulai dari *end effector*, algoritma menarik ujung rantai langsung ke posisi target lalu memindahkan setiap joint sebelumnya secara berurutan ke belakang sambil mempertahankan panjang bone tetap (*backward pass*). (2) Karena root ikut tergeser, algoritma mengembalikan root ke posisi jangkar aslinya lalu menyesuaikan kembali setiap joint dari root menuju ujung (*forward pass*). (3) Siklus maju-mundur ini diulang beberapa iterasi hingga jarak *end effector* ke target berada di bawah toleransi error (tanpa memerlukan invers matriks Jacobian).

---

## Q3. Spline, Euler Angle, dan Quaternion

### Q3.(a) Jaminan Spline Catmull–Rom vs Jalur *Piecewise-Linear*
Berbeda dari jalur *piecewise-linear* yang hanya memiliki kontinuitas posisi ($C^0$) sehingga kamera patah arah secara mendadak di tiap titik kontrol, **spline Catmull–Rom** menjamin dua hal sekaligus: (1) kurva **melewati tepat setiap titik kontrol** (*interpolating spline*, $q(0)=P_1, q(1)=P_2$), dan (2) memiliki **kontinuitas turunan pertama ($C^1$)** sehingga tangen/arah kecepatan kamera menyambung mulus tanpa sudut tajam.

### Q3.(b) Matriks $R_x, R_y, R_z$, Urutan $R_z R_y R_x$, & Sumbu Gimbal Lock
$$R_x(\alpha)=\begin{bmatrix}1&0&0\\0&\cos\alpha&-\sin\alpha\\0&\sin\alpha&\cos\alpha\end{bmatrix},\;
R_y(\beta)=\begin{bmatrix}\cos\beta&0&\sin\beta\\0&1&0\\-\sin\beta&0&\cos\beta\end{bmatrix},\;
R_z(\gamma)=\begin{bmatrix}\cos\gamma&-\sin\gamma&0\\\sin\gamma&\cos\gamma&0\\0&0&1\end{bmatrix}$$
- Untuk urutan **$R = R_z(\text{roll})\,R_y(\text{yaw})\,R_x(\text{pitch})$**, sudut tengah yaitu **`yaw = ±90°`** memicu **gimbal lock**.
- **Mengapa:** Pada $\beta = 90^\circ$, $R_y(90^\circ)$ memetakan sumbu rotasi $x$ menjadi $-z$ (sejajar dengan sumbu rotasi $z$ milik $R_z$). Akibatnya, memutar `pitch` ($R_x$) dan memutar `roll` ($R_z$) kini memutar objek mengelilingi sumbu dunia yang **sama**—hanya selisih `(pitch - roll)` yang berpengaruh dan **1 derajat kebebasan (DOF) hilang**.

### Q3.(c) Norm Quaternion & Akibat *Drift*
- Sebuah quaternion rotasi $q = (w, x, y, z) = (\cos\frac{\alpha}{2},\; \hat{a}\sin\frac{\alpha}{2})$ wajib berupa **quaternion satuan** dengan norm $\|q\| = \sqrt{w^2 + x^2 + y^2 + z^2} = \mathbf{1}$.
- Jika $\|q\|$ melenceng dari `1` akibat akumulasi galat pembulatan *floating-point* setelah perkalian berulang, matriks rotasi hasil konversinya tidak lagi ortonormal sehingga menyebabkan **peregangan/penciutan skala (*non-unit scaling*) dan distorsi *shear*** pada model. Solusinya adalah menormalisasi ulang ($q \leftarrow q/\|q\|$) secara berkala.

### Q3.(d) Mengapa Slerp Berkecepatan Sudut Konstan vs Blend Linear
Quaternion satuan hidup di permukaan bola 4D (*unit 3-sphere* $S^3$). **Slerp (*Spherical Linear Interpolation*)** menginterpolasi sudut langsung di sepanjang busur lingkaran besar (*great-circle geodesic*) pada $S^3$ dengan rumus $\frac{\sin((1-t)\theta)}{\sin\theta}q_0 + \frac{\sin(t\theta)}{\sin\theta}q_1$, sehingga setiap penambahan $\Delta t$ menghasilkan perubahan sudut rotasi fisik yang **persis sama (kecepatan sudut konstan)** pada jalur terpendek (dengan cek $q_0 \cdot q_1 < 0 \implies -q_1$). Sebaliknya, *blend* linear antar Euler angle atau antar elemen matriks memotong tali busur (*chord*) di dalam bola atau mengikuti koordinat melengkung yang tidak seragam, sehingga kecepatan putarnya melambat di ujung/mempercepat di tengah dan dapat berbelok melalui orientasi antara yang tidak wajar.

---

## Q4. Insiden Nyata & Bertanggal (Gimbal Lock & Foot-Sliding)

### Ringkasan Kasus
1. **Gimbal Lock Apollo 11 (Juli 1969 — Collins, 1974; Mindell, 2008):** Platform inersia (*Inertial Measurement Unit* / IMU) pada *Apollo Guidance Computer* menggunakan hanya 3 cincin gimbal fisik (bukan 4, demi menghemat bobot & ruang). Jika wahana miring mendekati $85^\circ\text{–}90^\circ$ pada sumbu tengah, dua cincin gimbal sejajar dan platform mengalami **gimbal lock**, kehilangan referensi sikap 3-sumbu. Michael Collins bahkan bercanda meminta "gimbal keempat untuk Natal" (*Carrying the Fire*, 1974), dan perangkat lunak memasang zona larangan merah di indikator FDAI (*8-ball*) agar pilot tidak pernah masuk ke sudut singular tersebut.
2. **Glitch Animasi & Foot-Sliding *Cyberpunk 2077* (Desember 2020 – Januari 2021):** Saat peluncuran *Cyberpunk 2077* (10 Desember 2020), media teknologi dan pemain mendokumentasikan secara luas berbagai glitch animasi karakter, T-posing, serta *foot-sliding* di mana perpindahan *root* karakter di dunia tidak sinkron dengan siklus langkah animasi (terutama pada *frame rate* rendah/streaming aset terlambat), yang berujung pada permintaan maaf publik dan peta jalan perbaikan oleh CD Projekt Red pada **Januari 2021**.

### Jawaban Q4.(a)–Q4.(d)
- **Q4.(a)** Secara fisik, saat gimbal tengah berputar $90^\circ$, sumbu putar gimbal dalam dan gimbal luar menjadi sejajar (*collinear*) sehingga tidak ada torsi mekanis yang mampu merespons rotasi pada sumbu ketiga; begitu platform terkunci dan kehilangan referensi inersia, kru Apollo tidak bisa sekadar "berotasi sedikit lagi" karena komputer panduan sudah kehilangan acuan orientasi absolut dan harus melakukan *realignment* manual terhadap bintang menggunakan sekstan optik.
- **Q4.(b)** Inspector menampilkan sudut Euler karena intuitif bagi desainer manusia (*"putar 45° ke kanan"*), tetapi di dalam engine seluruh penyimpanan, komposisi bone, dan interpolasi keyframe dilakukan menggunakan **quaternion** agar 100% kebal terhadap gimbal lock, bebas singularitas, dan mendukung *slerp* berkecepatan sudut konstan.
- **Q4.(c) Pengecekan kuantitatif foot-sliding sebelum rilis:** Bandingkan posisi dunia (*world-space*) sendi kaki yang sedang berada pada fase menapak (*stance phase*, ketinggian $y_{\text{foot}} < \epsilon$) antara frame $t$ dan $t + \Delta t$: hitung $\text{slide\_dist} = \|\mathbf{p}_{\text{foot}}(t+\Delta t) - \mathbf{p}_{\text{foot}}(t)\|_{xz}$ (atau selisih $|\text{root\_travel}(t) - \text{stride\_per\_cycle} \times \text{cycle\_rate} \times t|$). Tes otomatis *CI/unit test* wajib **FAIL** jika `slide_dist` melebihi ambang toleransi (mis. `> 0.02 m` per siklus).
- **Q4.(d) Tanggal & Sumber Lengkap:**
  1. Mindell, D. A. (2008). *Digital Apollo: Human and Machine in Spaceflight*. MIT Press.
  2. Collins, M. (1974). *Carrying the Fire: An Astronaut's Journeys*. Farrar, Straus and Giroux (catatan misi Apollo 11, Juli 1969).
  3. CD Projekt Red. (13 Januari 2021). *Our Commitment to Quality* (pernyataan resmi pasca-peluncuran *Cyberpunk 2077*, 10 Desember 2020).
  4. Marschner & Shirley (5e, 2021), Bab 13; Godot Engine Documentation (4.2+): `Skeleton3D`, `SkeletonIK3D`, `Curve3D`, `Quaternion`.

---

## Q5. Alur Data Game Loop Real-Time

```text
  +-------------------------------------------------------------------------+
  |                      GAME LOOP (60 fps -> 16.67 ms/frame)               |
  |                                                                         |
  |  [1. INPUT]  --->  [2. UPDATE (dt)]  --->  [3. RENDER]  ---> [4. PRESENT]|
  |  Keyboard/          |  - Fisika / Root       |  (Pipeline      Swap     |
  |  Mouse/Gamepad      |  - AI / Camera Spline  |   Modul 3:      Buffers  |
  |                     |  - Animasi & IK/FK     |   MVP -> Clip   (VSync)  |
  |                     |    (<<< LOKASI FK:     |   -> Raster ->           |
  |                     |     hitung world M     |   Z-Buffer ->            |
  |                     |     tiap bone & slerp) |   Shading)               |
  |                     +------------------------+--------------------------+
  +-----------------------------------<-------------------------------------+
```
- **Lokasi Forward Kinematics (FK):** Berjalan di dalam tahap **Update (Animasi)** setiap frame untuk menyusun transformasi lokal seluruh *bone* dari *root* ke *leaf* menjadi matriks *world* bone ($M_{\text{bone}}$).
- **Lokasi Renderer Modul 3:** Mengambil alih pada tahap **Render** dengan menerima matriks *world* bone/objek ($M$) dan pose kamera spline ($V$) untuk menjalankan pipeline `P @ V @ M`, *clipping*, rasterisasi, *z-buffer*, dan *fragment shading* ke *framebuffer*.
