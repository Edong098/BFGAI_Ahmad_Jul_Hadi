# 🎨 StudioAI: Generative AI Image Studio
> Submission Proyek Akhir: **Belajar Fundamental Generative AI** - **Dicoding Indonesia**

StudioAI adalah aplikasi berbasis web interaktif yang memanfaatkan model **Stable Diffusion v1-5** untuk menghasilkan gambar dari teks (*Text-to-Image*), serta melakukan penyuntingan gambar tingkat lanjut menggunakan teknik *Inpainting* dan *Outpainting*. Proyek ini dibangun menggunakan **Streamlit** dan **Hugging Face Diffusers Pipeline**.

---

## 🚀 Fitur Utama

Aplikasi ini dibagi menjadi dua modul utama di antarmuka web:

### 1. ✨ Tab GENERATE (Text to Image)
Menghasilkan gambar AI dari deskripsi teks (*prompt*) dengan kontrol parameter penuh:
* **Prompt & Negative Prompt**: Tentukan detail gambar yang diinginkan serta elemen yang ingin dihindari.
* **Quality Steps & CFG Scale**: Mengatur jumlah langkah iterasi (15-50) dan tingkat kepatuhan model terhadap prompt (CFG Scale).
* **Seed Control**: Memastikan hasil generasi gambar dapat direproduksi secara konsisten.
* **Scheduler Selection**: Mendukung beberapa scheduler populer seperti **Euler Ancestral (Euler A)**, **DPM++ Multistep (DPM++)**, dan **DDIM**.
* **Batch Inference**: Menghasilkan hingga 4 gambar sekaligus dalam satu kali proses.
* **Select for Edit**: Pilih salah satu gambar hasil generasi untuk langsung dikirim ke tab penyuntingan (*Edit*).

### 2. 🛠️ Tab EDIT (Inpainting & Outpainting)
Melakukan modifikasi lokal dan ekspansi pada gambar pilihan:
* **Inpainting (Edit Objek)**: Coret bagian gambar tertentu langsung di layar menggunakan kuas lukis interaktif, berikan prompt baru, dan atur tingkat kecocokan perubahannya (*Strength*).
* **Outpainting (Zoom Out)**: Memperluas bidang gambar (kanvas) sebesar 128px ke segala arah menggunakan teknik pengisian otomatis berbasis kecerdasan buatan (*generative expansion*).

### 3. 🧹 Manajemen Memori (VRAM)
* Tombol **Flush RAM / VRAM** untuk membersihkan cache CUDA secara dinamis guna mencegah terjadinya *Out of Memory* (OOM) saat dijalankan di lingkungan komputasi terbatas seperti Google Colab T4 GPU.

---

## 📁 Struktur Repositori

```text
.
├── Pipeline_submission_BFGAI_Ahmad_Jul_Hadi.ipynb  # Notebook eksperimen pipeline Stable Diffusion
├── Streamlit_submission_BFGAI_Ahmad_Jul_Hadi.ipynb # Notebook untuk eksekusi Streamlit & Ngrok
├── app.py                                          # Antarmuka Pengguna (UI) Streamlit
├── logic.py                                        # Logika Backend & Integrasi Model Diffusers
├── requirements.txt                                # Daftar dependensi pustaka Python
├── tugas.md                                        # Panduan kriteria submission Dicoding
└── README.md                                       # Dokumentasi proyek (berkas ini)
```

---

## 🛠️ Persyaratan Sistem & Instalasi

Pastikan Anda menggunakan Python versi **3.8 atau yang lebih baru** dan direkomendasikan memiliki akses ke perangkat keras GPU CUDA untuk performa maksimal.

### 1. Kloning Repositori
```bash
git clone <URL_REPOS_ANDA>
cd BFGAI_Ahmad_Jul_Hadi
```

### 2. Instal Dependensi
Gunakan berkas `requirements.txt` untuk menginstal seluruh pustaka yang diperlukan:
```bash
pip install -r requirements.txt
```

### 3. Menjalankan Aplikasi Secara Lokal
Jalankan perintah berikut untuk mengaktifkan server lokal Streamlit:
```bash
streamlit run app.py
```
Aplikasi akan otomatis terbuka di peramban Anda di alamat `http://localhost:8501`.

---

## ☁️ Deployment via Google Colab & Ngrok

Jika Anda menggunakan Google Colab (seperti di notebook `Streamlit_submission_BFGAI_Ahmad_Jul_Hadi.ipynb`), Anda dapat membagikan aplikasi ini secara online menggunakan **Ngrok Tunnel**:

1. Dapatkan *Autentikasi Token* gratis dari situs resmi [Ngrok](https://dashboard.ngrok.com/).
2. Masukkan token Anda pada cell konfigurasi di notebook:
   ```python
   auth_token = "TOKEN_NGROK_ANDA"
   ```
3. Jalankan seluruh cell di notebook untuk mengaktifkan tunnel publik. Tautan akses akan muncul di bagian output cell dalam bentuk: `https://xxxx-xxxx-xxxx.ngrok-free.dev`.

---

## 🧠 Model yang Digunakan
* **Text-to-Image**: `runwayml/stable-diffusion-v1-5`
* **Inpainting & Outpainting**: `runwayml/stable-diffusion-inpainting`

---

## 🧑‍💻 Penulis
* **Nama**: Ahmad Jul Hadi
* **Program**: Belajar Fundamental Generative AI - Dicoding Indonesia
