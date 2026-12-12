# Panduan Praktikum Final Jaringan Komputer
# Bagian B — Implementasi Fisik

> **Dokumen ini khusus untuk sesi praktikum offline menggunakan perangkat fisik.**
>
> Panduan ini berfokus pada MikroTik RouterBOARD, switch Mercusys, PC/laptop Windows sebagai client, laptop manajemen, dan VM Ubuntu sebagai SRV-Yan.
>
> **Prefix jaringan kelompok:** `192.191.0.0/22`  
> **Zona DNS:** `netics.org`  
> **IP SRV-Yan:** `192.191.2.130`  
> **Durasi pengerjaan:** 2 jam  
> **Waktu penilaian asisten:** 30 menit setelah pengerjaan

---

## Daftar Isi

1. [Tujuan dan Batas Panduan](#1-tujuan-dan-batas-panduan)
2. [Perangkat dan Pembagian Tugas](#2-perangkat-dan-pembagian-tugas)
3. [Topologi Fisik](#3-topologi-fisik)
4. [Pemetaan Kabel dan Port](#4-pemetaan-kabel-dan-port)
5. [Rancangan IP yang Digunakan](#5-rancangan-ip-yang-digunakan)
6. [Urutan Pengerjaan Fisik](#6-urutan-pengerjaan-fisik)
7. [Tahap 1 — Persiapan dan Reset RouterBOARD](#7-tahap-1--persiapan-dan-reset-routerboard)
8. [Tahap 2 — Membuat Jaringan Backbone untuk Manajemen](#8-tahap-2--membuat-jaringan-backbone-untuk-manajemen)
9. [Tahap 3 — Memasang dan Memeriksa Semua Kabel](#9-tahap-3--memasang-dan-memeriksa-semua-kabel)
10. [Tahap 4 — Konfigurasi IP pada R1, R2, dan R3](#10-tahap-4--konfigurasi-ip-pada-r1-r2-dan-r3)
11. [Tahap 5 — Konfigurasi DHCP Server](#11-tahap-5--konfigurasi-dhcp-server)
12. [Tahap 6 — Menyiapkan VM Ubuntu SRV-Yan dan Static Lease](#12-tahap-6--menyiapkan-vm-ubuntu-srv-yan-dan-static-lease)
13. [Tahap 7 — Konfigurasi OSPF](#13-tahap-7--konfigurasi-ospf)
14. [Tahap 8 — Menghubungkan WAN ITS dan Mengaktifkan NAT](#14-tahap-8--menghubungkan-wan-its-dan-mengaktifkan-nat)
15. [Tahap 9 — Konfigurasi DNS BIND pada Ubuntu](#15-tahap-9--konfigurasi-dns-bind-pada-ubuntu)
16. [Tahap 10 — Konfigurasi Web Server NGINX](#16-tahap-10--konfigurasi-web-server-nginx)
17. [Tahap 11 — Membagikan DNS ke Client melalui DHCP](#17-tahap-11--membagikan-dns-ke-client-melalui-dhcp)
18. [Tahap 12 — Mengatur Client Windows](#18-tahap-12--mengatur-client-windows)
19. [Tahap 13 — Konfigurasi Firewall](#19-tahap-13--konfigurasi-firewall)
20. [Tahap 14 — Pengujian Policy Access](#20-tahap-14--pengujian-policy-access)
21. [Tahap 15 — Backup Konfigurasi Router](#21-tahap-15--backup-konfigurasi-router)
22. [Checklist Akhir](#22-checklist-akhir)
23. [Pembagian Waktu 2 Jam](#23-pembagian-waktu-2-jam)
24. [Troubleshooting Perangkat Fisik](#24-troubleshooting-perangkat-fisik)

---

## 1. Tujuan dan Batas Panduan

Panduan ini menjelaskan pekerjaan yang dilakukan **langsung pada perangkat fisik saat sesi praktikum**.

Komponen yang digunakan:

- MikroTik RouterBOARD sebagai R1, R2, dan R3.
- Switch Mercusys sebagai switch Backbone.
- PC/laptop fisik sebagai client RhodesIsland, Ursus, dan Laterano.
- Satu laptop Windows sebagai laptop manajemen MikroTik.
- Satu laptop lain yang menjalankan VM Ubuntu sebagai SRV-Yan.
- Kabel Ethernet dari jaringan WAN ITS di ruang LP2.

Dokumen ini menggunakan metode konfigurasi manual melalui WinBox/Terminal agar setiap tahap dapat diperiksa sebelum melanjutkan ke tahap berikutnya.

### Ketentuan penting dari lembar praktikum

1. Implementasi dilakukan pada MikroTik RouterBOARD, switch Mercusys, dan PC fisik.
2. Setiap RouterBOARD harus di-reset dan diberi identitas R1, R2, atau R3.
3. Ketiga router dikelola melalui jaringan Backbone menggunakan satu laptop kelompok.
4. SRV-Yan menggunakan VM Ubuntu dengan mode jaringan **Bridged ke port Ethernet**.
5. Laptop yang menjalankan VM Ubuntu harus berbeda dari laptop manajemen MikroTik.
6. Static lease SRV-Yan harus menggunakan **MAC address milik interface VM Ubuntu**.
7. Koneksi WAN menggunakan kabel Ethernet WAN ITS dari ruang LP2, bukan perangkat NAT virtual.
8. Waktu pengerjaan adalah 2 jam, dilanjutkan penilaian asisten selama 30 menit.

---

## 2. Perangkat dan Pembagian Tugas

### 2.1 Daftar perangkat

| No. | Perangkat | Jumlah | Fungsi |
|---:|---|---:|---|
| 1 | MikroTik RouterBOARD | 3 | Router R1, R2, dan R3 |
| 2 | Switch Mercusys | 1 | Menghubungkan ketiga router melalui Backbone |
| 3 | PC/laptop fisik | 3 | Client RhodesIsland, Ursus, dan Laterano |
| 4 | Laptop Windows | 1 | Mengelola R1, R2, dan R3 melalui Backbone |
| 5 | Laptop lain dengan VM Ubuntu | 1 | Menjalankan DNS dan Web Server SRV-Yan |
| 6 | Kabel Ethernet | Secukupnya | Menghubungkan semua perangkat |
| 7 | Kabel WAN ITS | 1 | Sumber koneksi WAN untuk R1 |
| 8 | WinBox | 1 instalasi | Mengakses dan mengonfigurasi RouterBOARD |

Jumlah laptop dapat disesuaikan dengan perangkat yang tersedia, tetapi **laptop manajemen dan laptop yang menjalankan VM Ubuntu harus berbeda**.

### 2.2 Pembagian tugas anggota

| Peran anggota | Tanggung jawab |
|---|---|
| Operator R1 | Mengonfigurasi R1, WAN ITS, NAT, dan rule dasar firewall |
| Operator R2 | Mengonfigurasi R2, DHCP Ursus, dan policy firewall Ursus |
| Operator R3 | Mengonfigurasi R3, DHCP Yan/Laterano, OSPF, dan firewall SRV-Yan |
| Operator Backbone | Memasang switch, mengatur IP laptop manajemen, dan memeriksa akses WinBox |
| Operator Server | Menyiapkan VM Ubuntu, static lease, BIND, dan NGINX |
| Operator Client | Menguji DHCP, DNS, HTTP, ping, dan firewall dari Windows |

Satu anggota boleh memegang lebih dari satu tugas. Namun, sepakati siapa yang mengetik perintah pada setiap router agar konfigurasi tidak tertukar.

### 2.3 Persiapan sebelum mulai

- [ ] WinBox sudah tersedia pada laptop manajemen.
- [ ] Laptop manajemen memiliki port Ethernet atau USB-to-Ethernet adapter.
- [ ] Laptop server dapat menjalankan VM Ubuntu.
- [ ] Ubuntu dapat diakses melalui terminal.
- [ ] BIND (`bind9`/`named`) dan NGINX tersedia pada Ubuntu.
- [ ] Tiga RouterBOARD dan switch Mercusys tersedia.
- [ ] Semua kabel Ethernet tersedia.
- [ ] Anggota sudah mengetahui nama perangkat yang menjadi R1, R2, dan R3.

---

## 3. Topologi Fisik

Berikut bentuk hubungan perangkat yang harus dipasang secara fisik.

```mermaid
flowchart TB
    WAN["Kabel WAN ITS<br/>Ruang LP2"]
    R1["R1<br/>MikroTik RouterBOARD"]
    R2["R2<br/>MikroTik RouterBOARD"]
    R3["R3<br/>MikroTik RouterBOARD"]
    SW["Switch Mercusys<br/>Backbone"]
    PC1["PC/Laptop Windows<br/>RhodesIsland"]
    PC2["PC/Laptop Windows<br/>Ursus"]
    PC3["PC/Laptop Windows<br/>Laterano"]
    VM["Laptop Server<br/>VM Ubuntu SRV-Yan<br/>BIND + NGINX"]
    MGMT["Laptop Windows<br/>Manajemen MikroTik"]

    WAN ---|"Ethernet"| R1
    R1 ---|"ether2 ↔ ether2"| R2
    R1 ---|"ether3 ↔ ether3"| R3
    R2 ---|"ether3 ↔ ether2"| R3

    R1 ---|"ether5"| SW
    R2 ---|"ether5"| SW
    R3 ---|"ether5"| SW
    SW ---|"Port bebas"| MGMT

    R1 ---|"ether1"| PC1
    R2 ---|"ether4"| PC2
    R3 ---|"ether4"| PC3
    R3 ---|"ether1"| VM
```

### Cara membaca topologi

- R1 melayani LAN RhodesIsland.
- R2 melayani LAN Ursus.
- R3 melayani LAN Laterano dan LAN SRV-Yan.
- Ketiga router saling terhubung melalui tiga link antar-router.
- Ketiga interface `ether5` dihubungkan ke switch Mercusys sebagai Backbone.
- Laptop manajemen masuk ke switch Mercusys agar dapat mengakses ketiga router.
- Kabel WAN ITS masuk ke `ether4` R1.
- VM Ubuntu SRV-Yan terhubung ke `ether1` R3 melalui adapter Ethernet laptop yang menggunakan mode Bridged.

---

## 4. Pemetaan Kabel dan Port

**Ikuti tabel ini saat memasang kabel. Jangan mengandalkan posisi router di atas meja; baca label port pada perangkat.**

| No. | Koneksi | Port perangkat pertama | Port perangkat kedua |
|---:|---|---|---|
| 1 | LAN RhodesIsland | R1 `ether1` | Ethernet PC RhodesIsland |
| 2 | Link R1–R2 | R1 `ether2` | R2 `ether2` |
| 3 | Link R1–R3 | R1 `ether3` | R3 `ether3` |
| 4 | Link R2–R3 | R2 `ether3` | R3 `ether2` |
| 5 | LAN Ursus | R2 `ether4` | Ethernet PC Ursus |
| 6 | LAN SRV-Yan | R3 `ether1` | Ethernet laptop host VM Ubuntu |
| 7 | LAN Laterano | R3 `ether4` | Ethernet PC Laterano |
| 8 | Backbone R1 | R1 `ether5` | Port bebas switch Mercusys |
| 9 | Backbone R2 | R2 `ether5` | Port bebas switch Mercusys |
| 10 | Backbone R3 | R3 `ether5` | Port bebas switch Mercusys |
| 11 | Laptop manajemen | Ethernet laptop manajemen | Port bebas switch Mercusys |
| 12 | WAN ITS | Kabel Ethernet WAN ITS | R1 `ether4` |

### Hal yang harus diperhatikan

- Port switch Mercusys untuk Backbone boleh menggunakan port bebas karena switch digunakan sebagai switch unmanaged.
- Port switch tidak perlu dikonfigurasi VLAN khusus untuk topologi ini.
- Jangan menukar R3 `ether2` dan `ether3`.
  - R3 `ether2` terhubung ke R2 `ether3`.
  - R3 `ether3` terhubung ke R1 `ether3`.
- Kabel WAN ITS hanya masuk ke R1 `ether4`.
- Jangan menghubungkan laptop manajemen ke LAN client jika tujuan tahap tersebut adalah mengelola router melalui Backbone.

### Checklist pemasangan kabel

- [ ] R1 `ether2` ↔ R2 `ether2`.
- [ ] R1 `ether3` ↔ R3 `ether3`.
- [ ] R2 `ether3` ↔ R3 `ether2`.
- [ ] R1 `ether5` → switch Mercusys.
- [ ] R2 `ether5` → switch Mercusys.
- [ ] R3 `ether5` → switch Mercusys.
- [ ] Laptop manajemen → switch Mercusys.
- [ ] PC RhodesIsland → R1 `ether1`.
- [ ] PC Ursus → R2 `ether4`.
- [ ] PC Laterano → R3 `ether4`.
- [ ] Ethernet laptop server/VM → R3 `ether1`.
- [ ] WAN ITS → R1 `ether4`.

---

## 5. Rancangan IP yang Digunakan

Gunakan alamat berikut secara konsisten pada semua perangkat.

### 5.1 Alokasi subnet

| Segmen | Kebutuhan | Prefix | Network address | Gateway/router | Pool DHCP | Broadcast |
|---|---:|---:|---|---|---|---|
| RhodesIsland | 220 host | `/24` | `192.191.0.0` | `192.191.0.1` | `192.191.0.10–192.191.0.254` | `192.191.0.255` |
| Ursus | 150 host | `/24` | `192.191.1.0` | `192.191.1.1` | `192.191.1.10–192.191.1.254` | `192.191.1.255` |
| Laterano | 75 host | `/25` | `192.191.2.0` | `192.191.2.1` | `192.191.2.10–192.191.2.126` | `192.191.2.127` |
| Yan | 20 host | `/27` | `192.191.2.128` | `192.191.2.129` | `192.191.2.135–192.191.2.158` | `192.191.2.159` |
| Backbone | Minimal 16 interface | `/27` | `192.191.2.160` | R1 `.161`, R2 `.162`, R3 `.163` | Tidak ada | `192.191.2.191` |
| Link R1–R2 | 2 host | `/30` | `192.191.2.192` | R1 `.193`, R2 `.194` | Tidak ada | `192.191.2.195` |
| Link R1–R3 | 2 host | `/30` | `192.191.2.196` | R1 `.197`, R3 `.198` | Tidak ada | `192.191.2.199` |
| Link R2–R3 | 2 host | `/30` | `192.191.2.200` | R2 `.201`, R3 `.202` | Tidak ada | `192.191.2.203` |

### 5.2 IP setiap interface router

| Router | Interface | IP address | Fungsi |
|---|---|---|---|
| R1 | `ether1` | `192.191.0.1/24` | LAN RhodesIsland |
| R1 | `ether2` | `192.191.2.193/30` | Link ke R2 |
| R1 | `ether3` | `192.191.2.197/30` | Link ke R3 |
| R1 | `ether4` | DHCP Client | WAN ITS |
| R1 | `ether5` | `192.191.2.161/27` | Backbone |
| R2 | `ether2` | `192.191.2.194/30` | Link ke R1 |
| R2 | `ether3` | `192.191.2.201/30` | Link ke R3 |
| R2 | `ether4` | `192.191.1.1/24` | LAN Ursus |
| R2 | `ether5` | `192.191.2.162/27` | Backbone |
| R3 | `ether1` | `192.191.2.129/27` | LAN SRV-Yan |
| R3 | `ether2` | `192.191.2.202/30` | Link ke R2 |
| R3 | `ether3` | `192.191.2.198/30` | Link ke R1 |
| R3 | `ether4` | `192.191.2.1/25` | LAN Laterano |
| R3 | `ether5` | `192.191.2.163/27` | Backbone |

### 5.3 Alamat perangkat khusus

| Perangkat | IP address | Cara memperoleh |
|---|---|---|
| Laptop manajemen | `192.191.2.164/27` | IP statis pada Ethernet |
| SRV-Yan VM Ubuntu | `192.191.2.130/27` | DHCP static lease berdasarkan MAC VM |
| PC RhodesIsland | Pool RhodesIsland | DHCP |
| PC Ursus | Pool Ursus | DHCP |
| PC Laterano | Pool Laterano | DHCP |

**Penting:** alamat `192.191.2.130` khusus untuk VM SRV-Yan. Jangan menetapkan alamat tersebut secara manual pada PC client lain.

---

## 6. Urutan Pengerjaan Fisik

Ikuti urutan ini agar tim tidak mengerjakan beberapa tahap yang saling bergantung secara bersamaan.

1. Identifikasi dan beri label R1, R2, R3.
2. Reset konfigurasi ketiga RouterBOARD.
3. Hubungkan `ether5` ketiga router ke switch Mercusys.
4. Hubungkan laptop manajemen ke switch Mercusys.
5. Atur IP Backbone pada R1, R2, R3.
6. Atur IP statis laptop manajemen.
7. Pastikan laptop manajemen dapat mengakses ketiga router melalui WinBox.
8. Pasang kabel LAN dan link antar-router.
9. Konfigurasikan alamat IP semua interface.
10. Konfigurasikan DHCP Server pada setiap LAN.
11. Siapkan VM Ubuntu dan buat static lease SRV-Yan.
12. Konfigurasikan OSPF.
13. Hubungkan WAN ITS dan konfigurasikan NAT.
14. Konfigurasikan BIND dan NGINX pada Ubuntu.
15. Bagikan DNS internal melalui DHCP.
16. Atur PC Windows sebagai DHCP client.
17. Terapkan firewall.
18. Lakukan seluruh pengujian policy access.
19. Simpan backup konfigurasi ketiga router.

Jangan melanjutkan ke tahap berikutnya jika pengujian tahap sebelumnya belum berhasil.

---

## 7. Tahap 1 — Persiapan dan Reset RouterBOARD

### 7.1 Identifikasi router

Pilih tiga RouterBOARD dan beri label fisik:

- Router pertama: **R1**
- Router kedua: **R2**
- Router ketiga: **R3**

Tempel label kecil di dekat masing-masing perangkat agar tidak tertukar ketika konfigurasi.

### 7.2 Hubungkan laptop untuk akses awal

1. Nyalakan RouterBOARD.
2. Hubungkan laptop ke router menggunakan kabel Ethernet.
3. Buka WinBox.
4. Masuk ke tab **Neighbors**.
5. Tunggu sampai RouterBOARD terdeteksi.
6. Pilih perangkat berdasarkan MAC address.
7. Login menggunakan kredensial yang berlaku pada perangkat tersebut.

Password awal dapat berbeda antar-model atau perangkat. Periksa label perangkat atau informasi dari asisten; jangan menganggap semua RouterBOARD selalu memakai password kosong.

Jika RouterBOARD tidak muncul di Neighbors:

- Periksa kabel dan lampu link.
- Pastikan adapter Ethernet laptop aktif.
- Coba port Ethernet lain yang tersedia.
- Hubungkan laptop langsung ke RouterBOARD untuk akses awal.
- Jika tetap gagal, minta bantuan asisten untuk akses console atau reset sesuai model.

### 7.3 Reset konfigurasi

Jika sudah dapat masuk ke Terminal RouterOS, jalankan:

```routeros
/system reset-configuration no-defaults=yes
```

Router akan meminta konfirmasi dan kemudian restart.

**Arti perintah:**

- `reset-configuration`: menghapus konfigurasi RouterOS.
- `no-defaults=yes`: tidak memasang konfigurasi default pabrik.

Lakukan pada R1, R2, dan R3 satu per satu.

> **Peringatan:** reset menghapus konfigurasi router. Pastikan perangkat yang di-reset benar. Jika akses terminal tidak tersedia, ikuti prosedur reset fisik sesuai model RouterBOARD dan arahan asisten; jangan menekan tombol reset dengan durasi tebakan.

### 7.4 Login kembali setelah reset

1. Tunggu RouterBOARD selesai restart.
2. Buka kembali WinBox.
3. Cari perangkat pada tab Neighbors.
4. Login kembali.
5. Buka **New Terminal**.

Lakukan hal yang sama untuk ketiga router.

### 7.5 Periksa versi RouterOS dan interface

Pada setiap router jalankan:

```routeros
/system resource print
/interface print
```

Catat versi RouterOS dan nama interface.

Perintah OSPF dalam panduan ini menggunakan sintaks **RouterOS v7**. Jika perangkat menggunakan RouterOS v6, jangan langsung menempelkan blok OSPF v7; konfirmasikan versi konfigurasi yang harus digunakan kepada asisten.

---

## 8. Tahap 2 — Membuat Jaringan Backbone untuk Manajemen

Tahap ini penting karena seluruh router akan dikelola melalui satu laptop yang terhubung ke switch Mercusys.

### 8.1 Pasang tiga router ke switch

Hubungkan:

- R1 `ether5` ke port bebas switch Mercusys.
- R2 `ether5` ke port bebas switch Mercusys.
- R3 `ether5` ke port bebas switch Mercusys.
- Laptop manajemen ke port bebas switch Mercusys.

Nyalakan switch dan pastikan lampu link pada port yang digunakan menyala.

### 8.2 Atur IP Backbone pada R1

Masuk ke Terminal R1 melalui WinBox, lalu jalankan:

```routeros
/system identity set name=R1
/ip address add address=192.191.2.161/27 interface=ether5 comment="Backbone"
```

Verifikasi:

```routeros
/ip address print
```

### 8.3 Atur IP Backbone pada R2

Masuk ke R2, lalu jalankan:

```routeros
/system identity set name=R2
/ip address add address=192.191.2.162/27 interface=ether5 comment="Backbone"
```

Verifikasi:

```routeros
/ip address print
```

### 8.4 Atur IP Backbone pada R3

Masuk ke R3, lalu jalankan:

```routeros
/system identity set name=R3
/ip address add address=192.191.2.163/27 interface=ether5 comment="Backbone"
```

Verifikasi:

```routeros
/ip address print
```

### 8.5 Atur IP statis laptop manajemen Windows

Laptop manajemen harus berada pada subnet Backbone yang sama.

1. Tekan `Windows + R`.
2. Ketik:

   ```text
   ncpa.cpl
   ```

3. Tekan Enter.
4. Klik kanan adapter **Ethernet** yang terhubung ke switch Mercusys.
5. Pilih **Properties**.
6. Klik dua kali **Internet Protocol Version 4 (TCP/IPv4)**.
7. Pilih **Use the following IP address**.
8. Isi seperti berikut.

| Pengaturan | Nilai |
|---|---|
| IP address | `192.191.2.164` |
| Subnet mask | `255.255.255.224` |
| Default gateway | Kosongkan |
| Preferred DNS server | Kosongkan |
| Alternate DNS server | Kosongkan |

9. Klik **OK**, lalu **Close**.

Jangan memilih Obtain an IP address automatically pada adapter Backbone laptop manajemen. Alamat `.164` harus tetap statis.

### 8.6 Uji koneksi Backbone dari Windows

Buka Command Prompt dan jalankan:

```cmd
ping -n 3 192.191.2.161
ping -n 3 192.191.2.162
ping -n 3 192.191.2.163
```

Hasil yang diharapkan adalah ketiga alamat memberikan balasan.

### 8.7 Kelola router melalui WinBox menggunakan IP

Setelah ping berhasil:

1. Buka WinBox.
2. Pada kolom **Connect To**, masukkan `192.191.2.161`.
3. Login ke R1.
4. Ulangi untuk `192.191.2.162` (R2).
5. Ulangi untuk `192.191.2.163` (R3).

Mulai tahap ini, laptop manajemen dapat mengelola seluruh router melalui Backbone tanpa perlu memindahkan kabel dari satu router ke router lain.

Jika koneksi IP belum berhasil, periksa kembali IP laptop, subnet mask, alamat `ether5`, kabel switch, dan status interface.

---

## 9. Tahap 3 — Memasang dan Memeriksa Semua Kabel

Setelah akses Backbone berhasil, pasang kabel LAN dan link antar-router sesuai tabel pada bagian 4.

Periksa interface pada masing-masing router:

```routeros
/interface print
```

Kolom status harus menunjukkan interface yang terhubung dalam kondisi aktif/running. Nama dan tampilan status dapat berbeda menurut versi RouterOS.

### Pemeriksaan link antar-router

Pastikan kabel berikut sudah terpasang:

- R1 `ether2` ↔ R2 `ether2`
- R1 `ether3` ↔ R3 `ether3`
- R2 `ether3` ↔ R3 `ether2`

Jangan lanjutkan konfigurasi routing sebelum link fisik menyala.

Kabel WAN ITS dapat dipasang pada R1 `ether4`. Jika belum tersedia, pemasangan WAN dapat dilakukan ketika masuk tahap WAN.

---

## 10. Tahap 4 — Konfigurasi IP pada R1, R2, dan R3

Jalankan blok sesuai router. Jangan menempelkan blok R1 ke R2 atau R3.

### 10.1 Konfigurasi R1

Buka Terminal R1:

```routeros
/ip address add address=192.191.0.1/24 interface=ether1 comment="LAN RhodesIsland"
/ip address add address=192.191.2.193/30 interface=ether2 comment="Link R1-R2"
/ip address add address=192.191.2.197/30 interface=ether3 comment="Link R1-R3"
```

Alamat Backbone `192.191.2.161/27` sudah dibuat pada Tahap 2. Jangan menambahkan alamat yang sama untuk kedua kalinya.

Verifikasi:

```routeros
/ip address print
```

### 10.2 Konfigurasi R2

Buka Terminal R2:

```routeros
/ip address add address=192.191.2.194/30 interface=ether2 comment="Link R1-R2"
/ip address add address=192.191.2.201/30 interface=ether3 comment="Link R2-R3"
/ip address add address=192.191.1.1/24 interface=ether4 comment="LAN Ursus"
```

Alamat Backbone `192.191.2.162/27` sudah dibuat pada Tahap 2.

Verifikasi:

```routeros
/ip address print
```

### 10.3 Konfigurasi R3

Buka Terminal R3:

```routeros
/ip address add address=192.191.2.129/27 interface=ether1 comment="LAN SRV-Yan"
/ip address add address=192.191.2.202/30 interface=ether2 comment="Link R2-R3"
/ip address add address=192.191.2.198/30 interface=ether3 comment="Link R1-R3"
/ip address add address=192.191.2.1/25 interface=ether4 comment="LAN Laterano"
```

Alamat Backbone `192.191.2.163/27` sudah dibuat pada Tahap 2.

Verifikasi:

```routeros
/ip address print
```

### 10.4 Uji link antar-router

Dari R1:

```routeros
ping 192.191.2.194
ping 192.191.2.198
```

Dari R2:

```routeros
ping 192.191.2.193
ping 192.191.2.202
```

Dari R3:

```routeros
ping 192.191.2.197
ping 192.191.2.201
```

**Kriteria berhasil:** setiap router dapat menjangkau alamat router tetangganya melalui link point-to-point.

Jika gagal, periksa port fisik, alamat `/30`, dan status interface.

---

## 11. Tahap 5 — Konfigurasi DHCP Server

DHCP Server memberikan IP secara otomatis kepada PC client pada setiap LAN.

DHCP Server dibuat pada:

- R1 `ether1` untuk RhodesIsland.
- R2 `ether4` untuk Ursus.
- R3 `ether4` untuk Laterano.
- R3 `ether1` untuk Yan/SRV-Yan.

### 11.1 DHCP Server pada R1 — RhodesIsland

Jalankan pada R1:

```routeros
/ip pool add name=pool-rhodes ranges=192.191.0.10-192.191.0.254
/ip dhcp-server network add address=192.191.0.0/24 gateway=192.191.0.1
/ip dhcp-server add name=dhcp-rhodes interface=ether1 address-pool=pool-rhodes disabled=no
```

### 11.2 DHCP Server pada R2 — Ursus

Jalankan pada R2:

```routeros
/ip pool add name=pool-ursus ranges=192.191.1.10-192.191.1.254
/ip dhcp-server network add address=192.191.1.0/24 gateway=192.191.1.1
/ip dhcp-server add name=dhcp-ursus interface=ether4 address-pool=pool-ursus disabled=no
```

### 11.3 DHCP Server pada R3 — Laterano

Jalankan pada R3:

```routeros
/ip pool add name=pool-laterano ranges=192.191.2.10-192.191.2.126
/ip dhcp-server network add address=192.191.2.0/25 gateway=192.191.2.1
/ip dhcp-server add name=dhcp-laterano interface=ether4 address-pool=pool-laterano disabled=no
```

### 11.4 DHCP Server pada R3 — Yan

Jalankan pada R3:

```routeros
/ip pool add name=pool-yan ranges=192.191.2.135-192.191.2.158
/ip dhcp-server network add address=192.191.2.128/27 gateway=192.191.2.129
/ip dhcp-server add name=dhcp-yan interface=ether1 address-pool=pool-yan disabled=no
```

### 11.5 Periksa DHCP Server

Pada setiap router:

```routeros
/ip pool print
/ip dhcp-server print
/ip dhcp-server network print
```

Pastikan server DHCP aktif dan terpasang pada interface yang benar.

> DNS server belum diisi pada tahap ini. Alamat DNS internal baru dibagikan setelah BIND pada SRV-Yan siap.

---

## 12. Tahap 6 — Menyiapkan VM Ubuntu SRV-Yan dan Static Lease

Tahap ini dilakukan pada laptop server yang berbeda dari laptop manajemen MikroTik.

### 12.1 Hubungkan laptop server secara fisik

1. Hubungkan port Ethernet laptop server ke R3 `ether1`.
2. Pastikan laptop server tidak menggunakan kabel yang sama dengan laptop manajemen.
3. Jalankan VM Ubuntu.
4. Atur adapter jaringan VM ke mode **Bridged**.
5. Pilih adapter Ethernet fisik laptop yang benar-benar terhubung ke R3 `ether1`.

Jangan memilih adapter Wi-Fi jika praktikum mengharuskan VM di-bridge ke port Ethernet.

### 12.2 Mengatur Bridged Adapter pada aplikasi virtualisasi

**Jika menggunakan VirtualBox:**

1. Matikan VM Ubuntu terlebih dahulu.
2. Buka **Settings → Network**.
3. Pilih **Adapter 1**.
4. Centang **Enable Network Adapter**.
5. Pada **Attached to**, pilih **Bridged Adapter**.
6. Pada **Name**, pilih Ethernet fisik laptop server.
7. Pastikan **Cable Connected** aktif.
8. Klik OK dan jalankan VM.

**Jika menggunakan VMware Workstation:**

1. Matikan VM Ubuntu.
2. Buka **VM Settings → Network Adapter**.
3. Pilih **Bridged: Connected directly to the physical network**.
4. Pastikan adapter yang dijembatani adalah Ethernet fisik laptop server.
5. Aktifkan **Connect at power on**.
6. Jalankan kembali VM.

Nama menu dapat sedikit berbeda menurut versi aplikasi virtualisasi.

### 12.3 Pastikan Ubuntu menggunakan DHCP

Di dalam Ubuntu, buka Terminal:

```bash
ip -br link
ip -br addr
```

Cari interface yang terhubung ke Ethernet bridged. Nama interface dapat berupa `ens33`, `enp0s3`, `ens160`, atau nama lain.

Catat dua hal:

- Nama interface, misalnya `ens33`.
- MAC address pada interface tersebut.

Untuk melihat detail MAC address:

```bash
ip link show ens33
```

Ganti `ens33` dengan nama interface yang sebenarnya.

MAC address ditampilkan setelah teks `link/ether`, misalnya:

```text
link/ether 08:00:27:12:34:56
```

**Gunakan MAC address VM Ubuntu, bukan MAC address Ethernet laptop Windows host.**

#### Ubuntu Desktop

1. Buka **Settings → Network**.
2. Pada bagian Wired, klik ikon pengaturan.
3. Buka tab IPv4.
4. Pilih **Automatic (DHCP)**.
5. Klik Apply.
6. Putuskan lalu sambungkan kembali koneksi Wired jika diperlukan.

#### Ubuntu Server

Periksa file konfigurasi Netplan:

```bash
ls /etc/netplan/
```

Buka file yang tersedia, misalnya:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Pastikan interface Ethernet menggunakan DHCP. Contoh struktur:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: true
```

Ganti `ens33` dengan nama interface yang benar. Jangan menimpa konfigurasi Netplan yang sudah memiliki pengaturan lain tanpa memeriksanya terlebih dahulu.

Simpan, kemudian jalankan:

```bash
sudo netplan try
```

Jika konfigurasi berhasil dan koneksi tetap tersedia, konfirmasi perubahan. Jika yakin benar, terapkan:

```bash
sudo netplan apply
```

### 12.4 Buat static lease pada R3

Setelah MAC address VM diketahui, masuk ke R3 melalui WinBox/Terminal.

Ganti MAC contoh berikut dengan MAC address VM Ubuntu yang sebenarnya:

```routeros
/ip dhcp-server lease add address=192.191.2.130 mac-address=AA:BB:CC:DD:EE:FF server=dhcp-yan comment="Static SRV-Yan"
```

Alamat `192.191.2.130` berada di luar pool DHCP Yan, yaitu `192.191.2.135–192.191.2.158`.

Jika MAC address VM sudah pernah memperoleh dynamic lease, jangan membuat lease kedua dengan MAC yang sama. Periksa terlebih dahulu:

```routeros
/ip dhcp-server lease print detail
```

Jika ditemukan lease untuk MAC VM tersebut, ubah lease yang ada menjadi static dan atur alamatnya:

```routeros
/ip dhcp-server lease make-static [find mac-address="AA:BB:CC:DD:EE:FF"]
/ip dhcp-server lease set [find mac-address="AA:BB:CC:DD:EE:FF"] address=192.191.2.130 server=dhcp-yan comment="Static SRV-Yan"
```

### 12.5 Minta Ubuntu memperoleh alamat kembali

Di Ubuntu, ganti `ens33` dengan nama interface yang sebenarnya.

```bash
sudo dhclient -r ens33
sudo dhclient -v ens33
ip -4 addr show ens33
ip route
```

Jika `dhclient` belum tersedia:

```bash
sudo apt update
sudo apt install -y isc-dhcp-client
```

Periksa hasil pada R3:

```routeros
/ip dhcp-server lease print detail
```

**Kriteria berhasil:**

- MAC address lease sama dengan MAC interface VM Ubuntu.
- Address adalah `192.191.2.130`.
- Server adalah `dhcp-yan`.
- Lease berstatus `bound`.

Di Ubuntu, alamat interface harus menunjukkan `192.191.2.130/27` dan default route melalui `192.191.2.129`.

---

## 13. Tahap 7 — Konfigurasi OSPF

OSPF menghubungkan jaringan di belakang R1, R2, dan R3 tanpa membuat static route antar-router.

### 13.1 Ketentuan OSPF

- Ketiga router menggunakan OSPFv2.
- Semua router berada pada area `0.0.0.0`.
- Router ID harus unik.
- Link antar-router menggunakan tipe point-to-point (`ptp`).
- Interface LAN dan Backbone diiklankan sebagai passive.
- Interface WAN R1 `ether4` tidak dimasukkan ke OSPF.
- Jangan membuat static route antar-router.

### 13.2 Peta OSPF

| Router | Router ID | Interface point-to-point | Interface passive | Tidak diikutkan |
|---|---|---|---|---|
| R1 | `1.1.1.1` | `ether2`, `ether3` | `ether1`, `ether5` | `ether4` |
| R2 | `2.2.2.2` | `ether2`, `ether3` | `ether4`, `ether5` | — |
| R3 | `3.3.3.3` | `ether2`, `ether3` | `ether1`, `ether4`, `ether5` | — |

### 13.3 Konfigurasi OSPF pada R1

```routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=1.1.1.1 disabled=no
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-v2 disabled=no
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp disabled=no
/routing ospf interface-template add area=area0 interfaces=ether1,ether5 passive=yes disabled=no
```

### 13.4 Konfigurasi OSPF pada R2

```routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=2.2.2.2 disabled=no
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-v2 disabled=no
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp disabled=no
/routing ospf interface-template add area=area0 interfaces=ether4,ether5 passive=yes disabled=no
```

### 13.5 Konfigurasi OSPF pada R3

```routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=3.3.3.3 disabled=no
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-v2 disabled=no
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp disabled=no
/routing ospf interface-template add area=area0 interfaces=ether1,ether4,ether5 passive=yes disabled=no
```

### 13.6 Verifikasi neighbor OSPF

Tunggu beberapa detik, lalu pada setiap router jalankan:

```routeros
/routing ospf neighbor print
```

Neighbor yang diharapkan:

| Router | Neighbor yang harus terlihat |
|---|---|
| R1 | R2 (`2.2.2.2`) dan R3 (`3.3.3.3`) |
| R2 | R1 (`1.1.1.1`) dan R3 (`3.3.3.3`) |
| R3 | R1 (`1.1.1.1`) dan R2 (`2.2.2.2`) |

Semua neighbor harus mencapai status **Full**.

### 13.7 Periksa interface dan routing table

```routeros
/routing ospf interface print
/ip route print
```

Pastikan:

- `ether2` dan `ether3` merupakan interface point-to-point.
- Interface LAN dan `ether5` passive.
- Rute ke subnet lain dipelajari melalui OSPF.
- Tidak ada static route antar-router yang dibuat secara manual.

### 13.8 Jika neighbor belum Full

Periksa:

1. Kabel antar-router.
2. IP `/30` di kedua ujung link.
3. Router ID yang tidak boleh sama.
4. Area OSPF harus sama.
5. Interface-template sudah mengarah ke port yang benar.
6. Versi RouterOS dan sintaks OSPF.

Jangan melanjutkan ke NAT dan pengujian client sebelum OSPF terbentuk dengan benar.

---

## 14. Tahap 8 — Menghubungkan WAN ITS dan Mengaktifkan NAT

Koneksi WAN fisik berasal dari kabel Ethernet yang tersedia di ruang LP2.

### 14.1 Pasang kabel WAN

1. Pastikan kabel WAN ITS yang diberikan memang merupakan jalur WAN untuk praktikum.
2. Hubungkan kabel tersebut ke R1 `ether4`.
3. Pastikan lampu link pada port menyala.
4. Jangan menghubungkan WAN ITS ke R2 atau R3.

### 14.2 Aktifkan DHCP Client pada R1

Jika jaringan WAN ITS memberikan alamat melalui DHCP, jalankan pada R1:

```routeros
/ip dhcp-client add interface=ether4 add-default-route=yes use-peer-dns=yes disabled=no
```

Periksa:

```routeros
/ip dhcp-client print detail
```

Status yang diharapkan adalah `bound`.

Jika WAN ITS tidak memberikan lease DHCP, jangan mengarang IP, gateway, atau DNS statis. Konfirmasikan parameter WAN yang benar kepada asisten/pengelola jaringan.

### 14.3 Aktifkan NAT masquerade pada R1

Jalankan:

```routeros
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade comment="NAT ke WAN ITS"
```

NAT masquerade menerjemahkan alamat sumber dari jaringan internal saat trafik keluar melalui WAN.

Periksa:

```routeros
/ip firewall nat print
```

### 14.4 Sebarkan default route melalui OSPF

Pada R1:

```routeros
/routing ospf instance set [find name=ospf-v2] originate-default=if-installed
```

Perintah ini membuat R1 mengiklankan default route kepada router OSPF lain selama R1 memiliki default route aktif.

### 14.5 Verifikasi WAN dan default route

Pada R1:

```routeros
/ip dhcp-client print detail
/ip route print
ping 8.8.8.8
```

Pastikan DHCP Client `bound`, default route `0.0.0.0/0` tersedia, dan ping ke IP publik berhasil.

Pada R2 dan R3:

```routeros
/ip route print
ping 8.8.8.8
```

Pastikan default route diterima melalui OSPF.

Pengujian internet dari LAN Ursus perlu dilakukan sebelum firewall policy Ursus diterapkan, karena policy akhir memang membatasi Ursus agar tidak mengakses tujuan selain SRV-Yan.

---

## 15. Tahap 9 — Konfigurasi DNS BIND pada Ubuntu

SRV-Yan menjalankan DNS authoritative untuk zona `netics.org`.

Alamat server harus tetap:

```text
192.191.2.130/27
Gateway: 192.191.2.129
```

### 15.1 Pastikan paket tersedia

Di Ubuntu:

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils dnsutils
```

Jika paket sudah terpasang, perintah ini akan memastikan paket tersedia dan diperbarui.

### 15.2 Konfigurasi named.conf.options

Buka:

```bash
sudo nano /etc/bind/named.conf.options
```

Pastikan terdapat blok `options` berikut. Sesuaikan isi blok yang sudah ada; jangan membuat dua blok `options` yang saling bertentangan.

```conf
options {
    directory "/var/cache/bind";

    listen-on { any; };
    listen-on-v6 { any; };

    allow-query {
        localhost;
        192.191.0.0/22;
    };

    recursion yes;

    allow-recursion {
        localhost;
        192.191.0.0/22;
    };

    forwarders {
        1.1.1.1;
        8.8.8.8;
    };

    dnssec-validation no;
};
```

Simpan file.

### 15.3 Konfigurasi named.conf.local

Buka:

```bash
sudo nano /etc/bind/named.conf.local
```

Tambahkan:

```conf
zone "netics.org" {
    type master;
    file "/etc/bind/db.netics.org";
};
```

Simpan file.

### 15.4 Buat zone file db.netics.org

Buat file:

```bash
sudo nano /etc/bind/db.netics.org
```

Isi:

```dns
$TTL    604800
@       IN      SOA     ns1.netics.org. admin.netics.org. (
                              1         ; Serial
                         604800         ; Refresh
                          86400         ; Retry
                        2419200         ; Expire
                         604800 )       ; Negative Cache TTL
;

@       IN      NS      ns1.netics.org.
@       IN      A       192.191.2.130
ns1     IN      A       192.191.2.130
www     IN      A       192.191.2.130
```

Simpan file.

Catatan:

- `ns1.netics.org` menunjuk ke `192.191.2.130`.
- `www.netics.org` menunjuk ke `192.191.2.130`.
- `@` merupakan domain utama `netics.org`.
- Jika isi zone file diubah di kemudian hari, naikkan angka Serial agar perubahan dikenali oleh DNS.

### 15.5 Validasi konfigurasi BIND

Jalankan:

```bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
```

Kriteria berhasil:

- `named-checkconf` tidak menampilkan error.
- `named-checkzone` menampilkan status `OK`.

### 15.6 Jalankan BIND

```bash
sudo systemctl enable --now bind9
sudo systemctl restart bind9
sudo systemctl status bind9 --no-pager
```

Pastikan status service aktif/running.

### 15.7 Uji DNS dari Ubuntu sendiri

```bash
dig @127.0.0.1 ns1.netics.org +short
dig @127.0.0.1 www.netics.org +short
dig @127.0.0.1 google.com +short
```

Hasil yang diharapkan:

- `ns1.netics.org` → `192.191.2.130`
- `www.netics.org` → `192.191.2.130`
- `google.com` → satu atau beberapa alamat IP publik.

Jika query domain internal berhasil tetapi domain eksternal gagal, periksa koneksi WAN dan forwarder DNS.

---

## 16. Tahap 10 — Konfigurasi Web Server NGINX

SRV-Yan juga harus melayani website `www.netics.org`.

### 16.1 Pastikan NGINX terpasang

```bash
sudo apt install -y nginx curl
```

### 16.2 Siapkan folder website

```bash
sudo mkdir -p /var/www/netics
```

### 16.3 Gunakan file index.html dari lembar praktikum

Lembar praktikum menyediakan file `index.html` melalui tautan berikut:

[Unduh/lihat file index.html praktikum](https://drive.google.com/file/d/1zRuE893fImNfZQkZHzAofK4cMjssqglC/view?usp=sharing)

Langkah:

1. Buka tautan di atas dari laptop.
2. Unduh file `index.html`.
3. Pindahkan file ke VM Ubuntu, misalnya melalui shared folder virtual machine, drag-and-drop, atau USB.
4. Pastikan nama file adalah `index.html`.
5. Salin ke folder website:

   ```bash
   sudo cp ~/Downloads/index.html /var/www/netics/index.html
   ```

   Jika file berada di folder lain, sesuaikan lokasi sumbernya.

6. Atur permission:

   ```bash
   sudo chown -R www-data:www-data /var/www/netics
   sudo chmod 755 /var/www/netics
   sudo chmod 644 /var/www/netics/index.html
   ```

Jika file dari tautan tidak dapat diunduh, minta salinan file kepada asisten. Jangan mengganti file yang diwajibkan dengan halaman lain jika asisten meminta file tersebut secara spesifik.

### 16.4 Buat konfigurasi server NGINX

Buka:

```bash
sudo nano /etc/nginx/sites-available/netics.org
```

Isi:

```nginx
server {
    listen 80;
    server_name www.netics.org netics.org;

    root /var/www/netics;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Simpan file.

### 16.5 Aktifkan konfigurasi website

Jalankan:

```bash
sudo ln -s /etc/nginx/sites-available/netics.org /etc/nginx/sites-enabled/netics.org
```

Jika muncul pesan bahwa file atau link sudah ada, periksa:

```bash
ls -l /etc/nginx/sites-enabled/
```

Jangan membuat link duplikat.

### 16.6 Uji dan restart NGINX

```bash
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl restart nginx
sudo systemctl status nginx --no-pager
```

Kriteria berhasil:

- `nginx -t` menampilkan `syntax is ok` dan `test is successful`.
- Service NGINX aktif/running.

### 16.7 Uji website dari Ubuntu

```bash
curl -I -H "Host: www.netics.org" http://127.0.0.1
```

Hasil yang diharapkan adalah:

```text
HTTP/1.1 200 OK
```

Jika Ubuntu menggunakan firewall UFW dan statusnya aktif, izinkan trafik yang diperlukan dari jaringan praktikum:

```bash
sudo ufw allow from 192.191.0.0/22 to any port 53 proto udp
sudo ufw allow from 192.191.0.0/22 to any port 53 proto tcp
sudo ufw allow from 192.191.0.0/22 to any port 80 proto tcp
sudo ufw allow from 192.191.0.0/24 to any port 22 proto tcp
```

Aturan terakhir hanya untuk SSH dari RhodesIsland. Jangan mengaktifkan UFW jika belum memahami rule yang sudah ada; periksa dengan `sudo ufw status verbose` terlebih dahulu.

---

## 17. Tahap 11 — Membagikan DNS ke Client melalui DHCP

Setelah BIND berjalan, atur agar semua DHCP Server membagikan alamat DNS `192.191.2.130`.

### 17.1 Atur DNS pada DHCP R1

Jalankan di R1:

```routeros
/ip dhcp-server network set [find address="192.191.0.0/24"] dns-server=192.191.2.130
```

### 17.2 Atur DNS pada DHCP R2

Jalankan di R2:

```routeros
/ip dhcp-server network set [find address="192.191.1.0/24"] dns-server=192.191.2.130
```

### 17.3 Atur DNS pada DHCP R3

Jalankan di R3:

```routeros
/ip dhcp-server network set [find address="192.191.2.0/25"] dns-server=192.191.2.130
/ip dhcp-server network set [find address="192.191.2.128/27"] dns-server=192.191.2.130
```

### 17.4 Verifikasi pengaturan DNS DHCP

Pada masing-masing router:

```routeros
/ip dhcp-server network print
```

Pastikan setiap network LAN menggunakan DNS `192.191.2.130`.

---

## 18. Tahap 12 — Mengatur Client Windows

Bagian ini berlaku untuk PC/laptop Windows yang digunakan sebagai client RhodesIsland, Ursus, dan Laterano.

**Windows tidak menggunakan perintah `udhcpc`.** DHCP client sudah tersedia di Windows. Gunakan pengaturan otomatis atau `ipconfig /renew`.

### 18.1 Hubungkan PC Windows

Hubungkan kabel Ethernet:

- PC RhodesIsland ke R1 `ether1`.
- PC Ursus ke R2 `ether4`.
- PC Laterano ke R3 `ether4`.

### 18.2 Aktifkan DHCP pada Windows

Pada masing-masing PC:

1. Tekan `Windows + R`.
2. Ketik `ncpa.cpl`, lalu Enter.
3. Klik kanan adapter **Ethernet** yang terhubung ke router.
4. Pilih **Properties**.
5. Klik dua kali **Internet Protocol Version 4 (TCP/IPv4)**.
6. Pilih **Obtain an IP address automatically**.
7. Pilih **Obtain DNS server address automatically**.
8. Klik OK dan Close.

Jangan menggunakan IP statis untuk PC client biasa.

### 18.3 Minta alamat DHCP baru

Buka Command Prompt:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

Jika ingin memperbarui adapter tertentu dan nama adapter adalah Ethernet:

```cmd
ipconfig /release "Ethernet"
ipconfig /renew "Ethernet"
```

Nama adapter dapat berbeda, misalnya `Ethernet 2`.

### 18.4 Periksa alamat IP

Alamat yang diharapkan:

| PC client | Rentang IP | Subnet mask | Default gateway | DNS |
|---|---|---|---|---|
| RhodesIsland | `192.191.0.10–192.191.0.254` | `255.255.255.0` | `192.191.0.1` | `192.191.2.130` |
| Ursus | `192.191.1.10–192.191.1.254` | `255.255.255.0` | `192.191.1.1` | `192.191.2.130` |
| Laterano | `192.191.2.10–192.191.2.126` | `255.255.255.128` | `192.191.2.1` | `192.191.2.130` |

Alamat IP aktual tidak harus selalu `.10`; yang penting berada dalam pool segmen yang benar.

### 18.5 Uji gateway

Contoh dari PC RhodesIsland:

```cmd
ping -n 3 192.191.0.1
```

Dari PC Ursus:

```cmd
ping -n 3 192.191.1.1
```

Dari PC Laterano:

```cmd
ping -n 3 192.191.2.1
```

### 18.6 Uji SRV-Yan dan DNS

Dari setiap PC:

```cmd
ping -n 3 192.191.2.130
nslookup www.netics.org
```

Hasil DNS yang diharapkan:

```text
Name:    www.netics.org
Address: 192.191.2.130
```

Uji website:

```cmd
curl -I http://www.netics.org
```

Hasil yang diharapkan adalah `HTTP/1.1 200 OK`.

Jika Wi-Fi laptop client masih aktif, nonaktifkan sementara selama pengujian agar jalur yang diuji benar-benar menggunakan Ethernet praktikum.

---

## 19. Tahap 13 — Konfigurasi Firewall

Terapkan firewall pada **`chain=forward`** sesuai Policy Access.

### 19.1 Policy Access yang harus dipenuhi

| No. | Sumber → Tujuan | Layanan | Action |
|---:|---|---|---|
| 1 | Seluruh ruang → SRV-Yan | DNS UDP/TCP 53, HTTP TCP 80, ICMP | Accept |
| 2 | RhodesIsland → SRV-Yan | SSH TCP 22 | Accept |
| 3 | Ruang lain → SRV-Yan | Layanan selain yang diizinkan di atas | Drop |
| 4 | Ursus → seluruh tujuan selain SRV-Yan | Seluruh layanan | Drop |
| 5 | RhodesIsland dan Laterano → Ursus | Seluruh layanan | Accept |

### 19.2 Pahami urutan rule

Urutan rule penting karena RouterOS memproses rule dari atas ke bawah.

Urutan yang digunakan:

1. Accept `established,related`.
2. Drop `invalid`.
3. Accept layanan yang diizinkan.
4. Drop trafik yang dilarang dan aktifkan logging.

Jangan menaruh rule drop sebelum rule accept yang diperlukan.

### 19.3 Firewall R1

R1 menjadi router jalur RhodesIsland dan WAN. Tambahkan rule dasar:

```routeros
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="Accept established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="Drop invalid"
```

### 19.4 Firewall R2 — Policy Ursus

Jalankan di R2:

```routeros
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="Accept established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="Drop invalid"

/ip firewall filter add chain=forward src-address=192.191.0.0/24 dst-address=192.191.1.0/24 action=accept comment="No5: RhodesIsland to Ursus"
/ip firewall filter add chain=forward src-address=192.191.2.0/25 dst-address=192.191.1.0/24 action=accept comment="No5: Laterano to Ursus"

/ip firewall filter add chain=forward src-address=192.191.1.0/24 dst-address=!192.191.2.130 action=drop log=yes log-prefix="DROP-URSUS: " comment="No4: Block Ursus except SRV-Yan"
```

Penjelasan:

- Rule No. 5 mengizinkan RhodesIsland dan Laterano mengakses Ursus.
- Rule No. 4 menolak trafik yang berasal dari Ursus jika tujuannya bukan SRV-Yan.
- Trafik Ursus menuju SRV-Yan tetap diteruskan ke R3 agar diperiksa oleh firewall R3.
- Rule drop mencatat trafik yang ditolak dengan prefix `DROP-URSUS:`.

### 19.5 Firewall R3 — Policy SRV-Yan

Jalankan di R3:

```routeros
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="Accept established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="Drop invalid"

/ip firewall filter add chain=forward dst-address=192.191.2.130 protocol=udp dst-port=53 action=accept comment="No1: Allow DNS UDP to SRV-Yan"
/ip firewall filter add chain=forward dst-address=192.191.2.130 protocol=tcp dst-port=53 action=accept comment="No1: Allow DNS TCP to SRV-Yan"
/ip firewall filter add chain=forward dst-address=192.191.2.130 protocol=tcp dst-port=80 action=accept comment="No1: Allow HTTP to SRV-Yan"
/ip firewall filter add chain=forward dst-address=192.191.2.130 protocol=icmp action=accept comment="No1: Allow ICMP to SRV-Yan"

/ip firewall filter add chain=forward src-address=192.191.0.0/24 dst-address=192.191.2.130 protocol=tcp dst-port=22 action=accept comment="No2: RhodesIsland SSH to SRV-Yan"

/ip firewall filter add chain=forward dst-address=192.191.2.130 action=drop log=yes log-prefix="DROP-SRVYAN: " comment="No3: Drop other services to SRV-Yan"
```

Penjelasan:

- DNS UDP port 53 diizinkan.
- DNS TCP port 53 diizinkan.
- HTTP TCP port 80 diizinkan.
- ICMP/ping ke SRV-Yan diizinkan.
- SSH TCP port 22 hanya diizinkan dari RhodesIsland.
- Trafik lain menuju SRV-Yan ditolak dan dicatat.

### 19.6 Periksa urutan firewall

Pada setiap router:

```routeros
/ip firewall filter print
```

Pastikan rule berada pada urutan yang benar.

Jika RouterBOARD benar-benar baru di-reset tanpa konfigurasi default, rule di atas dapat dimasukkan sesuai urutan. Jika terdapat rule bawaan atau rule lama, jangan langsung menambahkan duplikat; periksa dan sesuaikan terlebih dahulu.

---

## 20. Tahap 14 — Pengujian Policy Access

Lakukan pengujian dari PC fisik yang berada pada ruang berbeda. Catat IP aktual setiap PC menggunakan:

```cmd
ipconfig
```

### 20.1 Policy No. 1 — Semua ruang boleh mengakses DNS, HTTP, dan ICMP ke SRV-Yan

Lakukan dari RhodesIsland, Ursus, dan Laterano:

```cmd
ping -n 3 192.191.2.130
nslookup www.netics.org
curl -I http://www.netics.org
```

Hasil yang diharapkan:

- Ping berhasil.
- `www.netics.org` resolve menjadi `192.191.2.130`.
- Website memberikan respons `200 OK`.

Untuk menguji DNS melalui TCP dari Windows:

```cmd
nslookup -vc www.netics.org 192.191.2.130
```

### 20.2 Policy No. 2 — SSH hanya dari RhodesIsland ke SRV-Yan

Dari PC RhodesIsland, buka PowerShell:

```powershell
Test-NetConnection 192.191.2.130 -Port 22
```

Rule firewall harus mengizinkan koneksi ini.

Agar hasil `TcpTestSucceeded` menjadi `True`, service SSH harus aktif pada Ubuntu. Jika belum terpasang dan memang diperlukan untuk demonstrasi:

```bash
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
```

Setelah service aktif, ulangi tes dari RhodesIsland.

### 20.3 Policy No. 3 — Ruang lain tidak boleh mengakses layanan selain yang diizinkan pada SRV-Yan

Dari Laterano dan Ursus, uji port SSH:

```powershell
Test-NetConnection 192.191.2.130 -Port 22
```

Uji juga port lain yang tidak diizinkan, misalnya TCP 443:

```powershell
Test-NetConnection 192.191.2.130 -Port 443
```

Hasil yang diharapkan: koneksi tidak berhasil dan rule drop R3 mencatat trafik tersebut.

Catatan: `Connection refused` dapat berarti paket mencapai server tetapi service tidak mendengarkan port tersebut. Untuk membuktikan firewall melakukan drop, periksa counter dan log pada R3, bukan hanya pesan dari client.

### 20.4 Policy No. 4 — Ursus tidak boleh mengakses tujuan selain SRV-Yan

Dari PC Ursus, uji:

```cmd
ping -n 3 <IP-RhodesIsland>
ping -n 3 <IP-Laterano>
ping -n 3 8.8.8.8
```

Ganti placeholder dengan IP aktual PC yang diuji.

Hasil yang diharapkan:

- Ursus tidak dapat mengakses RhodesIsland.
- Ursus tidak dapat mengakses Laterano.
- Ursus tidak dapat mengakses internet.
- Log `DROP-URSUS:` muncul pada R2.

Ursus tetap boleh mengakses layanan SRV-Yan yang diizinkan pada Policy No. 1.

### 20.5 Policy No. 5 — RhodesIsland dan Laterano boleh mengakses Ursus

Dari RhodesIsland:

```cmd
ping -n 3 <IP-Ursus>
```

Dari Laterano:

```cmd
ping -n 3 <IP-Ursus>
```

Hasil yang diharapkan adalah ping berhasil.

Ping membuktikan konektivitas ICMP. Jika asisten meminta pembuktian layanan TCP tertentu, uji port yang memang sedang aktif pada PC Ursus menggunakan:

```powershell
Test-NetConnection <IP-Ursus> -Port <PORT-AKTIF>
```

### 20.6 Periksa counter dan log firewall

Pada R2:

```routeros
/ip firewall filter print stats
/log print where message~"DROP-URSUS"
```

Pada R3:

```routeros
/ip firewall filter print stats
/log print where message~"DROP-SRVYAN"
```

Hasil yang harus terlihat:

- Counter rule accept bertambah ketika layanan yang diizinkan diuji.
- Counter rule drop bertambah ketika layanan yang dilarang diuji.
- Log R2 memiliki prefix `DROP-URSUS:`.
- Log R3 memiliki prefix `DROP-SRVYAN:`.

### 20.7 Perbedaan Connection Refused dan Timeout

| Hasil | Arti umum |
|---|---|
| `Connection refused` | Host tujuan dapat dijangkau, tetapi tidak ada service yang menerima koneksi pada port tersebut atau koneksi ditolak oleh host. |
| `Timed out` | Tidak ada balasan dalam batas waktu; dapat disebabkan paket di-drop firewall atau jalur jaringan bermasalah. |
| `TcpTestSucceeded: True` | Koneksi TCP ke port tujuan berhasil dibuat. |
| Ping berhasil | Koneksi ICMP ke tujuan berhasil. |

Karena itu, selalu cocokkan hasil client dengan counter dan log firewall pada router.

---

## 21. Tahap 15 — Backup Konfigurasi Router

Setelah konfigurasi dan pengujian selesai, simpan backup pada masing-masing RouterBOARD.

### 21.1 Backup R1

```routeros
/system backup save name=R1-FINAL
/export file=R1-FINAL
/file print
```

### 21.2 Backup R2

```routeros
/system backup save name=R2-FINAL
/export file=R2-FINAL
/file print
```

### 21.3 Backup R3

```routeros
/system backup save name=R3-FINAL
/export file=R3-FINAL
/file print
```

Setiap router harus memiliki:

- File `.backup` untuk backup biner RouterOS.
- File `.rsc` untuk export konfigurasi teks.

### 21.4 Unduh file dari WinBox

Pada WinBox:

1. Hubungkan ke router.
2. Buka menu **Files**.
3. Cari file backup dan export router.
4. Drag file ke folder laptop manajemen atau gunakan tombol download yang tersedia.
5. Ulangi pada R1, R2, dan R3.

Buat folder penyimpanan di laptop:

```text
Backup-Praktikum-Final/
├── R1-FINAL.backup
├── R1-FINAL.rsc
├── R2-FINAL.backup
├── R2-FINAL.rsc
├── R3-FINAL.backup
└── R3-FINAL.rsc
```

Pastikan seluruh file benar-benar tersimpan dan ukurannya tidak 0 KB.

---

## 22. Checklist Akhir

### A. Perangkat dan kabel

- [ ] R1, R2, dan R3 sudah diberi label.
- [ ] Ketiga RouterBOARD sudah di-reset.
- [ ] Switch Mercusys menyala.
- [ ] Semua link fisik terpasang sesuai tabel.
- [ ] Kabel WAN ITS masuk ke R1 `ether4`.
- [ ] Lampu link pada port yang digunakan menyala.

### B. Backbone dan manajemen

- [ ] R1 `ether5` = `192.191.2.161/27`.
- [ ] R2 `ether5` = `192.191.2.162/27`.
- [ ] R3 `ether5` = `192.191.2.163/27`.
- [ ] Laptop manajemen = `192.191.2.164/27`.
- [ ] Laptop manajemen dapat ping ketiga router.
- [ ] WinBox dapat mengakses R1, R2, dan R3 melalui IP Backbone.

### C. IP dan DHCP

- [ ] Semua IP interface sesuai tabel.
- [ ] DHCP RhodesIsland aktif pada R1 `ether1`.
- [ ] DHCP Ursus aktif pada R2 `ether4`.
- [ ] DHCP Laterano aktif pada R3 `ether4`.
- [ ] DHCP Yan aktif pada R3 `ether1`.
- [ ] PC Windows memperoleh alamat sesuai subnet.
- [ ] Static lease SRV-Yan menggunakan MAC VM Ubuntu.
- [ ] SRV-Yan memperoleh `192.191.2.130/27`.

### D. Routing dan WAN

- [ ] Semua link point-to-point dapat saling ping.
- [ ] Neighbor OSPF R1, R2, dan R3 berstatus Full.
- [ ] Interface LAN dan Backbone passive.
- [ ] Interface WAN R1 tidak ikut OSPF.
- [ ] R1 mendapatkan lease dari WAN ITS jika WAN menyediakan DHCP.
- [ ] NAT masquerade pada R1 aktif.
- [ ] Default route tersebar melalui OSPF.

### E. DNS dan HTTP

- [ ] BIND aktif pada Ubuntu.
- [ ] `named-checkconf` berhasil.
- [ ] `named-checkzone netics.org` berhasil.
- [ ] `ns1.netics.org` mengarah ke `192.191.2.130`.
- [ ] `www.netics.org` mengarah ke `192.191.2.130`.
- [ ] NGINX aktif.
- [ ] Website `www.netics.org` memberikan HTTP `200 OK`.
- [ ] DHCP seluruh LAN membagikan DNS `192.191.2.130`.

### F. Firewall

- [ ] DNS UDP/TCP 53 ke SRV-Yan diizinkan dari seluruh ruang.
- [ ] HTTP TCP 80 ke SRV-Yan diizinkan dari seluruh ruang.
- [ ] ICMP ke SRV-Yan diizinkan dari seluruh ruang.
- [ ] SSH TCP 22 ke SRV-Yan diizinkan hanya dari RhodesIsland.
- [ ] Layanan lain ke SRV-Yan ditolak.
- [ ] Ursus tidak dapat mengakses tujuan selain SRV-Yan.
- [ ] RhodesIsland dan Laterano dapat mengakses Ursus.
- [ ] Log `DROP-URSUS:` terlihat pada R2.
- [ ] Log `DROP-SRVYAN:` terlihat pada R3.

### G. Backup

- [ ] R1 memiliki `.backup` dan `.rsc`.
- [ ] R2 memiliki `.backup` dan `.rsc`.
- [ ] R3 memiliki `.backup` dan `.rsc`.
- [ ] Semua file sudah diunduh ke laptop manajemen.

---

## 23. Pembagian Waktu 2 Jam

Pembagian ini merupakan target kerja internal tim, bukan pengganti instruksi asisten.

| Waktu | Pekerjaan |
|---|---|
| Menit 00–15 | Identifikasi perangkat, reset RouterBOARD, pemasangan switch dan kabel utama |
| Menit 15–30 | Konfigurasi Backbone, IP laptop manajemen, akses WinBox ke tiga router |
| Menit 30–45 | Konfigurasi IP interface dan DHCP Server |
| Menit 45–60 | Static lease VM Ubuntu dan konfigurasi OSPF |
| Menit 60–70 | WAN ITS, DHCP Client R1, NAT, dan default route OSPF |
| Menit 70–90 | BIND, NGINX, dan pengujian lokal SRV-Yan |
| Menit 90–105 | Distribusi DNS, konfigurasi client Windows, dan firewall |
| Menit 105–115 | Pengujian seluruh Policy Access |
| Menit 115–120 | Backup konfigurasi dan pengecekan akhir |

**Prioritas:** pastikan koneksi fisik, IP, DHCP, dan OSPF berhasil sebelum mengerjakan DNS dan firewall. Jika fondasi jaringan belum benar, pengujian layanan di tahap akhir akan ikut gagal.

---

## 24. Troubleshooting Perangkat Fisik

| Masalah | Kemungkinan penyebab | Pemeriksaan dan tindakan |
|---|---|---|
| RouterBOARD tidak muncul di WinBox Neighbors | Kabel, adapter Ethernet, atau perangkat belum menyala | Periksa lampu link, kabel, dan coba koneksi langsung ke router. |
| Laptop manajemen tidak dapat ping router | IP Backbone atau subnet mask salah | Periksa IP `.161`, `.162`, `.163`, dan IP laptop `.164/27`. |
| Interface router tidak running | Kabel salah port, kabel rusak, atau interface nonaktif | Jalankan `/interface print`, periksa kabel dan lampu link. |
| PC Windows mendapat IP `169.254.x.x` | DHCP Server tidak terjangkau | Periksa kabel, port LAN, DHCP Server, pool, lalu jalankan `ipconfig /renew`. |
| PC Windows mendapat subnet yang salah | Terhubung ke port LAN/router yang salah | Cocokkan kabel dengan tabel port dan periksa `ipconfig /all`. |
| SRV-Yan tidak mendapat IP `.130` | MAC lease salah, VM tidak bridged, atau VM memakai adapter yang salah | Periksa MAC di Ubuntu, mode Bridged, interface Ethernet host, dan lease di R3. |
| OSPF neighbor tidak Full | Link `/30`, area, router ID, atau interface-template salah | Periksa `/routing ospf neighbor print`, `/routing ospf interface print`, dan `/ip address print`. |
| R2/R3 tidak memiliki default route | WAN R1 belum bound atau default route belum diiklankan | Periksa DHCP Client R1 dan `originate-default=if-installed`. |
| R1 tidak mendapat IP WAN | Kabel WAN atau mekanisme akses WAN bermasalah | Periksa `/ip dhcp-client print detail`; konfirmasi parameter WAN ke asisten. |
| Domain internal tidak resolve | BIND mati, zone file salah, atau DNS DHCP belum diatur | Jalankan `named-checkconf`, `named-checkzone`, `systemctl status bind9`, dan `nslookup`. |
| Domain resolve tetapi website gagal | NGINX mati, file index tidak ada, atau server block salah | Jalankan `nginx -t`, `systemctl status nginx`, dan `curl -I`. |
| Ping SRV-Yan gagal dari semua ruang | IP server salah, OSPF belum benar, atau firewall salah urutan | Periksa IP VM, route, dan counter firewall R3. |
| Ursus masih dapat mengakses internet setelah firewall | Rule drop R2 belum aktif atau salah urutan | Periksa `/ip firewall filter print stats` dan log `DROP-URSUS:`. |
| Port yang seharusnya diblokir tetap terbuka | Rule accept terlalu luas atau drop berada di bawah rule yang salah | Periksa urutan rule pada R3 dan counter `DROP-SRVYAN:`. |

### Perintah pemeriksaan cepat RouterOS

```routeros
/interface print
/ip address print
/ip route print
/ip dhcp-server print
/ip dhcp-server lease print
/routing ospf neighbor print
/ip firewall filter print stats
/log print
```

### Perintah pemeriksaan cepat Windows

```cmd
ipconfig /all
ipconfig /release
ipconfig /renew
ping -n 3 192.191.2.130
nslookup www.netics.org
curl -I http://www.netics.org
```

### Perintah pemeriksaan cepat Ubuntu

```bash
ip -br addr
ip route
sudo systemctl status bind9 --no-pager
sudo systemctl status nginx --no-pager
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
dig @127.0.0.1 www.netics.org +short
curl -I -H "Host: www.netics.org" http://127.0.0.1
```

---

## Acuan Dokumen

Panduan ini disusun khusus berdasarkan instruksi **BAGIAN B (Sesi Praktikum Final)** pada lembar Praktikum Final Jaringan Komputer, dengan menggunakan rancangan subnet kelompok `192.191.0.0/22` dan pemetaan interface yang telah ditetapkan untuk kelompok.

- Lembar Praktikum Final Jaringan Komputer — bagian topologi, pemetaan port, subnet, Policy Access, dan Bagian B.
- Rancangan alamat IP kelompok `192.191.0.0/22`.
- Ketentuan implementasi fisik: MikroTik RouterBOARD, switch Mercusys, PC fisik, laptop manajemen Backbone, VM Ubuntu bridged, static lease berdasarkan MAC VM, dan WAN ITS dari ruang LP2.

**Akhir dokumen — Bagian B: Implementasi Fisik Praktikum Final Jaringan Komputer.**
