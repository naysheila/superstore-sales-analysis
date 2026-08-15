superstore sales analysis

deskripsi:
project ini menganalisis data penjualan Superstore untuk menemukan pola profitabilitas berdasarkan diskon, kategori produk, region , dan segmen customer. Tujuannya untuk memberikan rekomendasi kebijakan diskon yang lebih tepat sasaran bagi perusahaan.

Tools:
- Python: Pandas untuk data cleaning & analysis, Jupyter Notebook
- MySQL: penyimpanan data & validasi ulang insight dengan SQL
- excel: PivotTable & Dashboard untuk visualisasi

Alur analisis:
1. data collection: dataset sample Superstore (9994 baris, 13 kolom) dari Kaggle
2. Data cleaning: menghapus 17 baris data duplikat, verifikasi tidak ada missing values
3. Database: Load data bersih ke MYSQL, validasi ulang insight menggunakan query SQL
4. visualization: membuat dashboard interaktif dengan PivotTable dan PivotChart di Excel

Insight Utama
1. Titik Kritis diskon
   diskon di atas 30% secara konsisten menyebabkan kerugian rata-rata. di bawah itu (0-20%), transaksi masih menghasilkan         profit positif.
2. toleransi diskon berbeda per kategori produk
   setiap sub category memiliki "titik aman" diskon yang berbeda, tergantung margin awal produknya:
   - tahan diskon tinggi (aman hingga 30-40%: Copiers, Machines
   - sensitif, cepat rugi (aman di 0-10%): Tables, Binders, Art
3. performa regional
   region West memiliki rata-rata profit tertinggi (33.93) sementara Central terendah (17.10). ini dipengaruhi khusus oleh performa rendah segmen customer di region tersebut
4. kombinasi region-segment terbaik
   Est-Home office merupakan kombinasi paling menguntungkan (53.44 rata-rata profit), jauh diatas rataa-rata keseluruhan

dashboard excel
<img width="672" height="742" alt="image" src="https://github.com/user-attachments/assets/8182b7b1-5d3a-4715-a019-4ee637ee02c3" />

file dalam repo:
- 'analisis_superstore_clean.ipynb' : Notebook analisis Python (EDA, cleaning, koneksi database)
- 'SampleSuperstore.csv': dataset asli
- 'superstore_clean.xlsx': dashboard excel dengan PivotTable & Chart

rekomendasi bisnis
perusahaan sebaiknya menetapkan batas diskon maksimal per kategori produk, bukan kebijakan diskon seragam untuk semua produk. kategori dengan margin tipis (Tables, Binders) perlu kebijakan diskon yang lebih ketat dibanding kategori dengan margin besar (Copiers, Machines)
