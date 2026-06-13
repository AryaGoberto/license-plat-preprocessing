# Analisis Otsu Thresholding pada Segmentasi Citra Pelat Nomor

Proyek ini menganalisis pengaruh nilai **Otsu Thresholding** terhadap hasil segmentasi citra pelat nomor kendaraan. Fokus utama proyek ini adalah menentukan nilai threshold otomatis berdasarkan histogram grayscale, kemudian mengevaluasi kualitas hasil segmentasi melalui foreground ratio, separability score, dan analisis sensitivitas threshold.

## Tujuan

- Mengubah citra RGB menjadi grayscale.
- Menghitung histogram intensitas citra grayscale.
- Menentukan threshold optimal menggunakan metode Otsu.
- Menghasilkan citra biner hasil segmentasi.
- Menganalisis pengaruh perubahan nilai threshold terhadap hasil segmentasi.

## Metode

Alur pemrosesan citra yang digunakan:

```text
Input Citra
    ↓
Konversi RGB ke Grayscale
    ↓
Perhitungan Histogram Intensitas
    ↓
Penentuan Threshold Otsu
    ↓
Binarisasi Citra
    ↓
Evaluasi dan Analisis Hasil
```

## Dataset

Dataset berupa citra pelat nomor kendaraan yang disimpan di dalam folder:

```text
input/
```

Format gambar yang didukung:

```text
.jpg, .jpeg, .png, .webp
```

## Hasil Singkat

Berdasarkan pengujian pada 7 citra pelat nomor, nilai threshold Otsu berada pada rentang **98–133**. Hasil ini menunjukkan bahwa metode Otsu mampu menyesuaikan nilai threshold secara otomatis berdasarkan distribusi intensitas setiap citra. Seluruh citra memperoleh separability score di atas **0,70**, sehingga metode Otsu cukup baik dalam memisahkan foreground dan background.

## Analisis

Analisis dilakukan melalui beberapa aspek:

- Statistik grayscale dan nilai threshold Otsu.
- Histogram intensitas dan hasil segmentasi biner.
- Between-class variance sebagai dasar pemilihan threshold optimal.
- Sensitivitas threshold dengan membandingkan hasil pada nilai `T-20`, `T`, dan `T+20`.

Hasil menunjukkan bahwa Otsu bekerja cukup baik pada citra dengan perbedaan intensitas yang jelas antara objek dan latar belakang. Namun, hasil segmentasi masih dipengaruhi oleh pencahayaan, bayangan, noise, dan dominasi objek selain pelat nomor.

## Cara Menjalankan

1. Clone repository.

```bash
git clone https://github.com/AryaGoberto/license-plat-preprocessing.git
cd license-plat-preprocessing
```

2. Buat folder `input/`, lalu masukkan citra pelat nomor ke dalam folder tersebut.

```text
input/
├── img1.jpeg
├── img2.jpeg
└── ...
```

3. Jalankan notebook atau script analisis Otsu Thresholding.

4. Hasil analisis akan menampilkan:
   - citra input,
   - citra grayscale,
   - histogram grayscale,
   - threshold Otsu,
   - citra biner,
   - foreground ratio,
   - separability score,
   - analisis sensitivitas threshold.

## Kesimpulan

Metode Otsu Thresholding efektif digunakan untuk menentukan threshold secara otomatis pada segmentasi citra pelat nomor. Nilai threshold yang dihasilkan dapat berbeda pada setiap citra karena dipengaruhi oleh kondisi pencahayaan dan distribusi intensitas. Metode ini bekerja lebih baik pada citra dengan kontras yang jelas, tetapi kurang optimal pada citra dengan pencahayaan tidak merata atau kontras rendah.

