# Panduan Final Praktikum Jaringan Komputer

## Persiapan GNS3 (Bagian A) dan Implementasi Fisik (Bagian B)

> **Tujuan dokumen:** menjadi panduan kerja tim untuk menyiapkan seluruh
> kebutuhan praktikum final, mulai dari simulasi di GNS3 sampai
> implementasi pada MikroTik RouterBOARD dan perangkat fisik.
>
> **Prefix IP kelompok:** `192.191.0.0/22`  
> **Zona DNS:** `netics.org`  
> **IP SRV-Yan:** `192.191.2.130`  
> **Kode kelompok pada contoh halaman web:** `B11` — ubah jika kode
> kelompok berbeda.

------------------------------------------------------------------------

## Daftar Isi

- [1. Pembagian Pengerjaan dan
  Ketentuan](#1-pembagian-pengerjaan-dan-ketentuan)
- [2. Hubungan dengan Modul 1–5](#2-hubungan-dengan-modul-15)
- [3. Gambaran Topologi](#3-gambaran-topologi)
- [4. Pemetaan Perangkat dan Port](#4-pemetaan-perangkat-dan-port)
- [5. Rancangan IP dan VLSM](#5-rancangan-ip-dan-vlsm)
- [Bagian A: Persiapan di GNS3](#bagian-a-persiapan-di-gns3)
  - [6.1 Membuat Topologi](#61-membuat-topologi)
  - [6.2 Konfigurasi IP Router](#62-konfigurasi-ip-router)
  - [6.3 Pengujian Backbone](#63-pengujian-backbone)
  - [6.4 DHCP Server dan Static Lease](#64-dhcp-server-dan-static-lease)
  - [6.5 Konfigurasi OSPF](#65-konfigurasi-ospf)
  - [6.6 Pengujian Antar-Client](#66-pengujian-antar-client)
  - [6.7 NAT dan Default Route](#67-nat-dan-default-route)
  - [6.8 DNS BIND dan Web Server
    NGINX](#68-dns-bind-dan-web-server-nginx)
  - [6.9 Distribusi DNS melalui DHCP](#69-distribusi-dns-melalui-dhcp)
  - [6.10 Firewall sesuai Policy
    Access](#610-firewall-sesuai-policy-access)
  - [6.11 Backup Konfigurasi dan Export
    Project](#611-backup-konfigurasi-dan-export-project)
- [Bagian B: Implementasi Fisik Saat
  Praktikum](#bagian-b-implementasi-fisik-saat-praktikum)
- [8. Checklist Pengujian Akhir](#8-checklist-pengujian-akhir)
- [9. Troubleshooting Cepat](#9-troubleshooting-cepat)
- [10. Pembagian Waktu yang
  Disarankan](#10-pembagian-waktu-yang-disarankan)
- [11. Referensi](#11-referensi)

------------------------------------------------------------------------

## 1. Pembagian Pengerjaan dan Ketentuan

Praktikum final dibagi menjadi dua bagian yang saling berhubungan.

| Bagian | Dikerjakan di mana?                          | Tujuan                                                                                                            |
|:-------|:---------------------------------------------|:------------------------------------------------------------------------------------------------------------------|
| **A**  | GNS3, di luar sesi praktikum                 | Menyelesaikan simulasi, konfigurasi, dan pengujian seluruh jaringan menggunakan MikroTik-CHR dan `netics-pc`.     |
| **B**  | Perangkat fisik, saat sesi praktikum offline | Menerapkan topologi dan konfigurasi Bagian A pada MikroTik RouterBOARD, switch Mercusys, PC fisik, dan VM Ubuntu. |

### Ketentuan dari lembar praktikum

- Praktikan diharapkan sudah mempelajari Modul 1 sampai Modul 5.
- Bagian A dikerjakan terlebih dahulu di GNS3, di luar sesi praktikum.
- Bagian B dilaksanakan secara offline dengan durasi pengerjaan **2
  jam**.
- Asisten penguji melakukan penilaian selama **30 menit setelah
  pengerjaan**.
- Tidak ada remedial.
- Referensi online diperbolehkan, tetapi lembar praktikum menyatakan
  bahwa **AI Overview/LLM tidak boleh digunakan untuk menjawab soal**.
  Patuhi aturan asisten dan gunakan dokumen ini sebagai catatan
  persiapan tim, bukan sebagai pengganti pemahaman materi.

### Prinsip pengerjaan

1.  Selesaikan Bagian A sampai semua checklist berhasil.
2.  Simpan konfigurasi setiap router dalam format `.backup` dan `.rsc`.
3.  Simpan juga project GNS3 agar topologi dapat dibuka kembali.
4.  Saat Bagian B, gunakan rancangan IP dan pemetaan port yang sama.
5.  Sesuaikan bagian yang memang berbeda: **NAT1 pada GNS3 diganti
    dengan koneksi WAN ITS pada implementasi fisik**.
6.  Jangan mengimpor konfigurasi lama secara membabi buta. Periksa
    kembali interface, MAC address SRV-Yan, dan status WAN.

------------------------------------------------------------------------

## 2. Hubungan dengan Modul 1–5

Materi final menggabungkan beberapa konsep dari lima modul berikut.

| Modul                                                                                                                | Materi yang perlu dikuasai                                                                                                 | Penerapan pada praktikum final                                                                                         |
|:---------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------|
| [Modul 1 — Crimping dan Wireshark](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-1) | Dasar IP dan port, tools jaringan seperti `ping`, `ssh`, `nc`, topologi, switch, DHCP, crimping kabel, dan analisis paket. | Memahami alamat IP, koneksi fisik, port layanan, pengujian koneksi, serta analisis trafik.                             |
| [Modul 2 — Jaringan Komputer](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-2)      | Penggunaan GNS3, koneksi NAT, NGINX, reverse proxy, model jaringan, DNS, dan zone file.                                    | Menyiapkan simulasi, koneksi internet, DNS authoritative, dan web server SRV-Yan.                                      |
| [Modul 3 — Jaringan Komputer](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-3)      | TCP dan UDP, TCP three-way handshake, sequence/ACK, analisis trafik, `iperf3`, `tcpdump`, dan simulasi jaringan.           | Memahami DNS UDP/TCP, HTTP, SSH, serta membedakan koneksi yang ditolak firewall dan koneksi yang ditolak oleh service. |
| [Modul 4 — Jaringan Komputer](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-4)      | MikroTik-CHR, subnetting, VLSM, routing statis, routing dinamis, dan OSPF.                                                 | Menjadi dasar konfigurasi router, alokasi IP, OSPF, dan penyebaran default route.                                      |
| [Modul 5 — Jaringan Komputer](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-5)      | MikroTik RouterBOARD, akses WinBox, reset/restore, firewall, logging, dan NAT.                                             | Menjadi dasar implementasi fisik Bagian B, firewall policy, NAT, serta pengelolaan RouterBOARD.                        |

------------------------------------------------------------------------

## 3. Gambaran Topologi

Topologi terdiri dari tiga router yang saling terhubung, empat segmen
LAN, satu switch backbone, dan satu koneksi WAN.

``` mermaid
flowchart TB
    WAN["NAT1 (Bagian A) / WAN ITS (Bagian B)"]
    R1["R1"]
    R2["R2"]
    R3["R3"]
    SW["SW-Backbone"]
    RI["RhodesIsland"]
    UR["Ursus"]
    LA["Laterano"]
    YAN["SRV-Yan<br/>DNS + NGINX"]

    WAN ---|"R1 ether4"| R1
    R1 ---|"ether2 ↔ ether2"| R2
    R1 ---|"ether3 ↔ ether3"| R3
    R2 ---|"ether3 ↔ ether2"| R3

    R1 ---|"ether5"| SW
    R2 ---|"ether5"| SW
    R3 ---|"ether5"| SW

    R1 ---|"ether1"| RI
    R2 ---|"ether4"| UR
    R3 ---|"ether4"| LA
    R3 ---|"ether1"| YAN
```

**Perbedaan utama A dan B:**

- **Bagian A:** `R1 ether4` terhubung ke node `NAT1` di GNS3.
- **Bagian B:** `R1 ether4` terhubung ke jaringan **WAN ITS**
  menggunakan kabel Ethernet yang tersedia di ruang LP2.
- Backbone tetap menggunakan `ether5` dari ketiga router yang terhubung
  ke switch Mercusys.
- Pada Bagian B, satu laptop kelompok digunakan untuk mengelola MikroTik
  melalui backbone. Laptop lain digunakan untuk menjalankan VM Ubuntu
  SRV-Yan.

------------------------------------------------------------------------

## 4. Pemetaan Perangkat dan Port

### 4.1 Pemetaan perangkat

| Node             | Peran                               | Bagian A — GNS3      | Bagian B — Fisik                      |
|:-----------------|:------------------------------------|----------------------|:--------------------------------------|
| R1               | Router RhodesIsland dan gateway WAN | MikroTik-CHR         | MikroTik RouterBOARD                  |
| R2               | Router Ursus                        | MikroTik-CHR         | MikroTik RouterBOARD                  |
| R3               | Router Laterano dan SRV-Yan         | MikroTik-CHR         | MikroTik RouterBOARD                  |
| SW-Backbone      | Switch backbone                     | Ethernet Switch GNS3 | Switch Mercusys                       |
| RhodesIsland     | Client uji                          | `netics-pc`          | PC/laptop fisik                       |
| Ursus            | Client uji                          | `netics-pc`          | PC/laptop fisik                       |
| Laterano         | Client uji                          | `netics-pc`          | PC/laptop fisik                       |
| SRV-Yan          | DNS dan HTTP server                 | `netics-pc`          | VM Ubuntu yang di-bridge ke Ethernet  |
| Laptop manajemen | Mengelola router melalui backbone   | Tidak wajib          | Laptop kelompok                       |
| WAN              | Akses jaringan luar                 | NAT1                 | WAN ITS dari kabel Ethernet ruang LP2 |

### 4.2 Pemetaan port

| Link             | Ujung 1                               | Ujung 2                                      |
|:-----------------|:--------------------------------------|:---------------------------------------------|
| LAN RhodesIsland | R1 `ether1`                           | RhodesIsland `eth0`                          |
| Link R1–R2       | R1 `ether2`                           | R2 `ether2`                                  |
| Link R1–R3       | R1 `ether3`                           | R3 `ether3`                                  |
| Link R2–R3       | R2 `ether3`                           | R3 `ether2`                                  |
| LAN Ursus        | R2 `ether4`                           | Ursus `eth0`                                 |
| LAN SRV-Yan      | R3 `ether1`                           | SRV-Yan `eth0` / interface VM yang di-bridge |
| LAN Laterano     | R3 `ether4`                           | Laterano `eth0`                              |
| Backbone         | R1 `ether5`, R2 `ether5`, R3 `ether5` | Port bebas pada SW-Backbone                  |
| WAN              | R1 `ether4`                           | NAT1 pada Bagian A / WAN ITS pada Bagian B   |

**Catatan penting:**

- Aktifkan **Show/Hide interface labels** di GNS3 agar label port
  terlihat.
- Pada perangkat fisik, periksa kembali label port dan jalankan
  `/interface print` sebelum memasang kabel.
- Jangan menukar `R3 ether2` dan `R3 ether3`: `R3 ether2` terhubung ke
  R2, sedangkan `R3 ether3` terhubung ke R1.
- Port switch backbone bebas karena switch Mercusys berfungsi sebagai
  switch unmanaged.

------------------------------------------------------------------------

## 5. Rancangan IP dan VLSM

Prefix yang digunakan kelompok adalah:

``` text
192.191.0.0/22
```

Rentang keseluruhan adalah `192.191.0.0` sampai `192.191.3.255`, dengan
total 1.024 alamat.

### 5.1 Tabel alokasi subnet final

| Segmen       | Kebutuhan host/interface | Prefix | Network address | Gateway / IP router             | Pool DHCP                     | Broadcast       |
|:-------------|-------------------------:|-------:|:----------------|:--------------------------------|:------------------------------|:----------------|
| RhodesIsland |                 220 host |  `/24` | `192.191.0.0`   | `192.191.0.1` — R1 `ether1`     | `192.191.0.10–192.191.0.254`  | `192.191.0.255` |
| Ursus        |                 150 host |  `/24` | `192.191.1.0`   | `192.191.1.1` — R2 `ether4`     | `192.191.1.10–192.191.1.254`  | `192.191.1.255` |
| Laterano     |                  75 host |  `/25` | `192.191.2.0`   | `192.191.2.1` — R3 `ether4`     | `192.191.2.10–192.191.2.126`  | `192.191.2.127` |
| Yan          |                  20 host |  `/27` | `192.191.2.128` | `192.191.2.129` — R3 `ether1`   | `192.191.2.135–192.191.2.158` | `192.191.2.159` |
| Backbone     |     Minimal 16 interface |  `/27` | `192.191.2.160` | R1 `.161`, R2 `.162`, R3 `.163` | Tidak ada                     | `192.191.2.191` |
| Link R1–R2   |                   2 host |  `/30` | `192.191.2.192` | R1 `.193`, R2 `.194`            | Tidak ada                     | `192.191.2.195` |
| Link R1–R3   |                   2 host |  `/30` | `192.191.2.196` | R1 `.197`, R3 `.198`            | Tidak ada                     | `192.191.2.199` |
| Link R2–R3   |                   2 host |  `/30` | `192.191.2.200` | R2 `.201`, R3 `.202`            | Tidak ada                     | `192.191.2.203` |

### 5.2 Catatan perhitungan

- VLSM dikerjakan dari kebutuhan host terbesar ke terkecil.
- Rumus dasar: `2^h - 2 ≥ jumlah host`, dengan `h` adalah jumlah bit
  host.
- RhodesIsland membutuhkan 220 host, sehingga `/24` menyediakan 254
  alamat usable.
- Ursus membutuhkan 150 host, sehingga `/24` menyediakan 254 alamat
  usable.
- Laterano membutuhkan 75 host, sehingga `/25` menyediakan 126 alamat
  usable.
- Yan membutuhkan 20 host, sehingga `/27` menyediakan 30 alamat usable.
- Backbone membutuhkan minimal `2^(n+1)` interface. Karena terdapat tiga
  MikroTik, `n = 3`, sehingga kebutuhan minimal adalah `2^(3+1) = 16`
  interface. `/28` hanya menyediakan 14 alamat usable, sehingga
  digunakan `/27` yang menyediakan 30 alamat usable.
- Setiap link point-to-point antar-router menggunakan `/30`, dengan dua
  alamat usable.

### 5.3 Alamat khusus SRV-Yan dan laptop manajemen

| Perangkat        | IP                            | Keterangan                                              |
|:-----------------|:------------------------------|:--------------------------------------------------------|
| Gateway Yan      | `192.191.2.129/27`            | R3 `ether1`                                             |
| SRV-Yan          | `192.191.2.130/27`            | DHCP static lease, di luar pool                         |
| Cadangan         | `192.191.2.131–192.191.2.134` | Tidak dimasukkan ke pool DHCP                           |
| Laptop manajemen | `192.191.2.164/27`            | IP statis pada NIC laptop yang terhubung ke SW-Backbone |

Laptop manajemen menggunakan alamat `.164/27` agar dapat mengakses IP
backbone ketiga router. Untuk kebutuhan mengakses router yang berada
pada subnet yang sama, default gateway pada laptop manajemen tidak wajib
diisi.

------------------------------------------------------------------------

## Bagian A: Persiapan di GNS3

Bagian ini harus diselesaikan sebelum sesi praktikum fisik.

## 6.1 Membuat Topologi

Buat project baru, misalnya:

``` text
Final-Jarkom-B11
```

Tambahkan perangkat:

- 3 × MikroTik-CHR: `R1`, `R2`, `R3`
- 1 × Ethernet Switch: `SW-Backbone`
- 4 × `netics-pc`: `RhodesIsland`, `Ursus`, `Laterano`, `SRV-Yan`
- 1 × NAT: `NAT1`

Hubungkan perangkat sesuai tabel [Pemetaan Port](#42-pemetaan-port).

Sebelum konfigurasi:

1.  Pastikan semua link terpasang pada port yang benar.
2.  Nyalakan ketiga router dan semua client.
3.  Buka console setiap router.
4.  Pastikan RouterOS yang digunakan mendukung konfigurasi OSPF RouterOS
    v7 (`/routing ospf interface-template`).
5.  Simpan project GNS3 secara berkala.

## 6.2 Konfigurasi IP Router

Perintah berikut menggunakan RouterOS v7 dan prefix kelompok `192.191`.

> Jalankan setiap blok pada router yang sesuai. Jangan menempelkan
> konfigurasi R1 ke terminal R2 atau R3.

### R1

``` routeros
/system identity set name=R1
/ip address add address=192.191.0.1/24 interface=ether1 comment="LAN RhodesIsland"
/ip address add address=192.191.2.193/30 interface=ether2 comment="Link R1-R2"
/ip address add address=192.191.2.197/30 interface=ether3 comment="Link R1-R3"
/ip address add address=192.191.2.161/27 interface=ether5 comment="Backbone"
```

`ether4` belum diberi IP statis karena nantinya memperoleh IP dari NAT1
melalui DHCP Client.

### R2

``` routeros
/system identity set name=R2
/ip address add address=192.191.2.194/30 interface=ether2 comment="Link R1-R2"
/ip address add address=192.191.2.201/30 interface=ether3 comment="Link R2-R3"
/ip address add address=192.191.1.1/24 interface=ether4 comment="LAN Ursus"
/ip address add address=192.191.2.162/27 interface=ether5 comment="Backbone"
```

### R3

``` routeros
/system identity set name=R3
/ip address add address=192.191.2.129/27 interface=ether1 comment="LAN SRV-Yan"
/ip address add address=192.191.2.202/30 interface=ether2 comment="Link R2-R3"
/ip address add address=192.191.2.198/30 interface=ether3 comment="Link R1-R3"
/ip address add address=192.191.2.1/25 interface=ether4 comment="LAN Laterano"
/ip address add address=192.191.2.163/27 interface=ether5 comment="Backbone"
```

### Verifikasi IP router

Jalankan pada setiap router:

``` routeros
/ip address print
/interface print
```

Pastikan alamat dan interface sesuai tabel. Jika ada IP yang salah,
hapus entri yang salah terlebih dahulu, kemudian tambahkan alamat yang
benar.

## 6.3 Pengujian Backbone

Backbone adalah jaringan `192.191.2.160/27` yang menghubungkan `ether5`
ketiga router melalui SW-Backbone.

Jalankan pengujian berikut:

**Dari R1:**

``` routeros
ping 192.191.2.162
ping 192.191.2.163
```

**Dari R2:**

``` routeros
ping 192.191.2.161
ping 192.191.2.163
```

**Dari R3:**

``` routeros
ping 192.191.2.161
ping 192.191.2.162
```

**Kriteria berhasil:** ketiga router mendapatkan reply ketika melakukan
ping ke dua router lainnya melalui jaringan backbone.

Jika gagal, periksa kabel `ether5`, port switch, alamat `/27`, dan
status interface.

## 6.4 DHCP Server dan Static Lease

DHCP Server hanya dibuat pada empat segmen LAN:

- RhodesIsland pada R1 `ether1`
- Ursus pada R2 `ether4`
- Laterano pada R3 `ether4`
- Yan pada R3 `ether1`

### DHCP R1 — RhodesIsland

``` routeros
/ip pool add name=pool-rhodes ranges=192.191.0.10-192.191.0.254
/ip dhcp-server network add address=192.191.0.0/24 gateway=192.191.0.1
/ip dhcp-server add name=dhcp-rhodes interface=ether1 address-pool=pool-rhodes disabled=no
```

### DHCP R2 — Ursus

``` routeros
/ip pool add name=pool-ursus ranges=192.191.1.10-192.191.1.254
/ip dhcp-server network add address=192.191.1.0/24 gateway=192.191.1.1
/ip dhcp-server add name=dhcp-ursus interface=ether4 address-pool=pool-ursus disabled=no
```

### DHCP R3 — Laterano dan Yan

``` routeros
/ip pool add name=pool-laterano ranges=192.191.2.10-192.191.2.126
/ip dhcp-server network add address=192.191.2.0/25 gateway=192.191.2.1
/ip dhcp-server add name=dhcp-laterano interface=ether4 address-pool=pool-laterano disabled=no

/ip pool add name=pool-yan ranges=192.191.2.135-192.191.2.158
/ip dhcp-server network add address=192.191.2.128/27 gateway=192.191.2.129
/ip dhcp-server add name=dhcp-yan interface=ether1 address-pool=pool-yan disabled=no
```

### Static lease SRV-Yan

SRV-Yan harus selalu mendapatkan IP `192.191.2.130`, bukan alamat acak
dari pool.

1.  Buka console SRV-Yan.
2.  Cari MAC address interface yang terhubung ke R3:

``` bash
ip link show eth0
```

3.  Catat MAC address setelah `link/ether`.
4.  Pada terminal R3, ganti `AA:BB:CC:DD:EE:FF` dengan MAC address
    SRV-Yan:

``` routeros
/ip dhcp-server lease add address=192.191.2.130 mac-address=AA:BB:CC:DD:EE:FF server=dhcp-yan comment="Static SRV-Yan"
```

5.  Minta ulang alamat DHCP pada SRV-Yan:

``` bash
ip addr flush dev eth0
udhcpc -i eth0
ip -4 addr show eth0
```

6.  Verifikasi pada R3:

``` routeros
/ip dhcp-server lease print detail
```

**Kriteria berhasil:** SRV-Yan memperoleh `192.191.2.130/27` dan lease
tersebut berstatus `bound`, bukan dynamic lease biasa. IP `.130` berada
di luar pool `.135–.158`.

### Verifikasi seluruh client

Pada setiap client:

``` bash
ip -4 addr show eth0
ip route
```

Rentang yang diharapkan:

| Client       | IP yang diharapkan           |
|:-------------|:-----------------------------|
| RhodesIsland | `192.191.0.10–192.191.0.254` |
| Ursus        | `192.191.1.10–192.191.1.254` |
| Laterano     | `192.191.2.10–192.191.2.126` |
| SRV-Yan      | **`192.191.2.130/27`**       |

Uji gateway masing-masing:

``` bash
# RhodesIsland
ping -c 3 192.191.0.1

# Ursus
ping -c 3 192.191.1.1

# Laterano
ping -c 3 192.191.2.1

# SRV-Yan
ping -c 3 192.191.2.129
```

## 6.5 Konfigurasi OSPF

Ketentuan OSPF:

- Ketiga router menggunakan OSPFv2.
- Tidak boleh membuat static route antar-router.
- Link antar-router menggunakan tipe **point-to-point (`ptp`)**.
- Interface LAN dan backbone dimasukkan sebagai **passive**.
- Interface uplink R1 `ether4` tidak dimasukkan ke OSPF.
- Semua router berada pada area backbone `0.0.0.0`.

### Peta interface OSPF

| Router | Router ID | Interface point-to-point | Interface passive            | Tidak diikutkan |
|:-------|:----------|:-------------------------|:-----------------------------|:----------------|
| R1     | `1.1.1.1` | `ether2`, `ether3`       | `ether1`, `ether5`           | `ether4`        |
| R2     | `2.2.2.2` | `ether2`, `ether3`       | `ether4`, `ether5`           | —               |
| R3     | `3.3.3.3` | `ether2`, `ether3`       | `ether1`, `ether4`, `ether5` | —               |

### OSPF R1

``` routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=1.1.1.1 disabled=no
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-v2 disabled=no
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp disabled=no
/routing ospf interface-template add area=area0 interfaces=ether1,ether5 passive=yes disabled=no
```

### OSPF R2

``` routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=2.2.2.2 disabled=no
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-v2 disabled=no
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp disabled=no
/routing ospf interface-template add area=area0 interfaces=ether4,ether5 passive=yes disabled=no
```

### OSPF R3

``` routeros
/routing ospf instance add name=ospf-v2 version=2 router-id=3.3.3.3 disabled=no
/routing ospf area add name=area0 area-id=0.0.0.0 instance=ospf-v2 disabled=no
/routing ospf interface-template add area=area0 interfaces=ether2,ether3 type=ptp disabled=no
/routing ospf interface-template add area=area0 interfaces=ether1,ether4,ether5 passive=yes disabled=no
```

### Verifikasi OSPF

Tunggu beberapa detik setelah semua router selesai dikonfigurasi.

Pada setiap router:

``` routeros
/routing ospf neighbor print
/routing ospf interface print
/ip route print
```

**Kriteria berhasil:**

- R1 melihat neighbor `2.2.2.2` melalui `ether2` dan `3.3.3.3` melalui
  `ether3`.
- R2 melihat neighbor `1.1.1.1` melalui `ether2` dan `3.3.3.3` melalui
  `ether3`.
- R3 melihat neighbor `1.1.1.1` melalui `ether3` dan `2.2.2.2` melalui
  `ether2`.
- Semua neighbor mencapai state `Full`.
- Tidak ada neighbor OSPF yang terbentuk melalui `ether5`.
- `ether2` dan `ether3` bertipe `ptp`.
- Interface LAN dan `ether5` berstatus passive.
- `ether4` R1 tidak muncul sebagai interface OSPF.
- Rute jaringan router lain muncul sebagai rute OSPF dinamis (umumnya
  berflag `DAo` dan distance `110`).

**Ingat:** OSPF otomatis mempelajari dan menyebarkan rute. Jangan
menambahkan static route antar-router untuk menggantikan OSPF.

## 6.6 Pengujian Antar-Client

Catat IP setiap client terlebih dahulu:

``` bash
ip -4 addr show eth0
```

Kemudian lakukan ping silang.

**Dari RhodesIsland:**

``` bash
ping -c 3 192.191.2.130
ping -c 3 <IP-Ursus>
ping -c 3 <IP-Laterano>
```

**Dari Ursus:**

``` bash
ping -c 3 192.191.2.130
ping -c 3 <IP-Laterano>
```

**Dari Laterano:**

``` bash
ping -c 3 192.191.2.130
```

Ganti `<IP-Ursus>` dan `<IP-Laterano>` dengan alamat yang benar-benar
diperoleh dari DHCP.

**Kriteria berhasil:** client yang berbeda subnet dapat saling
berkomunikasi melalui routing OSPF.

## 6.7 NAT dan Default Route

Pada Bagian A, hanya R1 yang terhubung ke NAT1 melalui `ether4`.

### Konfigurasi R1

``` routeros
/ip dhcp-client add interface=ether4 add-default-route=yes use-peer-dns=yes disabled=no
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade comment="NAT ke Internet"
/routing ospf instance set [find name=ospf-v2] originate-default=if-installed
```

Penjelasan:

- DHCP Client membuat R1 memperoleh IP dan default gateway dari NAT1.
- Masquerade menerjemahkan alamat sumber jaringan internal saat paket
  keluar melalui `ether4`.
- `originate-default=if-installed` membuat R1 mengumumkan default route
  ke router OSPF lain selama default route aktif tersedia pada R1.

### Verifikasi

Pada R1:

``` routeros
/ip dhcp-client print detail
/ip route print
ping 8.8.8.8
```

Pastikan DHCP Client berstatus `bound` dan default route `0.0.0.0/0`
tersedia.

Pada R2 dan R3:

``` routeros
/ip route print
ping 8.8.8.8
```

Pastikan keduanya mempelajari default route dari OSPF.

Pada client:

``` bash
ping -c 3 8.8.8.8
```

Pada tahap ini gunakan IP publik untuk menguji koneksi internet. DNS
internal belum didistribusikan sampai langkah berikutnya.

## 6.8 DNS BIND dan Web Server NGINX

SRV-Yan menjalankan dua layanan:

1.  **BIND/named:** DNS authoritative untuk zona `netics.org`.
2.  **NGINX:** HTTP server yang melayani `www.netics.org`.

Alamat SRV-Yan harus tetap `192.191.2.130`.

### A. Instalasi paket pada SRV-Yan GNS3 (`netics-pc`)

Appliance `netics-pc` umumnya berbasis Alpine Linux.

``` bash
apk update
apk add bind bind-tools nginx curl
mkdir -p /var/cache/bind /etc/bind /var/www/netics
```

Jika perintah `named` atau `named-checkconf` tidak ditemukan, periksa
lokasi program dan tambahkan direktori sistem ke PATH:

``` bash
export PATH=$PATH:/usr/local/sbin:/usr/sbin:/sbin
```

### B. Konfigurasi BIND

Buat `/etc/bind/named.conf.options`:

``` bash
cat <<'EOF' > /etc/bind/named.conf.options
options {
    directory "/var/cache/bind";
    listen-on { any; };
    allow-query { localhost; 192.191.0.0/22; };
    recursion yes;
    allow-recursion { localhost; 192.191.0.0/22; };
    forwarders {
        1.1.1.1;
        8.8.8.8;
    };
    dnssec-validation no;
};
EOF
```

Buat `/etc/bind/named.conf.local`:

``` bash
cat <<'EOF' > /etc/bind/named.conf.local
zone "netics.org" {
    type master;
    file "/etc/bind/db.netics.org";
};
EOF
```

Buat zone file `/etc/bind/db.netics.org`:

``` bash
cat <<'EOF' > /etc/bind/db.netics.org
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
EOF
```

Untuk appliance Alpine yang konfigurasi utamanya belum meng-include
kedua file tersebut, buat `/etc/bind/named.conf`:

``` bash
cat <<'EOF' > /etc/bind/named.conf
include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
EOF
```

### C. Validasi dan jalankan BIND

``` bash
named-checkconf
named-checkzone netics.org /etc/bind/db.netics.org
```

Jika tidak ada error, jalankan BIND:

``` bash
pkill named 2>/dev/null
named -c /etc/bind/named.conf
```

Uji DNS langsung pada SRV-Yan:

``` bash
dig @127.0.0.1 www.netics.org +short
dig @127.0.0.1 ns1.netics.org +short
dig @127.0.0.1 google.com +short
```

Hasil yang diharapkan:

- `www.netics.org` → `192.191.2.130`
- `ns1.netics.org` → `192.191.2.130`
- `google.com` → satu atau beberapa IP publik Google, sebagai bukti
  forwarder bekerja.

### D. Buat halaman web NGINX

Buat `/var/www/netics/index.html`:

``` bash
cat <<'EOF' > /var/www/netics/index.html
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>www.netics.org</title>
    <style>
        * {
            box-sizing: border-box;
        }
        body {
            margin: 0;
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            font-family: Arial, sans-serif;
            background: #f1f5f9;
            color: #1e293b;
        }
        .container {
            max-width: 600px;
            margin: 20px;
            padding: 45px 35px;
            text-align: center;
            background: white;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.08);
        }
        h1 {
            margin-bottom: 15px;
            color: #2563eb;
            font-size: 2rem;
        }
        p {
            color: #64748b;
            line-height: 1.7;
        }
        .message {
            margin: 25px 0;
            font-size: 1.1rem;
            color: #334155;
        }
        .footer {
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid #e2e8f0;
            font-size: 0.9rem;
        }
        .highlight {
            font-weight: bold;
            color: #2563eb;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Selamat! 🎉🎉</h1>
        <p class="message">
            Sudah berhasil menamatkan
            <span class="highlight">Praktikum Jarkom</span>!
        </p>
        <div class="footer">
            <p>
                Hosted on <span class="highlight">SRV-Yan</span><br>
                <span class="highlight">B11</span>
            </p>
        </div>
    </div>
</body>
</html>
EOF
```

Jika kode kelompok bukan B11, ganti teks `B11` pada file HTML.

### E. Konfigurasi NGINX pada appliance Alpine

Buat server block `/etc/nginx/http.d/netics.conf`:

``` bash
mkdir -p /etc/nginx/http.d

cat <<'EOF' > /etc/nginx/http.d/netics.conf
server {
    listen 80;
    server_name www.netics.org netics.org;
    root /var/www/netics;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
EOF
```

Jika konfigurasi default mengganggu, nonaktifkan file default yang
aktif. Lalu uji dan jalankan:

``` bash
nginx -t
pkill nginx 2>/dev/null
nginx
```

Uji dari SRV-Yan:

``` bash
curl -I -H "Host: www.netics.org" http://127.0.0.1
curl -H "Host: www.netics.org" http://127.0.0.1
```

**Kriteria berhasil:** `nginx -t` menyatakan konfigurasi valid dan
respons HTTP menunjukkan `200 OK`.

### F. Catatan untuk Ubuntu pada Bagian B

Bagian B menggunakan VM Ubuntu, bukan appliance Alpine. Konfigurasi zona
BIND dan isi HTML tetap sama, tetapi perintah instalasi, service, dan
lokasi server block NGINX dapat berbeda.

Jika paket belum tersedia:

``` bash
sudo apt update
sudo apt install -y bind9 bind9-utils dnsutils nginx curl
```

Gunakan file BIND berikut:

- `/etc/bind/named.conf.options`
- `/etc/bind/named.conf.local`
- `/etc/bind/db.netics.org`

Pada Ubuntu, file `/etc/bind/named.conf` bawaan biasanya sudah
meng-include `named.conf.options` dan `named.conf.local`. Periksa
terlebih dahulu dan **jangan menimpa konfigurasi utama bawaan tanpa
alasan**.

Validasi dan jalankan BIND:

``` bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
sudo systemctl enable --now bind9
sudo systemctl restart bind9
```

Untuk NGINX Ubuntu, buat `/etc/nginx/sites-available/netics.conf` dengan
isi server block yang sama, lalu aktifkan:

``` bash
sudo mkdir -p /var/www/netics
sudo ln -s /etc/nginx/sites-available/netics.conf /etc/nginx/sites-enabled/netics.conf
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl restart nginx
```

Jika instalasi Ubuntu menggunakan `conf.d` alih-alih
`sites-available/sites-enabled`, letakkan server block di
`/etc/nginx/conf.d/netics.conf`.

## 6.9 Distribusi DNS melalui DHCP

Setelah DNS BIND di SRV-Yan berjalan, sebarkan alamat DNS
`192.191.2.130` melalui DHCP Server pada setiap router.

**R1:**

``` routeros
/ip dhcp-server network set [find address="192.191.0.0/24"] dns-server=192.191.2.130
```

**R2:**

``` routeros
/ip dhcp-server network set [find address="192.191.1.0/24"] dns-server=192.191.2.130
```

**R3:**

``` routeros
/ip dhcp-server network set [find address="192.191.2.0/25"] dns-server=192.191.2.130
/ip dhcp-server network set [find address="192.191.2.128/27"] dns-server=192.191.2.130
```

Pada setiap client, minta ulang DHCP. Untuk appliance Alpine:

``` bash
udhcpc -i eth0
cat /etc/resolv.conf
```

Pastikan `nameserver 192.191.2.130` muncul.

Uji dari client:

``` bash
dig www.netics.org +short
dig +tcp www.netics.org +short
ping -c 2 www.netics.org
curl -I http://www.netics.org
ping -c 2 google.com
```

**Kriteria berhasil:** client dapat me-resolve `www.netics.org` menjadi
`192.191.2.130`, mengakses halaman NGINX, dan melakukan resolusi domain
eksternal melalui forwarder.

## 6.10 Firewall sesuai Policy Access

Firewall yang diminta berada pada **`chain=forward`**, karena aturan
mengendalikan trafik yang melewati router menuju jaringan atau server
lain.

### Prinsip urutan rule

1.  `established,related` ditempatkan paling atas agar paket balasan
    dari koneksi yang sudah diizinkan dapat kembali.
2.  `invalid` di-drop setelah rule established/related.
3.  Rule izin layanan diletakkan sebelum rule drop.
4.  Rule drop terakhir yang relevan diberi logging agar trafik yang
    ditolak dapat diperiksa.

### Pembagian tanggung jawab

| Router | Tanggung jawab                                                                                                          |
|:-------|:------------------------------------------------------------------------------------------------------------------------|
| R1     | Rule dasar stateful: menerima `established,related` dan menolak `invalid`.                                              |
| R2     | Mengatur kebijakan trafik Ursus, termasuk akses RhodesIsland/Laterano ke Ursus dan pembatasan trafik keluar dari Ursus. |
| R3     | Mengatur akses menuju SRV-Yan: DNS, HTTP, ICMP, SSH dari RhodesIsland, dan drop layanan lain.                           |

### A. Firewall R1

``` routeros
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="Accept established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="Drop invalid"
```

### B. Firewall R2 — Policy Ursus

``` routeros
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="Accept established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="Drop invalid"

/ip firewall filter add chain=forward src-address=192.191.0.0/24 dst-address=192.191.1.0/24 action=accept comment="No5: RhodesIsland to Ursus"
/ip firewall filter add chain=forward src-address=192.191.2.0/25 dst-address=192.191.1.0/24 action=accept comment="No5: Laterano to Ursus"

/ip firewall filter add chain=forward src-address=192.191.1.0/24 dst-address=!192.191.2.130 action=drop log=yes log-prefix="DROP-URSUS: " comment="No4: Block Ursus except SRV-Yan"
```

Penjelasan rule terakhir:

- `src-address=192.191.1.0/24` berarti sumber trafik berasal dari
  jaringan Ursus.
- `dst-address=!192.191.2.130` berarti tujuan adalah semua alamat selain
  SRV-Yan.
- Trafik Ursus menuju SRV-Yan tetap diteruskan ke R3 untuk diperiksa
  oleh firewall R3.
- Trafik Ursus ke RhodesIsland, Laterano, atau internet akan di-drop dan
  dicatat pada log R2.

### C. Firewall R3 — Policy SRV-Yan

``` routeros
/ip firewall filter add chain=forward connection-state=established,related action=accept comment="Accept established,related"
/ip firewall filter add chain=forward connection-state=invalid action=drop comment="Drop invalid"

/ip firewall filter add chain=forward dst-address=192.191.2.130 protocol=udp dst-port=53 action=accept comment="No1: Allow DNS UDP to SRV-Yan"
/ip firewall filter add chain=forward dst-address=192.191.2.130 protocol=tcp dst-port=53 action=accept comment="No1: Allow DNS TCP to SRV-Yan"
/ip firewall filter add chain=forward dst-address=192.191.2.130 protocol=tcp dst-port=80 action=accept comment="No1: Allow HTTP to SRV-Yan"
/ip firewall filter add chain=forward dst-address=192.191.2.130 protocol=icmp action=accept comment="No1: Allow ICMP to SRV-Yan"

/ip firewall filter add chain=forward src-address=192.191.0.0/24 dst-address=192.191.2.130 protocol=tcp dst-port=22 action=accept comment="No2: RhodesIsland SSH to SRV-Yan"

/ip firewall filter add chain=forward dst-address=192.191.2.130 action=drop log=yes log-prefix="DROP-SRVYAN: " comment="No3: Drop other services to SRV-Yan"
```

Rule terakhir memastikan layanan menuju SRV-Yan selain DNS, HTTP, ICMP,
dan SSH dari RhodesIsland ditolak serta dicatat.

> **Perhatian:** urutan rule penting. Jangan memindahkan rule drop ke
> atas rule accept. Jika sebelumnya sudah ada firewall rule lain,
> periksa `/ip firewall filter print` sebelum menambahkan konfigurasi
> agar urutannya tidak bertabrakan atau terduplikasi.

### D. Tabel policy yang harus dibuktikan

| No. | Sumber → Tujuan                       | Layanan                           | Hasil  |
|----:|:--------------------------------------|:----------------------------------|:-------|
|   1 | Seluruh ruang → SRV-Yan               | DNS UDP/TCP 53, HTTP TCP 80, ICMP | Accept |
|   2 | RhodesIsland → SRV-Yan                | SSH TCP 22                        | Accept |
|   3 | Ruang lain → SRV-Yan                  | Layanan selain yang diizinkan     | Drop   |
|   4 | Ursus → seluruh tujuan selain SRV-Yan | Seluruh layanan                   | Drop   |
|   5 | RhodesIsland dan Laterano → Ursus     | Seluruh layanan                   | Accept |

### E. Pengujian firewall

Sebelum menguji, catat IP client dengan:

``` bash
ip -4 addr show eth0
```

Agar counter mudah diamati, penghitung rule dapat di-reset pada router
terkait:

``` routeros
/ip firewall filter reset-counters-all
```

Jalankan pengujian berikut.

| Pengujian                        | Dari client                                              | Perintah                                                                                                                  | Hasil yang diharapkan                                                                                                                          |
|:---------------------------------|:---------------------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------|
| No. 1 — DNS, HTTP, ICMP          | RhodesIsland, Laterano, Ursus                            | `ping -c 2 192.191.2.130`, `dig www.netics.org +short`, `dig +tcp www.netics.org +short`, `curl -I http://www.netics.org` | Ping berhasil, DNS UDP/TCP menghasilkan `192.191.2.130`, HTTP `200 OK`.                                                                        |
| No. 2 — SSH diizinkan            | RhodesIsland                                             | `nc -zv -w 3 192.191.2.130 22`                                                                                            | Lolos firewall. Bisa `open` jika SSH aktif atau `Connection refused` secara instan jika service belum aktif. Counter rule SSH di R3 bertambah. |
| No. 3 — layanan lain diblokir    | Laterano dan Ursus; uji juga RhodesIsland untuk port 443 | `nc -zv -w 3 192.191.2.130 22` dan `nc -zv -w 3 192.191.2.130 443`                                                        | Untuk layanan yang tidak diizinkan, koneksi timeout dan log `DROP-SRVYAN:` muncul di R3.                                                       |
| No. 4 — Ursus ke luar diblokir   | Ursus                                                    | `ping -c 2 <IP-RhodesIsland>`, `ping -c 2 <IP-Laterano>`, `ping -c 2 8.8.8.8`                                             | 100% packet loss dan log `DROP-URSUS:` muncul di R2.                                                                                           |
| No. 5 — akses ke Ursus diizinkan | RhodesIsland dan Laterano                                | `ping -c 2 <IP-Ursus>`                                                                                                    | Ping berhasil. Paket balasan dari Ursus lolos melalui rule `established,related`.                                                              |

Ganti alamat dalam tanda `<...>` dengan IP aktual yang diperoleh dari
DHCP.

### F. Memeriksa counter dan log

Pada R2 dan R3:

``` routeros
/ip firewall filter print stats
/log print where message~"DROP"
```

Yang perlu diperhatikan:

- **R2:** counter rule No. 5 dan No. 4 bertambah sesuai pengujian. Log
  penolakan Ursus memiliki prefix `DROP-URSUS:`.
- **R3:** counter rule DNS UDP/TCP, HTTP, ICMP, SSH, dan drop bertambah
  sesuai pengujian. Log penolakan layanan SRV-Yan memiliki prefix
  `DROP-SRVYAN:`.

### G. Memahami `Connection refused` dan `timeout`

Keduanya memiliki arti berbeda:

- **`Connection refused` secara instan:** paket sudah sampai ke SRV-Yan,
  tetapi tidak ada service yang mendengarkan port tersebut. Ini dapat
  menjadi bukti bahwa paket dari RhodesIsland lolos dari firewall untuk
  port 22.
- **`timed out`:** paket tidak mendapatkan balasan dalam batas waktu.
  Untuk pengujian port yang memang diblokir, ini adalah hasil yang
  diharapkan.

Jika ingin pengujian SSH dari RhodesIsland menampilkan `open` atau
`succeeded`, aktifkan SSH server pada SRV-Yan.

Pada Ubuntu:

``` bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

Pada Alpine:

``` bash
apk add openssh
ssh-keygen -A
mkdir -p /run/sshd
/usr/sbin/sshd
```

Setelah SSH aktif, ulangi pengujian dari RhodesIsland dan bandingkan
dengan Laterano/Ursus.

## 6.11 Backup Konfigurasi dan Export Project

Setelah semua pengujian berhasil, simpan konfigurasi pada
**masing-masing router**.

### R1

``` routeros
/system backup save name=R1-B11
/export file=R1-B11
/file print
```

### R2

``` routeros
/system backup save name=R2-B11
/export file=R2-B11
/file print
```

### R3

``` routeros
/system backup save name=R3-B11
/export file=R3-B11
/file print
```

Pastikan setiap router memiliki dua jenis file:

- `.backup` — backup biner RouterOS.
- `.rsc` — export konfigurasi berbentuk teks yang dapat dibaca dan
  digunakan kembali.

Unduh atau salin file backup ke laptop kelompok melalui WinBox bagian
**Files** atau metode transfer yang tersedia.

### Export project GNS3

Simpan project GNS3 dalam format portable agar dapat dipindahkan dan
dibuka di komputer lain:

1.  Pilih menu **File → Export Project** atau **Export portable
    project**.
2.  Pilih project final kelompok.
3.  Gunakan kompresi yang disarankan GNS3.
4.  Simpan file hasil export di folder backup kelompok.
5.  Pastikan file hasil export dapat ditemukan dan ukurannya tidak 0 KB.

### Catatan persistensi SRV-Yan di GNS3

Appliance `netics-pc` dapat memiliki direktori persisten yang terbatas.
Modul pengenalan GNS3 menjelaskan penggunaan persistent volume, antara
lain `/root`, `/etc`, dan `/etc/network`.

- Simpan script pemulihan seperti `init-srv-yan.sh` di `/root`.
- Simpan salinan script tersebut di laptop kelompok atau repository.
- Pastikan konfigurasi BIND dan NGINX dapat dibuat ulang jika node
  dihapus atau dibuat ulang.
- Perhatikan bahwa direktori web `/var/www/netics` belum tentu termasuk
  volume persisten pada template yang digunakan. Simpan salinan
  `index.html` secara terpisah.
- Jangan menganggap instalasi paket dan konfigurasi otomatis aman hanya
  karena project GNS3 sudah disimpan.

------------------------------------------------------------------------

## Bagian B: Implementasi Fisik Saat Praktikum

Bagian B menerapkan rancangan Bagian A pada perangkat fisik. **Jangan
membuat rancangan IP atau topologi baru** kecuali ada instruksi dari
asisten.

## 7.1 Perangkat yang harus disiapkan

- 3 MikroTik RouterBOARD untuk R1, R2, R3.
- 1 switch Mercusys.
- PC/laptop fisik untuk RhodesIsland, Ursus, dan Laterano.
- 1 laptop untuk manajemen MikroTik melalui backbone.
- 1 laptop lain untuk menjalankan VM Ubuntu SRV-Yan.
- Kabel Ethernet yang cukup.
- WinBox pada laptop manajemen.
- VM Ubuntu dengan BIND/named dan NGINX terpasang.

**Penting:** laptop yang menjalankan VM Ubuntu SRV-Yan harus berbeda
dari laptop yang digunakan untuk mengelola MikroTik.

## 7.2 Pasang kabel sesuai topologi

Gunakan tabel [Pemetaan Port](#42-pemetaan-port) sebagai acuan.

Urutan pemasangan yang disarankan:

1.  Hubungkan R1 `ether2` ke R2 `ether2`.
2.  Hubungkan R1 `ether3` ke R3 `ether3`.
3.  Hubungkan R2 `ether3` ke R3 `ether2`.
4.  Hubungkan R1, R2, dan R3 `ether5` ke port bebas pada switch
    Mercusys.
5.  Hubungkan PC RhodesIsland ke R1 `ether1`.
6.  Hubungkan PC Ursus ke R2 `ether4`.
7.  Hubungkan PC Laterano ke R3 `ether4`.
8.  Hubungkan interface Ethernet VM Ubuntu SRV-Yan ke R3 `ether1`
    melalui mode bridged.
9.  Hubungkan kabel WAN ITS ke R1 `ether4`.
10. Hubungkan laptop manajemen ke port bebas pada switch Mercusys.

Periksa lampu link pada port router dan switch. Pastikan tidak ada kabel
yang tertukar.

## 7.3 Reset RouterBOARD

Setiap RouterBOARD harus dibersihkan sesuai ketentuan praktikum.

> **Peringatan:** reset menghapus konfigurasi pada router. Pastikan
> router yang di-reset benar dan tidak menyimpan konfigurasi penting
> yang harus dipertahankan.

Jika dapat masuk ke terminal RouterOS, gunakan:

``` routeros
/system reset-configuration no-defaults=yes
```

Router akan restart dan kembali dalam kondisi tanpa konfigurasi default.

Setelah reset:

1.  Buka WinBox pada laptop manajemen.
2.  Buka tab **Neighbors**.
3.  Pilih perangkat berdasarkan MAC address.
4.  Login menggunakan akun yang berlaku pada perangkat. Pada beberapa
    versi, username awal adalah `admin` dengan password kosong; versi
    lain dapat meminta password saat login pertama.
5.  Beri identitas router sesuai perangkat: `R1`, `R2`, atau `R3`.

Jika tidak dapat menemukan router, periksa koneksi kabel dan pastikan
laptop berada pada interface Ethernet yang aktif. Modul RouterBOARD juga
membahas akses melalui WinBox, WebFig, SSH, dan console.

## 7.4 Siapkan akses manajemen melalui backbone

Laptop manajemen harus terhubung ke switch Mercusys yang sama dengan
ketiga interface `ether5` router.

Atur IPv4 Ethernet laptop manajemen secara manual:

| Pengaturan      | Nilai                                           |
|:----------------|:------------------------------------------------|
| IP address      | `192.191.2.164`                                 |
| Subnet mask     | `255.255.255.224`                               |
| Default gateway | Kosongkan untuk akses lokal backbone            |
| DNS             | Tidak wajib untuk pengelolaan router melalui IP |

Setelah alamat `ether5` ketiga router dikonfigurasi, laptop manajemen
dapat mengakses:

| Router | IP backbone     |
|:-------|:----------------|
| R1     | `192.191.2.161` |
| R2     | `192.191.2.162` |
| R3     | `192.191.2.163` |

Lakukan ping dari laptop manajemen:

``` bash
ping 192.191.2.161
ping 192.191.2.162
ping 192.191.2.163
```

Jika berhasil, lanjutkan pengelolaan melalui WinBox menggunakan alamat
IP backbone masing-masing router.

## 7.5 Terapkan konfigurasi Bagian A ke RouterBOARD

Setelah akses backbone berhasil:

1.  Atur identity setiap router.
2.  Masukkan IP pada seluruh interface sesuai tabel.
3.  Pastikan IP `ether5` sama dengan rancangan.
4.  Konfigurasikan DHCP Server pada LAN masing-masing.
5.  Buat static lease SRV-Yan menggunakan **MAC address VM Ubuntu yang
    sebenarnya**.
6.  Konfigurasikan OSPF sesuai tabel interface.
7.  Hubungkan R1 `ether4` ke WAN ITS dan aktifkan DHCP Client.
8.  Pasang NAT masquerade pada R1.
9.  Pastikan default route tersebar melalui OSPF.
10. Konfigurasikan DNS BIND dan NGINX pada VM Ubuntu.
11. Distribusikan DNS server melalui DHCP.
12. Terapkan firewall dan lakukan seluruh pengujian.

Perintah RouterOS untuk IP, DHCP, OSPF, NAT, DNS DHCP option, firewall,
dan backup sama dengan Bagian A. Gunakan blok perintah pada bagian
sebelumnya sebagai acuan.

### Perhatian saat menggunakan file `.rsc` dari GNS3

Asisten praktikum memperbolehkan konfigurasi dilakukan satu per satu
atau menggunakan import `.rsc`. Jika memilih import:

- Gunakan file router yang benar: `R1-B11.rsc` untuk R1, dan seterusnya.
- Pastikan nama interface pada RouterBOARD sama dengan rancangan.
- Periksa kembali alamat IP dan status interface.
- **Perbarui MAC address static lease SRV-Yan** dengan MAC interface VM
  Ubuntu yang digunakan saat praktikum. MAC appliance `netics-pc` di
  GNS3 tidak sama dengan MAC VM Ubuntu.
- Pastikan DHCP Client pada R1 `ether4` aktif dan mendapatkan lease dari
  WAN ITS.
- Periksa ulang OSPF neighbor dan default route setelah import.

Jangan mengimpor `.backup` CHR ke RouterBOARD yang berbeda
perangkat/jenis. Gunakan export `.rsc` sebagai konfigurasi yang dapat
diperiksa dan disesuaikan.

## 7.6 Konfigurasi VM Ubuntu sebagai SRV-Yan

Pada laptop server:

1.  Jalankan VM Ubuntu.
2.  Atur network adapter VM ke **Bridged Adapter**.
3.  Pilih NIC Ethernet fisik laptop yang terhubung ke R3 `ether1`.
4.  Jangan memilih Wi-Fi jika praktikum mengharuskan VM terhubung
    melalui port Ethernet.
5.  Pastikan interface VM memperoleh koneksi jaringan melalui DHCP.

Cari nama interface dan MAC address VM:

``` bash
ip -br link
ip -br addr
```

Nama interface Ubuntu dapat berupa `ens33`, `enp0s3`, atau nama lain,
bukan selalu `eth0`.

Catat MAC address interface yang di-bridge. Gunakan MAC tersebut pada
static lease DHCP di R3:

``` routeros
/ip dhcp-server lease add address=192.191.2.130 mac-address=AA:BB:CC:DD:EE:FF server=dhcp-yan comment="Static SRV-Yan"
```

Ganti MAC contoh dengan MAC yang benar-benar terlihat dari dalam VM
Ubuntu.

Pastikan VM mendapatkan:

``` text
192.191.2.130/27
Gateway: 192.191.2.129
DNS:     192.191.2.130
```

Jangan mengatur IP statis manual pada VM jika ketentuan mengharuskan
SRV-Yan memperoleh alamat melalui DHCP static lease.

### Konfigurasi service Ubuntu

Gunakan konfigurasi BIND dan NGINX pada [Bagian
6.8](#68-dns-bind-dan-web-server-nginx), khususnya subbagian **Catatan
untuk Ubuntu pada Bagian B**.

Pastikan:

``` bash
sudo named-checkconf
sudo named-checkzone netics.org /etc/bind/db.netics.org
sudo systemctl status bind9
sudo nginx -t
sudo systemctl status nginx
```

Uji:

``` bash
dig @127.0.0.1 www.netics.org +short
dig @127.0.0.1 google.com +short
curl -I -H "Host: www.netics.org" http://127.0.0.1
```

## 7.7 Ganti NAT1 dengan WAN ITS

Pada Bagian B, tidak ada node NAT1. Gunakan kabel Ethernet WAN ITS dari
ruang LP2 yang terhubung ke R1 `ether4`.

Pada R1:

``` routeros
/ip dhcp-client add interface=ether4 add-default-route=yes use-peer-dns=yes disabled=no
/ip firewall nat add chain=srcnat out-interface=ether4 action=masquerade comment="NAT ke WAN ITS"
/routing ospf instance set [find name=ospf-v2] originate-default=if-installed
```

Verifikasi:

``` routeros
/ip dhcp-client print detail
/ip route print
ping 8.8.8.8
```

Pastikan DHCP Client pada `ether4` mendapatkan alamat dan default route.
Jika tidak mendapatkan lease, periksa kabel WAN, link interface, dan
ketentuan akses jaringan ITS bersama asisten. Jangan mengarang alamat IP
statis WAN.

------------------------------------------------------------------------

## 8. Checklist Pengujian Akhir

Gunakan checklist ini sebelum menyatakan konfigurasi selesai.

### 8.1 Topologi dan IP

- [ ] R1, R2, R3 terhubung sesuai pemetaan port.
- [ ] Semua port `ether5` terhubung ke switch backbone.
- [ ] Semua IP router sesuai tabel VLSM.
- [ ] Tidak ada IP yang terduplikasi.
- [ ] Laptop manajemen dapat ping `.161`, `.162`, dan `.163`.

### 8.2 DHCP

- [ ] RhodesIsland mendapatkan IP dari subnet `192.191.0.0/24`.
- [ ] Ursus mendapatkan IP dari subnet `192.191.1.0/24`.
- [ ] Laterano mendapatkan IP dari subnet `192.191.2.0/25`.
- [ ] SRV-Yan selalu mendapatkan `192.191.2.130/27`.
- [ ] Static lease SRV-Yan menggunakan MAC address VM yang benar.

### 8.3 OSPF dan routing

- [ ] Setiap router melihat dua neighbor OSPF dengan state `Full`.
- [ ] Link antar-router bertipe point-to-point.
- [ ] Interface LAN dan backbone berstatus passive.
- [ ] Uplink R1 `ether4` tidak diikutkan ke OSPF.
- [ ] Tidak ada static route antar-router.
- [ ] Semua client dapat saling ping sebelum firewall diterapkan.

### 8.4 WAN dan NAT

- [ ] DHCP Client R1 `ether4` berstatus `bound`.
- [ ] R1 memiliki default route.
- [ ] R2 dan R3 mempelajari default route dari OSPF.
- [ ] NAT masquerade aktif pada R1.
- [ ] Client dapat ping `8.8.8.8` sebelum policy firewall membatasi
  trafik Ursus.

### 8.5 DNS dan HTTP

- [ ] BIND/named berjalan pada SRV-Yan.
- [ ] Zona `netics.org` berhasil divalidasi.
- [ ] `ns1.netics.org` mengarah ke `192.191.2.130`.
- [ ] `www.netics.org` mengarah ke `192.191.2.130`.
- [ ] Forwarder `1.1.1.1` atau `8.8.8.8` berfungsi.
- [ ] NGINX berjalan dan menampilkan halaman kelompok.
- [ ] Semua DHCP network mengirimkan DNS server `192.191.2.130`.

### 8.6 Firewall

- [ ] DNS UDP/TCP 53 dari seluruh ruang ke SRV-Yan berhasil.
- [ ] HTTP TCP 80 dari seluruh ruang ke SRV-Yan berhasil.
- [ ] ICMP dari seluruh ruang ke SRV-Yan berhasil.
- [ ] SSH TCP 22 ke SRV-Yan hanya diizinkan dari RhodesIsland.
- [ ] Layanan lain menuju SRV-Yan diblokir.
- [ ] Ursus tidak dapat mengakses tujuan selain SRV-Yan.
- [ ] RhodesIsland dan Laterano dapat mengakses Ursus.
- [ ] Log `DROP-URSUS:` terlihat di R2 saat pengujian No. 4.
- [ ] Log `DROP-SRVYAN:` terlihat di R3 saat pengujian No. 3.

### 8.7 Backup

- [ ] R1 memiliki file `.backup` dan `.rsc`.
- [ ] R2 memiliki file `.backup` dan `.rsc`.
- [ ] R3 memiliki file `.backup` dan `.rsc`.
- [ ] File backup sudah disalin ke laptop kelompok.
- [ ] Project GNS3 sudah diexport dan dapat dibuka kembali.

------------------------------------------------------------------------

## 9. Troubleshooting Cepat

| Gejala                                             | Kemungkinan penyebab                                                                                                  | Pemeriksaan                                                                                   |
|:---------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------|
| Client tidak mendapat IP                           | DHCP Server mati, kabel salah, interface salah, pool habis                                                            | `/ip dhcp-server print`, `/ip pool print`, `/ip dhcp-server lease print`, `ip link show eth0` |
| SRV-Yan tidak mendapat `.130`                      | MAC static lease salah atau MAC yang dipakai masih MAC appliance GNS3                                                 | `ip link show` di VM, lalu periksa `/ip dhcp-server lease print detail` di R3                 |
| Ping gateway gagal                                 | Salah subnet, gateway, interface, atau kabel                                                                          | `/ip address print`, `/interface print`, `ip route` pada client                               |
| Backbone tidak saling ping                         | Port `ether5` salah, switch/kabel bermasalah, IP `/27` salah                                                          | Ping antar-IP `.161`, `.162`, `.163`; cek link dan alamat                                     |
| OSPF neighbor tidak `Full`                         | Port link antar-router salah, alamat `/30` tidak cocok, OSPF tidak aktif, atau firewall input memblokir protokol OSPF | `/routing ospf neighbor print`, `/routing ospf interface print`, `/ip address print`          |
| Antar-client tidak saling ping                     | OSPF belum terbentuk atau route belum dipelajari                                                                      | `/ip route print`, `/routing ospf neighbor print`                                             |
| R1 bisa internet tetapi R2/R3 tidak                | Default route belum diumumkan melalui OSPF atau NAT belum benar                                                       | Periksa `originate-default=if-installed`, `/ip route print`, dan NAT di R1                    |
| IP server benar tetapi domain tidak resolve        | BIND tidak berjalan, zone file salah, atau DNS belum disebarkan melalui DHCP                                          | `named-checkconf`, `named-checkzone`, `dig`, `cat /etc/resolv.conf`                           |
| Domain resolve tetapi web tidak terbuka            | NGINX tidak aktif, server block salah, atau TCP 80 diblokir                                                           | `nginx -t`, `systemctl status nginx`, `curl`, counter firewall R3                             |
| SSH menghasilkan `Connection refused`              | Paket sampai ke server tetapi service SSH belum aktif                                                                 | Periksa counter rule SSH R3 dan status `sshd`                                                 |
| SSH menghasilkan timeout dari client yang dilarang | Firewall berhasil melakukan drop                                                                                      | Periksa counter dan log `DROP-SRVYAN:` di R3                                                  |
| WAN ITS tidak mendapat IP                          | Kabel/link salah atau akses WAN memerlukan ketentuan tertentu dari ITS                                                | `/interface print`, `/ip dhcp-client print detail`; konfirmasi ke asisten                     |

**Catatan RouterBOARD:** jika menggunakan konfigurasi default pabrik,
beberapa port dapat berada dalam bridge dan firewall bawaan dapat
memengaruhi akses. Praktikum ini menggunakan reset tanpa default agar
konfigurasi dapat dibangun sesuai rancangan. Jika asisten
menginstruksikan metode reset lain, ikuti instruksi asisten dan periksa
kembali konfigurasi bawaan.

------------------------------------------------------------------------

## 10. Pembagian Waktu yang Disarankan

Bagian B memiliki waktu pengerjaan 2 jam. Pembagian berikut hanya target
internal tim agar pekerjaan tidak menumpuk di akhir.

| Waktu         | Fokus                                                                      |
|:--------------|:---------------------------------------------------------------------------|
| 00–15 menit   | Cek perangkat, reset RouterBOARD, pasang kabel, dan identifikasi port.     |
| 15–30 menit   | Konfigurasi IP backbone dan akses tiga router melalui laptop manajemen.    |
| 30–50 menit   | Konfigurasi IP interface LAN/link dan DHCP, termasuk static lease SRV-Yan. |
| 50–70 menit   | Konfigurasi dan verifikasi OSPF.                                           |
| 70–80 menit   | Hubungkan WAN ITS, DHCP Client, NAT, dan default route OSPF.               |
| 80–100 menit  | Pastikan VM Ubuntu, BIND, NGINX, dan distribusi DNS berjalan.              |
| 100–115 menit | Terapkan firewall dan lakukan tes policy access.                           |
| 115–120 menit | Simpan backup/export dan pastikan semua file tersimpan.                    |

Jika satu tahap belum berhasil, jangan langsung melanjutkan ke tahap
berikutnya. Perbaiki layer yang bermasalah terlebih dahulu: fisik/link →
IP → DHCP → routing → WAN → DNS/HTTP → firewall.

------------------------------------------------------------------------

## 11. Referensi

### Dokumen praktikum

- [Praktikum Final Jaringan
  Komputer](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom)
- [Modul
  1](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-1)
- [Modul
  2](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-2)
- [Modul
  3](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-3)
- [Modul
  4](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-4)
- [Modul
  5](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-5)
- [Modul Pengenalan
  GNS3](https://github.com/arsitektur-jaringan-komputer/Modul-Jarkom/tree/master/Modul-GNS3)

### Catatan sumber

Rancangan topologi, kebutuhan host, pembagian subnet, pemetaan port,
pembagian Bagian A/B, dan policy access pada dokumen ini mengikuti
lembar **Praktikum Final Jaringan Komputer** yang diberikan. Alamat IP
`192.191.0.0/22` dan contoh kode kelompok `B11` mengikuti panduan GNS3
yang disertakan bersama materi.

Konfigurasi perintah merupakan panduan persiapan berdasarkan rancangan
tersebut. Selalu cocokkan kondisi perangkat, versi RouterOS, interface,
serta instruksi asisten saat pelaksanaan fisik.

------------------------------------------------------------------------

**Akhir dokumen — semoga praktikum final berjalan lancar.**
