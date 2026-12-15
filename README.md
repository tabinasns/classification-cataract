# Klasifikasi Katarak dari Citra Fundus

Aplikasi web berbasis **Streamlit** untuk mengklasifikasikan citra fundus retina menjadi terindikasi **katarak** atau **tidak alias normal**, menggunakan transfer learning (MobileNetV2) hasil perbandingan dengan VGG16. Proyek ini berasal dari tugas akhir (skripsi) dan publikasi ilmiah.

## Demo: 
https://citrafundus-classification.streamlit.app/
nb: aplikasi mungkin membutuhkan beberapa detik untuk bisa dijalankan

**Tampilan Aplikasi**
| Terindikasi katarak | Tidak terindikasi katarak | Tidak teridentifikasi
|---|---|---|
| ![Hasil katarak](aset/hasil-katarak.png) | ![Hasil normal](aset/hasil-normal.png) | ![Hasil tidak teridentifikasi](aset/hasil-tidakteridentifikasi.png)


> ⚠️ **Bukan alat diagnosis.** Proyek ini dibuat untuk tujuan penelitian dan pembelajaran. Hasil prediksi tidak menggantikan pemeriksaan oleh dokter mata.

---

## Daftar Isi

- [Cara Kerja](#cara-kerja)
- [Dataset](#dataset)
- [Hasil](#hasil)
- [Struktur Repositori](#struktur-repositori)
- [Menjalankan Aplikasi](#menjalankan-aplikasi)
- [Melatih Ulang Model](#melatih-ulang-model)
- [Keterbatasan](#keterbatasan)
- [Publikasi](#publikasi)

---

## Cara Kerja

Saat pengguna mengunggah gambar, aplikasi menjalankan alur berikut:

1. **Validasi gambar.** Model pendeteksi fundus (`model_mobilenet_fundus.keras`) memeriksa apakah gambar benar-benar citra fundus. Jika bukan, aplikasi menampilkan peringatan dan berhenti.
2. **Praproses.** Gambar diubah ukurannya menjadi 180×180 piksel, channel hijau diambil, lalu diperjelas dengan CLAHE (*Contrast Limited Adaptive Histogram Equalization*). Channel hijau dipilih karena umumnya memberi kontras terbaik pada struktur retina.
3. **Klasifikasi.** Model MobileNet (`model_mobilenet_katarak_new.keras`) memprediksi probabilitas katarak. Nilai ≥ 0,5 dilabeli *Terindikasi Katarak*, selain itu akan terlabel *Tidak Terindikasi Katarak*.
4. **Hasil.** Aplikasi menampilkan gambar asli, hasil CLAHE, label prediksi, dan tingkat keyakinan.

## Dataset

- **Sumber:**  Kaggle https://www.kaggle.com/datasets/gunavenkatdoddi/eye-diseases-classification?select=dataset
- **Jumlah data:** 500 citra retina normal, 500 citra retina katarak
- **Pembagian data:** 80% training dan 20% testing 

Dataset **tidak disertakan** di repositori ini. Unduh dari sumber di atas bila ingin melatih ulang model.

## Hasil

Evaluasi pada data uji ([ISI: jumlah gambar test]):

| Model | Akurasi | Precision | Recall | F1-score |
|---|---|---|---|---|
| VGG16 | 0.96 | 0.97 | 0.96 | 0.96 |
| MobileNetV2 | [0.97 | 0.97 | 0.97 | 0.97 |

Melihat dari hasil percobaan dengan dan tidak menggunakan teknik CLAHE; distribusi data yang merata; dan efisiensi waktu, model Mobilenet menjadi model yang cocok digunakan karena memiliki stabilitas, performa, dan efisiensi yang optimal dibandingkan VGG16

Grafik akurasi, loss, dan confusion matrix tersedia di `main.ipynb`.

## Struktur Repositori

```
.
├── main.py                 # Halaman pembuka (splash) aplikasi
├── pages/
│   ├── 1_Beranda.py        # Halaman beranda
│   ├── 2_Deteksi.py        # Unggah gambar dan prediksi
│   └── 3_Info.py           # Informasi dataset dan tugas akhir
├── model/                  # Model terlatih (.keras / .h5)
├── aset/                   # Gambar untuk antarmuka dan contoh uji
├── log/model.xlsx          # Catatan hasil pelatihan
├── main.ipynb              # Notebook praproses, pelatihan, dan evaluasi
├── requirements.txt        # Dependensi Python
├── packages.txt            # Dependensi sistem (untuk deployment)
└── .streamlit/runtime.txt  # Versi Python untuk Streamlit Cloud
```

## Menjalankan Aplikasi

**Prasyarat:** Python 3.10 dan Git.

```bash
# 1. Unduh repositori
git clone https://github.com/tabinasns/classification-cataract.git
cd classification-cataract

# 2. Buat virtual environment
python -m venv venv

# 3. Aktifkan
venv\Scripts\activate          # Windows
source venv/bin/activate       # macOS / Linux

# 4. Pasang dependensi
pip install -r requirements.txt

# 5. Jalankan
streamlit run main.py
```

Buka `http://localhost:8501` di browser. Pemuatan model saat pertama kali bisa memakan waktu beberapa detik.

**Mencoba aplikasi:** unggah gambar dari folder `aset/` (`ctr*` dan `normal*`), atau gunakan citra fundus milikmu sendiri (format JPG atau PNG).

**Masalah umum**

| Masalah | Penyebab dan solusi |
|---|---|
| Halaman splash tidak berpindah | Buka langsung `http://localhost:8501/Beranda` |
| Error saat menginstal atau memuat TensorFlow | Pastikan memakai Python 3.10 |
| Error terkait `libGL` di Linux | Pasang `libgl1` (`sudo apt install libgl1`) |

## Melatih Ulang Model

1. Unduh dataset dan susun menjadi folder per kelas: `cataract/` dan `normal/`.
2. Buka `main.ipynb`.
3. Ubah variabel path di sel awal (`dataset_path`, `base_output_path`, `model_path`). Saat ini masih berisi path lokal penulis.
4. Pasang paket tambahan yang dipakai notebook, antara lain `scikit-learn`, `matplotlib`, `seaborn`, `visualkeras`, dan `psutil`.
5. Jalankan sel secara berurutan: praproses (CLAHE), pembagian data, pelatihan VGG16 dan MobileNetV2, lalu evaluasi.

## Keterbatasan

- Dataset berasal dari sumber publik **tanpa ID pasien**, sehingga kemungkinan gambar dari pasien yang sama berada di data latih dan data uji tidak dapat dikesampingkan. Akurasi bisa lebih tinggi daripada performa sebenarnya.
- Model **belum divalidasi pada data eksternal** (dari kamera fundus atau rumah sakit lain), sehingga performanya pada data baru belum diketahui.
- Klasifikasi hanya dua kelas (katarak dan normal), tanpa tingkat keparahan.
- Aplikasi bukan perangkat medis dan tidak boleh dipakai untuk keputusan klinis.

## Publikasi
Baca lebih lanjut terkait penelitian ini melalui publikasi berikut
Tabina Shafa Nabila Syahda; Mochamad Nizar Palefi Ma'ady; Berlian Rahmy Lidiawaty. *A Comparative Study of VGG16, MobileNet, and Ensemble Methods on Fundus Image-Based Cataract Detection*, 2025. DOI: https://doi.org/10.1109/ICADEIS65852.2025.10933004




[ISI: pilih lisensi, misalnya MIT, atau tulis "Hak cipta dilindungi" jika belum memilih]

---

Dibuat oleh [Tabina Shafa Nabila Syahda](https://github.com/tabinasns).
