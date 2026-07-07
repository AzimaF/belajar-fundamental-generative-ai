# Submission Kelas Belajar Fundamental Generative AI - Dicoding

Repositori ini berisi proyek submission untuk kelas **Belajar Fundamental Generative AI** di Dicoding. Proyek ini mendemonstrasikan pemahaman tentang konsep dasar Generative AI, khususnya dalam pemrosesan dan generasi teks/gambar menggunakan pipeline, serta diimplementasikan ke dalam aplikasi web interaktif sederhana menggunakan **Streamlit**.

## 🚀 Fitur Utama
- **Pipeline Generative AI**: Menggunakan `diffusers`, `transformers`, dan `torch` untuk menjalankan model Generative AI.
- **Antarmuka Pengguna Interaktif**: Aplikasi web dibangun menggunakan **Streamlit** untuk memudahkan interaksi antara user dengan model Generative AI.
- **Optimalisasi Performa**: Terintegrasi dengan `accelerate`, `safetensors`, dan `xformers` untuk komputasi dan manajemen memori yang lebih efisien.

## 📸 Hasil (Screenshot / Demo)

Berikut adalah hasil dan pencapaian dari aplikasi yang telah dibuat:

![Screenshot Hasil Aplikasi](rating-submission.png)

*(Terdapat juga file `video_demo_aplikasi_BFGAI.mp4` di dalam repositori ini untuk melihat demonstrasi lebih lanjut mengenai berjalannya aplikasi).*

## 🛠️ Teknologi yang Digunakan
- **Python**
- **PyTorch** (`torch>=2.0.0`)
- **Hugging Face Ecosystem** (`diffusers`, `transformers`, `accelerate`, `safetensors`)
- **Streamlit** (`streamlit`, `streamlit-drawable-canvas`)
- **Utilitas**: `Pillow`, `numpy`, `matplotlib`, `xformers`, `pyngrok`

## ⚙️ Cara Menjalankan Proyek Secara Lokal

1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/AzimaF/belajar-fundamental-generative-ai.git
   cd belajar-fundamental-generative-ai
   ```

2. **Buat dan aktifkan virtual environment (opsional namun disarankan):**
   ```bash
   python -m venv venv
   # Di Windows:
   venv\Scripts\activate
   # Di Linux/macOS:
   source venv/bin/activate
   ```

3. **Install semua dependensi:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Jalankan Aplikasi Streamlit:**
   Notebook yang tersedia (`Streamlit_submission_BFGAI_Fauzan.ipynb`) bisa dieksekusi langkah demi langkah (terutama jika berjalan di Colab/Kaggle), atau jika Anda sudah mengubahnya ke bentuk file `.py`, Anda bisa langsung menjalankan perintah berikut:
   ```bash
   streamlit run app.py 
   ```
   *Catatan: Jika berjalan di environment berbasis cloud (seperti Google Colab), pustaka `pyngrok` dapat digunakan untuk meng-ekspos local port menjadi public URL.*

## 📂 Struktur Repositori
- `Pipeline_submission_BFGAI_Fauzan.ipynb` : Notebook untuk eksperimen dan pembuatan pipeline model AI.
- `Streamlit_submission_BFGAI_Fauzan.ipynb` : Notebook yang berisi implementasi dan deployment UI melalui Streamlit.
- `requirements.txt` : Daftar modul dan library Python yang diperlukan.
- `rating-submission.png` : Gambar bukti screenshot/hasil.
- `video_demo_aplikasi_BFGAI.mp4` : Video demo aplikasi.
- `README.md` : Dokumentasi repositori.

## 👤 Author
- **Fauzan (AzimaF)**
