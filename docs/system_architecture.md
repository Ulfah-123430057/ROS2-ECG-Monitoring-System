# Arsitektur Sistem

Dokumen ini menjelaskan rancangan arsitektur sistem ROS2 ECG Monitoring System.

## 1. Gambaran Umum

Sistem dirancang untuk mengintegrasikan rangkaian akuisisi sinyal ECG dengan ROS 2 sehingga data dapat dikirim, diterima, dan divisualisasikan melalui komunikasi antar-node.

## 2. Komponen Sistem

1. Rangkaian akuisisi sinyal ECG 1-Lead berbasis AD620.
2. Node Publisher untuk mengirimkan data ECG.
3. ROS 2 Topic sebagai jalur komunikasi.
4. Node Subscriber untuk menerima data ECG.
5. Visualisasi sinyal ECG.

## 3. Komunikasi ROS 2

Node Publisher direncanakan menggunakan nama `ecg_publisher`.

Node Subscriber direncanakan menggunakan nama `ecg_subscriber`.

Topic komunikasi yang direncanakan adalah `/ecg_signal`.

## 4. Diagram Arsitektur

Diagram arsitektur sistem akan ditambahkan setelah implementasi ROS 2 selesai.
