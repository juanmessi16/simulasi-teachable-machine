# 🏎️ AI Highway Racer — Simulasi Teachable Machine

Simulasi game balap mobil 2 jalur yang dikendalikan menggunakan kamera melalui model **Google Teachable Machine**. Pemain dapat memindahkan mobil ke jalur kiri atau kanan hanya dengan menunjukkan objek atau gestur di depan webcam.


---

## 🕹️ Cara Bermain

| Kontrol | Jalur Kiri (⬅️) | Jalur Kanan (➡️) | Lainnya |
| :--- | :--- | :--- | :--- |
| **Kamera AI** | Objek **Putih** / kelas `Kiri` | Objek **Merah** / kelas `Kanan` | — |
| **Keyboard** | `A` atau `⬅️ Arrow Left` | `D` atau `➡️ Arrow Right` | `Spasi` (Mulai/Ulang), `P` (Jeda) |
| **Tombol Layar** | Klik **Jalur Kiri** | Klik **Jalur Kanan** | Tombol **Jeda** & **Reset** |

---

## 🚀 Cara Menjalankan

Karena browser memerlukan akses kamera, jalankan file `simulasi.html` melalui server lokal (bukan dibuka langsung sebagai file biasa):

1. Clone repositori ini:
   ```bash
   git clone https://github.com/juanmessi16/simulasi-teachable-machine.git
   cd simulasi-teachable-machine
   ```
2. Buka folder di **VS Code**, lalu jalankan `simulasi.html` menggunakan ekstensi **Live Server**, atau jalankan lewat terminal:
   ```bash
   python -m http.server 8000
   ```
   Lalu buka `http://localhost:8000/simulasi.html` di browser.

---

## 🧠 Menggunakan Model Teachable Machine Sendiri

1. Buat **Image Project** di [Teachable Machine](https://teachablemachine.withgoogle.com/train/image).
2. Buat kelas bernama **`Kiri`** (untuk belok kiri), **`Kanan`** (untuk belok kanan), dan **`None`** (opsional untuk posisi netral).
3. Latih model (*Train Model*), lalu pilih **Export Model** → **Upload my model**.
4. Salin tautan model yang dihasilkan ke kolom **Teachable Machine Model URL** di dalam aplikasi sebelum menekan **Aktifkan AI & Kamera**.
