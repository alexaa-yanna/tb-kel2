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

Sumber biaya: AWS Pricing Calculator, region Asia Pacific (Jakarta), 15 Desember 2026.
- Estimasi normal: https://calculator.aws/#/estimate?id=cee8efd6a40fc86afd9e80b565a9753569a2687b
- Estimasi puncak: https://calculator.aws/#/estimate?id=cb16ec0f6789b91883158398367cef8b2750d13b

Catatan: t3.micro (2 vCPU, 1 GiB) dipakai sebagai padanan 1 vCPU / 1 GB. Database normal memakai db.t3.small dengan storage 20 GB (minimum kalkulator; kebutuhan 12,3 GB), puncak memakai db.t3.medium dengan storage 120 GB, keduanya Single-AZ. Transfer keluar normal 40 GB dihitung manual (±0,132 USD/GB ≈ 5,28 USD) karena belum ada di estimasi normal. Biaya rata-rata/bulan = (11 × normal + 1 × puncak) ÷ 12, mencakup komputasi, database, storage, dan transfer keluar.

Kurs: 1 USD = Rp 18.421 (JISDOR Bank Indonesia, 14 Desember 2026). Catatan: JISDOR untuk Selasa, 15 Desember 2026 belum dipublikasikan karena baru dirilis Bank Indonesia sekitar pukul 15.00 WIB.

| Alternatif | Layanan + padanan (2 provider) | Biaya normal (USD) | Biaya puncak (USD) | Rata-rata/bulan (USD) | Rata-rata/bulan (Rp) | Lolos? |
|---|---|---|---|---|---|---|
| ALT 1: VM / IaaS | AWS EC2 · Google Compute Engine | 60,61 | 197,47 | ±72 | ±Rp 1,33 juta | Lolos |
| ALT 2: PaaS | AWS Elastic Beanstalk (biaya = EC2 di bawahnya) · Google App Engine | 60,61 | 197,47 | ±72 | ±Rp 1,33 juta | Lolos |
| ALT 3: Kubernetes terkelola | AWS EKS · Google GKE | ±163 (perkiraan) | ±309 (perkiraan) | ±175 | ±Rp 3,23 juta | Lolos |
| ALT 4: Serverless | AWS Lambda · Google Cloud Run functions | ±53 (perkiraan) | ±196 (perkiraan) | ±65 | ±Rp 1,20 juta | Lolos |

Sebagai gambaran untuk PaaS: biaya normal ±Rp 1,12 juta/bulan dan biaya bulan puncak ±Rp 3,64 juta/bulan.

ALT 1 dan ALT 2 dari kalkulator AWS. ALT 3 dan ALT 4 adalah perkiraan berdasarkan harga publik (biaya klaster EKS ±73 USD/bulan ditambah node; Lambda dan API Gateway untuk ±1 juta dan ±10 juta request), bukan hasil kalkulator. Database, storage, dan transfer sama untuk semua alternatif, sehingga pembeda biaya ada di komputasi dan biaya tetap.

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
- **Biaya:** harga sewa VM sama dengan PaaS (±72 USD/bulan), tetapi biaya totalnya lebih tinggi karena kapasitas puncak harus disiapkan manual dan ada waktu admin untuk patch OS (3); PaaS auto scaling dan bisa turun di luar musim (4); K8s ada biaya klaster tetap ±73 USD/bulan dan node minimum (2); serverless bayar per pemakaian (4).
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
