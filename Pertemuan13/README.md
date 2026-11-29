# Pertemuan 13: Hands-On Reverse Proxy (NginxProxy & HalimunProxy)

Materi lengkap ada di [`Pertemuan13.md`](../Pertemuan13.md).

Dua lab terpisah, masing-masing punya compose file sendiri di `HandsOnServerProxy/`:

## NginxProxy

```bash
git clone https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank.git
cd Network-Security-Course-Bank/HandsOnServerProxy/NginxProxy
docker compose up -d --build
```

Buka `http://localhost:8080`.

## HalimunProxy

Jalankan setelah NginxProxy di-`down` (keduanya memakai port 8080):

```bash
cd ../../HandsOnServerProxy/HalimunProxy
docker compose up -d --build
```

Login Basic Auth: `admin` / `admin`.

## Cleanup

```bash
docker compose down -v
```

Jalankan di folder lab yang sedang aktif.

Repository: https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank
