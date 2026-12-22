# Runbook · Alert: error rate 5xx > 5% (pending 30 s)

Pemilik: Kelompok 2 · Diperbarui: 2026-12-22

Grafana: Alerting › Alert rules › p11-kel2 › Error Rate 5xx > 5% - app-24161562005

Aturan alert: error rate 5xx di atas 5% (jendela 1 menit), dievaluasi tiap 10 detik, pending period 30 detik. Runbook ini berlaku untuk insiden "aplikasi toko batik gagal melayani permintaan".

## 1. Gejala dan dasbor

- Alert berstatus Pending lalu Firing di Grafana
- /health menjawab 503; halaman / menjawab 500
- Uji kelompok (D.2): db mati JAM_DB_MATI -> Pending +.. s -> Firing +.. s (isi dari hasil D.2 yang sudah diulang)

## 2. Cek cepat (<= 5 menit)

```bash
curl -s -o /dev/null -w "%{http_code}\n" $URL/health
docker compose ps                  # lab: db Up (healthy)?
docker compose logs app --tail 20  # lab: PHP Fatal error / SQLSTATE?
```

- Production (Railway): buka tab Logs pada layanan app; ada SQLSTATE atau "connection refused"?
- Production (Railway): tab Deployments, apakah ada deploy dalam 1 jam terakhir? Cek juga tab Actions di GitHub.
- Grafana: panel p95 dan error rate 5xx, naik sejak jam berapa?

## 3. Mitigasi (jika ... maka ...)

- Jika db mati (container db Stopped atau /health 503 dengan SQLSTATE) maka nyalakan db (lab: `docker compose start db`), tunggu /health menjawab 200.
- Jika ada deploy kurang dari 1 jam sebelum error mulai maka rollback (langkah 5).
- Jika log menunjukkan variabel lingkungan atau secret hilang maka periksa daftar Variables di Railway (sebut nama secret-nya saja, jangan menempel nilainya) dan isi ulang lewat pemilik akun.
- Jika semua cek di atas normal tetapi error tetap tinggi maka eskalasi (langkah 4).

## 4. Eskalasi

- 15 menit belum pulih -> panggil IC (Lia Hikmatul Maula) lewat grup WA kelompok
- Data pribadi pengguna terdampak? -> IC (Lia Hikmatul Maula) memutuskan, Komunikasi (Mahya Dina) menulis pemberitahuan

## 5. Rollback

- Railway: deploy ulang tag image sebelumnya (tab Deployments, pilih deployment terakhir yang sehat)
- Pulih bila /health menjawab 200 dan alert kembali Normal

## Peran saat latihan insiden

| Peran | Nama |
|---|---|
| IC (komandan, menetapkan SEV) | Lia Hikmatul Maula |
| Operasi (satu-satunya yang mengubah sistem) | Aldila Hasna Salsabila |
| Komunikasi | Mahya Dina |
| Notulis / fasilitator | Fakhroni Achmadi |