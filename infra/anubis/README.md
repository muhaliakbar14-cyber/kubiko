# Anubis: anti-bot untuk pdf.kubiko.my.id

```
pengunjung → Caddy (VPS) → Anubis (:8889) → Stirling PDF
```

Semua pengunjung menyelesaikan teka-teki proof-of-work sekali, tanpa password. Aturan bawaan Anubis meloloskan permintaan yang tidak cocok aturan apa pun, jadi `botPolicy.yaml` mewajibkannya untuk semua path.

## Pasang

1. Di compose Stirling, ubah port host dari `8889:8080` menjadi `8890:8080`.
2. Sesuaikan nama network eksternal di `docker-compose.yml` dengan network tempat Stirling berjalan.
3. Jalankan `docker compose up -d` di folder ini.

Caddy tidak perlu diubah karena Anubis mengambil alih port 8889.

## Kembali seperti semula

`docker compose down` di folder ini, kembalikan port Stirling ke `8889:8080`, lalu `docker compose up -d` pada compose Stirling.

## Batasan

- Bot yang memakai browser sungguhan masih bisa lolos.
- Kunci tanda tangan dibuat acak, jadi setelah restart pengunjung mendapat teka-teki lagi.
