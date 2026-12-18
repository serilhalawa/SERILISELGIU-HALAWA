# UAS Machine Learning – Seriliselgiu Halawa

- **Nama:** Seriliselgiu Halawa
- **NIM:** 241011400460
- **Kelas:** Reg B
- **Random state:** 60 (dua digit terakhir NIM)

## Ringkasan hasil

### Bagian A – K-Means Clustering (data pelanggan kedai kopi)
- Jumlah data: 120 pelanggan.
- Jumlah cluster yang dipilih: **K = 4**.
- Silhouette score terbaik: **0,6325**.
- Inertia model akhir: **23,6910**.
- Cluster ditafsirkan sebagai pelanggan aktif bernilai tinggi, kasual hemat, rutin hemat, dan sesekali premium.
- Pelanggan baru yang paling dekat dengan batas dua cluster adalah **P5**, dengan selisih jarak dua centroid terdekat sekitar **0,1689**.

### Bagian B – PCA + K-Means (data smartphone)
- Jumlah data: 120 smartphone dengan 7 fitur.
- Tiga komponen PCA menyimpan **85,81%** variasi data.
- Dua komponen pertama menyimpan **78,95%** variasi data.
- Jumlah cluster yang dipilih pada ruang PCA: **K = 4**.
- Silhouette score pada ruang PCA: **0,7101**.
- Setelah label cluster disejajarkan, terdapat **2 smartphone** yang berbeda kelompok antara model PCA 2 komponen dan model 7 fitur.

### Bagian C – Q-Learning (labirin)
- Random agent (1.000 episode): 39 mencapai goal, 943 jatuh ke hole, dan 18 time out.
- Q-Learning: rata-rata reward 50 episode pertama **-49,56**, sedangkan 50 episode terakhir **9,98**.
- Jalur policy akhir: **10 langkah**, total reward **11**, dan tidak melewati lumpur.
- Reward lumpur titik impas untuk dua jalur manual: **-3**.

## Isi repositori

- `tugas_UAS.ipynb` – notebook yang telah dijalankan dan berisi kode, output, grafik, serta analisis.
- `Kopi_Data.csv` – dataset pelanggan kedai kopi.
- `Smartphone_Data.csv` – dataset spesifikasi smartphone.
- `Maze_Map.csv` – peta labirin untuk Q-Learning.

## Cara menjalankan

1. Pastikan semua file CSV berada dalam folder yang sama dengan `tugas_UAS.ipynb`.
2. Buka notebook menggunakan Jupyter Notebook, JupyterLab, atau Google Colab.
3. Jalankan seluruh sel dari atas ke bawah (*Run All*).
4. Library utama: `numpy`, `pandas`, dan `matplotlib`. Bagian bonus menggunakan `scikit-learn` hanya untuk perbandingan.
