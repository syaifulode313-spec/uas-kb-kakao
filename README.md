# Klasifikasi Penyakit Buah Kakao (UAS Kecerdasan Buatan)

Proyek individu mata kuliah Kecerdasan Buatan. Sistem membandingkan dua model (MobileNetV2 dan SVM) untuk mengenali penyakit buah kakao dari foto, lalu menggabungkan hasil MobileNetV2 dengan gejala dari pengguna melalui aturan forward chaining dan certainty factor.

## Data
Dataset Cacao Diseases di Kaggle (pembuat zaldyjr), lisensi CC BY-SA 4.0. Cari dengan nama itu di Kaggle. Gambar tidak diunggah ke repositori ini. Link Google Drive Dataset Cacao Diseases: https://drive.google.com/drive/folders/1OKzZqfGAn6WUfzKJeyv2Jx90KYgAVIGL?usp=sharing

## Isi repositori
- UAS_KB_Kakao.ipynb: seluruh kode (pembagian data, SVM, MobileNetV2, validasi silang, aturan, aplikasi Gradio)
- requirements.txt: daftar pustaka

## Cara menjalankan
Buka notebook di Google Colab dengan GPU T4, unggah file zip dataset ke Google Drive, lalu jalankan sel dari atas ke bawah.

## Hasil ringkas (data uji, 878 gambar)
| Model | Akurasi | F1 rata-rata | Recall penggerek buah |
|---|---|---|---|
| SVM | 0,887 | 0,775 | 0,50 |
| MobileNetV2 | 0,871 | 0,746 | 0,90 |

## Pernyataan penggunaan AI
Alat: Claude (Anthropic). Bagian yang dibantu: penentuan topik dan judul, penyusunan kode, penjelasan sel notebook, pencarian sumber, dan draf awal naskah paper (diperiksa, dilengkapi, dan direvisi penulis). Cara memeriksa: kode dijalankan sendiri, keluaran dicocokkan dengan perhitungan manual, dan sumber dibuka dan dicek sendiri. Penafsiran hasil ditulis penulis.

## Catatan proses
Notebook dikerjakan di Google Colab sejak 6 Desember 2026. Repositori ini dibuat belakangan, sehingga riwayat commit dimulai dari saat repositori dibuat. Riwayat revisi notebook tersedia di Colab.
