# Optimasi Hyperparameter YOLO26 untuk Deteksi Tingkat Kematangan Buah Kelapa Sawit

Proyek ini berfokus pada optimasi hyperparameter model YOLO26 untuk meningkatkan performa deteksi tingkat kematangan buah kelapa sawit. Eksperimen dilakukan dengan membandingkan beberapa varian model YOLO26 serta tiga metode optimasi hyperparameter, yaitu Grid Search, Random Search, dan Bayesian Optimization.

## Gambaran Umum Proyek

Tahapan utama dalam proyek ini meliputi:

- Persiapan dan pemeriksaan dataset.
- Visualisasi distribusi data dan anotasi bounding box.
- Perbandingan performa varian YOLO26.
- Pemilihan model dasar (*base model*) terbaik.
- Optimasi hyperparameter menggunakan Grid Search.
- Optimasi hyperparameter menggunakan Random Search.
- Optimasi hyperparameter menggunakan Bayesian Optimization dengan Optuna.
- Perbandingan hasil optimasi berdasarkan metrik evaluasi dan visualisasi performa model.

## Teknologi yang Digunakan

- Python
- Ultralytics YOLO26
- PyTorch
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Albumentations
- Roboflow
- Optuna
- Scikit-learn
- Google Colab
- Google Drive

## Struktur Repository

```text
yolo26-hyperparameter-optimization/
│
├── notebooks/
│   └── YOLO26_Hyperparameter_Optimization.ipynb
│
├── results/
│   ├── model_comparison/
│   ├── grid_search/
│   ├── random_search/
│   ├── bayesian_optimization/
│   └── final_comparison/
│
├── .gitignore
├── requirements.txt
└── README.md
```

## Dataset

Dataset diperoleh dari Roboflow dan diunduh secara langsung ketika notebook dijalankan.

Informasi dataset:

- Workspace: `tommy-andrian`
- Project: `skripsi-qyzfk`
- Versi: `5`
- Format ekspor: YOLO26

Dataset digunakan untuk proses pelatihan, validasi, dan pengujian model.

**Catatan:** Akses dataset mungkin memerlukan izin dari pemilik dataset. API Key Roboflow harus menggunakan kredensial pribadi dan tidak boleh disimpan secara langsung di repository.

## Pemilihan Base Model YOLO26

Tahap awal eksperimen membandingkan empat varian model YOLO26 untuk menentukan model dasar yang akan digunakan dalam proses optimasi hyperparameter.

Varian model yang dibandingkan:

- YOLO26n (Nano)
- YOLO26s (Small)
- YOLO26m (Medium)
- YOLO26l (Large)

Konfigurasi pelatihan awal:

| Parameter | Nilai |
|---|---|
| Epochs | 50 |
| Image Size | 640 |
| Batch Size | 16 |
| Learning Rate | 0.001 |
| Optimizer | muSGD |
| Weight Decay | 0.005 |

Berdasarkan kesimpulan dalam notebook, YOLO26m dipilih sebagai *base model* untuk tahap optimasi hyperparameter.

## Metode Optimasi Hyperparameter

Tiga metode optimasi digunakan untuk mencari kombinasi hyperparameter terbaik berdasarkan performa model.

### 1. Grid Search

Grid Search menguji seluruh kombinasi hyperparameter yang telah ditentukan.

Ruang pencarian:

| Hyperparameter | Nilai |
|---|---|
| Learning Rate | 0.0001, 0.001, 0.01 |
| Batch Size | 4, 8, 16 |
| Optimizer | AdamW, muSGD |
| Weight Decay | 0.0005, 0.005 |
| Epochs | 50 |

Total kombinasi yang diuji adalah 36 konfigurasi.

### 2. Random Search

Random Search mengambil kombinasi hyperparameter secara acak dari ruang pencarian yang telah ditentukan.

Konfigurasi eksperimen:

| Hyperparameter | Nilai |
|---|---|
| Learning Rate | 0.0001–0.01 (skala logaritmik) |
| Batch Size | 4, 8, 16 |
| Optimizer | AdamW, muSGD |
| Weight Decay | 0.0005, 0.005 |
| Jumlah Trial | 15 |
| Epochs | 100 |
| Image Size | 640 |
| Random State | 42 |

### 3. Bayesian Optimization

Bayesian Optimization menggunakan Optuna untuk mencari kombinasi hyperparameter berdasarkan hasil evaluasi trial sebelumnya.

Konfigurasi eksperimen:

| Hyperparameter | Nilai |
|---|---|
| Learning Rate | 0.0001–0.01 (skala logaritmik) |
| Batch Size | 4, 8, 16 |
| Optimizer | AdamW, muSGD |
| Weight Decay | 0.0005, 0.005 |
| Jumlah Trial | 15 |
| Epochs | 50 |
| Image Size | 640 |
| Objective | Memaksimalkan mAP@50-95 |

Model terbaik dipilih berdasarkan nilai mAP@50-95 tertinggi.

## Metrik Evaluasi

Performa model dievaluasi menggunakan beberapa metrik object detection:

| Metrik | Keterangan |
|---|---|
| Precision | Mengukur ketepatan prediksi positif model. |
| Recall | Mengukur kemampuan model menemukan objek yang sebenarnya. |
| mAP@50 | Mean Average Precision pada IoU 0.50. |
| mAP@50-95 | Mean Average Precision pada rentang IoU 0.50 hingga 0.95. |

Selain metrik tersebut, notebook juga melakukan visualisasi confusion matrix, kurva pelatihan, dan hasil deteksi untuk membandingkan performa setiap metode optimasi.

## Perbandingan Metode Optimasi

Tahap akhir membandingkan hasil terbaik dari ketiga metode:

- Grid Search
- Random Search
- Bayesian Optimization

Perbandingan dilakukan berdasarkan:

- Precision dan Recall.
- mAP@50 dan mAP@50-95.
- Waktu pelatihan.
- Confusion matrix.
- Kurva pelatihan.
- Hasil deteksi objek.

## Cara Menjalankan Proyek

1. Buka notebook `YOLO26_Hyperparameter_Optimization.ipynb` menggunakan Google Colab.
2. Hubungkan Google Drive apabila diperlukan untuk mengakses dan menyimpan hasil eksperimen.
3. Pilih runtime dengan GPU yang tersedia.
4. Jalankan instalasi library dan konfigurasi lingkungan.
5. Masukkan API Key Roboflow milik sendiri ketika diminta.
6. Jalankan sel notebook secara berurutan.
7. Pastikan dataset dan lokasi penyimpanan model sudah sesuai.
8. Jalankan seluruh tahapan eksperimen dan evaluasi.

**Catatan:** Proses training dan optimasi membutuhkan sumber daya komputasi yang cukup besar. Penggunaan GPU sangat disarankan.

## Hasil dan Evaluasi

Hasil eksperimen dapat disimpan di direktori `results/`, meliputi:

- Hasil perbandingan varian YOLO26.
- Rekapitulasi hasil Grid Search.
- Rekapitulasi hasil Random Search.
- Rekapitulasi hasil Bayesian Optimization.
- Confusion matrix.
- Grafik pelatihan.
- Visualisasi hasil deteksi.
- Perbandingan performa metode optimasi.

Metrik hasil eksperimen akan ditambahkan setelah hasil yang sesuai diverifikasi dan dipilih untuk dipublikasikan.

Hindari mengunggah seluruh dataset, file bobot model berukuran besar, database eksperimen, atau kredensial pribadi tanpa alasan yang jelas.

## Penulis

**Tommy Andrian**
