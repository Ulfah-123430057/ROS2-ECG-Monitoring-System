# ROS2 ECG Monitoring System

**Sistem Akuisisi dan Visualisasi Sinyal ECG Berbasis ROS 2**

## 1. Deskripsi Proyek

ROS2 ECG Monitoring System merupakan proyek pengembangan sistem monitoring elektrokardiogram (ECG) yang mengintegrasikan rangkaian akuisisi sinyal ECG dengan Robot Operating System 2 (ROS 2).

Proyek ini bertujuan untuk mengimplementasikan komunikasi data antara node Publisher dan Subscriber pada ROS 2 dalam proses pengiriman dan visualisasi sinyal ECG.

Sistem akuisisi ECG yang digunakan merupakan rangkaian ECG 1-Lead berbasis *Instrumentation Amplifier* AD620.

## 2. Tujuan Proyek

- Mengintegrasikan sistem akuisisi sinyal ECG dengan ROS 2.
- Mengimplementasikan komunikasi menggunakan node Publisher dan Subscriber.
- Mengirimkan data sinyal ECG melalui ROS 2 Topic.
- Menampilkan visualisasi gelombang ECG pada komputer.
- Memahami penerapan komunikasi ROS 2 dalam bidang instrumentasi biomedis.

## 3. Arsitektur Sistem

Sistem yang dikembangkan direncanakan terdiri atas beberapa bagian berikut:

1. Sistem akuisisi sinyal ECG.
2. Node Publisher untuk mengirimkan data ECG.
3. ROS 2 Topic sebagai jalur komunikasi data.
4. Node Subscriber untuk menerima data ECG.
5. Sistem visualisasi gelombang ECG.

## 4. Perangkat Keras

- AD620 Instrumentation Amplifier
- Elektroda ECG
- Rangkaian pengondisi sinyal
- Komponen elektronika pendukung
- Komputer atau laptop

## 5. Perangkat Lunak

- Robot Operating System 2 (ROS 2)
- Python
- Pixi
- PowerShell
- Git dan GitHub

## 6. Node ROS 2

| Node | Fungsi |
|---|---|
| `ecg_publisher` | Mengirimkan data sinyal ECG |
| `ecg_subscriber` | Menerima dan menampilkan data sinyal ECG |

**Topic yang direncanakan:** `/ecg_signal`

## 7. Status Pengembangan

**Status: Tahap Awal Pengembangan**

Saat ini, repository dan dokumentasi awal proyek sedang disiapkan. Implementasi ROS 2, pengembangan node, integrasi sistem, dan pengujian akan dilakukan secara bertahap.

## 8. Anggota Kelompok

- Ulfah Zakiyah Sa'adah (123430057)
- dlll
- 

## 9. Dokumentasi

Dokumentasi proyek mencakup proses instalasi, konfigurasi ROS 2, perancangan sistem, implementasi node, pengujian komunikasi, serta hasil visualisasi sinyal ECG.

---

**Program Studi Teknik Biomedis**  
**Institut Teknologi Sumatera (ITERA)**
