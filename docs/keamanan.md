# Evaluasi keamanan · Kelompok 2 · 2026-12-28 (P12)
Alat: Trivy 0.76.0, composer 2.10.3, PHPStan 2.3.1, Semgrep 1.182.1

## 6. Risiko yang diterima
| Temuan | Keputusan | Alternatif ditolak | Akibat | Tinjau ulang |
|---|---|---|---|---|
| T-04: password latihan di docker-compose.yml, k8s/app.yaml, stack.yml | Terima risiko. Hanya untuk lab, tidak dipakai di layanan lain | Memindahkan ke .env dan Kubernetes Secret sekarang | Password latihan terbaca di repo publik | P13 |
| AWS-0089: logging bucket nonaktif | Terima risiko. Bucket latihan tanpa data pribadi | Mengaktifkan access logging | Akses ke bucket tidak tercatat | Sebelum dipakai di cloud sungguhan |
| AWS-0132: tanpa customer managed key | Terima risiko. KMS berbayar | Memakai customer managed key | Kunci dikelola provider | Sebelum menyimpan data asli |

Catatan: alarm palsu index.php baris 7 (komentar contoh). AWS-0090 tidak termasuk risiko yang diterima: versioning diperbaiki di P14.
Bagian 1–5 dan 7 dilengkapi menyusul.