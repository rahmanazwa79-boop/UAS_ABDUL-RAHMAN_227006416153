
# Forestfires

## 📌 Tujuan Proyek
Proyek ini bertujuan untuk menganalisis dataset Forest Fires guna memahami pola kebakaran hutan berdasarkan faktor cuaca (temperatur, kelembapan, kecepatan angin, dan curah hujan). Selain itu, analisis ini menggunakan teknik clustering untuk mengelompokkan kejadian kebakaran berdasarkan kesamaan karakteristik, sehingga dapat membantu dalam memahami kondisi yang sering memicu kebakaran besar.

## 📂 Dataset yang Digunakan
Dataset yang digunakan adalah Forest Fires Dataset dari UCI Machine Learning Repository, yang berisi 517 sampel dengan fitur-fitur sebagai berikut:

X, Y → lokasi geografis (koordinat daerah hutan di Portugal).

month, day → waktu kejadian kebakaran.

temp → suhu dalam °C.

RH → kelembapan relatif (%).

wind → kecepatan angin (km/h).

rain → curah hujan (mm).

area → luas area hutan yang terbakar (hektar).

## ⚙️ Algoritma yang Digunakan
K-Means Clustering

Alasan pemilihan:

K-Means adalah algoritma clustering yang sederhana namun efektif untuk mengelompokkan data berdimensi numerik.

Dataset forest fires memiliki banyak fitur numerik (temp, RH, wind, rain, area) sehingga cocok untuk K-Means.

Hasil clustering dapat memberikan insight tentang pola kebakaran berdasarkan kondisi cuaca dan faktor lingkungan.

## 🔑 Langkah Utama Analisis
Import dataset dan memahami struktur data (exploratory data analysis).

Preprocessing data:

Konversi kategori (month, day) menjadi numerik.

Normalisasi/standardisasi fitur numerik agar skala data seragam.

Menentukan jumlah cluster optimal menggunakan metode Elbow dan Silhouette Score.

Menerapkan K-Means Clustering pada fitur utama (temp, RH, wind, rain, area).

Visualisasi hasil clustering dengan scatter plot dan heatmap untuk melihat distribusi cluster.

Interpretasi hasil dengan membandingkan karakteristik masing-masing cluster.