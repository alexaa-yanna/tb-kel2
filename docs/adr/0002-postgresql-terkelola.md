# 0002 · Data memakai PostgreSQL terkelola, foto produk di object storage
Status: Diterima · Tanggal: 2026-12-16

## Konteks
Sistem menyimpan data pelanggan (nama, alamat, HP), produk, dan pesanan yang saling berelasi. Kebutuhan disk 1 tahun ±12,3 GB (1.000 pengguna) sampai ±120,3 GB (10.000 pengguna), sudah termasuk backup. Pada pengukuran P8, CPU database (110,03%) lebih cepat habis daripada CPU aplikasi (74,80%). Aplikasi dasar sudah memakai PostgreSQL. Di P8 (B.8), database yang berjalan di Pod tanpa volume kehilangan seluruh data saat dimatikan, dan tim toko tidak punya admin database.

## Keputusan
Kami memakai Amazon RDS for PostgreSQL (Single-AZ): db.t3.small saat normal dan db.t3.medium saat puncak. Foto produk disimpan di Amazon S3, bukan di database.

## Alternatif yang ditolak
Alternatif di bawah tidak dinilai di matriks C, sehingga alasan penolakannya ditulis tanpa skor.
- PostgreSQL dijalankan sendiri (di VM atau container): backup, patch, dan pemulihan menjadi tugas 3 pegawai tanpa staf IT, dan P8 menunjukkan data hilang bila tidak ada volume.
- Database NoSQL (mis. DynamoDB): data pelanggan dan pesanan bersifat relasional, dan kode aplikasi harus ditulis ulang.
- Foto di dalam database: memperbesar database yang sudah menjadi sumber daya paling cepat habis.

## Konsekuensi
- (+) Backup dan patch dikelola provider, dan kapasitas bisa dinaikkan saat Harbolnas/Lebaran.
- (+) PostgreSQL standar, sehingga data bisa dipindah ke provider lain lewat dump.
- (-) Database menyala sepanjang bulan dan biayanya tetap, walau toko sepi.
- (-) Single-AZ: gangguan zona atau pemeliharaan bisa membuat toko mati sementara. Risiko terhadap target 99,5% ini diterima dengan sadar demi biaya, dan ditinjau ulang (ke Multi-AZ) bila toko tidak lagi toleran terhadap gangguan.
