# Rencana Implementasi Tugas IDS dengan Machine Learning

**Tujuan**

Jalankan eksperimen klasifikasi lima kelas pada dataset Kaggle dari lingkungan lokal, lalu dokumentasikan hasil yang dapat direproduksi di GitHub dan PDF.

**Arsitektur**

Satu notebook di root `W14` memuat data, menyiapkan fitur, melatih model, dan menghitung metrik. Sumber laporan dan PDF berada di `docs/` bersama gambar hasil yang diperlukan sumber laporan.

**Perangkat**

Python 3.14, Jupyter, pandas, scikit-learn, matplotlib, seaborn, Pandoc, dan LaTeX.

**Rancangan**

[Rancangan eksperimen](../specs/2026-12-18-ids-machine-learning-design.md)

Gunakan data latih sebagai sumber pemetaan kategori dan aturan pemilihan fitur. Pakai data uji dari arsip Kaggle untuk evaluasi. Kerjakan satu perubahan logis per tahap. Setiap commit menggunakan deskripsi bahasa Indonesia dan memerlukan instruksi eksplisit. Push ke `origin/main` dilakukan setelah seluruh pemeriksaan lulus dan ada instruksi eksplisit untuk push.

## Tahap pengerjaan

### 1. Lingkungan lokal

- [ ] Buat `.gitignore` untuk `.venv/`, CSV pada `data/`, dan checkpoint notebook. Simpan versi dependensi langsung yang telah diuji di `requirements.txt`.
- [ ] Buat `.venv` dari Python 3.14 dan pasang dependensi. Jalankan pemeriksaan dependensi dan uji satu notebook sementara yang mengimpor pustaka dan membaca kedua CSV.
- Pesan commit `chore(setup): siapkan lingkungan notebook`.

### 2. Pemuatan dan eksplorasi

- [ ] Buat `ids_machine_learning.ipynb` di root. Baca CSV dari `data/`, keluarkan `Unnamed: 0` pada data uji, lalu periksa jumlah baris, kesesuaian kolom, keberadaan `xAttack`, dan nilai kosong.
- [ ] Tampilkan tipe fitur dan frekuensi masing-masing kelas. Jalankan notebook dan periksa data latih berukuran 125.973 × 42 serta data uji berukuran 10.000 × 42 setelah indeks dikeluarkan.
- Pesan commit `feat(data): muat dan periksa dataset IDS`.

### 3. Transformasi

- [ ] Pisahkan `xAttack` sebagai label. Terapkan one-hot encoding pada `protocol_type`, `service`, dan `flag`, dengan kategori diambil dari data latih. Tetapkan satu pemetaan label ke lima kelas untuk kedua set.
- [ ] Jalankan notebook. Periksa nama dan urutan fitur latih dan uji, lima label hasil transformasi, dan kesesuaian jumlah baris sebelum serta sesudah transformasi.
- Pesan commit `feat(preprocessing): kodekan fitur dan label`.

### 4. Model awal

- [ ] Latih AdaBoost, Random Forest, Extra Trees, dan Gradient Boosting dengan seed tetap. Catat parameter, waktu pelatihan, dan prediksi tiap model pada data uji. Catat perubahan parameter dari referensi yang diperlukan oleh versi pustaka.
- [ ] Jalankan notebook. Periksa setiap model menghasilkan 10.000 prediksi dari kelas yang valid dan mencatat waktu pelatihan.
- Pesan commit `feat(model): latih model klasifikasi awal`.

### 5. Seleksi fitur

- [ ] Bandingkan varian awal dengan varian pengurangan fitur berdasarkan variasi dan varian kepentingan fitur serta korelasi. Tentukan seleksi dari data latih dan catat fitur terpilih. Jalankan MLP pada varian akhir.
- [ ] Jalankan notebook. Periksa setiap varian memakai fitur yang sama pada data latih dan data uji serta menghasilkan satu hasil per model yang direncanakan.
- Pesan commit `feat(features): bandingkan varian seleksi fitur`.

### 6. Evaluasi

- [ ] Tambahkan tabel akurasi, macro F1, dan waktu pelatihan, serta confusion matrix model dengan akurasi tertinggi. Simpan gambar yang digunakan laporan di `docs/figures/`.
- [ ] Jalankan notebook dari kernel baru. Periksa rentang skor 0–1 dan total 10.000 prediksi di confusion matrix.
- Pesan commit `feat(evaluation): sajikan hasil evaluasi model`.

### 7. Panduan dan laporan

- [ ] Tulis `README.md` dengan versi Python, cara mengunduh kedua CSV, langkah pemasangan, langkah menjalankan notebook, dan tautan laporan. Uji urutan perintahnya dari root proyek.
- Pesan commit `docs(readme): tulis panduan menjalankan proyek`.
- [ ] Susun `docs/laporan-ids.md` dan render menjadi `docs/laporan-ids.pdf`. Gunakan data dari notebook yang telah dijalankan dan identitas sampul dari PDF Smart Contract yang diberikan pengguna. Cocokkan angka, judul gambar, tautan, dan tampilan halaman PDF.
- Pesan commit `docs(report): tambahkan laporan eksperimen IDS`.

Untuk menjalankan notebook tanpa antarmuka grafis dari root proyek, simpan hasil eksekusi di direktori sementara.

```bash
.venv/bin/jupyter-nbconvert --to notebook --execute \
  --ExecutePreprocessor.timeout=1800 --output-dir=/tmp \
  ids_machine_learning.ipynb
```
