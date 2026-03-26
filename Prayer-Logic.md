# 🕌 Logika Jadwal Sholat (Prayer Logic)

[English](Prayer-Logic-EN) | **Bahasa Indonesia**

Bagian ini menjelaskan bagaimana Al-Ye'AnDiMo menghitung jadwal sholat dan mengelola transisi mode display.

## 🧮 Algoritma Perhitungan

Al-Ye'AnDiMo menggunakan library [adhan-js](https://github.com/batoulapps/adhan-js) dengan konfigurasi berikut:

- **Metode Kalkulasi**: `CalculationMethod.Singapore()`
- **Koordinat**: Diambil dari `settings.lat` dan `settings.lng`.
- **Koreksi Waktu (Offset)**: Memberikan fleksibilitas bagi pengurus masjid jika jadwal display sedikit berbeda dengan jadwal lokal resmi.
