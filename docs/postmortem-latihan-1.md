# Postmortem Latihan 1 — Gangguan Database & Alert Error Rate 5xx

- **Tanggal:** 21 Desember 2026
- **Layanan:** `app-24161562005` (Kelompok 2, Codespace `aldilaaa-00`)
- **Peran Latihan:** Operasi (Aldila Hasna Salsabila)
- **Status Akhir:** Container `tb-kel2-db-1` dipulihkan pada `16:09:17`; aturan D.1 tersimpan (`Normal`), transisi `Pending`/`Firing` belum terekam penuh pada jendela uji.

## Ringkasan Kejadian
Pada latihan D.2, container `tb-kel2-db-1` dihentikan pada `15:59:32` dan dinyalakan kembali pada `16:09:17` (durasi gangguan sekitar 9 menit 45 detik) untuk menguji respons aturan alert `Error Rate 5xx > 5% - app-24161562005` di Grafana.

## Linimasa Singkat
- `15:59:32`: `docker compose -f docker-compose.yml -f docker-compose.otel.yml stop db` (`tb-kel2-db-1` berhenti).
- Pengecekan Grafana: aturan aktif di folder `p11-kel2`, grup `p11-alert-5xx` (*evaluation interval* `15m`, *pending period* `30m`), tab `Instances` & `History` belum mencatat transisi saat dicek.
- `16:09:17`: `docker compose -f docker-compose.yml -f docker-compose.otel.yml start db` (`tb-kel2-db-1` kembali aktif).

## Akar Masalah & Faktor Kontribusi
1. Interval evaluasi `15m` dan *pending period* `30m` terlalu panjang untuk menangkap transisi `Pending` → `Firing` → `Normal` dalam simulasi singkat.
2. Ketidakstabilan sesi port `3000`/LGTM di Codespaces dan pemakaian *contact point* `empty` membatasi visibilitas *real-time*.

## Tindak Lanjut (Action Items)
- Memakai grup evaluasi dengan interval lebih cepat pada latihan berikutnya agar transisi status terekam jelas.
- Memastikan *screenshot* `docker compose ps` pada A.2 menampilkan `db` secara utuh dan menambahkan keterangan run gagal pada A.3.

## Budaya Tanpa Menyalahkan (Blameless)
Temuan ini dicatat sebagai bahan perbaikan runbook, konfigurasi alert, dan koordinasi latihan insiden kelompok.
