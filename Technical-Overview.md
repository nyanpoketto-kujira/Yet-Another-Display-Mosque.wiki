# 🏗️ Ringkasan Teknis (Technical Overview)

[English](Technical-Overview-EN) | **Bahasa Indonesia**

Bagian ini menjelaskan arsitektur sistem dan bagaimana komponen-komponen utama saling berinteraksi.

## 📡 Sinkronisasi Real-Time (SSE)

Al-Ye'AnDiMo menggunakan **Server-Sent Events (SSE)** untuk menjaga sinkronisasi antara **Panel Admin** dan **Main Display**.

- **Endpoint**: `/api/events`
- **Mekanisme**:
  1. Saat pengaturan diubah di `/admin`, admin memanggil `POST /api/settings`.
  2. Server memperbarui `data/settings.json` dan memicu `events.ts`.
  3. `events.ts` mengirimkan payload `"reload"` ke semua Main Display yang terhubung.
  4. Main Display menerima event dan memanggil `settings.load()` untuk memperbarui state tanpa refresh halaman.
