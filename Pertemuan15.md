# 👁️ Pertemuan 15: IDS dengan Snort

## Daftar Isi
0. [Setup Lab](#0-setup-lab)
1. [Apa itu IDS (Intrusion Detection System)?](#1-apa-itu-ids-intrusion-detection-system)
2. [Arsitektur Snort](#2-arsitektur-snort)
3. [Mode Operasi Snort](#3-mode-operasi-snort)
4. [Anatomi Rules Snort](#4-anatomi-rules-snort)
5. [Hands-On: Instalasi & Konfigurasi Dasar Snort](#5-hands-on-instalasi--konfigurasi-dasar-snort)
6. [Hands-On: Menulis Custom Rules (Nmap & Brute Force)](#6-hands-on-menulis-custom-rules-nmap--brute-force)
7. [Hands-On: Analisis Alert Snort](#7-hands-on-analisis-alert-snort)
8. [Latihan Mandiri](#8-latihan-mandiri)

---

## 0. Setup Lab

```bash
git clone https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank.git
cd Network-Security-Course-Bank/Labs

docker compose -f docker-compose-p15.yml up -d
docker compose -f docker-compose-p15.yml ps
```

Tunggu `target-ids` sampai statusnya `Up` (±1-2 menit di percobaan pertama — compose menginstall paket `snort` otomatis, termasuk **preseed jawaban HOME_NET** supaya instalasi tidak hang menunggu dialog interaktif).

**Verifikasi instalasi Snort berhasil:**
```bash
docker compose -f docker-compose-p15.yml exec target-ids snort -V
```
Harus menampilkan versi Snort (bukan error "command not found").

Container yang dipakai:
| Container | IP | Role |
| :-------- | :- | :--- |
| `attacker-ids` | 172.26.0.5 | Kali — sumber serangan (nmap, dll) |
| `target-ids` | 172.26.0.10 | Ubuntu + Snort — sistem yang kita pantau |

Semua perintah `snort` dijalankan **di dalam `target-ids`**:
```bash
docker compose -f docker-compose-p15.yml exec target-ids bash
```
Semua perintah serangan dijalankan **di dalam `attacker-ids`** (buka terminal baru):
```bash
docker compose -f docker-compose-p15.yml exec attacker-ids bash
apt-get update -qq && apt-get install -y -qq nmap > /dev/null
```

---

## 1. Apa itu IDS (Intrusion Detection System)?

**IDS** adalah sistem yang memantau trafik jaringan atau aktivitas sistem untuk mendeteksi aktivitas mencurigakan atau serangan yang sedang berlangsung.

**Perbedaan IDS vs IPS:**
- **IDS (Detection)**: Hanya mendeteksi dan memberi alert.
- **IPS (Prevention)**: Mendeteksi dan melakukan aksi blokir secara otomatis.

---

## 2. Arsitektur Snort

Snort adalah IDS/IPS open-source paling populer di dunia. Komponen utamanya:
1. **Packet Decoder**: Mengambil paket dari interface jaringan.
2. **Preprocessor**: Merapikan paket sebelum dianalisis (misal: HTTP dynamic decoding).
3. **Detection Engine**: Mencocokkan paket dengan database rules (aturan).
4. **Logging & Alerting**: Mengeluarkan hasil deteksi ke file log atau dashboard.

---

## 3. Mode Operasi Snort

- **Sniffer Mode**: Membaca paket dan menampilkan di layar (seperti tcpdump).
- **Packet Logger Mode**: Mencatat semua paket ke dalam folder log.
- **IDS Mode**: Mencocokkan paket dengan aturan dan mengeluarkan alert.

---

## 4. Anatomi Rules Snort

Struktur dasar sebuah rule:
`[Action] [Protocol] [Src IP] [Src Port] -> [Dst IP] [Dst Port] (Options)`

**Contoh:**
`alert icmp any any -> any any (msg:"Ping Terdeteksi"; sid:1000001; rev:1;)`

---

## 5. Hands-On: Instalasi & Konfigurasi Dasar Snort

Snort **sudah terinstall otomatis** di container `target-ids` sejak [section 0](#0-setup-lab). Masuk ke container-nya:

```bash
docker compose -f ../Labs/docker-compose-p15.yml exec target-ids bash

# Cek versi (konfirmasi instalasi berhasil)
snort -V

# Jalankan sniffer mode (akan terus menampilkan paket live, Ctrl+C untuk stop)
snort -v -i eth0
```

Buka terminal lain, masuk ke `attacker-ids`, lalu `ping -c 3 172.26.0.10` — paket ICMP akan langsung muncul di layar sniffer Snort.

---

## 6. Hands-On: Menulis Custom Rules (Nmap & Brute Force)

Kita akan membuat aturan sendiri di file `/etc/snort/rules/local.rules`.

### 6.1 Deteksi Nmap Stealth Scan
```bash
# Tambahkan ke local.rules
alert tcp any any -> $HOME_NET any (msg:"Nmap Stealth Scan Detected"; flags:S; sid:1000002;)
```

### 6.2 Deteksi SSH Brute Force
```bash
# Deteksi 5 attempt dalam 60 detik
alert tcp any any -> $HOME_NET 22 (msg:"SSH Brute Force Attempt"; detection_filter:track by_src, count 5, seconds 60; sid:1000003;)
```

---

## 7. Hands-On: Analisis Alert Snort

1. **Jalankan Snort dengan local.rules** (di dalam `target-ids`):
```bash
snort -A console -q -c /etc/snort/snort.conf -i eth0
```
Biarkan terminal ini terbuka (Snort berjalan di foreground, menampilkan alert secara real-time).

2. **Lakukan Serangan dari `attacker-ids`** (terminal lain):
```bash
nmap -sS 172.26.0.10
```

3. **Lihat Output di Snort**:
Akan muncul alert: `[**] [1:1000002:0] Nmap Stealth Scan Detected [**]`

> **Troubleshooting:** Kalau Snort langsung keluar dengan error `ERROR: Can't find default policy ...` atau tidak ada alert sama sekali, cek dulu `cat /etc/snort/rules/local.rules` — pastikan rule dari section 6 benar-benar tersimpan (gunakan `echo '...' >> /etc/snort/rules/local.rules`, bukan `>` yang menimpa isi file).

---

## 8. Latihan Mandiri

### Latihan 1: Deteksi HTTP Attack
Buatlah rule Snort untuk mendeteksi serangan SQL Injection sederhana yang mengandung kata kunci `UNION SELECT` di dalam request HTTP.

### Latihan 2: Snort sebagai IPS (Inline Mode)
Pelajari tentang mode **DAQ (Data Acquisition)** yang memungkinkan Snort berjalan secara inline untuk memblokir paket (IPS), bukan hanya memberi alert.

---

## Cleanup

```bash
cd Labs
docker compose -f docker-compose-p15.yml down -v
```

---

## 📚 Repository
GitHub: https://github.com/Muhammad-Ikhwan-Fathulloh/Network-Security-Course-Bank

Lab compose: `Labs/docker-compose-p15.yml`
