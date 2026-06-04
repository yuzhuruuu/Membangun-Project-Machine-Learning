# Membangun Project Machine Learning (BMLP)

Repositori ini berisi proyek *submission* akhir untuk program BMLP. Proyek ini mencakup implementasi dua teknik utama dalam Machine Learning, yaitu **Klasifikasi (Classification)** dan **Klasterisasi (Clustering)**, menggunakan bahasa pemrograman Python.

## Struktur Repositori

Di dalam repositori ini, terdapat beberapa file utama yang mencakup *notebook* analisis, dataset, dan model yang telah dilatih (*saved models*):

### Notebooks
* `[Klasifikasi]_Submission_Akhir_BMLP_Annisa_Yusri_Nur_Rochmah.ipynb` : Notebook yang berisi alur kerja (*pipeline*) lengkap untuk proyek klasifikasi, mulai dari pra-pemrosesan data, eksplorasi model, hingga evaluasi dan *hyperparameter tuning*.
* `[Clustering]_Submission_Akhir_BMLP_Annisa_Yusri_Nur_Rochmah.ipynb` : Notebook yang berisi alur kerja untuk proyek klasterisasi data menggunakan algoritma *unsupervised learning* (termasuk reduksi dimensi dengan PCA).

### Datasets
* `data_clustering.csv` : Dataset utama yang digunakan untuk proses *clustering*.
* `data_clustering_inverse.csv` : Dataset hasil transformasi/inverse dari proses *clustering*.

### Models
* `decision_tree_model.h5` : Model klasifikasi menggunakan algoritma Decision Tree.
* `explore_RandomForest_classification.h5` : Model klasifikasi hasil eksplorasi menggunakan algoritma Random Forest.
* `tuning_classification.h5` : Model klasifikasi terbaik setelah melalui proses *hyperparameter tuning*.
* `model_clustering.h5` : Model utama yang dihasilkan dari proses *clustering*.
* `PCA_model_clustering.h5` : Model Principal Component Analysis (PCA) yang digunakan untuk mereduksi dimensi data pada proses *clustering*.

## Teknologi & Library yang Digunakan
* **Bahasa Pemrograman:** Python 3.x
* **Library Machine Learning:** Scikit-Learn
* **Manipulasi & Analisis Data:** Pandas, NumPy
* **Visualisasi Data:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook / Google Colab

## Cara Menjalankan Proyek
1.  **Clone repositori ini** ke lokal mesin Anda:
    ```bash
    git clone [https://github.com/yuzhuruuu/membangun-project-machine-learning.git](https://github.com/yuzhuruuu/membangun-project-machine-learning.git)
    cd membangun-project-machine-learning
    ```
2.  Buka *notebook* menggunakan **Jupyter Notebook** lokal atau unggah (*upload*) ke **Google Colab**.
3.  Pastikan semua *library* yang dibutuhkan sudah terinstal. Anda bisa menginstalnya menggunakan `pip`:
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn
    ```
4.  Jalankan *cell* di dalam *notebook* secara berurutan untuk mereproduksi proses analisis data, pelatihan model, dan hasil evaluasinya. Jika ingin langsung menggunakan model yang sudah ada, Anda dapat me-load file `.h5` yang tersedia di repositori.

## 👤 Author
**Annisa Yusri Nur Rochmah** Mahasiswa Sistem Informasi
