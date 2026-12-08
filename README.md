# 🏎️ AI Highway Racer — Teachable Machine Edition

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)

**AI Highway Racer** adalah simulasi game balap mobil 2 jalur berbasis web yang dikendalikan secara *real-time* menggunakan **Computer Vision** dari **Google Teachable Machine** dan **TensorFlow.js**. Pemain dapat mengarahkan mobil ke jalur kiri atau kanan hanya dengan menunjukkan objek/gestur di depan webcam tanpa menyentuh keyboard!

---

## ✨ Fitur Utama

### 🤖 AI Vision Studio (Teachable Machine)
- **Kontrol Tanpa Sentuh (*Hands-Free*):** Klasifikasi gambar langsung dari webcam menggunakan model Teachable Machine.
- **Real-Time Confidence Bars:** Visualisasi persentase akurasi prediksi untuk setiap kelas secara *live*.
- **Custom Model URL & Threshold Slider:** Mendukung penggantian URL model Teachable Machine milikmu sendiri langsung dari UI serta pengaturan sensitivitas akurasi (`40%` – `95%`).
- **Mirror Camera Toggle:** Opsi membalik tampilan kamera (*mirror*) serta tombol *Start/Stop* kamera kapan saja.

### 🎮 Gameplay & Visual Modern
- **Glassmorphism Dark UI:** Desain antarmuka modern dan responsif untuk layar desktop maupun mobile.
- **Animasi Halus & Efek Partikel:** Perpindahan jalur mulus dengan kemiringan mobil (*car tilt*), lampu depan neon, asap knalpot, serta efek ledakan partikel.
- **Sistem 3 Nyawa & Power-Up:**
  - ❤️ **3 Nyawa (Lives):** Memberikan kesempatan bertahan sebelum *Game Over* disertai masa kebal sesaat setelah tabrakan.
  - 🪙 **Koin Emas:** Tambahan skor bonus **+5 poin**.
  - 🛡️ **Perisai Energi (Shield):** Melindungi mobil dan menghancurkan mobil lawan saat bertabrakan.
- **High Score Otomatis:** Rekor skor tertinggi tersimpan secara permanen di browser menggunakan `localStorage`.
- **Web Audio Synthesizer:** Efek suara interaktif (perpindahan jalur, koin, perisai, tabrakan) tanpa file audio eksternal, lengkap dengan tombol *Mute/Unmute*.

---

## 🕹️ Cara Bermain & Kontrol

Game ini mendukung **3 metode kontrol** sekaligus:

| Metode Kontrol | Pindah ke Jalur Kiri (⬅️) | Pindah ke Jalur Kanan (➡️) | Aksi Lainnya |
| :--- | :--- | :--- | :--- |
| **Kamera AI** | Tunjukkan objek **Putih** / kelas `Kiri` | Tunjukkan objek **Merah** / kelas `Kanan` | — |
| **Keyboard** | Tombol `A` atau `⬅️ Arrow Left` | Tombol `D` atau `➡️ Arrow Right` | `Spasi` (Mulai/Ulang), `P` (Jeda) |
| **Layar Sentuh / Mouse** | Klik tombol **Jalur Kiri** di bawah arena | Klik tombol **Jalur Kanan** di bawah arena | Tombol **Jeda** & **Reset** di Header |

---

## 🚀 Cara Menjalankan Proyek

Karena browser modern menerapkan kebijakan keamanan untuk akses **Webcam** (`getUserMedia`), jalankan file menggunakan *local web server* (atau HTTPS):

### Opsi 1: Menggunakan VS Code Live Server (Direkomendasikan)
1. Clone repositori ini:
   ```bash
   git clone https://github.com/USERNAME_KAMU/NAMA_REPO_KAMU.git
   cd NAMA_REPO_KAMU
   ```
2. Buka folder proyek di **Visual Studio Code**.
3. Install ekstensi **Live Server**, klik kanan pada `simulasi.html`, lalu pilih **"Open with Live Server"**.

### Opsi 2: Menggunakan Python HTTP Server
Jalankan perintah berikut di terminal pada direktori proyek:
```bash
python -m http.server 8000
```
Lalu buka browser dan akses `http://localhost:8000/simulasi.html`.

---

## 🧠 Menggunakan Model Teachable Machine Sendiri

1. Buka [Teachable Machine](https://teachablemachine.withgoogle.com/train/image) dan buat **Image Project** baru.
2. Buat kelas dengan nama yang mengandung kata kunci berikut (tidak peka huruf besar/kecil):
   - **`Kiri`** (atau `Putih` / `Left`) untuk pindah ke jalur kiri.
   - **`Kanan`** (atau `Merah` / `Right`) untuk pindah ke jalur kanan.
   - **`None`** (opsional) untuk kondisi netral tanpa aksi.
3. Klik **Train Model**, lalu pilih **Export Model** -> **Upload my model** (Cloud).
4. Salin tautan (*Sharable Link*) yang diberikan, lalu tempelkan ke kolom **Teachable Machine Model URL** di panel sebelah kanan aplikasi sebelum menekan tombol **Aktifkan AI & Kamera**.

---

## 📁 Struktur Proyek

```text
.
├── simulasi.html   # Aplikasi utama (UI, Game Engine Canvas, & Integrasi TensorFlow.js)
└── README.md       # Dokumentasi proyek
```

---

## 🛠️ Teknologi yang Digunakan

- **HTML5 Canvas API** — Rendering grafik permainan 60 FPS
- **Modern CSS3** — CSS Grid/Flexbox, Custom Variables, & Glassmorphism UI
- **Web Audio API** — Sintesis efek suara *real-time*
- **TensorFlow.js (`@tensorflow/tfjs`)** — Runtime Machine Learning di browser
- **Teachable Machine Image (`@teachablemachine/image`)** — Klasifikasi objek berbasis webcam

---

## 📝 Lisensi

Proyek ini dibuat untuk tujuan pembelajaran dan eksperimen Computer Vision berbasis web. Bebas digunakan dan dikembangkan lebih lanjut!
