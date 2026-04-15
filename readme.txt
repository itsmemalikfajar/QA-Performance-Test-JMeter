# Performance Testing: Fitur Tambah Kendaraan - Aplikasi Satpol PP DIY

## Deskripsi Proyek
Proyek ini bertujuan untuk menguji ketahanan dan performa fitur "Tambah Kendaraan" pada aplikasi Satpol PP DIY menggunakan Apache JMeter. Pengujian difokuskan pada skenario input data dalam jumlah besar secara simultan.

## Skenario Pengujian
- **Tools:** Apache JMeter
- **Metode:** Load Testing & Endurance Testing
- **Data Driven:** Menggunakan CSV untuk variabel jenis dan merek kendaraan.
- **Dynamic Data:** Menggunakan fungsi `${__Random}` untuk nomor plat dan `${__RandomDate}` untuk tanggal pajak.

## Hasil Pengujian (Summary)
Berdasarkan pengujian terakhir dengan 10 Concurrent Users:
- **Average Response Time:** 223ms (Sangat stabil)
- **Error Rate:** 0% pada Login, ~13% pada Tambah Kendaraan (Localhost limit).
- **Throughput:** 3.7 requests/second.

## Kesimpulan
Sistem mampu menangani beban input data dengan sangat cepat (rata-rata < 300ms) pada kondisi beban rendah hingga menengah. Limitasi pada throughput dipengaruhi oleh sumber daya perangkat keras lokal (localhost).