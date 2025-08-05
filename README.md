# Analisis Sentimen Twitter Terhadap Pilpres Indonesia 2024 Menggunakan Algoritma Naive Bayes dengan Teknik Undersampling

## Ringkasan Proyek

 Proyek ini adalah implementasi analisis sentimen pada data Twitter (sekarang X) berbahasa Indonesia terkait topik Pemilihan Presiden (Pilpres) Indonesia 2024.  Tujuannya adalah untuk mengklasifikasikan tweet ke dalam tiga kategori sentimen: positif, negatif, dan netral.  Untuk mengatasi ketidakseimbangan kelas pada dataset, di mana sentimen netral mendominasi, proyek ini menggunakan teknik *undersampling*.  Algoritma Naive Bayes dipilih sebagai model klasifikasi karena kesederhanaan, kecepatan, dan efisiensinya dalam mengolah data teks.

## Latar Belakang

 Media sosial, khususnya Twitter, memainkan peran penting dalam diskusi politik, dan analisis sentimen pada platform ini dapat memberikan wawasan mengenai opini publik.  Tantangan utama dalam analisis sentimen pada data Twitter adalah ketidakseimbangan distribusi kelas, di mana data sentimen netral lebih banyak daripada sentimen positif dan negatif.  Ketidakseimbangan ini dapat menyebabkan bias pada model klasifikasi, sehingga performanya menurun.  Oleh karena itu, diperlukan teknik seperti *undersampling* untuk menyamakan distribusi kelas dan menghasilkan prediksi yang lebih akurat.

## Metodologi

Alur penelitian ini mengikuti tahapan sebagai berikut:
1.   **Pengambilan Data**: Mengumpulkan data tweet berbahasa Indonesia terkait Pilpres Indonesia 2024 dari Twitter.
2.   **Pra-pemrosesan Data (Preprocessing)**: Membersihkan dan mempersiapkan teks agar siap diolah. Tahap ini mencakup:
    *  *Case Folding*: Mengubah semua huruf menjadi huruf kecil.
    *  *Tokenisasi*: Memecah teks menjadi unit-unit kecil (token).
    *  *Stopword Removal*: Menghapus kata-kata umum yang tidak signifikan seperti "dan", "di", atau "yang".
    *  *Lemmatizing dan Stemming*: Mengubah kata-kata menjadi bentuk dasarnya untuk mengurangi variasi kata.
3.  **Pelabelan (Labeling) dan Undersampling**:
    *  Memberikan label sentimen (positif, negatif, netral) pada data yang semula tidak berlabel (unlabeled).
    *  Menerapkan teknik *undersampling* untuk menyeimbangkan jumlah data di setiap kelas, terutama dengan mengurangi data dari kelas mayoritas (netral).
4.   **Pembagian Data (Splitting Data)**: Membagi dataset yang sudah seimbang menjadi data latih (training data) dan data uji (testing data) dengan proporsi 80:20.
5.   **Pemodelan (Modelling)**: Menerapkan algoritma Multinomial Naive Bayes (MultinomialNB) untuk melatih model klasifikasi sentimen.
6.   **Evaluasi Model (Evaluation)**: Mengukur performa model menggunakan metrik akurasi, presisi, recall, F1-score, dan confusion matrix.

## Hasil

*  **Akurasi Model**: Model Naive Bayes yang dikembangkan mencapai akurasi sebesar 0.90 (90%).
* **Metrik Evaluasi**:
    *  Presisi: 0.91.
    *  Recall: 0.90.
    *  F1-Score: 0.90.
*  **K-Fold Cross Validation**: Hasil validasi menunjukkan akurasi rata-rata sebesar 0.93, mengindikasikan stabilitas dan generalisasi model yang baik.
*  **Perbandingan dengan Baseline**: Model ini menunjukkan peningkatan performa yang signifikan dibandingkan dengan model baseline, dengan akurasi 0.90 versus 0.50.

## Kontributor

*  **Akram Kemal Dewantara** (20.83.0569) - Universitas Amikom Yogyakarta
