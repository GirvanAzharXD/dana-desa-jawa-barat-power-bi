# Dana Desa Jawa Barat 2024 — Dashboard Power BI

Dashboard interaktif untuk menjawab satu pertanyaan: **apakah Dana Desa yang lebih besar berarti kemiskinan yang lebih rendah?**

Analisis mencakup 19 kabupaten/kota penerima Dana Desa di Jawa Barat pada tahun 2024 (18 kabupaten dan Kota Banjar), menggabungkan data pagu dan realisasi Dana Desa dari DJPK Kementerian Keuangan dengan data tingkat kemiskinan dari BPS.

## Temuan Utama

**1. Dana terkonsentrasi, penyaluran hampir sempurna.**
Total Dana Desa Jawa Barat 2024 sebesar Rp6.331,12 miliar dan 99,91% sudah tersalurkan. Sepuluh kabupaten teratas menerima Rp4,34 triliun (68,6% dari total), dan Kab. Bogor sendiri menerima Rp610,67 miliar atau hampir sepersepuluh dari seluruh dana.
*Recommended action:* DPMD Provinsi Jawa Barat memprioritaskan pendampingan dan evaluasi penyaluran di Kab. Subang dan Kab. Bogor, dua wilayah dengan realisasi terendah (99,52% dan 99,55%) yang menyisakan dana tertahan sekitar Rp1,36 miliar dan Rp2,73 miliar, agar sisa itu tidak terulang pada tahun berikutnya.

**2. Dana yang lebih besar tidak selalu berarti kemiskinan yang lebih rendah.**
Indramayu, Kuningan, dan Cirebon menerima dana di atas rata-rata tetapi tingkat kemiskinannya juga di atas rata-rata. Indramayu tertinggi dengan 11,93%, sementara Kab. Bekasi terendah dengan 4,80%. Rata-rata kemiskinan 19 wilayah adalah 8,84%.
*Recommended action:* Bappeda dan Dinas Sosial Provinsi Jawa Barat memprioritaskan program pengentasan kemiskinan terpadu di Indramayu, Kuningan, dan Cirebon, dengan penurunan persentase penduduk miskin sebagai indikator keberhasilan.

**3. Ringkasan prioritas keputusan.**
Prioritas pendampingan penyaluran: Kab. Subang dan Kab. Bogor. Prioritas evaluasi kemiskinan: Indramayu, Kuningan, dan Cirebon. Prioritas pengawasan: Kab. Bogor sebagai penerima terbesar (Rp610,67 miliar). Sebanyak 13 dari 19 wilayah mencapai realisasi 100%.

## Tampilan Dashboard

### Halaman 1 — Overview
! [Overview](screenshots/01-overview.png)

### Halaman 2 — Dana vs Kemiskinan
! [Dana vs Kemiskinan](screenshots/02-dana-vs-kemiskinan.png)

### Halaman 3 — Peringkat dan Ringkasan Keputusan
! [Peringkat](screenshots/03-peringkat.png)

## Sumber Data

- **DJPK Kementerian Keuangan**, Portal Data SIKD: pagu dan realisasi Dana Desa per kabupaten/kota, tahun 2024.
- **BPS**, *Data dan Informasi Kemiskinan Kabupaten/Kota Tahun 2024* (Katalog 3205014), berdasarkan Susenas Maret 2024: persentase dan jumlah penduduk miskin per kabupaten/kota.

## Tools dan Metode

- **Excel** untuk pengumpulan dan pembersihan data awal.
- **Power Query** untuk transformasi dan pembentukan tabel dimensi.
- **Power BI Desktop** untuk pemodelan dan visualisasi, dengan model bintang sederhana: satu tabel dimensi kabupaten/kota dan dua tabel fakta (Dana Desa dan kemiskinan).
- **DAX** untuk measure total pagu, total realisasi, persentase realisasi, rata-rata kemiskinan, dan format tampilan kartu KPI.

## Isi Repo

- `Dana_Desa_Jabar_2024.pbix` — file dashboard Power BI, buka dengan Power BI Desktop.
- `Dana_Desa_Jabar_2024.pdf` — ekspor PDF tiga halaman dashboard.
- `Dana_Desa_Jabar_2024-2.xlsx` — data gabungan Dana Desa dan kemiskinan 19 kabupaten/kota.
- `screenshots/` — tangkapan layar tiga halaman dashboard.

## Keterbatasan

- Analisis berada pada level kabupaten/kota, bukan level desa, sehingga ketimpangan antar desa di dalam satu kabupaten tidak terlihat.
- Data hanya mencakup tahun 2024, jadi hubungan dana dan kemiskinan yang ditampilkan bersifat potret satu tahun, bukan bukti sebab akibat.
- Rata-rata kemiskinan dihitung sebagai rata-rata sederhana antar wilayah, bukan rata-rata tertimbang jumlah penduduk.