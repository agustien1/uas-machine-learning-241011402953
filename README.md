# UAS Machine Learning – K-Means, PCA, & Q-Learning

- **Nama** : Agustien Eka Suci Calista
- **NIM** : 241011402953
- **Kelas** : Reg B /  (coret salah satu)
- **random_state** : 53

## Ringkasan Hasil

### Bagian A – K-Means (Kopi_Data.csv)
- Inertia K=4 bergantung inisialisasi: 23,691 (terbaik), 45,792, 105,248 (local minimum). `kmeans_best` memilih 23,691.
- **K terpilih = 4** (elbow di K=4; silhouette tertinggi **0,6325**).
- Segmen: premium (24 pelanggan), jarang & hemat (30), harian hemat (35), reguler menengah (31).
- Pelanggan paling meragukan: **P5** (selisih jarak ke dua centroid terdekat 0,169).

### Bagian B – PCA + K-Means (Smartphone_Data.csv)
- Explained variance: PC1 44,52%, PC2 34,43%; 2 komponen = **78,95%**; ≥80% butuh **3 komponen** (85,81%).
- **K terpilih = 4** pada data PCA (silhouette **0,7101**).
- Segmen: Entry-level (30), Mid-range ringkas (32), Gaming/baterai jumbo (30), Flagship (28).
- Hanya **2 dari 120** HP yang berbeda cluster antara model PCA dan 7 fitur.
- HP baru: H1 Entry-level, H2 Flagship, H3 Gaming/baterai jumbo, H4 Mid-range ringkas.

### Bagian C – Q-Learning (Maze_Map.csv)
- Jalur manual: lewat lumpur 8 langkah (reward +4); memutar 10 langkah (reward +11).
- Random agent: 52 goal, 916 hole, 32 time out dari 1000 episode.
- Training 500 episode: reward rata-rata −48,5 (50 pertama) → +10,66 (50 terakhir).
- Jalur yang dipelajari: 10 langkah, tanpa lumpur, total reward **+11**.
- Reward lumpur −1/−2 → lewat lumpur; −5/−10 → memutar. Titik impas total reward: −3.
- alpha 0,01 gagal mencapai G; epsilon_decay 0,999 membuat reward training rendah.

### Bonus
Hasil sklearn identik untuk scaler, PCA, dan K-Means kopi; K-Means smartphone beda 1 data.

## Isi Repositori
`README.md`, `tugas_UAS.ipynb`, `Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv`
