# Pertemuan 11: CVE & CVSS

Materi lengkap ada di [`Pertemuan11.md`](../Pertemuan11.md).

## Jalankan Lab

Pertemuan ini memakai lab yang sama dengan Pertemuan 9 dan 10:

```bash
git clone https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank.git
cd Network-Security-Course-Bank/Labs
docker compose -f docker-compose-p9.yml up -d
docker compose -f docker-compose-p9.yml exec attacker-web bash
```

## Cleanup

```bash
docker compose -f docker-compose-p9.yml down -v
```

Repository: https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank
