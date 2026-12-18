# IDS dengan Machine Learning

Eksperimen klasifikasi lima kelas trafik dari pasangan CSV Kaggle. Notebook membandingkan AdaBoost, Random Forest, Extra Trees, Gradient Boosting, dan MLP pada varian fitur yang berbeda. [Notebook referensi Kaggle](https://www.kaggle.com/code/anirudh257/understanding-intrusion-detection)

Pada 10.000 data uji, Extra Trees dengan fitur awal mencapai akurasi tertinggi (77,46%). Gradient Boosting dengan fitur awal mencapai macro F1 tertinggi (0,5497).

## Menjalankan secara lokal

Jalankan perintah dari root repositori. Konfigurasi diuji dengan Python 3.14.4 dan uv. [Panduan instalasi uv](https://docs.astral.sh/uv/getting-started/installation/)

```bash
uv venv --python 3.14 .venv
uv pip install --python .venv/bin/python -r requirements.txt
```

Unduh dataset versi 1 dan tempatkan `Train_data.csv` serta `test_data.csv` di `data/`. Kedua CSV disimpan lokal dan dikecualikan dari Git. [Dataset Kaggle](https://www.kaggle.com/datasets/what0919/intrusion-detection/versions/1)

Pada Linux atau WSL, arsip juga dapat diambil dengan perintah berikut.

```bash
mkdir -p data
archive="$(mktemp)"
curl --fail --location   'https://www.kaggle.com/api/v1/datasets/download/what0919/intrusion-detection?datasetVersionNumber=1'   --output "$archive" && unzip -n "$archive" -d data
rm "$archive"
```

Buka [ids_machine_learning.ipynb](ids_machine_learning.ipynb) dengan kernel Python dari `.venv` dan jalankan semua sel. Perintah berikut menjalankan notebook tanpa antarmuka grafis dan menulis salinan hasil ke direktori sementara.

```bash
OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1   .venv/bin/jupyter-nbconvert --to notebook --execute   --ExecutePreprocessor.timeout=1800   --output-dir="$(mktemp -d)" ids_machine_learning.ipynb
```

Pelatihan dapat memakan beberapa menit. Notebook menghasilkan tabel metrik dan dua grafik di `docs/figures/`.

## Laporan

- [Laporan PDF](docs/laporan-ids.pdf)
- [Sumber LaTeX](docs/laporan-ids.tex)
- [Data referensi](docs/laporan-ids.bib)

Untuk merender ulang PDF, gunakan Latexmk, XeLaTeX, Biber, dan paket `biblatex-ieee`. Pastikan Times New Roman tersedia di lingkungan yang menjalankan XeLaTeX. Jalankan perintah berikut dari root proyek.

```bash
build_dir="$(mktemp -d)"
(cd docs && latexmk -xelatex -outdir="$build_dir" laporan-ids.tex) &&
  cp "$build_dir/laporan-ids.pdf" docs/laporan-ids.pdf
```
