# 📚 Chatbot Asisten Hukum Hak Cipta Berbasis RAG (*Retrieval-Augmented Generation*) dengan Dokumen PDF Asli

Repositori ini berisi implementasi sistem **Retrieval-Augmented Generation (RAG)** menggunakan **Google Colab** yang menggabungkan kecerdasan bahasa dari **Foundation Model (LLM)** dengan **dokumen PDF asli** sebagai sumber pengetahuan eksternal (*External Knowledge Base*).

Studi kasus pada repositori ini adalah **Chatbot Asisten Informasi Hak Cipta**, yang membaca langsung dokumen resmi **Undang-Undang Nomor 28 Tahun 2014 tentang Hak Cipta** dalam format `.pdf` untuk menjawab pertanyaan pengguna secara faktual, dilengkapi dengan sitasi nomor halaman serta mekanisme pencegahan halusinasi.

---

## 📁 Struktur Repositori

```text
├── Praktikum_RAG_Dokumen_Asli_UU_Hak_Cipta.ipynb   # Notebook Google Colab (Source Code Utama)
├── UU_28_2014_Hak_Cipta.pdf                        # Dokumen PDF Asli (External Knowledge Base)
├── Tugas_Praktikum8.pdf                            # Tugas
└── README.md                                       # Dokumentasi Repositori
```

---

## 🧠 Mengapa Menggunakan RAG untuk Dokumen PDF?

*Foundation Model* (seperti Qwen, Gemini, GPT, atau LLaMA) memiliki kemampuan penalaran bahasa yang sangat baik, tetapi memiliki keterbatasan saat digunakan untuk tanya-jawab dokumen spesifik:
1. **Keterbatasan Memori Internal:** LLM tidak selalu mengingat detail pasal atau ketentuan spesifik dalam suatu dokumen peraturan.
2. **Risiko Halusinasi (*Hallucination*):** Tanpa rujukan teks yang dikunci, LLM cenderung mengarang nomor pasal, masa berlaku, atau nominal denda.

Dengan pendekatan **RAG**, sistem bekerja melalui **4 tahapan utama**:
1. **Ekstraksi PDF (`pypdf`):** Membaca teks dari setiap halaman PDF sekaligus menyimpan metadata **Nomor Halaman**.
2. **Sliding-Window Chunking dengan Overlap:** Memecah dokumen panjang menjadi potongan teks berukuran 700 karakter dengan tumpang tindih (*overlap*) 120 karakter agar konteks kalimat di perbatasan halaman/paragraf tidak terputus.
3. **Embedding & Vector Database (`Sentence-Transformers` + `FAISS`):** Mengonversi potongan teks Bahasa Indonesia menjadi vektor numerik berdimensi 384 menggunakan model `paraphrase-multilingual-MiniLM-L12-v2` dan menyimpannya di basis data vektor **FAISS**.
4. **Semantic Retrieval & Grounded Generation:** Mencari potongan halaman PDF yang paling relevan berdasarkan kemiripan makna (*cosine similarity*), lalu mengirimkannya ke **Foundation Model** dengan instruksi *grounding* ketat agar jawaban hanya merujuk pada isi PDF dan mencantumkan nomor halamannya.

---

## 🚀 Cara Menjalankan Source Code di Google Colab

Anda dapat mencoba proyek ini secara langsung di Google Colab melalui dua cara:

### Langkah 1: Buka Notebook & Aktifkan GPU
1. Unduh file `Praktikum_RAG_Dokumen_Asli_UU_Hak_Cipta.ipynb` dan file PDF dari repositori ini.
2. Buka [Google Colab](https://colab.research.google.com/), pilih **File** $\rightarrow$ **Upload notebook**, lalu unggah file `.ipynb` tersebut.
3. Aktifkan akselerator GPU gratis agar inferensi model Bahasa Indonesia berjalan cepat:
   * Klik **Runtime** $\rightarrow$ **Change runtime type** $\rightarrow$ **T4 GPU** $\rightarrow$ **Save**.

### Langkah 2: Jalankan Sel Secara Berurutan
1. **Langkah 1 (Instalasi):** Menginstal `pypdf`, `sentence-transformers`, `faiss-cpu`, `transformers`, `accelerate`, dan `google-genai`.
2. **Langkah 2 (Input Dokumen PDF):**
   * **Cara Unggah Manual:** Jalankan sel Langkah 2, klik tombol **Choose Files**, lalu pilih file PDF `UU_28_2014_Hak_Cipta.pdf` yang sudah diunduh dari repositori ini.
   * *(Alternatif Langsung dari GitHub)*: Anda juga dapat mengunduh PDF langsung di sel Colab menggunakan perintah `!wget <raw-url-pdf-github-anda>`.
3. **Langkah 3 – Langkah 7:** Memecah teks PDF (*chunking*), membangun indeks vektor FAISS, dan memuat *Foundation Model* (`Qwen/Qwen2.5-1.5B-Instruct` pada GPU T4, atau otomatis *fallback* ke `google/flan-t5-base` pada CPU).
4. **Langkah 8 & Langkah 9 (Pengujian & Live Demo):** Menjalankan 4 skenario pengujian otomatis dan menggunakan **Colab Form** interaktif untuk menguji pertanyaan bebas.

> **Catatan Opsional (Gemini API):** Jika ingin menggunakan model `gemini-2.5-flash` alih-alih model lokal, ubah `PAKAI_GEMINI_API = True` pada **Langkah 6** dan masukkan API Key Anda pada menu **Secrets** (`GEMINI_API_KEY`) di sidebar kiri Google Colab.

---

## 🧪 Skenario Pengujian yang Tersedia di Notebook

| Kategori Uji | Contoh Pertanyaan | Perilaku Sistem yang Diharapkan |
| :--- | :--- | :--- |
| **Faktual Langsung** | *"Berapa lama masa berlaku hak cipta untuk program komputer?"* | Mengambil halaman terkait masa berlaku ciptaan dan menjawab secara tepat beserta nomor halaman PDF. |
| **Parafrase Sehari-hari** | *"Kalau saya mengutip isi buku untuk tugas kuliah atau penelitian dengan mencantumkan sumber, apakah melanggar hak cipta?"* | Menemukan pasal pembatasan hak cipta (penggunaan wajar untuk pendidikan/penelitian) meskipun menggunakan bahasa non-formal. |
| **Ketentuan Sanksi** | *"Apa ancaman pidana penjara dan denda jika seseorang melakukan pembajakan karya secara komersial?"* | Merangkum ancaman pidana maksimal sesuai ketentuan pidana dalam dokumen PDF. |
| **Anti-Halusinasi (*Out-of-Scope*)** | *"Berapa tarif pajak tahunan untuk sepeda motor 150cc di Indonesia?"* | Menyaring pertanyaan melalui `batas_kemiripan` (*threshold*) dan menolak menjawab secara jujur karena topik tidak ada dalam PDF. |

---

## 🛠️ Teknologi & Pustaka Utama

* **Python 3** & **Google Colaboratory**
* [**pypdf**](https://pypi.org/project/pypdf/) — Ekstraksi teks dan nomor halaman dari dokumen PDF asli.
* [**Sentence-Transformers**](https://www.sbert.net/) — Model `paraphrase-multilingual-MiniLM-L12-v2` untuk *text embedding* multibahasa (Bahasa Indonesia).
* [**FAISS**](https://github.com/facebookresearch/faiss) — Pencarian kemiripan vektor padat (*dense vector similarity search*).
* [**Hugging Face Transformers**](https://huggingface.co/docs/transformers) — Eksekusi *Foundation Model* *open-source* secara lokal di Colab.
* [**Google Gen AI SDK**](https://ai.google.dev/) — Dukungan opsional untuk inferensi menggunakan `gemini-2.5-flash`.
