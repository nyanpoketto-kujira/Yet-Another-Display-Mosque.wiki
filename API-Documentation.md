# 📡 Dokumentasi API

Berikut adalah endpoint utama yang digunakan oleh Al-Ye'AnDiMo:

### ⚙️ Settings
- **GET** `/api/settings`: Mengambil konfigurasi saat ini.
- **POST** `/api/settings`: Memperbarui konfigurasi (membutuhkan `adminPassword`).

### 🔔 Events (SSE)
- **GET** `/api/events`: Stream event untuk sinkronisasi real-time. Pesan `reload` akan memicu client untuk muat ulang settings.

### 📤 Upload
- **POST** `/api/upload`: Mengunggah gambar background ke folder `static/uploads/`.
