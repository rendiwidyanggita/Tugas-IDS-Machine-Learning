---
title-meta: "Tugas IDS dengan Machine Learning"
author-meta: "Rendi Widya Anggita"
lang: id
papersize: a4
fontsize: 11pt
mainfont: Times New Roman
geometry: margin=24mm
colorlinks: true
linkcolor: MidnightBlue
urlcolor: MidnightBlue
---

\begin{titlepage}
\thispagestyle{empty}
\centering
\vspace*{39mm}
{\large\textsc{Laporan Praktikum}\par}
\vspace{8mm}
{\color{MidnightBlue}\rule{75mm}{0.8pt}\par}
\vspace{12mm}
{\Huge\bfseries IDS dengan Machine Learning\par}
\vspace{7mm}
{\large Klasifikasi Trafik Jaringan dengan Lima Kelas\par}
\vfill
{\Large\bfseries Rendi Widya Anggita\par}
\vspace{3mm}
{\large 2311102278\quad\textbar\quad S1IF-11-01\par}
\vfill
{\large Program Studi S1 Teknik Informatika\par}
{\large Universitas Telkom Kampus Purwokerto\par}
\vspace{4mm}
{\large Desember 2026\par}
\vspace*{14mm}
\end{titlepage}

# 1. Pendahuluan

*Intrusion detection system* (IDS) membantu menemukan aktivitas jaringan atau sistem yang mengindikasikan insiden keamanan. Pada tugas ini, fungsi deteksi dipelajari sebagai klasifikasi multikelas terhadap catatan koneksi yang sudah memiliki fitur dan label. Ruang lingkup pengujian adalah evaluasi offline pada dataset yang disediakan. [1]

Eksperimen mengimplementasikan ulang alur notebook *Understanding Intrusion detection*. Pertanyaan yang diuji adalah bagaimana seleksi fitur memengaruhi akurasi, macro F1, dan waktu pelatihan, serta model mana yang memberi hasil tertinggi pada data uji. [2]

# 2. Dataset dan eksplorasi

Notebook memakai pasangan CSV dari dataset *intrusion detection* versi 1. Data latih berisi 125.973 koneksi dan data uji berisi 10.000 koneksi. Setelah kolom indeks tambahan pada data uji dibuang, kedua set memiliki skema yang sama, yaitu 41 fitur dan satu label **xAttack**. Pemeriksaan saat membaca CSV juga mengonfirmasi bahwa kedua set lengkap dan memuat kelima kelas. [3]

| Kelas | Data latih | Data uji |
|:--|--:|--:|
| dos | 45.927 | 3.332 |
| normal | 67.343 | 4.329 |
| probe | 11.656 | 1.053 |
| r2l | 995 | 1.199 |
| u2r | 52 | 87 |

Contoh fitur adalah **duration** untuk durasi koneksi, **protocol_type** dan **service** untuk kategori protokol dan layanan, serta **src_bytes** dan **dst_bytes** untuk jumlah byte. Distribusi kelas timpang, terutama karena kelas **u2r** hanya memiliki 52 contoh latih dan **r2l** memiliki 995. Akurasi total karena itu dilengkapi dengan macro F1 dan tabel hasil per kelas.

\clearpage

# 3. Metode

## 3.1 Transformasi fitur dan label

Kolom **xAttack** dipisahkan sebagai target. One-hot encoding mengubah **protocol_type**, **service**, dan **flag** menjadi kolom indikator. Encoder mempelajari kategori dari data latih dan menggunakan kolom keluaran yang sama saat mentransformasi data uji. Kategori uji yang baru menghasilkan nol pada seluruh indikator untuk fitur itu. Label dikodekan dalam satu pemetaan yang digunakan pada kedua set, dengan urutan **dos**, **normal**, **probe**, **r2l**, dan **u2r**.

Fitur **num_outbound_cmds** konstan pada data latih, sehingga dikeluarkan dari kedua set. Setelah encoding, varian awal memuat 114 fitur. Setiap keputusan transformasi dan seleksi fitur diambil dari data latih.

## 3.2 Varian fitur

| Varian | Fitur | Aturan |
|:---------------------------|------:|:--------------------------------------------------------------|
| Fitur awal | 114 | Seluruh fitur hasil transformasi yang bervariasi. |
| Variasi rendah | 105 | Keluarkan sembilan fitur numerik dengan simpangan baku terkecil. Indikator diskret yang dikecualikan di referensi dipertahankan. |
| Kepentingan dan korelasi | 21 | Gabungkan hingga 12 fitur berkepentingan positif teratas dari setiap ensemble. Dari 25 kandidat, prioritaskan rata-rata kepentingan lebih tinggi dan keluarkan fitur yang berkorelasi absolut di atas 0,90 dengan fitur yang sudah terpilih. |

## 3.3 Pelatihan dan evaluasi

AdaBoost, Random Forest, Extra Trees, dan Gradient Boosting dilatih pada ketiga varian. MLP dengan dua lapisan tersembunyi berukuran 64 dan 32 neuron ditambahkan pada varian terakhir, dengan standardisasi dan *early stopping*. Jumlah estimator ditetapkan sebanyak 100 untuk AdaBoost, 10 untuk Random Forest dan Extra Trees, serta 200 untuk Gradient Boosting. Seed 42 digunakan. Dibandingkan kode Kaggle, implementasi ini memakai parameter terkini, one-hot encoding yang konsisten antarset, dan seleksi fitur yang dihitung ulang. Percobaan Linear Regression di notebook referensi memakai R². Perbandingan di laporan ini menggunakan pengklasifikasi dan metrik klasifikasi. [2, 4]

Akurasi adalah proporsi prediksi yang benar. Macro F1 adalah rata-rata F1 per kelas dengan bobot yang sama. Waktu pelatihan mengukur pemanggilan **fit**, termasuk standardisasi internal untuk MLP. Pengukuran dilakukan pada CPU AMD Ryzen 5 5600H menggunakan Python 3.14.4 dan scikit-learn 1.10.0, dengan satu thread untuk operasi numerik. Waktu dapat berubah pada eksekusi lain. [4]

\clearpage

# 4. Hasil dan pembahasan

## 4.1 Perbandingan model

| Varian | Model | Akurasi | Macro F1 | Latih (detik) |
|:---------------------------|:----------------------|--------:|---------:|--------------:|
| Fitur awal | Extra Trees | 77,46% | 0,5269 | 1,053 |
| Fitur awal | Gradient Boosting | 75,94% | 0,5497 | 31,705 |
| Fitur awal | AdaBoost | 75,94% | 0,5276 | 134,762 |
| Fitur awal | Random Forest | 74,33% | 0,4884 | 0,815 |
| Variasi rendah | Gradient Boosting | 77,23% | 0,4992 | 31,313 |
| Variasi rendah | Extra Trees | 76,38% | 0,5095 | 1,048 |
| Variasi rendah | AdaBoost | 74,75% | 0,4872 | 122,721 |
| Variasi rendah | Random Forest | 73,21% | 0,4610 | 0,721 |
| Kepentingan dan korelasi | MLP | 75,51% | 0,5362 | 10,228 |
| Kepentingan dan korelasi | AdaBoost | 74,94% | 0,5027 | 53,650 |
| Kepentingan dan korelasi | Extra Trees | 74,91% | 0,4823 | 0,404 |
| Kepentingan dan korelasi | Random Forest | 74,73% | 0,4774 | 0,523 |
| Kepentingan dan korelasi | Gradient Boosting | 74,34% | 0,4738 | 31,335 |

![Akurasi dan macro F1 untuk 13 kombinasi model dan varian.](figures/perbandingan-model.png){width=91%}

\clearpage

## 4.2 Model dengan akurasi tertinggi

**Extra Trees** pada varian **Fitur awal** memperoleh akurasi **77,46%** dengan 7.746 prediksi benar. Macro F1 tertinggi adalah **0,5497**, dicapai **Gradient Boosting** pada varian **Fitur awal**.

![Confusion matrix Extra Trees, varian Fitur awal, pada 10.000 data uji.](figures/confusion-matrix.png){width=70%}

| Kelas | Presisi | Recall | F1 | Jumlah uji |
|:--|--:|--:|--:|--:|
| dos | 0,961 | 0,814 | 0,881 | 3.332 |
| normal | 0,681 | 0,967 | 0,800 | 4.329 |
| probe | 0,806 | 0,706 | 0,752 | 1.053 |
| r2l | 0,963 | 0,086 | 0,158 | 1.199 |
| u2r | 0,500 | 0,023 | 0,044 | 87 |

Recall kelas **r2l** adalah **8,59%**, sedangkan recall **u2r** adalah **2,30%**. Sebanyak 1.095 koneksi **r2l** dan 74 koneksi **u2r** diprediksi sebagai **normal**. Kesalahan itu penting pada IDS karena koneksi berlabel anomali dapat terlewat. Macro F1 memberi kelima kelas bobot yang sama sehingga kesalahan kelas langka ikut tercermin dalam skor ringkasan.

## 4.3 Perbandingan dengan notebook Kaggle

Bagian kesimpulan notebook Kaggle menyoroti Extra Trees (76,4%) dan Gradient Boosting (77,1%) pada varian akhirnya. Pemetaan kategori, aturan seleksi fitur, dan versi pustaka berbeda dalam implementasi ini. Angka dari Kaggle digunakan sebagai acuan pembahasan. [2]

\clearpage

# 5. Kesimpulan

Dari 13 kombinasi, **Extra Trees** dengan varian **Fitur awal** mencatat akurasi tertinggi, **77,46%**. Akurasi terbaik dengan fitur awal adalah 77,46%, sedangkan varian kepentingan dan korelasi mencapai hingga 75,51% dengan 21 fitur. Pelatihan tercepat adalah **Extra Trees** pada varian **Kepentingan dan korelasi**, yaitu **0,404 detik**.

Pengujian menggunakan satu set data uji offline. Hasil ini menunjukkan performa pada pasangan CSV tersebut. Evaluasi di jaringan dengan distribusi trafik berbeda diperlukan untuk menilai penerapannya lebih luas.

# Referensi

1. Karen Scarfone dan Peter Mell. *Guide to Intrusion Detection and Prevention Systems (IDPS)*. NIST SP 800-94, 2007. [Publikasi NIST](https://csrc.nist.gov/pubs/sp/800/94/final)
2. Anirudh Thatipelli. *Understanding Intrusion detection*. [Notebook Kaggle](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection)
3. what0919. *intrusion detection*, versi 1. [Dataset Kaggle](https://www.kaggle.com/datasets/what0919/intrusion-detection/versions/1)
4. scikit-learn. *Metrics and scoring*. [Dokumentasi evaluasi model](https://scikit-learn.org/stable/modules/model_evaluation.html)
5. Rendi Widya Anggita. *Tugas IDS dengan Machine Learning*. [Repositori GitHub](https://github.com/rendiwidyanggita/Tugas-IDS-Machine-Learning)
