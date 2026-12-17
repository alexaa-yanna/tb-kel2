# Pengujian Sistem – Toko Batik Online UMKM

## D.1 Tabel 1: Kebutuhan dan Kriteria Lulus

| Kebutuhan (P9) | Skenario Uji | Kriteria Lulus |
|---|---|---|
| Pelanggan dapat melihat dan mencari katalog sekitar 300 produk batik beserta foto dan harga. | Membuka halaman katalog dan mencari produk batik berdasarkan nama. | Katalog menampilkan produk, foto, dan harga. Produk yang dicari ditampilkan sesuai kata kunci. |
| Pelanggan dapat memasukkan produk ke keranjang dan mengubah jumlah pembelian. | Menambahkan produk ke keranjang, kemudian mengubah jumlah pembelian. | Produk berhasil masuk ke keranjang dan jumlah serta total harga diperbarui dengan benar. |
| Pelanggan dapat melakukan pemesanan dan pembayaran melalui payment gateway. | Melakukan pemesanan dan memeriksa respons pembayaran dari payment gateway. | Pesanan tercatat dan status pembayaran sesuai respons payment gateway. |
| Pelanggan dapat memeriksa ongkos kirim berdasarkan alamat tujuan. | Memasukkan alamat tujuan dan meminta perhitungan ongkos kirim. | Ongkos kirim ditampilkan sesuai alamat tujuan. |
| Pegawai dapat mengelola produk, stok, dan pesanan melalui halaman administrasi. | Pegawai menambah atau mengubah produk, stok, dan data pesanan. | Perubahan produk, stok, dan pesanan berhasil disimpan dan ditampilkan dengan benar. |
| Uptime website minimal 99,5% per bulan. | Memantau endpoint /health setiap 5 menit selama minimal 24 jam. | Uptime minimal 99,5%. |
| Latency halaman utama, katalog, dan produk. | Pengujian k6 pada 100 VU sesuai asumsi 1.000 pengguna dengan 10% pengguna bersamaan. | p95 di bawah 3 detik. |
| Sistem dapat pulih setelah terjadi gangguan. | Melakukan pengujian pemulihan sebanyak 3 kali dan mencatat waktu pemulihan. | MTTR kurang dari 5 menit. |

**Catatan:** Target uptime 99,5% berasal dari P9. Target MTTR 5 menit merupakan target pengujian yang perlu dikonfirmasi kelompok. Jumlah VU pengujian dibatasi maksimal 100 sesuai Modul P10.


## D.2 Tabel 2: Hasil Uji Fungsional (compose di Codespaces, 17 Desember 2026)

| ID | Langkah | Diharapkan | Aktual | Status |
|---|---|---|---|---|
| F-01 | Buka halaman utama | 200, judul tampil | 200, judul tampil | Lulus |
| F-02 | Simpan nama "Lia" | 302, nama muncul di daftar | 302, daftar belum dicek | Belum lengkap |
| F-03 | Simpan nama kosong | 400 | 400 | Lulus |
| F-04 | Kirim nama berupa array | 400 | belum diuji | Belum |
| F-05 | Alamat tidak ada | 404 | belum diuji | Belum |
| F-06 | Cek /health | 200 | 200, db ok | Lulus |
| F-07 | /health saat DB mati | 503 | belum diuji | Belum |

## F.3 Tabel 4: Reliability

| Pengukuran | Hasil |
|---|---|
| Waktu pulih uji 1 / 2 / 3 | belum diuji |
| MTTR | belum diuji |
| Kode selain 200 saat deploy | belum diuji |
