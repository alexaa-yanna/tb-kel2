# Toko Batik Online UMKM · Kelompok 2 (Kasus No. 2)

Sistem toko online untuk UMKM batik dengan 3 pegawai tanpa staf IT: katalog produk berfoto, keranjang, pembayaran lewat payment gateway, dan cek ongkos kirim.

## Anggota
| NIM | Nama | Peran (Tabel 0) |
|-----|------|-----------------|
| 24161562030 | Lia Hikmatul Maula | Analis kebutuhan |
| 24161562036 | Mahya Dina | Penulis ADR / koordinator |
| 24161562005 | Aldila Hasna Salsabila | Perancang diagram |
| 24161562032 | Fakhroni Achmadi | Analis solusi & biaya |

## Aplikasi dasar
Buku tamu dari repo cc-24161562036-app milik Mahya Dina, dipilih karena sudah berjalan dengan docker compose (P7) dan manifest Kubernetes (P8) sudah disiapkan. 

## Cara menjalankan
- Docker compose (P7): `docker compose up -d --build`, buka localhost:8080
- Kubernetes (P8): manifest di `k8s/`

## Dokumen desain
- [Kebutuhan](docs/kebutuhan.md) · [Keputusan](docs/keputusan.md)
- [Arsitektur](docs/arsitektur.md) · [ADR](docs/adr/)
- Deploy otomatis ke Railway lewat GitHub Actions.
