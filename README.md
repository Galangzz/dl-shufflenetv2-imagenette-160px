# Klasifikasi Imagenette 160 piksel dengan ShuffleNetV2

Tugas akhir Deep Learning Kelompok 07, Universitas Negeri Surabaya. Proyek ini membandingkan pelatihan ShuffleNetV2 dari nol (Base) dan fine-tuning bobot ImageNet (TL), lalu menguji pengaruh augmentasi, modul atensi, dan distilasi pada klasifikasi sepuluh kelas.

**Untuk membaca hasil**, buka [notebook rangkuman](20_rangkuman_akhir.ipynb) atau [laporan Word](final_report/Laporan_Tugas_Akhir_ShuffleNetV2_Imagenette.docx). Notebook sudah menyimpan tabel dan grafik hasil eksekusi.

## Menjalankan proyek

Lingkungan eksperimen menggunakan Linux x86_64, Python 3.12, JupyterLab, dan uv. Dari direktori utama proyek, siapkan lingkungan baru dengan perintah berikut. Jika `.venv` sudah tersedia, mulai dari perintah kedua.

```sh
uv venv --python 3.12 .venv
uv pip sync --python .venv/bin/python requirements.txt
.venv/bin/jupyter-lab
```

Pilih kernel Python dari lingkungan proyek. Untuk memeriksa perangkat yang terlihat oleh PyTorch, jalankan:

```sh
.venv/bin/python -c "import torch; print(torch.__version__, torch.cuda.get_device_name(0) if torch.cuda.is_available() else 'CPU')"
```

Eksperimen acuan menggunakan RTX 3050 Laptop GPU. Untuk reproduksi awal, jalankan [notebook audit](01_audit_imagenette.ipynb) dari atas ke bawah. Notebook ini mengambil arsip Imagenette bila diperlukan, memeriksa checksum, lalu membuat manifest dan pemetaan kelas. Unduhan awal dataset serta bobot pralatih memerlukan akses jaringan jika berkas belum tersedia di cache. Setelah audit, jalankan [pilot 50 batch](02_pilot_shufflenet.ipynb) untuk memeriksa waktu dan memori pada perangkat yang digunakan.

## Peta eksperimen

| Notebook | Pertanyaan atau keluaran |
| --- | --- |
| 01–02 | Audit data dan split, pemeriksaan keluaran model, lalu pilot pelatihan. |
| 03–05 · H1 | Pemilihan laju belajar untuk Base dan TL serta weight decay. |
| 06–07 · H2–H3 | Perbandingan ukuran batch dan batas epoch dengan early stopping. |
| 08–10 · H4 | Penyaringan empat lebar model, konfirmasi finalis pada tiga seed, lalu perbandingan stage standar dan kustom. |
| 11–13 · E1–E3 | Base tanpa augmentasi, TL tanpa augmentasi, dan TL dengan augmentasi. |
| 14–17 · E4–E7 | Penambahan MDC, Coordinate Attention, distilasi dari guru ResNet50, dan alternatif EDCA. |
| [18 · E8](18_e8.ipynb) | Penguncian checkpoint dan uji ketahanan terhadap derau Gaussian, rotasi, serta perubahan kecerahan. |
| [19 · E9](19_e9.ipynb) | Grad-CAM++ untuk 30 citra uji, tiga per kelas, dengan seed 2026. |
| [20 · Rangkuman](20_rangkuman_akhir.ipynb) | Tabel lintas eksperimen, grafik perbandingan, dan kesimpulan. |

Jalankan notebook menurut nomor untuk mereproduksi rangkaian dari awal. Untuk mengulang pelatihan sambil mempertahankan hasil acuan, gunakan direktori kerja terpisah. Notebook 20 mengharapkan tepat satu berkas `*/summary.json` per tahap H1–H4 dan E1–E7. Beberapa percobaan pada direktori tahap yang sama perlu dipilih secara eksplisit sebelum digabungkan.

## Hasil dan protokol evaluasi

[Manifest audit](audit/split_manifest.csv) menetapkan 8.522 citra latih, 947 citra validasi internal, dan 3.925 citra uji akhir. Penyetelan dan pemilihan checkpoint menggunakan top-1 validasi internal. E1–E7 memakai lebar x1.0 pada seed 42, 43, dan 44.

| Evaluasi | Top-1 | Macro-F1 |
| --- | ---: | ---: |
| E3, validasi internal, rata-rata ± simpangan baku tiga seed | 96,09% ± 0,56 poin | 0,9606 ± 0,0056 |
| E8, checkpoint E3 seed 44, uji bersih | 94,85% | 0,9483 |
| E8, checkpoint yang sama, derau Gaussian σ = 0,10 | 69,45% | 0,6772 |

E3 (TL dengan augmentasi) memperoleh rata-rata tertinggi di antara tujuh ablasi x1.0. Pada penyetelan lebar H4a, TL x2.0 mencapai 97,82% pada validasi. Kedua hasil menjawab pertanyaan eksperimen yang berbeda.

- **Penyetelan dan ablasi:** setiap direktori tahap menyimpan hasil per percobaan di bawah `run_*/`. [Grafik ablasi](final_report/e1_e7_ablation.png) merangkum perbandingan E1–E7.
- **Uji akhir:** [protokol penguncian](e8/locked_protocol.json) mencatat identitas checkpoint. [Metrik E8](e8/metrics.csv) merinci setiap kondisi uji.
- **Interpretasi:** [panel pertama](e9/panel_01.png) dan [panel kedua](e9/panel_02.png) menampilkan citra asli, peta aktivasi, dan overlay. [Daftar sampel](e9/samples.json) menghubungkan panel dengan citra sumber.

Panduan untuk mengubah notebook, dependensi, atau hasil eksperimen ada di [AGENTS.md](AGENTS.md).
