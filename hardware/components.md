# Komponen Perangkat Keras

Dokumen ini berisi daftar komponen yang digunakan dalam perancangan sistem akuisisi sinyal Electrocardiogram (ECG) 1-Lead berbasis AD620.

## 1. Komponen Utama

| No. | Komponen | Fungsi |
|---|---|---|
| 1 | AD620 | Instrumentation amplifier untuk penguatan sinyal diferensial |
| 2 | Elektroda ECG | Menangkap aktivitas listrik jantung |
| 3 | LM358/LM324 | Pengolahan sinyal, filter, dan buffer |
| 4 | Resistor | Mengatur karakteristik rangkaian |
| 5 | Kapasitor | Mendukung proses penyaringan sinyal |
| 6 | Dioda 1N4148 | Proteksi input rangkaian |
| 7 | Potensiometer | Pengaturan penguatan sinyal |
| 8 | PCB | Media implementasi rangkaian |

## 2. Sistem Akuisisi ECG

Sistem menggunakan konfigurasi ECG 1-Lead dengan penguatan awal menggunakan AD620.

Sinyal yang diperoleh selanjutnya melalui tahap pengondisian dan pemrosesan sebelum diteruskan ke sistem akuisisi data.

## 3. Dokumentasi

Gambar rangkaian, skematik, dan dokumentasi perangkat keras akan ditambahkan pada folder `circuit_diagram`.
