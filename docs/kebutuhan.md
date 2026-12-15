# Kebutuhan
# Kebutuhan Sistem · Toko Batik Online UMKM (Kasus No. 2)

## 1. Workload

- **Jenis:** Web, karena sistem digunakan pelanggan untuk melihat katalog batik, mencari produk, memasukkan barang ke keranjang, dan melakukan pemesanan melalui website.
- **Pola beban:** Musiman, karena jumlah pengunjung meningkat pada periode Harbolnas dan menjelang Lebaran.
- **Waktu puncak:** Harbolnas dan menjelang Lebaran, dengan perkiraan peningkatan beban sekitar 5–10 kali dibandingkan kondisi normal.
- **Sumber daya yang paling dulu habis:** CPU, terutama pada database. Hasil pengukuran P8 menunjukkan CPU database mencapai 110,03%, sedangkan CPU aplikasi mencapai 74,80%. Hal ini menunjukkan bahwa database perlu mendapatkan perhatian khusus.
- **Strategi kapasitas:** Menggunakan auto scaling pada aplikasi PaaS ketika jumlah pengunjung meningkat serta menyesuaikan kapasitas database sesuai kebutuhan. Kapasitas dapat diturunkan kembali ketika periode ramai berakhir.

## 2. Asumsi

| Asumsi | Nilai | Sumber / Alasan |
|---|---:|---|
| Jumlah pelanggan awal | 2.000 | Data kasus toko batik |
| Jumlah produk | 300 produk | Asumsi perencanaan karena jumlah produk tidak disebutkan dalam data kasus |
| Pesanan normal | 50 pesanan/hari | Data kasus toko batik |
| Pengguna bersamaan saat puncak | 10% | Asumsi persentase pelanggan aktif secara bersamaan |
| Jeda antar-request | 5 detik | Asumsi jeda interaksi pelanggan |
| Waktu CPU per request | 7,94 ms | Hasil pengukuran P8 |
| RAM aplikasi saat dibebani | 63,97 MiB | Hasil pengukuran Docker Stats P8 |
| CPU aplikasi saat dibebani | 74,80% | Hasil pengukuran Docker Stats P8 |
| CPU database saat dibebani | 110,03% | Hasil pengukuran Docker Stats P8 |
| RAM OS | 500 MiB | Asumsi sesuai modul |
| Data per pengguna per bulan | 0,5 MB | Asumsi data profil dan pesanan |
| Data awal | 150 MB | Asumsi 300 produk × 0,5 MB foto per produk |
| Ukuran halaman | 200 KB | Asumsi ukuran halaman setelah optimasi gambar |
| Headroom | 30% | Cadangan kapasitas untuk mengantisipasi peningkatan beban |

**Perhitungan waktu CPU per request:**

Rumus:

Waktu CPU per request = (CPU aplikasi / 100) / RPS

Perhitungan:

= 0,748 / 94,17

= 0,00794 detik

= **7,94 ms**

## 3. Tabel Kebutuhan

| Kebutuhan | 1.000 pengguna | 10.000 pengguna |
|---|---:|---:|
| Pengguna bersamaan saat puncak | 100 orang | 1.000 orang |
| Request per detik | 20 RPS | 200 RPS |
| Kebutuhan vCPU (+ headroom) | 0,206 → 1 vCPU | 2,064 → 4 vCPU |
| Kebutuhan RAM | 1 GB | 4 × 1 GB |
| Disk 1 tahun (termasuk backup) | ±12,3 GB | ±120,3 GB |
| Bandwidth puncak | 32 Mbps | 320 Mbps |

### Langkah Perhitungan

**1. Pengguna bersamaan**

Rumus:

Pengguna bersamaan = Jumlah pengguna × 10%

Untuk 1.000 pengguna:

1.000 × 10% = **100 orang**

Untuk 10.000 pengguna:

10.000 × 10% = **1.000 orang**

**2. Request per detik (RPS)**

Rumus:

RPS = Pengguna bersamaan / Jeda antar-request

Untuk 1.000 pengguna:

100 / 5 = **20 RPS**

Untuk 10.000 pengguna:

1.000 / 5 = **200 RPS**

**3. Kebutuhan vCPU**

Rumus:

vCPU kerja = RPS × Waktu CPU per request

Untuk 1.000 pengguna:

20 × 0,00794 = 0,1588 vCPU

Dengan headroom 30%:

0,1588 × 1,3 = 0,2064 vCPU

Dibulatkan menjadi **1 vCPU**.

Untuk 10.000 pengguna:

200 × 0,00794 = 1,588 vCPU

Dengan headroom 30%:

1,588 × 1,3 = 2,064 vCPU

Dibulatkan menjadi **4 vCPU** sesuai pilihan kapasitas mesin pada modul.

Untuk perencanaan RAM, diasumsikan kapasitas tersebut dijalankan menggunakan empat instance aplikasi, masing-masing dengan 1 vCPU.

**4. Kebutuhan RAM**

Rumus:

RAM = (RAM aplikasi + RAM OS) × 1,3

Diketahui:

- RAM aplikasi = 63,97 MiB
- RAM OS = 500 MiB
- Headroom = 30%

Perhitungan:

(63,97 + 500) × 1,3 = 733,16 MiB

Dibulatkan menjadi **1 GB per instance**.

- 1.000 pengguna: 1 instance × 1 GB = **1 GB**.
- 10.000 pengguna: 4 instance × 1 GB = **4 GB**.

**5. Kebutuhan disk selama satu tahun**

Rumus:

Disk = Data awal + (Jumlah pengguna × Data per pengguna per bulan × 12)

Hasilnya dikalikan dua untuk menyediakan ruang backup.

Untuk 1.000 pengguna:

150 MB + (1.000 × 0,5 MB × 12)

= 6.150 MB

Dengan backup:

6.150 × 2 = 12.300 MB

= **±12,3 GB**

Untuk 10.000 pengguna:

150 MB + (10.000 × 0,5 MB × 12)

= 60.150 MB

Dengan backup:

60.150 × 2 = 120.300 MB

= **±120,3 GB**

**6. Kebutuhan bandwidth puncak**

Rumus:

Bandwidth = RPS × Ukuran halaman × 8

Ukuran halaman diasumsikan sebesar 200 KB.

Untuk 1.000 pengguna:

20 × 200 KB × 8 = **32 Mbps**

Untuk 10.000 pengguna:

200 × 200 KB × 8 = **320 Mbps**

Catatan: Bandwidth tersebut merupakan estimasi kebutuhan transfer pada beban puncak, bukan hasil pengukuran jaringan P8.

## 4. Target Layanan

- **Uptime:** 99,5% per bulan sebagai target ketersediaan layanan website.
- **Latency:** p95 halaman utama, katalog, dan halaman produk di bawah 3 detik.

Target tersebut digunakan sebagai sasaran pengujian dan evaluasi layanan. Pencapaiannya bergantung pada kemampuan provider, aplikasi, database, dan jaringan.

## 5. Kebutuhan Fungsional

1. Pelanggan dapat melihat dan mencari katalog sekitar 300 produk batik beserta foto dan harga.
2. Pelanggan dapat memasukkan produk ke keranjang dan mengubah jumlah pembelian.
3. Pelanggan dapat melakukan pemesanan dan pembayaran melalui payment gateway.
4. Pelanggan dapat memeriksa ongkos kirim berdasarkan alamat tujuan.
5. Pegawai dapat mengelola produk, stok, dan pesanan melalui halaman administrasi.
