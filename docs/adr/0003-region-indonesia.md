# 0003 · Provider AWS di region Jakarta (ap-southeast-3)
Status: Diterima · Tanggal: 2026-12-16

## Konteks
Toko batik adalah UMKM swasta (lingkup privat). Menurut PP 71/2019 Pasal 21, sistem privat boleh berada di luar negeri asal pengawasan tetap efektif, jadi region Indonesia bukan syarat wajib dan tidak ada alternatif yang GUGUR. Data pribadi pelanggan tetap tunduk pada UU PDP dan PP 33/2026 (berlaku 16 Januari 2027): transfer ke luar negeri bertingkat dan kegagalan pelindungan harus diberitahukan paling lambat 3 × 24 jam. Pelanggan berada di Indonesia dengan target p95 < 3 detik, dan toko wajib terdaftar sebagai PSE privat sebelum dibuka.

## Keputusan
Kami memilih public cloud AWS di region Jakarta (ap-southeast-3), dengan Google Cloud asia-southeast2 (Jakarta) sebagai pembanding.

## Alternatif yang ditolak
Alternatif di bawah tidak dinilai di matriks C.
- Region luar negeri (mis. Singapura): diperbolehkan untuk lingkup privat, tetapi menambah persyaratan transfer data pribadi ke luar negeri dan latensi ke pelanggan lebih tinggi.
- Google Cloud asia-southeast2: sama-sama di Jakarta dan layak. Dijadikan pembanding karena estimasi biaya dan padanan PaaS disusun di AWS.
- On-premise: butuh hardware dan perawatan, tidak sesuai anggaran dan kemampuan tim UMKM tanpa staf IT.

## Konsekuensi
- (+) Latensi rendah untuk pelanggan, dan data berada di dalam negeri sehingga pengawasan dan penanganan insiden lebih mudah.
- (-) Ketergantungan pada satu provider (lock-in); exit plan seperti ADR 0001.
- (-) Pendaftaran PSE privat tetap wajib sebelum toko dibuka, apa pun provider dan regionnya.
- (-) Ini rancangan untuk toko batik. Lingkungan latihan Tugas Besar (laptop, kind, layanan gratis) hanya memakai data contoh dan tidak memuat data pribadi pelanggan sungguhan, dan tidak ada resource AWS yang dibuat.
