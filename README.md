# Information Retrieval: TF-IDF + Cosine Similarity

Tugas mata kuliah Information Retrieval. Membangun mesin pencari sederhana untuk artikel jurnal ilmu perpustakaan berbahasa Indonesia, lalu mengevaluasinya dengan penilaian relevansi manual.

Dikerjakan secara individual sebagai bagian dari tugas kelompok; versi yang digunakan kelompok dapat berbeda.

## Isi notebook

1. **Muat data**: 7.542 artikel dari dataset Zenodo, disaring menjadi 5.890 artikel yang memiliki judul dan abstrak lengkap. Judul dan abstrak berbahasa Inggris atau Melayu diterjemahkan ke bahasa Indonesia.
2. **Preprocessing**: case folding, tokenisasi, penghapusan stopword (NLTK), dan stemming (Sastrawi). Dibandingkan empat varian: tokenisasi saja, + stopword, + stemming, dan penuh.
3. **TF-IDF** yang dihitung manual (TF = frekuensi term / panjang dokumen, IDF = log(N / DF)). Matriks berukuran 5.890 dokumen x 22.050 term.
4. **Pencarian** dengan cosine similarity, dibandingkan dengan pencarian literal (kata query harus muncul apa adanya).
5. **Evaluasi**: Precision@10, Recall (pool), dan F1 lewat penilaian manual dengan pooling.

## Hasil

Rata-rata pada penilaian manual (pooling):

| Metode | P@10 | Recall (pool) | F1 |
|--------|------|---------------|----|
| Literal | 0,78 | 0,56 | 0,648 |
| TF-IDF + Cosine | 0,82 | 0,59 | 0,682 |

Angka lengkap per query dan per varian preprocessing ada di notebook.

## Cara menjalankan

Notebook dibuat untuk Google Colab. Library: `pandas`, `numpy`, `scipy`, `nltk`, `Sastrawi`.

Beberapa langkah memerlukan berkas yang **tidak disertakan** di repo ini:
- Dataset sumber diunduh otomatis dari Zenodo oleh notebook (lihat sel pertama; periksa lisensi dan ketentuan sitasi di halaman Zenodo-nya).
- `data_transleted.csv` (hasil terjemahan) dan berkas penilaian manual (`pool_*_dinilai.csv`) dibuat sendiri dan tidak disertakan, sehingga sel yang memuatnya tidak dapat dijalankan ulang tanpa berkas tersebut.

## Catatan

Output sel di notebook disimpan agar hasilnya bisa dibaca tanpa menjalankan ulang.
