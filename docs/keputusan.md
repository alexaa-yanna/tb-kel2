# Keputusan Solusi · Toko Batik Online UMKM (Kelompok 2, Kasus 2)

## 1. Cek regulasi (syarat wajib dulu)

| Pertanyaan | Kasus kami | Regulasi → perlakuan |
|---|---|---|
| Ada data pribadi? | Ya: nama, alamat, HP pelanggan | UU PDP 27/2022 + PP 33/2026 → masuk bobot kepatuhan |
| Instansi pemerintah? | Tidak (UMKM swasta) | PP 71/2019 Pasal 21 → region luar negeri boleh, tidak ada alternatif GUGUR |
| Kesehatan atau bank? | Tidak | Permenkes / POJK tidak berlaku |
| Dibuka online? | Ya | Daftar PSE privat (Permenkominfo 5/2020 jo. 10/2021) → langkah wajib sebelum buka, tidak membedakan alternatif |

Kesimpulan: tidak ada syarat wajib yang menggugurkan alternatif. Data kartu pembayaran diurus payment gateway, bukan oleh sistem kami. Kepatuhan UU PDP (dasar pemrosesan, rencana notifikasi kegagalan pelindungan paling lambat 3 × 24 jam) menjadi kriteria berbobot.

## 2. Alternatif

Dasar ukuran dari `kebutuhan.md`: kondisi normal ≈ 1.000 pengguna (1 instance, 1 vCPU, 1 GB; disk 12,3 GB) dan puncak Harbolnas/Lebaran ≈ 10.000 pengguna (4 instance × 1 vCPU, 1 GB; disk 120,3 GB; bandwidth 320 Mbps).

Asumsi tambahan kelompok C (bukan dari `kebutuhan.md`):
- Database terkelola: normal 1 vCPU / 2 GB, puncak 2 vCPU / 4 GB. Dasarnya P8: database memakai 110,03% CPU pada 94,17 RPS (±11,7 ms per request), sehingga pada 20 RPS butuh ±0,23 vCPU dan pada 200 RPS ±2,3 vCPU, ditambah headroom.
- Transfer keluar: ±40 GB/bulan normal, ±400 GB/bulan puncak.
- Object storage foto produk: 5 GB.
- Puncak dianggap 1 bulan per tahun; sisanya 11 bulan normal.
- Biaya = rata-rata tahunan: (11 × normal + 1 × puncak) ÷ 12, mencakup komputasi, database, storage, dan transfer keluar. Sumber: kalkulator harga resmi, region Jakarta, kurs 1 USD = Rp … (isi).

| Alternatif | Layanan + padanan (2 provider) | Biaya normal | Biaya puncak | Rata-rata/bulan | Lolos? |
|---|---|---|---|---|---|
| ALT 1: VM / IaaS | AWS EC2 · Google Compute Engine | … | … | … | Lolos |
| ALT 2: PaaS | AWS Elastic Beanstalk · Google App Engine | … | … | … | Lolos |
| ALT 3: Kubernetes terkelola | AWS EKS · Google GKE | … | … | … | Lolos |
| ALT 4: Serverless | AWS Lambda · Google Cloud Run functions | … | … | … | Lolos |

## 3. Kriteria dan bobot (total 100)

| Kriteria | Bobot |
|---|---|
| Biaya | 30 |
| Keahlian tim | 25 |
| Skalabilitas | 15 |
| Kepatuhan | 10 |
| Keamanan | 10 |
| Waktu rilis | 10 |
| **Total** | **100** |

Bobot tertinggi: **Biaya**, karena UMKM beranggaran kecil dan beban sepi di luar musim, sehingga membayar kapasitas yang menganggur langsung memberatkan. Keahlian tim berada di urutan kedua karena 3 pegawai tidak punya staf IT untuk merawat server. Target uptime 99,5% (±3,6 jam mati per bulan) dan p95 < 3 detik dari `kebutuhan.md` dipertimbangkan pada kriteria Skalabilitas dan Keamanan.

## 4. Matriks keputusan (skor 1–5)

| Kriteria | Bobot | ALT 1 VM | ALT 2 PaaS | ALT 3 K8s | ALT 4 Serverless |
|---|---|---|---|---|---|
| Biaya | 30 | 3 | 4 | 2 | 4 |
| Keahlian tim | 25 | 2 | 5 | 1 | 3 |
| Skalabilitas | 15 | 2 | 4 | 5 | 5 |
| Kepatuhan | 10 | 3 | 4 | 3 | 4 |
| Keamanan | 10 | 2 | 4 | 3 | 4 |
| Waktu rilis | 10 | 3 | 5 | 2 | 2 |
| Nilai total | 100 | 2,50 | 4,35 | 2,40 | 3,70 |

Alasan skor:
- **Biaya:** VM bayar 24 jam walau sepi (3); PaaS bisa diskalakan turun di luar musim (4); K8s ada biaya klaster dan node minimum (2); serverless bayar per pemakaian (4).
- **Keahlian tim:** VM harus patch OS sendiri (2); PaaS cukup unggah aplikasi (5); K8s butuh admin klaster (1); serverless butuh aplikasi ditulis ulang menjadi fungsi (3).
- **Skalabilitas:** lonjakan 5–10× saat Harbolnas/Lebaran: VM manual (2); PaaS auto scaling (4); K8s dan serverless sangat elastis (5).
- **Kepatuhan:** PaaS dan serverless mengelola patch dan enkripsi bawaan (4); VM dan K8s bergantung konfigurasi sendiri (3).
- **Keamanan:** VM patch manual (2); layanan terkelola lebih aman secara bawaan (4); K8s kompleks (3).
- **Waktu rilis:** aplikasi P7 sudah berupa container, jadi PaaS tinggal deploy (5); VM butuh setup server (3); K8s butuh setup klaster (2); serverless butuh penulisan ulang (2).

## 5. Uji kepekaan

| Skenario | PaaS | Serverless | Pemenang |
|---|---|---|---|
| Dasar | 4,35 | 3,70 | PaaS |
| Biaya 40 (Keahlian 20, Waktu rilis 5) | 4,25 | 3,85 | PaaS |
| Biaya 20 (Keahlian 30, Waktu rilis 15) | 4,45 | 3,55 | PaaS |

Pemenang tidak berganti pada geseran bobot ±10 poin. Pemenang baru berganti bila bobot Keahlian tim turun ±22 poin dan dipindah ke Skalabilitas (25 → ±3), geseran yang tidak realistis untuk tim tanpa staf IT. Jadi keputusan ini kokoh.

## 6. Keputusan

- Alternatif: **PaaS** (alasan: (1) nilai tertinggi 4,35; (2) tanpa admin server, cocok untuk 3 pegawai tanpa staf IT; (3) bisa diskalakan naik-turun mengikuti musim Harbolnas/Lebaran dan hemat di luar musim).
- Model deployment: **public cloud**.
- Provider & region: **AWS, Jakarta** (kode region: `ap-southeast-3`). Pembanding: Google Cloud `asia-southeast2`. Dipilih di Indonesia agar latensi pelanggan rendah dan pengawasan data tetap mudah (PP 71/2019 Pasal 21 tidak mewajibkan untuk lingkup privat).
- Risiko lock-in & exit plan: konfigurasi PaaS spesifik provider. Exit plan: aplikasi sudah dikemas sebagai container (Dockerfile P7) dan manifest `k8s/app.yaml` (P8), sehingga bisa dipindah ke provider lain atau ke Kubernetes tanpa menulis ulang kode.
- Ditinjau ulang bila: pesanan naik 10× lipat dari rencana, biaya bulanan melewati anggaran, atau toko mulai menyimpan data yang diatur lebih ketat.
