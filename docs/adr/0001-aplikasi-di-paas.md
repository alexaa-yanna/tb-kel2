# 0001 · Aplikasi toko batik dijalankan di PaaS
Status: Diterima · Tanggal: 2026-12-16

## Konteks
Toko batik UMKM dikelola 3 pegawai tanpa staf IT dengan anggaran kecil. Bebannya musiman: kondisi normal ±1.000 pengguna (20 RPS, 1 instance 1 vCPU / 1 GB) dan puncak Harbolnas/Lebaran ±10.000 pengguna (200 RPS, 4 instance), naik 5–10 kali. Target layanan 99,5% uptime per bulan dan p95 < 3 detik. Kriteria berbobot tertinggi adalah Biaya (30), disusul Keahlian tim (25). Aplikasi sudah dikemas sebagai container (Dockerfile P7).

## Keputusan
Kami memilih PaaS di public cloud (padanan: AWS Elastic Beanstalk; pembanding Google App Engine) dengan nilai matriks 4,35, tertinggi dari empat alternatif.

## Alternatif yang ditolak
- Serverless (3,70): aplikasi harus ditulis ulang menjadi fungsi (waktu rilis 2, keahlian tim 3).
- VM / IaaS (2,50): patch OS dan kapasitas puncak diurus manual, padahal tidak ada staf IT (keahlian tim 2, skalabilitas 2, keamanan 2).
- Kubernetes terkelola (2,40): ada biaya klaster tetap ±73 USD/bulan dan butuh admin klaster (biaya 2, keahlian tim 1).

## Konsekuensi
- (+) Rilis cepat karena image P7 tinggal di-deploy, tanpa admin server, kapasitas naik-turun mengikuti musim.
- (+) Biaya rata-rata ±Rp 1,33 juta/bulan (normal ±Rp 1,12 juta, puncak ±Rp 3,64 juta; AWS Pricing Calculator Jakarta, kurs Rp 18.421). Biaya Kubernetes dan Serverless di matriks hanya perkiraan, bukan hasil kalkulator.
- (+) Uji kepekaan kokoh: bobot Biaya digeser ke 40 atau 20, PaaS tetap menang (4,25 dan 4,45). Pemenang baru berganti bila bobot Keahlian tim turun ±22 poin, yang tidak realistis untuk tim tanpa staf IT.
- (-) Kendali atas OS terbatas dan konfigurasi PaaS spesifik provider (lock-in sedang).
- (-) Exit plan: aplikasi sudah berupa container (Dockerfile P7) dengan manifest k8s/app.yaml (P8), sehingga bisa dipindah ke provider lain atau Kubernetes tanpa menulis ulang kode.
