# Proyek Klasifikasi Gambar

- **[Dicoding](dicoding.com)**
- Path: **Machine Learning**
- Course: **Belajar Fundamental Deep Learning**
- Submission Akhir (2/2): **Proyek Klasifikasi Gambar**.
- Nilai Submission: ⭐⭐⭐⭐⭐

## Kriteria Wajib

1. Bebas Memilih Dataset yang Ingin Dipakai, tetapi Harus Memiliki Minimal 1000 Gambar

    Dalam proyek ini, Anda bebas memilih dataset apa pun yang ingin digunakan selama dataset tersebut berisi minimal 1000 gambar. Ini bertujuan untuk memastikan bahwa dataset cukup besar untuk melatih model CNN yang efektif. Dataset bisa berupa gambar kucing, anjing, bunga, objek sehari-hari, atau topik lainnya, sesuai dengan minat dan tujuan proyek Anda.

2. Tidak Diperbolehkan Menggunakan Dataset yang Sudah Pernah Digunakan

    Untuk menjaga keragaman proyek dan menghindari penggunaan dataset yang telah digunakan di kelas atau latihan sebelumnya, seperti dataset Rock, Paper, Scissors dan X-Ray, kedua dataset tersebut tidak diperbolehkan. Hal ini dimaksudkan untuk mendorong Anda mencari dataset lain yang mungkin lebih kompleks atau jarang digunakan, sehingga dapat menghadirkan tantangan baru dan menghasilkan karya yang lebih orisinal.

3. Dataset Dibagi Menjadi Train Set, Test Set dan Validation Set

    Pembagian dataset ini adalah standar dalam machine learning untuk memastikan model dapat dilatih dengan baik dan dievaluasi secara objektif. X% dari dataset akan digunakan untuk melatih model (train set), sementara Y% digunakan untuk menguji model (test set) dan Z% untuk validasi. Pembagian ini membantu memastikan bahwa model tidak overfitting dan mampu menggeneralisasi dengan baik pada data baru.

4. Model Harus Menggunakan Model Sequential, Conv2D, Pooling Layer

    Dalam Keras, model Sequential adalah salah satu cara termudah dan paling intuitif untuk membangun arsitektur CNN. Model Sequential memungkinkan Anda menambahkan lapisan (layers) satu per satu, secara berurutan, yang sangat cocok untuk membangun CNN dasar.

5. Akurasi pada Training dan Testing Set Minimal Sebesar 85%

    Target akurasi minimal ini bertujuan untuk memastikan model yang Anda bangun cukup baik dan dapat diandalkan dalam mengenali gambar. Akurasi yang tinggi pada training dan testing set menunjukkan bahwa model berhasil belajar dari data dan mampu melakukan generalisasi dengan baik pada data yang belum pernah dilihat sebelumnya.

6. Membuat Plot Terhadap Akurasi dan Loss Model

    Visualisasi akurasi dan loss selama proses training sangat penting untuk memahami bagaimana model belajar. Plot ini akan menunjukkan bagaimana akurasi meningkat dan loss berkurang seiring waktu, serta membantu mendeteksi jika model mengalami overfitting atau underfitting. Dengan plot ini, Anda bisa melihat performa model secara visual dan melakukan penyesuaian jika diperlukan.

7. Menyimpan Model ke Dalam Format SavedModel, TF-Lite dan TFJS

    Siswa wajib menyimpan model dalam berbagai format memungkinkan model tersebut digunakan di berbagai platform dan aplikasi.

    - SavedModel adalah format standar TensorFlow yang bisa digunakan untuk deployment di server atau cloud.

    - TF-Lite adalah format yang dioptimalkan untuk perangkat mobile dan embedded.

    - TFJS adalah format untuk TensorFlow.js yang memungkinkan model dijalankan di browser dan aplikasi berbasis JavaScript.

## Kriteria Opsional

- Mengimplementasikan Callback
- Gambar-gambar pada dataset asli memiliki resolusi yang tidak seragam (Tanpa preprocessing)
- Dataset yang digunakan berisi minimal 10000 gambar.
- Akurasi pada training set dan testing set minimal 95%.
- Memiliki 3 buah kelas atau lebih.
- Melakukan inference menggunakan salah satu model (TF-Lite, TFJS atau savedmodel).
- Pastikan menyertakan bukti inferensi baik itu dalam bentuk screenshot atau output pada notebook

## Penilaian

- &starf;:
Semua kriteria utama terpenuhi, tetapi penulisan kode masih perlu banyak diperbaiki atau terindikasi melakukan plagiat.

- &starf;&starf;:
Semua kriteria utama terpenuhi, tetapi penulisan kode masih perlu diperbaiki.

- &starf;&starf;&starf;:
Semua kriteria utama terpenuhi, tetapi tidak terdapat saran yang terpenuhi.

- &starf;&starf;&starf;&starf;:
Semua kriteria utama terpenuhi dan menerapkan minimal 3 dari seluruh saran yang ada di atas.

- &starf;&starf;&starf;&starf;&starf;:
Semua kriteria utama terpenuhi dan menerapkan semua saran yang ada di atas.

## Ketentuan Berkas Submission

- Menggunakan bahasa pemrograman Python.
- Mengumpulkan file berikut.
    - Notebook pekerjaan Anda dengan format .ipynb.
    - Model disimpan dalam format savedmodel, TFJS, dan TF-Lite.
    - File requirements.txt.
- Berikut merupakan struktur direktori submission yang kami sarankan.
submission
    ```
    ├───tfjs_model
    | ├───group1-shard1of1.bin
    | └───model.json
    ├───tflite
    | ├───model.tflite
    | └───label.txt
    ├───saved_model
    | ├───saved_model.pb
    | └───variables
    ├───notebook.ipynb
    ├───README.md
    └───requirements.txt
    ```
    Pastikan terdapat file yang dibutuhkan pada submission yang dikirimkan.
- File ipynb yang dikirim telah dijalankan terlebih dahulu sehingga output telah ada tanpa reviewer perlu menjalankan ulang notebook.
- Mengirimkan pekerjaan Anda dalam 1 folder yang telah di-zip.


## Submission yang Tidak Sesuai Kriteria
Jika submission Anda tidak sesuai dengan kriteria, maka akan ditolak oleh reviewer, berikut poin-poinnya:

- Akurasi pada training dan testing set di bawah 85%.
- Tidak melampirkan kedua file .py dan .ipynb.
- Tidak menyimpan model dalam format savedmodel, TFJS, dan TF-Lite.
- File Jupyter Notebook belum dijalankan.
- Tidak menerapkan seluruh kriteria wajib.
- File submission tidak bisa di-load oleh platform Dicoding.
- Tidak melampirkan submission dengan bentuk archive .zip atau .rar.
- Menambahkan file requirements.txt