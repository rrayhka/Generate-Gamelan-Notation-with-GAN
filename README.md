# Gamelan-GAN

Eksperimen machine learning untuk memodelkan dan menghasilkan bagian musik gamelan. Repository ini berisi notebook untuk pendekatan generatif dan prediktif menggunakan data musikal, termasuk informasi nada, irama, laras, dan pathet.

## Isi repository

- `ganGamelan_1.ipynb` — eksperimen Conditional GAN untuk menghasilkan keluaran musik gamelan.
- `RNN.ipynb`, `LSTM.ipynb`, `biLSTM_Terpisah.ipynb` — eksperimen model recurrent untuk prediksi pola atau bagian instrumen.
- `CNN_Terpisah.ipynb`, `CNNLSTM_Terpisah.ipynb`, `CNNLSTM_Terpisah_new.ipynb` — eksperimen CNN dan kombinasi CNN-LSTM.
- `SeleksiFitur.ipynb` — eksplorasi dan seleksi fitur data.
- `DataGamelan-1.xlsx`, `ganLengkap.xlsx` — berkas dataset yang digunakan notebook.

## Teknologi

- Python
- Jupyter Notebook / Google Colab
- TensorFlow dan Keras
- NumPy, pandas, scikit-learn, Matplotlib, seaborn

## Menjalankan notebook

1. Buka notebook yang ingin dijalankan dengan Jupyter Notebook atau Google Colab.
2. Pastikan dataset tersedia di lokasi yang dapat diakses notebook.
3. Sesuaikan variabel lokasi berkas (`filePath` atau nama berkas CSV) dengan lokasi dataset.
4. Jalankan sel notebook secara berurutan.

Notebook membaca data Excel dengan pandas. Beberapa notebook juga menggunakan Google Colab atau mengharapkan berkas CSV yang tidak tercantum di repository.

## Catatan

Repository ini berisi beberapa eksperimen model dan pengolahan data dalam bentuk notebook. Hasil dan konfigurasi dapat berbeda antar-notebook; periksa isi notebook terkait untuk detail pemrosesan, pelatihan, dan evaluasi.
