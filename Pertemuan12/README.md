# Pertemuan 12: Setup VPS & Konfigurasi Nginx

Materi lengkap ada di [`Pertemuan12.md`](../Pertemuan12.md).

Pertemuan ini punya dua jalur:
- **Jalur A — VPS real** (berbayar, section 2 di `Pertemuan12.md`)
- **Jalur B — Docker lokal** (gratis, default untuk latihan)

## Jalankan Lab (Jalur B)

```bash
git clone https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank.git
cd Network-Security-Course-Bank
docker run -d --name netsec-nginx -p 8080:80 nginx:alpine
docker exec -it netsec-nginx sh
```

## Cleanup

```bash
docker rm -f netsec-nginx
```

Repository: https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank
