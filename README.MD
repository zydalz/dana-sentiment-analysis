# 📊 Analisis Sentimen Ulasan Aplikasi DANA (Google Play Store)

## 📝 Deskripsi Proyek
Proyek ini merupakan analisis sentimen end-to-end terhadap ulasan pengguna aplikasi dompet digital **DANA** di Google Play Store (periode Oktober - November 2025). Tujuannya adalah untuk memahami persepsi pengguna dan mengidentifikasi keluhan utama melalui pendekatan *Natural Language Processing* (NLP).

Proyek ini membandingkan dua metode pelabelan sentimen:
1. **Lexicon-Based** (Menggunakan kamus InSet).
2. **Deep Learning / Pre-trained LLM** (Menggunakan model `IndoBERT / RoBERTa` dari HuggingFace).

## 🛠️ Teknologi & Library
1. Python, Pandas, Matplotlib
2. NLTK & Sastrawi (Indonesian NLP)
3. HuggingFace Transformers (w11wo indonesian-roberta-base-sentiment-classifier)
4. Google Colab & NotebookLM


## ⚙️ Alur Kerja (Pipeline)
1. **Data Collection:** Scraping >27.000 ulasan menggunakan `google-play-scraper`.
2. **Text Preprocessing:** - *Cleaning* (Case folding, penghapusan URL, angka, dan tanda baca).
   - *Tokenization* (NLTK).
   - *Stopword Removal* (Sastrawi + Custom Stopwords).
   - *Stemming* (Sastrawi dengan implementasi **Multiprocessing** untuk efisiensi waktu).
3. **Labeling:** Pelabelan otomatis menjadi Sentimen Positif, Negatif, dan Netral.
4. **Visualisasi:** Pembuatan *WordCloud* untuk mengekstraksi kata kunci per sentimen, didukung dengan insight dari NotebookLM.

## 🛠️ Teknologi dan Library
* **Bahasa:** Python 3.13.0
* **Data Processing:** Pandas, NumPy
* **NLP & Text Mining:** NLTK, Sastrawi (Indonesian Stemmer)
* **Machine Learning:** HuggingFace `transformers` (IndoBERT/RoBERTa), Scikit-Learn
* **Visualization:** Matplotlib, WordCloud, Google NotebookLM
* **Environment:** Google Colab

## 📈 Visualisasi dan Insight
*(Insights ditarik dari hasil analisis kata kunci dominan di setiap kategori sentimen).*

### Kata Kunci Sentimen Positif
![WordCloud Positif](assets/wordcloud_positif.png)
*(Pengguna sering menyoroti kemudahan transaksi dan keamanan).*

### Kata Kunci Sentimen Negatif
![WordCloud Negatif](assets/wordcloud_negatif.png)
*(Keluhan utama sering kali berpusat pada masalah saldo, lambatnya proses`, atau eror PIN).*

![WordCloud Negatif](assets/wordcloud_netral.png)

### Visualisasi Workflow NotebookLM
![Workflow Analisis Sentimen](assets/notebooklm_workflow.png)

## 📚 Referensi & Landasan Teori
Selain menggunakan dokumentasi resmi dari setiap *library*, logika pemrosesan data dan pemilihan model machine learning dalam proyek ini merujuk pada:
* **Modul Mata Kuliah Machine Learning** 
  *(Catatan: Beberapa cell kode di dalam notebook telah dianotasi dengan penjelasan teoritis yang bersumber langsung dari modul pembelajaran ini untuk memastikan validitas metodologi).*

## 🚀 Cara Menjalankan Proyek
1. Clone repositori ini:
   ```bash
   git clone [https://github.com/zydalz/Analisis-Sentimen-DANA.git](https://github.com/zydalz/Analisis-Sentimen-DANA.git)

2. Install semua requirements:
    pip install -r requirements.txt

3. Buka notebook di folder notebooks/ menggunakan Jupyter atau Google Colab.

## 📁 Struktur Repositori
```text
├── data/
│   └── sample_data.csv            # Cuplikan struktur skema dataset mentah
├── notebooks/
│   └── analisis_sentimen_dana.ipynb # Source code utama beserta cell output
├── assets/                        # Direktori penyimpanan visualisasi gambar
├── requirements.txt               # Daftar dependensi library
├── .gitignore
└── README.md                      # Dokumentasi proyek