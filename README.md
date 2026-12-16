# Prediksi Hujan Signifikan Esok Hari dengan ANN (Time Series)

Memprediksi apakah curah hujan besok mencapai minimal 5 mm, berdasarkan data harian satu stasiun BMKG.

## Dataset
[Climate Data Daily IDN](https://www.kaggle.com/datasets/greegtitan/indonesia-climate) (Kaggle). File CSV tidak disertakan di repositori ini. Unduh `climate_data.csv` dan `station_detail.csv`, lalu taruh di folder `data/`.

## Isi
Preprocessing, training ANN, classification report, confusion matrix, ROC-AUC, cross validation K=10, dan prediksi data baru.

## Cara menjalankan
1. Gunakan Python 3.11 atau 3.12.
2. `pip install -r requirements.txt`
3. Buka `prediksi_hujan_ann.ipynb` di VS Code, lalu klik **Run All**.

## Video penjelasan
(tempel tautan YouTube di sini)