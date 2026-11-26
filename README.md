# PATRA PKL CCTV Dataset

Dataset hasil panen otomatis (`CCTV-Harvester`) + auto-labeling Gemini untuk fine-tuning deteksi PKL sudut *high-angle* CCTV pada proyek **PATRA**.

## Isi Repository
- `images/` — **33 gambar** frame CCTV terdeteksi PKL (format JPG).
- `labels/` — **33 file anotasi YOLO** yang berpasangan dengan `images/`.
- `data.yaml` — Konfigurasi 6 sub-kelas PATRA (`Emperan`, `Gerobak`, `Panggul`, `Payung`, `Sepeda-motor`, `Terpal`). *(Saat training `AI-Patra/yolo.py`, default `single_cls=True` otomatis menggabungkan ke-6 kelas menjadi 1 kelas `PKL`.)*
- `previews/` — **33 gambar visualisasi bounding box** untuk pengecekan cepat secara visual *(jangan ikut dimasukkan ke data training / upload training Roboflow)*.
- `negatif_bersih/` — **11 gambar 0-PKL** + label kosong (`images/` & `labels/`), opsional untuk ditambahkan sebagai *background negative* agar mengurangi *false positive*.

## Cara Pakai Cepat
```bash
git clone https://github.com/enricokeanan-ship-it/patra-dataset-pkl.git
```

Untuk training langsung dengan `AI-Patra/yolo.py`, gabungkan isi `images/` dan `labels/` (serta opsional sebagian `negatif_bersih/`) ke folder `train/` dataset PATRA tanpa menyentuh `valid/` dan `test/`.
