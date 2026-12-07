# Panduan kerja proyek ShuffleNetV2

Baca [README.md](README.md) untuk urutan notebook 01–20, lokasi artefak, dan hasil acuan. Sebelum mengubah satu tahap, periksa sel yang menghasilkan keluarannya dan notebook berikutnya yang membaca keluaran tersebut.

## Lingkungan dan dependensi

Jalankan notebook dari direktori utama dengan Jupyter pada lingkungan Python 3.12 di `.venv`. Kelola paket dengan uv. Catat setiap dependensi langsung di [requirements.in](requirements.in), lalu perbarui [requirements.txt](requirements.txt) agar seluruh pustaka yang dipasang tercantum beserta versinya.

```sh
uv pip compile --python .venv/bin/python requirements.in -o requirements.txt
uv pip sync --python .venv/bin/python requirements.txt
```

## Protokol eksperimen

- Gunakan [manifest audit](audit/split_manifest.csv) dan [pemetaan kelas](audit/class_to_idx.json) untuk semua tahap. Pergantian seed pelatihan tetap memakai pembagian data yang sama.
- Gunakan `train_internal` untuk melatih bobot dan `valid_internal` untuk pemilihan hiperparameter serta checkpoint berdasarkan top-1. Ambil macro-F1 dari checkpoint yang sama.
- Bandingkan E1–E7 pada lebar x1.0 dengan seed 42, 43, dan 44. Laporkan rata-rata dan simpangan baku sampel. Catat hasil TL x2.0 dalam konteks penyetelan lebar H4a.
- Pada E8, kunci checkpoint sebelum evaluasi pada `test_final`. Pada E9, cocokkan hash checkpoint dengan [protokol E8](e8/locked_protocol.json) dan gunakan sampel berstrata tiga citra per kelas dengan seed 2026.
- Pertahankan hasil acuan saat mengulang pelatihan. [Notebook 20](20_rangkuman_akhir.ipynb) mengharapkan satu ringkasan per tahap. Jika ada beberapa run, pilih dan catat run sumber secara eksplisit.

## Verifikasi perubahan

Jalankan notebook yang diubah secara berurutan dari kernel baru. Contoh berikut mengeksekusi pilot dan menulis kembali keluarannya. Gunakan salinan kerja terpisah jika hasil pilot acuan perlu dipertahankan.

```sh
.venv/bin/jupyter-nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=-1 02_pilot_shufflenet.ipynb
```

Periksa jumlah citra dan urutan kelas untuk perubahan data, perangkat dan memori untuk pilot, serta seed, metrik, dan identitas checkpoint untuk perubahan pelatihan. Saat merevisi laporan, cocokkan tabel, grafik, dan kesimpulan dengan hasil notebook 20. Gunakan persen untuk top-1, poin persentase untuk selisih top-1, dan skala 0–1 untuk macro-F1.
