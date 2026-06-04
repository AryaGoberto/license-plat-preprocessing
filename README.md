# Peningkatan Kualitas Citra Pelat Nomor

Project ini berisi implementasi pipeline preprocessing citra pelat nomor kendaraan secara klasik menggunakan **NumPy**, **PIL**, dan **Matplotlib**. Pipeline dibuat dari scratch tanpa menggunakan OpenCV, library deep learning, maupun OCR. Fokus utama project adalah memperbaiki kualitas citra hingga menghasilkan citra biner dan peta tepi yang lebih bersih sebagai dasar untuk tahap lanjutan seperti segmentasi karakter atau OCR tradisional.

## Latar Belakang

Citra pelat nomor sering ditemukan dalam kondisi kurang ideal, seperti buram, ber-noise, memiliki kontras rendah, atau mengalami pencahayaan tidak merata. Kondisi tersebut dapat menyulitkan proses analisis visual dan pembacaan karakter. Oleh karena itu, diperlukan tahap preprocessing untuk meningkatkan keterbacaan karakter pada pelat nomor.

## Tujuan Project

- Menerapkan pengolahan citra digital dasar dari scratch menggunakan NumPy dan PIL.
- Meningkatkan kualitas citra pelat nomor melalui tahapan preprocessing.
- Menghasilkan peta tepi dan citra biner yang lebih bersih.
- Menganalisis hasil preprocessing pada beberapa gambar pelat nomor dengan kondisi visual berbeda.

## Batasan Project

- Tidak menggunakan OpenCV.
- Tidak menggunakan library deep learning.
- Tidak melakukan OCR.
- Fokus hanya pada preprocessing citra, deteksi tepi, thresholding, dan pembersihan citra biner.

## Pipeline Pengolahan Citra

Tahapan utama yang digunakan dalam project ini adalah:

1. **Input Citra**  
   Membaca gambar RGB dari folder input dengan format `jpg`, `jpeg`, `png`, `bmp`, atau `webp`.

2. **Resize**  
   Menyamakan lebar maksimal citra menjadi 800 piksel menggunakan interpolasi bilinear.

3. **Grayscale**  
   Mengubah citra RGB menjadi grayscale menggunakan rumus luminance:

   ```text
   Gray = 0.299R + 0.587G + 0.114B
   ```

4. **CLAHE**  
   Meningkatkan kontras lokal menggunakan grid `8 x 8` dan clip limit `2.0`.

5. **Median Filter**  
   Mengurangi noise kecil menggunakan kernel median `3 x 3`.

6. **Sharpening**  
   Menajamkan karakter dan batas pelat menggunakan kernel penajaman dengan `amount = 1.0`.

7. **Edge Detection**  
   Menghasilkan peta tepi menggunakan Sobel dan Canny sederhana.

8. **Otsu Thresholding**  
   Menentukan threshold otomatis untuk mengubah citra menjadi citra biner.

9. **Morphology**  
   Membersihkan hasil biner menggunakan closing `3 x 3` dan opening `2 x 2`.

## Flowchart Pipeline

Kode berikut dapat ditempelkan ke [Mermaid Live Editor](https://mermaid.live/) untuk membuat flowchart pipeline:

```mermaid
flowchart TD
    A([Mulai]) --> B[Input Citra<br/>Baca gambar RGB dari folder input<br/>Format: jpg, jpeg, png, bmp, webp]
    B --> C[Resize<br/>Lebar maksimal 800 piksel<br/>Interpolasi bilinear]
    C --> D[Grayscale<br/>Konversi RGB ke grayscale<br/>Rumus luminance]
    D --> E[CLAHE<br/>Peningkatan kontras lokal<br/>Grid 8 x 8, clip limit 2.0]
    E --> F[Median Filter<br/>Reduksi noise<br/>Kernel 3 x 3]
    F --> G[Sharpening<br/>Penajaman karakter<br/>Kernel sharpening, amount 1.0]
    G --> H[Edge Detection<br/>Deteksi tepi menggunakan<br/>Sobel dan Canny sederhana]
    H --> I[Otsu Thresholding<br/>Threshold otomatis<br/>Membentuk citra biner]
    I --> J[Morphology<br/>Closing 3 x 3<br/>Opening 2 x 2]
    J --> K[Output<br/>Citra biner lebih bersih<br/>Siap untuk segmentasi/OCR tradisional]
    K --> L([Selesai])
```

## Parameter Utama

| Parameter | Nilai |
|---|---:|
| `target_width` | `800` |
| `use_wiener` | `False` |
| `clahe_grid` | `(8, 8)` |
| `clahe_clip` | `2.0` |
| `median_kernel` | `3` |
| `sharpen_amount` | `1.0` |
| `use_canny` | `True` |
| `invert_binary` | `True` |
| `closing_kernel` | `(3, 3)` |
| `closing_iter` | `1` |
| `opening_kernel` | `(2, 2)` |
| `opening_iter` | `1` |

## Hasil Pengujian

Pengujian dilakukan pada 13 gambar pelat nomor. Setiap gambar menghasilkan beberapa output antara, yaitu citra resize, grayscale, CLAHE, denoised, sharpened, Sobel magnitude, Canny edges, binary Otsu, dan binary cleaned.

Ringkasan nilai threshold Otsu:

| Nama Gambar | Threshold Otsu |
|---|---:|
| `cam1.jpeg` | 125 |
| `cam2.jpeg` | 114 |
| `cam3.jpeg` | 114 |
| `cam4.jpeg` | 127 |
| `cam5.jpeg` | 121 |
| `img1.jpeg` | 94 |
| `img2.jpg` | 142 |
| `img4.jpeg` | 152 |
| `img5.jpeg` | 147 |
| `img6.jpg` | 123 |
| `img7.jpg` | 159 |
| `img8.jpeg` | 110 |
| `img9.webp` | 128 |

Nilai threshold Otsu berada pada rentang **94 sampai 159** dengan rata-rata sekitar **127.38**. Perbedaan nilai ini menunjukkan bahwa setiap gambar memiliki kondisi pencahayaan, blur, dan kontras yang berbeda, sehingga threshold otomatis lebih sesuai dibanding threshold tetap.

## Analisis Singkat

- **CLAHE** memperjelas kontras antara karakter pelat dan latar.
- **Median Filter** mengurangi noise kecil sebelum penajaman.
- **Sharpening** membuat batas karakter lebih tegas.
- **Sobel dan Canny** menampilkan struktur tepi karakter dan pelat.
- **Otsu Thresholding** menentukan threshold otomatis sesuai kondisi gambar.
- **Morphology** membersihkan citra biner dan menyambungkan karakter yang terputus.

## Kesimpulan

Pipeline peningkatan kualitas citra pelat nomor berhasil diimplementasikan menggunakan NumPy dan PIL tanpa memanfaatkan OpenCV maupun deep learning. Melalui tahapan preprocessing seperti grayscale, peningkatan kontras, reduksi noise, penajaman citra, deteksi tepi, thresholding Otsu, dan operasi morfologi, sistem mampu menghasilkan citra biner yang lebih bersih pada 13 gambar uji dengan nilai threshold adaptif antara 94–159. Hasil ini menunjukkan bahwa metode yang digunakan cukup efektif sebagai tahap awal sebelum segmentasi karakter atau OCR, meskipun kualitas output tetap dipengaruhi oleh kondisi citra masukan dan parameter yang digunakan.

## Struktur Folder yang Disarankan

```text
project/
├── input/                  # Folder gambar pelat nomor
├── output/                 # Folder hasil preprocessing
├── notebook.ipynb          # Notebook utama
├── README.md               # Dokumentasi project
└── requirements.txt        # Daftar dependency
```

## Instalasi Dependency

Atau gunakan file `requirements.txt`:

```bash
pip install -r requirements.txt
```


## Cara Menjalankan

1. Simpan gambar pelat nomor ke folder `input/`.
2. Jalankan notebook utama.
3. Pipeline akan memproses setiap gambar dan menghasilkan output antara serta output akhir dan akan terbuat folder output/.

## Daftar Pustaka

Ahmad, M. M., Abdullah, S. N. H. S., & Jamil, N. (2016). Determining adaptive thresholds for image segmentation for a license plate recognition system. *International Journal of Computer Applications*. https://www.researchgate.net/publication/304808427_Determining_adaptive_thresholds_for_image_segmentation_for_a_license_plate_recognition_system

Ibrahim, N. K., Othman, M. A., & Khalifa, O. O. (2014). *License plate recognition (LPR): A review with experiments for Malaysia case study*. arXiv. https://arxiv.org/pdf/1401.5559

Otsu, N. (1979). A threshold selection method from gray-level histograms. *IEEE Transactions on Systems, Man, and Cybernetics, 9*(1), 62–66. https://doi.org/10.1109/TSMC.1979.4310076

Prasetyo, R. B. D. (2025). Preprocessing image for license plate detection: A systematic literature review. *Modern Computer Science*. https://epublikasi.digitallinnovation.com/index.php/mcs/article/download/241/146

Syafi’i, S. I., Tjondronegoro, D., & Setiawan, A. (2015). Segmentasi obyek pada citra digital menggunakan metode Otsu thresholding. *Jurnal Informatika Petra*. https://jurnalinformatika.petra.ac.id/index.php/inf/article/view/19480

Tavares, R. A. (2024). *Comparison of image preprocessing techniques for vehicle license plate recognition using OCR: Performance and accuracy evaluation*. arXiv. https://arxiv.org/abs/2410.13622

Yang, X., Li, H., & Zhang, Y. (2012). An improved median-based Otsu image thresholding algorithm. *Physics Procedia, 33*, 1359–1365. https://doi.org/10.1016/j.phpro.2012.05.219
