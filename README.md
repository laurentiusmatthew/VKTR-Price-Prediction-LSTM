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
https://finance.yahoo.com/quote/VKTR.JK/history/?utm_source=chatgpt.com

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
5. Membagi dataset menjadi data pelatihan (*training data*) dan data pengujian (*testing data*).

## 4. Performance Analysis (Analisis Performa)

Evaluasi dilakukan untuk mengetahui kemampuan model LSTM dalam memprediksi harga penutupan saham VKTR.

Performa model diukur menggunakan tiga metrik evaluasi, yaitu:

**a. Mean Absolute Error (MAE)**

MAE mengukur rata-rata selisih absolut antara harga aktual dan harga hasil prediksi. Semakin kecil nilai MAE, semakin dekat hasil prediksi dengan nilai aktual.

**b. Root Mean Squared Error (RMSE)**

RMSE mengukur besarnya kesalahan prediksi dengan memberikan penalti lebih besar terhadap kesalahan yang nilainya tinggi. Semakin kecil nilai RMSE, semakin baik performa model.

**c. Mean Absolute Percentage Error (MAPE)**

MAPE mengukur rata-rata persentase kesalahan antara harga aktual dan harga prediksi. Nilai yang lebih kecil menunjukkan hasil prediksi yang relatif lebih dekat dengan nilai aktual.

**Hasil Evaluasi Model:**

| Metrik | Hasil |
|---|---|
| MAE | Rp 182.01 |
| RMSE | [Rp 209.19 |
| MAPE | [Rp 28.96 |

**Visualisasi Hasil Prediksi**

Pada bagian ini ditampilkan grafik perbandingan antara harga penutupan aktual dengan harga yang diprediksi oleh model LSTM.

Grafik digunakan untuk melihat sejauh mana hasil prediksi mampu mengikuti pola pergerakan harga saham yang sebenarnya.

**Analisis Hasil:**

Hasil Pengujian menunjukkan tingkat kesalahan model dalam memprediksi harga penutupan saham VKTR. Perbandingan grafik harga aktual dan prediksi juga dapat digunakan untuk melihat kemampuan model dalam mengikuti pola pergerakan harga saham.

## 5. Coding (Implementasi Program)

Implementasi model dilakukan menggunakan Python melalui Google Colab. Beberapa library yang digunakan dalam proyek ini antara lain:

| Library | Fungsi |
|---|---|
| yfinance | Mengambil data historis saham dari Yahoo Finance |
| Pandas | Mengolah dan mengelola dataset |
| NumPy | Melakukan operasi numerik |
| Matplotlib | Membuat visualisasi data dan hasil prediksi |
| Scikit-learn | Normalisasi data dan evaluasi model |
| TensorFlow / Keras | Membangun dan melatih model LSTM |

**Tahapan implementasi program:**

1. Import library yang diperlukan.
2. Mengambil dataset historis saham VKTR.
3. Melakukan preprocessing dan normalisasi data.
4. Membentuk sekuens data sebagai input model.
5. Membangun arsitektur LSTM.
6. Melakukan proses training model.
7. Menghasilkan prediksi harga saham.
8. Melakukan inverse transformation untuk mengembalikan hasil prediksi ke skala harga asli.
9. Mengevaluasi hasil prediksi menggunakan MAE, RMSE, dan MAPE.
10. Membuat grafik perbandingan harga aktual dan harga prediksi.

**Source Code:**

Implementasi lengkap program dapat diakses melalui Google Colab berikut:

https://colab.research.google.com/drive/1TbaFbifndwDp8-si_8KlsFg57K2PQ8sB#scrollTo=ofWvCzdFZ-bm

---

**Kesimpulan**

Proyek ini menunjukkan penerapan metode Long Short-Term Memory (LSTM) dalam menyelesaikan permasalahan prediksi harga saham menggunakan data historis. Melalui proses preprocessing, training, dan evaluasi, model dapat digunakan untuk mempelajari pola data *time series* dan menghasilkan prediksi harga penutupan saham VKTR.

Hasil evaluasi digunakan untuk mengetahui tingkat akurasi prediksi serta memahami keterbatasan model dalam menghadapi perubahan harga saham di pasar modal.

