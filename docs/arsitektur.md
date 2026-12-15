
# Arsitektur Sistem Toko Batik Online

## 1. Konteks Sistem

Toko Batik Online merupakan sistem yang digunakan oleh UMKM untuk memasarkan dan menjual produk batik melalui website. Pelanggan dapat melihat katalog produk, memilih barang, memasukkan produk ke keranjang, melakukan pemesanan, dan menyelesaikan pembayaran secara online. Pemilik toko menggunakan sistem untuk mengelola informasi produk dan pesanan pelanggan. Sistem juga terhubung dengan layanan pihak ketiga untuk memproses pembayaran dan memeriksa biaya pengiriman. Arsitektur dirancang menggunakan layanan cloud agar mudah dikelola, dapat menyesuaikan kebutuhan, dan sesuai dengan anggaran UMKM.

## 2. Dokumen Terkait

- [Dokumen Kebutuhan](kebutuhan.md)
- [Keputusan Solusi Cloud](keputusan.md)
- [Architecture Decision Records](adr/)

## 3. D.1 Diagram Konteks (C4 Level 1)

Diagram konteks menggambarkan hubungan antara pengguna, sistem Toko Batik Online, dan layanan eksternal yang digunakan oleh sistem.

```mermaid
flowchart LR
    pelanggan["Pelanggan<br/>Melihat katalog, memilih produk,<br/>memesan, dan membayar"]
    pemilik["Pemilik Toko<br/>Mengelola produk dan<br/>pesanan pelanggan"]

    sistem["Sistem Toko Batik Online<br/>Sistem penjualan produk batik<br/>berbasis website"]

    payment["Payment Gateway<br/>Memproses pembayaran"]
    ongkir["Layanan Cek Ongkir<br/>Menyediakan informasi<br/>biaya pengiriman"]

    pelanggan -- "Melihat produk dan melakukan pemesanan" --> sistem
    pemilik -- "Mengelola produk dan pesanan" --> sistem

    sistem -- "Mengirim permintaan dan menerima status pembayaran" --> payment
    sistem -- "Meminta informasi biaya pengiriman" --> ongkir

    classDef kita fill:#0B1250,stroke:#0B1250,color:#fff
    classDef luar fill:#EEF0F8,stroke:#8A8FA0,stroke-dasharray: 5 5

    class sistem kita
    class payment,ongkir luar
```

## 4. D.2 Diagram Container (C4 Level 2)

Diagram container menggambarkan komponen utama sistem beserta teknologi dan layanan cloud yang digunakan berdasarkan keputusan solusi cloud kelompok.

```mermaid
flowchart LR
    pengguna["Pelanggan dan Pemilik Toko<br/>Browser"]

    subgraph aws["AWS Public Cloud - Jakarta (ap-southeast-3)"]
        aplikasi["Aplikasi Web<br/>PHP - PaaS"]

        database[("Database<br/>Amazon RDS PostgreSQL")]

        storage[("Penyimpanan Foto Produk<br/>Amazon S3")]

        aplikasi -- "SQL melalui TLS" --> database
        aplikasi -- "S3 API melalui HTTPS" --> storage
    end

    payment["Sistem Luar<br/>Payment Gateway"]
    ongkir["Sistem Luar<br/>Layanan Cek Ongkir"]

    pengguna -- "HTTPS" --> aplikasi

    aplikasi -- "API HTTPS - Pembayaran" --> payment
    aplikasi -- "API HTTPS - Cek Ongkir" --> ongkir

    classDef luar fill:#EEF0F8,stroke:#8A8FA0,stroke-dasharray: 5 5

    class payment,ongkir luar
```

## 5. Penjelasan Arsitektur

Arsitektur Toko Batik Online menggunakan model deployment public cloud dengan provider Amazon Web Services (AWS) pada region Jakarta (ap-southeast-3). Pemilihan solusi PaaS mengikuti hasil matriks keputusan kelompok.

Komponen utama arsitektur terdiri dari:

1. **Aplikasi Web PHP (PaaS)**  
   Digunakan untuk menjalankan aplikasi Toko Batik Online yang menyediakan katalog produk, keranjang belanja, pemesanan, dan pengelolaan produk serta pesanan.

2. **Amazon RDS PostgreSQL**  
   Digunakan sebagai database terkelola untuk menyimpan data produk, pelanggan, pesanan, dan transaksi yang diperlukan oleh aplikasi.

3. **Amazon S3**  
   Digunakan untuk menyimpan foto produk batik agar penyimpanan file gambar terpisah dari database.

4. **Payment Gateway**  
   Merupakan sistem eksternal yang digunakan untuk memproses pembayaran pelanggan dan memberikan informasi status pembayaran kepada aplikasi.

5. **Layanan Cek Ongkir**  
   Merupakan sistem eksternal yang digunakan aplikasi untuk memperoleh informasi biaya pengiriman berdasarkan layanan pengiriman yang tersedia.

Komunikasi antara pengguna dan aplikasi menggunakan HTTPS. Aplikasi berkomunikasi dengan database melalui SQL yang dilindungi TLS, sedangkan akses penyimpanan foto menggunakan S3 API melalui HTTPS. Integrasi dengan payment gateway dan layanan cek ongkir dilakukan melalui API HTTPS.

Dengan rancangan ini, sistem diharapkan dapat mendukung kebutuhan penjualan online UMKM, memisahkan penyimpanan data dan file, serta memanfaatkan layanan cloud yang mudah dikelola.
