# Rancangan Tugas IDS dengan Machine Learning

## Tujuan dan hasil akhir

Implementasikan ulang alur eksperimen klasifikasi trafik pada notebook Kaggle dalam satu notebook Jupyter. Simpan notebook, konfigurasi dependensi, README, sumber laporan, dan PDF di repositori [Tugas IDS Machine Learning](https://github.com/rendiwidyanggita/Tugas-IDS-Machine-Learning). Gunakan folder `W14` sebagai root Git.

## Dataset

Simpan `Train_data.csv` dengan 125.973 baris dan `test_data.csv` dengan 10.000 baris di `data/` pada root `W14`. Target `xAttack` memuat lima kelas, yaitu `normal`, `dos`, `probe`, `r2l`, dan `u2r`. Keluarkan kolom indeks tambahan `Unnamed: 0` dari data uji sebelum memeriksa skema. README menjelaskan cara mengambil dataset yang sama dengan referensi. CSV disimpan lokal karena keterangan lisensi di Kaggle belum menjelaskan izin redistribusi. [Dataset Kaggle versi 1](https://www.kaggle.com/datasets/what0919/intrusion-detection/versions/1)

## Alur eksperimen

1. Muat kedua CSV. Periksa dimensi, kesesuaian kolom fitur, kelengkapan nilai, dan distribusi kelas. Tampilkan pesan yang menyebut file atau kolom jika pemeriksaan gagal.
2. Pisahkan `xAttack` dari fitur. Pelajari kategori untuk one-hot encoding dan pemetaan label dari data latih, lalu gunakan pemetaan yang sama pada data uji. Periksa bahwa hasil transformasi kedua set memiliki jumlah dan urutan fitur yang sama.
3. Latih AdaBoost, Random Forest, Extra Trees, dan Gradient Boosting. Bandingkan fitur awal, pengurangan fitur berdasarkan variasi, dan pengurangan fitur berdasarkan kepentingan serta korelasi. Jalankan MLP pada varian akhir mengikuti referensi. Catat parameter, seed, dan penyesuaian terhadap pustaka yang dipakai. Jelaskan di metode bahwa pembanding Linear Regression dalam notebook sumber menghasilkan skor regresi R². Tabel akurasi memuat model klasifikasi. [Notebook Kaggle](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection)
4. Hitung akurasi dan macro F1 pada data uji berlabel. Cantumkan waktu pelatihan dalam detik dan confusion matrix untuk model dengan akurasi tertinggi. Bahas performa pada kelas langka serta sebutkan bahwa pemeringkatan model berlaku untuk data uji ini.
5. Jalankan ulang notebook dari kernel baru. Periksa kelengkapan hasil setiap varian, kesesuaian panjang prediksi dengan data uji, serta kecocokan tabel dan angka di PDF dengan hasil notebook.

## Laporan

Susun sampul, pendahuluan, dataset dan eksplorasi, metode, hasil dan pembahasan, kesimpulan, serta referensi. Ambil nama, NIM, kelas, program studi, dan kampus dari sampul `smart-contract.pdf` di folder induk `Simkacer`. Gunakan topik notebook untuk mengurutkan pembahasan metode. Cantumkan sumber Kaggle dan tautan GitHub. Simpan sumber dan PDF dalam `docs/`.

## Tahapan perubahan

| Tahap | Pesan commit |
| --- | --- |
| Catat rancangan eksperimen | `docs(plan): dokumentasikan rancangan eksperimen IDS` |
| Siapkan lingkungan proyek | `chore(setup): siapkan lingkungan notebook` |
| Muat dan periksa dataset | `feat(data): muat dan periksa dataset IDS` |
| Transformasi fitur dan label | `feat(preprocessing): kodekan fitur dan label` |
| Latih model awal | `feat(model): latih model klasifikasi awal` |
| Uji varian fitur | `feat(features): bandingkan varian seleksi fitur` |
| Ringkas evaluasi | `feat(evaluation): sajikan hasil evaluasi model` |
| Dokumentasikan cara menjalankan | `docs(readme): tulis panduan menjalankan proyek` |
| Masukkan sumber laporan dan PDF | `docs(report): tambahkan laporan eksperimen IDS` |

Kerjakan dan cek satu tahap pada satu waktu. Setelah tahap itu lulus pemeriksaan, buat satu commit untuk tanggung jawab logisnya dan push ke `origin/main` sesuai instruksi pengguna. Jalankan pemeriksaan akhir untuk memastikan semua hasil sudah terunggah.
