# 🧱 Pertemuan 14: Firewalling with iptables

## Daftar Isi
0. [Setup Lab](#0-setup-lab)
1. [Apa itu Firewall?](#1-apa-itu-firewall)
2. [Mengenal iptables: Tables & Chains](#2-mengenal-iptables-tables--chains)
3. [Arsitektur Paket dalam iptables](#3-arsitektur-paket-dalam-iptables)
4. [Hands-On: Konfigurasi Dasar (Drop & Accept)](#4-hands-on-konfigurasi-dasar-drop--accept)
5. [Hands-On: Membatasi Akses Port Spesifik](#5-hands-on-membatasi-akses-port-spesifik)
6. [Hands-On: Rate Limiting & Proteksi DoS](#6-hands-on-rate-limiting--proteksi-dos)
7. [Persistence: Menyimpan Aturan iptables](#7-persistence-menyimpan-aturan-iptables)
8. [Latihan Mandiri](#8-latihan-mandiri)

---

## 0. Setup Lab

```bash
git clone https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank.git
cd Network-Security-Course-Bank/Labs

docker compose -f docker-compose-p14.yml up -d
docker compose -f docker-compose-p14.yml ps
```

Tunggu sampai `target-fw` statusnya `Up` — compose otomatis menginstall `iptables`, `nginx`, dan tools pendukung di dalam container ini (±1-2 menit di percobaan pertama, perlu internet). Setelah install selesai, Nginx otomatis start di port 80 dalam container.

**Verifikasi sebelum mulai:**

```bash
# Dari host, pastikan web server target sudah hidup
docker compose -f docker-compose-p14.yml exec attacker-fw bash -c "apt-get update -qq && apt-get install -y -qq curl iputils-ping > /dev/null; curl -s -o /dev/null -w '%{http_code}\n' http://172.25.0.10"
# Harus menampilkan: 200
```

Container yang dipakai:
| Container | IP | Role |
| :-------- | :- | :--- |
| `attacker-fw` | 172.25.0.5 | Kali — mengirim ping/scan |
| `target-fw` | 172.25.0.10 | Ubuntu — tempat kita atur `iptables` |

Semua perintah `iptables` di bawah dijalankan **di dalam `target-fw`**:
```bash
docker compose -f docker-compose-p14.yml exec target-fw bash
```
Dan semua perintah `ping`/`curl` dari sisi penyerang dijalankan **di dalam `attacker-fw`** (buka terminal baru):
```bash
docker compose -f docker-compose-p14.yml exec attacker-fw bash
```

---

## 1. Apa itu Firewall?

Firewall adalah pengawal keamanan jaringan yang memantau dan mengontrol lalu lintas jaringan masuk dan keluar berdasarkan aturan keamanan yang ditentukan.

**Fungsi Utama:**
- Membatasi akses ke layanan yang tidak perlu.
- Mencegah serangan malware/Scanning.
- Mengatur segmentasi jaringan.

---

## 2. Mengenal iptables: Tables & Chains

Linux menggunakan framework **Netfilter** melalui utility `iptables`.

### 2.1 Tables
1. **Filter**: Tabel default untuk filtering paket.
2. **NAT**: Untuk Network Address Translation (routing).
3. **Mangle**: Untuk modifikasi header paket.

### 2.2 Chains (Alur)
- **INPUT**: Paket yang ditujukan ke server sendiri.
- **FORWARD**: Paket yang hanya lewat server (routing).
- **OUTPUT**: Paket yang keluar dari server sendiri.

---

## 3. Arsitektur Paket dalam iptables

```mermaid
graph LR
    A[Incoming Packet] --> B{INPUT Chain}
    B -->|Accept| C[Application]
    B -->|Drop| D[Packet Lost]
    B -->|Reject| E[ICMP Error Sent]
    
    C --> F{OUTPUT Chain}
    F --> G[Outgoing Packet]
```

---

## 4. Hands-On: Konfigurasi Dasar (Drop & Accept)

### 4.1 Cek Aturan Saat Ini
```bash
# Di dalam container target-fw
iptables -L -n -v
```
Di awal, semua chain (`INPUT`, `FORWARD`, `OUTPUT`) policy-nya `ACCEPT` dan belum ada rule — artinya semua trafik masih bebas lewat.

### 4.2 Blokir Ping (ICMP)
```bash
# Terminal 1 (attacker-fw): coba ping dulu SEBELUM diblokir -> harus berhasil
ping -c 3 172.25.0.10
```

```bash
# Terminal 2 (target-fw): blokir ICMP
iptables -A INPUT -p icmp -j DROP
```

```bash
# Kembali ke Terminal 1 (attacker-fw), ping lagi -> seharusnya 100% packet loss
ping -c 3 172.25.0.10
```

### 4.3 Menghapus Aturan
```bash
# Hapus aturan di chain INPUT urutan ke-1
iptables -D INPUT 1
```

---

## 5. Hands-On: Membatasi Akses Port Spesifik

Kita ingin server hanya bisa diakses via HTTP (Port 80), sedangkan port lain ditutup. Server web (`nginx`) di `target-fw` sudah berjalan sejak container start (lihat section 0).

**Sebelum apply rule — test dulu semua port terbuka:**
```bash
# Di attacker-fw
curl -s -o /dev/null -w "Port 80: %{http_code}\n" http://172.25.0.10
nc -zv 172.25.0.10 22 2>&1   # port 22 tidak ada service, tapi connection masih "terlihat" oleh network
```

**Apply rule di `target-fw`:**
```bash
# 1. Izinkan koneksi loopback (Localhost)
iptables -A INPUT -i lo -j ACCEPT

# 2. Izinkan koneksi establish (yang sudah berjalan)
iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT

# 3. Izinkan port 80 (HTTP)
iptables -A INPUT -p tcp --dport 80 -j ACCEPT

# 4. Blokir SEMUA yang lain (Default Policy)
iptables -P INPUT DROP
```

**Verifikasi dari `attacker-fw`:**
```bash
curl -s -o /dev/null -w "Port 80: %{http_code}\n" http://172.25.0.10   # masih 200, port 80 di-ACCEPT
ping -c 2 172.25.0.10                                                  # timeout, ICMP ikut terkena DROP policy
```

**Peringatan:** Di server remote (VPS/lab real yang bukan container latihan ini), selalu izinkan port SSH (22) dulu SEBELUM mengubah policy `INPUT` ke `DROP` — kalau tidak, Anda akan terkunci dari server Anda sendiri dan hanya bisa diperbaiki lewat console provider.

---

## 6. Hands-On: Rate Limiting & Proteksi DoS

Mencegah serangan Brute Force atau Flooding.

### 6.1 Membatasi Paket ICMP
```bash
# Izinkan ping maksimal 1 paket per detik
iptables -A INPUT -p icmp -m limit --limit 1/s -j ACCEPT
iptables -A INPUT -p icmp -j DROP
```

### 6.2 Proteksi Port Scanning
```bash
# Deteksi port scan dan log ke syslog
iptables -A INPUT -p tcp --tcp-flags ALL NONE -j LOG --log-prefix "NULL_SCAN: "
iptables -A INPUT -p tcp --tcp-flags ALL NONE -j DROP
```

---

## 7. Persistence: Menyimpan Aturan iptables

Aturan `iptables` akan hilang saat reboot. Untuk menyimpannya:

```bash
# Install tool persistence (non-interaktif supaya tidak muncul dialog "Save rules?")
DEBIAN_FRONTEND=noninteractive apt-get install -y iptables-persistent

# Simpan manual
mkdir -p /etc/iptables
iptables-save > /etc/iptables/rules.v4
```

---

## 8. Latihan Mandiri

### Latihan 1: SSH Hardening dengan iptables
Buatlah aturan `iptables` yang hanya memperbolehkan akses SSH (Port 22) dari IP spesifik (IP container Kali Anda). Cobalah akses dari container lain, seharusnya gagal.

### Latihan 2: Sinkronisasi Default Policy
Diskusikan perbedaan antara menggunakan `DROP` dan `REJECT`. Kapan sebaiknya kita menggunakan salah satunya dari sudut pandang keamanan?

---

## Cleanup

```bash
cd Labs
docker compose -f docker-compose-p14.yml down -v
```

---

## 📚 Repository
GitHub: https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank

Lab compose: `Labs/docker-compose-p14.yml`
