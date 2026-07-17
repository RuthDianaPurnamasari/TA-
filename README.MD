# Perbandingan Kinerja CNN dan Attention-BiLSTM pada Klasifikasi Berita Bahasa Indonesia Berdasarkan Skenario Representasi Teks

## Deskripsi Penelitian

Penelitian ini membandingkan kinerja model **Convolutional Neural Network (CNN)** dan **Attention-Bidirectional Long Short-Term Memory (Attention-BiLSTM)** dalam melakukan klasifikasi berita berbahasa Indonesia.

Perbandingan tidak hanya dilakukan berdasarkan jenis model, tetapi juga berdasarkan beberapa **skenario representasi teks**. Skenario tersebut dirancang untuk mengetahui pengaruh penggunaan judul, deskripsi, dan keyword terhadap performa klasifikasi berita.

Dataset utama penelitian diperoleh melalui proses crawling berita dari **Kompas.com**, sedangkan dataset **AG News** digunakan sebagai dataset benchmark internasional. Model dievaluasi menggunakan accuracy, precision, recall, F1-score, classification report, dan confusion matrix.

Selain evaluasi performa, penelitian ini menggunakan **SHAP (SHapley Additive exPlanations)** untuk menjelaskan fitur atau kata yang memengaruhi hasil prediksi model. Hasil eksperimen dan model terbaik selanjutnya diimplementasikan dalam dashboard berbasis **Streamlit**.

---

## Latar Belakang

Jumlah berita digital yang terus bertambah menyebabkan proses pengelompokan berita secara manual menjadi kurang efisien. Oleh karena itu, diperlukan sistem klasifikasi otomatis yang mampu mengelompokkan berita berdasarkan kategori tertentu.

CNN dan Attention-BiLSTM memiliki karakteristik yang berbeda dalam memproses teks. CNN memiliki kemampuan untuk mengenali pola lokal seperti kata dan frasa penting, sedangkan Attention-BiLSTM dapat mempelajari hubungan antarkata secara dua arah serta memberikan perhatian lebih besar pada bagian teks yang relevan.

Selain pemilihan model, komponen teks yang digunakan sebagai input juga dapat memengaruhi hasil klasifikasi. Judul berita memiliki informasi yang singkat dan padat, sedangkan deskripsi memberikan konteks tambahan. Keyword yang diekstrak menggunakan YAKE diharapkan dapat menambahkan informasi penting yang membantu model mengenali kategori berita.

Berdasarkan permasalahan tersebut, penelitian ini melakukan perbandingan CNN dan Attention-BiLSTM menggunakan beberapa skenario representasi teks.

---

## Tujuan Penelitian

Penelitian ini bertujuan untuk:

1. Membangun dataset berita berbahasa Indonesia dari Kompas.com melalui proses crawling.
2. Membandingkan kinerja CNN dan Attention-BiLSTM dalam klasifikasi berita.
3. Menganalisis pengaruh penambahan deskripsi terhadap performa model.
4. Menganalisis pengaruh keyword hasil ekstraksi YAKE terhadap performa model.
5. Mengetahui kombinasi model dan skenario representasi teks terbaik.
6. Menganalisis kesalahan klasifikasi menggunakan confusion matrix.
7. Menjelaskan faktor yang memengaruhi prediksi model menggunakan SHAP.
8. Mengimplementasikan hasil penelitian dalam dashboard Streamlit.

---

## Dataset

Penelitian menggunakan dua sumber dataset.

### 1. Dataset Kompas

Dataset utama diperoleh melalui proses crawling berita dari Kompas.com.

| Kategori | Jumlah Data Bersih |
|---|---:|
| Bola | 2.500 |
| Global | 2.500 |
| Money | 2.500 |
| Tekno | 2.497 |
| **Total** | **9.997** |

Dataset Kompas menggunakan bahasa Indonesia dan terdiri atas beberapa atribut utama, yaitu:

- `title`
- `description`
- `content`
- `category`
- `url`
- `publication_date`

Meskipun atribut `content` tersedia pada dataset hasil crawling, penelitian ini **tidak menggunakan content sebagai skenario representasi teks**.

### 2. Dataset AG News

AG News digunakan sebagai dataset benchmark internasional.

| Kategori | Data Latih |
|---|---:|
| World | 30.000 |
| Sports | 30.000 |
| Business | 30.000 |
| Sci/Tech | 29.871 |
| **Total data latih** | **119.871** |

Jumlah data uji setelah proses pemeriksaan dan pembersihan adalah **7.464 data**.

AG News digunakan untuk membandingkan konsistensi performa CNN dan Attention-BiLSTM pada dataset berita benchmark berbahasa Inggris.

---

## Skenario Representasi Teks

### Skenario Dataset Kompas

Penelitian menggunakan tiga skenario representasi teks pada dataset Kompas.

#### Skenario K1 — Title

```text
Title
