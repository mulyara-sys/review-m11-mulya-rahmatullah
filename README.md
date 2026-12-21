# review-m11-mulya-rahmatullah

## Permasalahan 
Mendeteksi kalimat kasar yang ditemukan pada komentar berita daring berbahasa Indonesia

## Metode
Naive Bayes, SVM (Support Vector Machine), KNN (K-Nearest Neighbors)

## Alur Proses
Pengumpulan data --> pra-pemrosesan --> SVM --> evaluasi 
Proses pelabelan dilakukan oleh 10 orang dan 3 anotator. Setiap komentar diberi label:

1 'tidak kasar' (not abusive): menyatakan komentar seperti "Pengetahuan tidak dapat menggantikan persahabatan. Aku (Patrick) lebih suka jadi idiot daripada kehilanganmu (Spongebob)"

2 'kasar tetapi tidak menyerang/menyinggung' (abusive but not offensive): menyatakan komentar seperti "Kencing onta asli apa onta bonbin bray yg bagus ?"

3 'kasar dan menyerang/menyinggung' (abusive and offensive): menyatakan komentar seperti "GOBLOK,ngapain beli indosat ? g ada untungnya, jaringan aja super lemot,di papua aja g ada jaringannya, mentok2 cuma 2G, harusnya pikir pakai otak bagaimana beli seluruh saham telkomsel dari singtel ???"

## Kelebihan
Akurasi 90,19% dengan menggunakan SVM serta melakukan seleksi fitur berdasarkan nilai mutual information antar kata.

## Keterbatasan
Menggunakan berita teratas tahun 2019

## Insight


## Uji coba colab
ada beberapa tahap yang dijalankan. 
step 0 - mengumpulkan data (berhasil). 
<img width="1363" height="634" alt="image" src="https://github.com/user-attachments/assets/1408d7c1-10d2-46c9-bc5a-d87a56a810a0" />

step 1 - saat membuat dataset gagal, karena file yang dibaca tidak ditemukan. 
<img width="1257" height="471" alt="image" src="https://github.com/user-attachments/assets/1c1e3e45-3f06-4fc4-b849-b002d0b97413" />



## Sumber 
https://doi.org/10.1109/ISRITI48646.2019.9034620

paper: https://ieeexplore.ieee.org/document/9034620

github: https://github.com/dhamirdesrul/Indonesian-Online-News-Comments

