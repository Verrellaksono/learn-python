# 📊 Python Data Analysis Project — Data Jobs Market

Proyek ini merupakan bagian dari pembelajaran bahasa pemrograman **Python** yang berfokus pada analisis data pasar pekerjaan di bidang data menggunakan **Pandas**. Dataset yang digunakan berasal dari [`lukebarousse/data_jobs`](https://huggingface.co/datasets/lukebarousse/data_jobs) di Hugging Face, yang berisi ratusan ribu lowongan pekerjaan di bidang data science, data engineering, dan data analysis.

---

## 🗂️ Struktur Direktori

```
Lesson/
├── 1_Pandas_Accessing_Data.ipynb
├── 2_Pandas_Date_Cleaning.ipynb
├── 3_Pandas_Data_Management.ipynb
├── 4_Pandas_Pivot_Table.ipynb
├── 5_Pandas_Index_Management.ipynb
├── 6_Exercise_Job_Demand.ipynb
├── 7_Pandas_Merge_Dataframe.ipynb
├── 8_Pandas_Concat_DataFrames.ipynb
├── 9_Pandas_Exporting_Data.ipynb
├── 10_Pandas_Applying_Functions.ipynb
├── 11_Pandas_Explode.ipynb
└── 12_Exercise_Trending_Skills.ipynb
```

---

## 📚 Materi

| No. | Notebook                             | Deskripsi                                                                                                               |
| --- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| 1   | `1_Pandas_Accessing_Data.ipynb`      | Cara mengakses dan memilih data dari DataFrame menggunakan `.loc`, `.iloc`, dan slicing kolom                           |
| 2   | `2_Pandas_Date_Cleaning.ipynb`       | Pembersihan data: mengisi nilai kosong pada kolom salary dengan median, dan menghapus duplikat                          |
| 3   | `3_Pandas_Data_Management.ipynb`     | Manajemen data DataFrame: filter, sorting, dan transformasi kolom                                                       |
| 4   | `4_Pandas_Pivot_Table.ipynb`         | Membuat pivot table untuk merangkum dan mengagregasi data lowongan kerja                                                |
| 5   | `5_Pandas_Index_Management.ipynb`    | Manajemen index DataFrame: `set_index`, `reset_index`, dan multi-indexing                                               |
| 6   | `6_Exercise_Job_Demand.ipynb`        | **Exercise:** Analisis permintaan pekerjaan data di Indonesia berdasarkan bulan menggunakan pivot table dan visualisasi |
| 7   | `7_Pandas_Merge_Dataframe.ipynb`     | Menggabungkan beberapa DataFrame dengan `merge()` (inner, left, right, outer join)                                      |
| 8   | `8_Pandas_Concat_DataFrames.ipynb`   | Menggabungkan DataFrame secara vertikal maupun horizontal dengan `concat()`                                             |
| 9   | `9_Pandas_Exporting_Data.ipynb`      | Ekspor hasil analisis ke berbagai format: CSV, Excel, dan lainnya                                                       |
| 10  | `10_Pandas_Applying_Functions.ipynb` | Menerapkan fungsi kustom ke DataFrame menggunakan `apply()` dan `lambda`                                                |
| 11  | `11_Pandas_Explode.ipynb`            | Menggunakan `.explode()` untuk memperluas kolom yang berisi list (contoh: daftar skill)                                 |
| 12  | `12_Exercise_Trending_Skills.ipynb`  | **Exercise:** Investigasi tren skill yang paling diminati untuk posisi Data Analyst dari waktu ke waktu                 |

---

## 🛠️ Teknologi & Library

| Library      | Kegunaan                                               |
| ------------ | ------------------------------------------------------ |
| `pandas`     | Manipulasi dan analisis data                           |
| `matplotlib` | Visualisasi data                                       |
| `datasets`   | Memuat dataset `lukebarousse/data_jobs`                |
| `ast`        | Parsing kolom skill bertipe string menjadi list Python |

---

## ⚙️ Cara Menjalankan

### 1. Clone Repository

```bash
git clone https://github.com/<username>/PYTHON_DATA_PROJECT.git
cd PYTHON_DATA_PROJECT
```

### 2. Buat dan Aktifkan Virtual Environment (Opsional)

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Mac/Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install pandas matplotlib datasets
```

### 4. Jalankan Jupyter Notebook

```bash
jupyter notebook
```

Lalu buka salah satu notebook di folder `Lesson/`.

---

## 📦 Dataset

Dataset yang digunakan adalah [`lukebarousse/data_jobs`](https://huggingface.co/datasets/lukebarousse/data_jobs) dari Hugging Face, yang berisi lebih dari **780.000+ lowongan pekerjaan** di bidang data dari seluruh dunia.

Dataset dimuat langsung via kode Python:

```python
from datasets import load_dataset

dataset = load_dataset('lukebarousse/data_jobs')
df = dataset['train'].to_pandas()
```

---

## 📈 Kolom Utama Dataset

| Kolom             | Deskripsi                                                   |
| ----------------- | ----------------------------------------------------------- |
| `job_title_short` | Tipe pekerjaan singkat (misal: Data Analyst, Data Engineer) |
| `job_country`     | Negara posting lowongan                                     |
| `job_posted_date` | Tanggal posting lowongan                                    |
| `salary_year_avg` | Rata-rata gaji tahunan                                      |
| `salary_hour_avg` | Rata-rata gaji per jam                                      |
| `job_skills`      | List skill yang dibutuhkan                                  |
| `company_name`    | Nama perusahaan                                             |

---

## 🎯 Tujuan Pembelajaran

Proyek ini dirancang untuk membantu memahami:

- ✅ Cara **memuat dan mengeksplorasi** dataset nyata dari Hugging Face
- ✅ Teknik **pembersihan data** (handling missing values, duplikat)
- ✅ **Manipulasi DataFrame** tingkat lanjut dengan Pandas
- ✅ Penggunaan **Pivot Table** untuk analisis agregasi
- ✅ Teknik **join dan concatenate** DataFrame
- ✅ **Visualisasi data** dengan Matplotlib
- ✅ Analisis **tren pasar kerja** di bidang data
