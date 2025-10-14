---
title: "Notes PMA"
date: 2025-10-08T19:05:37+07:00
draft: false
---

## Introduction to Machine Learning

---

## Data Exploration

---

## Univariate Linear Regression

---

## Logistic Regression

---

## Naive Bayes (Generative Model)

---

## Dimensionality Reduction

---

## Regularization and Overfitting

---

## Contoh Soal UTS

**1. Jelaskan dengan singkat apa perbedaan antara supervised learning dan unsupervised learning? Serta sebutkan masing-masing 2 contoh permasalahan yang bisa diselesaikan dengan supervised learning dan unsupervised learning!**

- **Supervised learning**: model dilatih dengan _input_ dan _label_ (target). Tujuan: mempelajari pemetaan dari fitur ke label.
    
    - Contoh masalah: (a) _Klasifikasi spam_ (spam vs bukan spam). (b) _Regresi harga rumah_ (prediksi harga berdasarkan fitur rumah).
        
- **Unsupervised learning**: model hanya dapat _input_ tanpa label; tujuannya menemukan struktur/ pola di data.
    
    - Contoh masalah: (a) _Customer segmentation_ (clustering untuk marketing). (b) _Deteksi anomali_ (mendeteksi transaksi penipuan tanpa label).
        

---

**2. Dalam supervised learning. salah satu hal yang hams dilakukan adalah untuk menyediakan data training dalam jumlah yang besar. Jelaskan secara singkat challenge apa saja yang dihadapi dalam pengembangan data training?**

- **Biaya pelabelan**: anotasi manual mahal dan memakan waktu (butuh ahli untuk label khusus).
    
- **Kualitas label / inkonsistensi**: label noisy atau annotator disagreement menurunkan performa.
    
- **Class imbalance**: kelas minoritas sedikit → model bias ke mayoritas.
    
- **Representativeness / sampling bias**: data tidak mewakili populasi nyata → poor generalization.
    
- **Privasi & legal**: pembatasan penggunaan data sensitif (GDPR, dsb.).
    
- **Data cleaning & preprocessing**: menghapus outlier, menangani missing values, normalisasi memakan usaha.
    
- **Concept drift**: distribusi target berubah seiring waktu (butuh pembaruan dataset).
    
- **Skalabilitas & penyimpanan**: menyimpan/ memproses dataset besar butuh infrastruktur.
    
- **Labeling edge-cases & definisi yang kabur**: aturan label tidak jelas → hasil inkonsisten.
    

---

**3. Logistic Regression dan Naive Bayes**

- **a. Jelaskan mengapa Sigmoid/Fungsi Logistik digunakan pada Logistic Regression!**
    
    - Sigmoid $(\sigma(z)=\frac{1}{1+e^{-z}})$ memetakan nilai real $(z\in(-\infty,\infty))$ ke rentang $((0,1))$, sehingga keluaran bisa diartikan sebagai _probabilitas_ kelas positif.
        
    - Fungsi ini bersifat kontinu dan terdiferensiasi → cocok untuk optimisasi (gradient descent).
        
    - Hubungan linear pada log-odds: $(\log\frac{p}{1-p}=w^\top x + b)$, sehingga model mempelajari _linear decision boundary_ pada fitur.
        
- **b. Jelaskan bagaimana multiclass classification bisa dilakukan dengan menggunakan metode one vs all pada logistic regression!**
    
    - Untuk $(K)$ kelas, latih $(K)$ classifier biner; classifier ke-$(k)$ dilatih untuk membedakan _kelas k_ vs _semua kelas lain_.
        
    - Saat prediksi, untuk input (x) hitung probabilitas dari setiap classifier $(p_k=\sigma(w_k^\top x + b_k))$. Pilih kelas dengan probabilitas tertinggi: $(\hat{y}=\arg\max_k p_k)$.
        
    - Catatan: OvA sederhana dan sering efektif; alternatif lain adalah _softmax / multinomial logistic regression_ yang memodelkan semua kelas sekaligus.
        
- **c. jelaskan apa yang dimaksud dengan independence assumption pada Naive Bayes?**
    
    - Asumsi: fitur-fitur bersifat **conditional independent** satu sama lain diberikan kelas (y). Secara matematis:  
        $$(P(x_1,\dots,x_n \mid y) = \prod_{i=1}^n P(x_i \mid y))$$
    - Keuntungan: menyederhanakan perhitungan likelihood sehingga training dan inferensi cepat.
        
    - Keterbatasan: asumsi sering tidak benar di praktik (fitur berkorelasi), namun model tetap sering bekerja cukup baik.
        

---

**4. Jelaskan, mengapa pada kasus klasifikasi, akurasi tidak selalu tepat digunakan?**

- **Class imbalance**: mis. jika kelas positif 1% saja, model yang selalu prediksi negatif dapat punya akurasi 99% tapi berguna nol.
    
- **Biaya kesalahan berbeda**: false positive & false negative memiliki konsekuensi yang berbeda (mis. diagnosis medis). Akurasi tidak membedakannya.
    
- **Tidak menunjukkan trade-off precision/recall**: akurasi tidak memberi informasi tentang presisi atau sensitivitas.
    
- **Kalibrasi probabilitas**: akurasi hanya melihat keputusan akhir, bukan seberapa baik probabilitas yang diprediksi.
    
- **Alternatif yang lebih informatif**: precision, recall, F1, AUC-ROC, confusion matrix, atau metrik berbobot menurut biaya.
    

---

**5. Salah satu cara melakukan eksperimen adalah dengan cross-validation. Jelaskan bagaimana prosedur cross-validation dilakukan dan kapan cross-validation tepat digunakan?**

- **Prosedur k-fold cross-validation (umum)**:
    
    1. Acak & bagi dataset menjadi $(k)$ subset (fold) yang kurang-lebih sama ukuran. Untuk klasifikasi biasanya gunakan _stratified_ agar proporsi kelas terjaga.
        
    2. Untuk setiap $(i=1..k)$: jadikan fold $(i)$ sebagai _validation set_, gabungkan sisanya sebagai _training set_. Latih model pada training set lalu evaluasi pada validation set.
        
    3. Ambil rata-rata metrik performa dari $(k)$ putaran → estimasi generalisasi yang lebih stabil.
        
- **Varian**: leave-one-out (LOO), repeated k-fold, stratified k-fold.
    
- **Kapan tepat digunakan**:
    
    - **Data terbatas**: ingin memaksimalkan pemakaian data untuk training dan validasi.
        
    - **Model selection / hyperparameter tuning**: memberikan estimasi performa yang lebih andal daripada satu split.
        
    - **Membutuhkan estimasi variance** performa model (dari fold ke fold).
        
- **Kapan tidak cocok / perlu hati-hati**:
    
    - **Time-series / data berurutan**: harus pakai time-series split (jangan acak).
        
    - **Dataset sangat besar**: satu train/validation split sering cukup dan lebih cepat.
        
    - **Hyperparameter tuning tanpa nested CV**: jika melakukan hyperparameter search, gunakan _nested CV_ untuk menghindari bias optimistik dari pengujian pada data yang sudah dipakai untuk memilih hyperparameter.
        

---