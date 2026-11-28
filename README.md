# VKTR-Price-Prediction-LSTM

# Prediksi Harga Saham VKTR Menggunakan LSTM

## 1. Introduction (Pendahuluan)

Perkembangan teknologi Deep Learning memungkinkan komputer untuk mempelajari pola dari data historis dan menggunakannya untuk membuat prediksi. Salah satu metode Deep Learning yang dapat digunakan untuk menganalisis data berurutan (*sequential data*) adalah Recurrent Neural Network (RNN), khususnya Long Short-Term Memory (LSTM).

Dalam proyek ini, LSTM diterapkan untuk memprediksi harga saham PT VKTR Teknologi Mobilitas Tbk (VKTR) berdasarkan data historis harga saham. Model akan mempelajari pola pergerakan harga penutupan (*Closing Price*) pada periode sebelumnya untuk memperkirakan harga penutupan pada hari perdagangan berikutnya.

Tujuan dari proyek ini adalah:
- Mengimplementasikan model LSTM untuk kasus prediksi harga saham.
- Mempelajari pola pergerakan harga saham berdasarkan data historis.
- Mengukur performa model dalam melakukan prediksi menggunakan beberapa metrik evaluasi.

## 2. Case Description (Deskripsi Kasus)

Harga saham merupakan salah satu jenis data *time series* yang mengalami perubahan dari waktu ke waktu. Pergerakan harga saham dapat dipengaruhi oleh berbagai faktor, sehingga memprediksi harga saham pada periode berikutnya menjadi suatu tantangan.

Pada proyek ini, permasalahan yang diangkat adalah bagaimana memprediksi harga penutupan saham VKTR menggunakan data historis dengan menerapkan algoritma LSTM.

Model LSTM digunakan karena memiliki kemampuan untuk mempelajari hubungan dalam data berurutan serta mengingat informasi dari periode sebelumnya.

**Pendekatan yang digunakan:**
- **Input:** Data historis harga penutupan saham VKTR.
- **Metode:** Long Short-Term Memory (LSTM).
- **Output:** Prediksi harga penutupan saham VKTR pada hari perdagangan berikutnya.
- **Jenis permasalahan:** Univariate Time Series Forecasting.

Dengan pendekatan ini, model diharapkan dapat mengenali pola historis harga saham dan menghasilkan prediksi berdasarkan pola yang telah dipelajari.

## 3. Data Description (Deskripsi Data)

Dataset yang digunakan merupakan data historis saham PT VKTR Teknologi Mobilitas Tbk dengan kode saham **VKTR.JK** yang diperoleh melalui Yahoo Finance menggunakan library Python `yfinance`.

Dataset berisi data harga saham berdasarkan periode perdagangan harian.

**Sumber dataset:**
- Platform: Yahoo Finance
- Stock Ticker: VKTR.JK
- Data Type: Historical Stock Price
- Frequency: Daily

**Atribut yang digunakan:**

| Atribut | Deskripsi |
|---|---|
| Date | Tanggal perdagangan saham |
| Close | Harga penutupan saham |

Dalam proyek ini, atribut Close digunakan sebagai fitur utama (*input feature*) sekaligus dasar untuk menentukan nilai target prediksi.

**Tahapan pengolahan data:**

1. Mengambil data historis saham VKTR dari Yahoo Finance.
2. Memilih kolom harga penutupan (*Close*).
3. Melakukan normalisasi data menggunakan MinMaxScaler agar rentang nilai lebih sesuai untuk proses pelatihan model.
4. Membentuk data sekuens berdasarkan sejumlah hari sebelumnya sebagai input model LSTM.
