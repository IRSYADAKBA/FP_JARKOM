# Panduan DHCP Client di Windows 10/11

## Pengganti Perintah `udhcpc` untuk Laptop Client Praktikum Jaringan Komputer

> **Tujuan:** membantu anggota kelompok yang menggunakan laptop Windows
> sebagai client DHCP pada praktikum final Jaringan Komputer.
>
> **Prefix jaringan kelompok:** `192.191.0.0/22`  
> **DNS internal:** `192.191.2.130`  
> **Zona DNS:** `netics.org`

------------------------------------------------------------------------

## 1. Hal Penting: Windows Tidak Menggunakan `udhcpc`

`udhcpc` adalah program DHCP client yang umum digunakan pada Linux
berbasis BusyBox, termasuk beberapa appliance `netics-pc` di GNS3.

**Windows 10/11 tidak perlu menginstal atau menjalankan `udhcpc`.**
Windows sudah memiliki layanan bawaan bernama **DHCP Client** yang
meminta alamat IP secara otomatis dari DHCP Server MikroTik.

| Sistem operasi / perangkat    | Cara meminta alamat DHCP               |
|-------------------------------|----------------------------------------|
| Linux / appliance `netics-pc` | `udhcpc -i eth0`                       |
| Windows 10/11                 | `ipconfig /renew`                      |
| Windows melalui GUI           | **Obtain an IP address automatically** |

Jadi, apabila laptop client kelompok menggunakan Windows, gunakan
panduan ini sebagai pengganti langkah `udhcpc`.

## 2. Pastikan Laptop Terhubung ke Port LAN yang Benar

Sambungkan kabel Ethernet laptop Windows ke port router sesuai
ruang/client yang sedang diuji.

| Client           | Port router | Gateway         | Rentang IP DHCP yang diharapkan |
|------------------|-------------|-----------------|---------------------------------|
| RhodesIsland     | R1 `ether1` | `192.191.0.1`   | `192.191.0.10–192.191.0.254`    |
| Ursus            | R2 `ether4` | `192.191.1.1`   | `192.191.1.10–192.191.1.254`    |
| Laterano         | R3 `ether4` | `192.191.2.1`   | `192.191.2.10–192.191.2.126`    |
| Yan client biasa | R3 `ether1` | `192.191.2.129` | `192.191.2.135–192.191.2.158`   |

**Catatan khusus Yan:**

- IP `192.191.2.130` disediakan untuk SRV-Yan melalui DHCP static lease.
- Laptop Windows client biasa di LAN Yan tidak seharusnya mengambil
  alamat `.130`; alamat itu khusus SRV-Yan.
- Jika SRV-Yan dijalankan sebagai VM Ubuntu, static lease harus
  menggunakan MAC address interface jaringan VM yang di-bridge ke
  Ethernet.

Sebelum pengujian, putuskan sementara koneksi Wi-Fi agar pengujian
benar-benar melewati kabel Ethernet dan router praktikum. Jangan lakukan
ini jika Wi-Fi sedang diperlukan untuk pekerjaan lain.

## 3. Cara 1 — Mengaktifkan DHCP melalui Pengaturan Windows

Ini cara paling mudah dan disarankan untuk pemula.

### Langkah 1: Buka Network Connections

1.  Tekan `Windows + R`.
2.  Ketik `ncpa.cpl`.
3.  Tekan Enter.
4.  Cari adapter **Ethernet** yang kabelnya terhubung ke router
    praktikum.

### Langkah 2: Buka Properties Ethernet

1.  Klik kanan adapter **Ethernet**.
2.  Pilih **Properties**.
3.  Klik dua kali **Internet Protocol Version 4 (TCP/IPv4)**.

### Langkah 3: Pilih konfigurasi otomatis

Pastikan dua pilihan berikut aktif:

- **Obtain an IP address automatically**
- **Obtain DNS server address automatically**

Klik **OK**, kemudian klik **Close**.

Jika Windows menggunakan bahasa Indonesia, pilihannya dapat tampil
sebagai:

- **Dapatkan alamat IP secara otomatis**
- **Dapatkan alamat server DNS secara otomatis**

### Langkah 4: Minta alamat DHCP terbaru

Setelah pengaturan disimpan, lanjutkan ke bagian 4 untuk meminta dan
memeriksa alamat IP.

------------------------------------------------------------------------

## 4. Cara 2 — Meminta IP DHCP melalui Command Prompt

Cara ini merupakan padanan perintah `udhcpc` pada Windows.

### Langkah 1: Buka Command Prompt

1.  Tekan tombol Windows.
2.  Ketik `cmd`.
3.  Buka **Command Prompt**.

Perintah pemeriksaan biasa tidak harus dijalankan sebagai Administrator.
Jika Windows menolak perintah tertentu, buka Command Prompt dengan **Run
as administrator**.

### Langkah 2: Periksa nama adapter dan konfigurasi

``` cmd
ipconfig /all
```

Cari bagian adapter Ethernet yang digunakan. Perhatikan:

- `Description`: nama perangkat jaringan.
- `DHCP Enabled`: seharusnya `Yes`.
- `Physical Address`: MAC address adapter.
- `IPv4 Address`: alamat IP yang diterima.
- `Subnet Mask`: subnet mask.
- `Default Gateway`: alamat gateway router.
- `DHCP Server`: alamat DHCP Server yang memberikan lease.
- `DNS Servers`: alamat DNS yang digunakan.

### Langkah 3: Lepaskan alamat IP lama (opsional)

Jika laptop masih menyimpan lease lama atau berpindah segmen:

``` cmd
ipconfig /release
```

Koneksi jaringan dapat terputus sementara sampai alamat baru diperoleh.

### Langkah 4: Minta alamat IP baru

``` cmd
ipconfig /renew
```

Windows akan meminta alamat IP baru kepada DHCP Server yang dapat
dijangkau melalui adapter jaringan. Tunggu sampai proses selesai.

### Langkah 5: Periksa hasilnya

``` cmd
ipconfig /all
```

Pastikan alamat IP sesuai dengan segmen tempat laptop terhubung.

### Ringkasan perintah

| Tujuan                  | Perintah Windows     |
|-------------------------|----------------------|
| Melihat konfigurasi IP  | `ipconfig /all`      |
| Melepaskan lease DHCP   | `ipconfig /release`  |
| Meminta lease DHCP baru | `ipconfig /renew`    |
| Membersihkan cache DNS  | `ipconfig /flushdns` |
| Melihat routing table   | `route print`        |

Jika ingin memperbarui adapter tertentu saja, gunakan nama adapter yang
terlihat di Windows:

``` cmd
ipconfig /release "Ethernet"
ipconfig /renew "Ethernet"
```

Ganti `Ethernet` jika nama adapter di laptop berbeda, misalnya
`Ethernet 2`.

------------------------------------------------------------------------

## 5. Cara 3 — Menggunakan PowerShell

PowerShell dapat digunakan untuk memeriksa dan mengaktifkan DHCP pada
adapter Windows.

### Langkah 1: Buka PowerShell sebagai Administrator

Klik kanan Start, lalu pilih **Terminal (Admin)** atau **Windows
PowerShell (Admin)**.

### Langkah 2: Lihat nama adapter

``` powershell
Get-NetAdapter
```

Contoh nama adapter:

``` text
Name       InterfaceDescription                  Status
----       --------------------                  ------
Ethernet   Realtek PCIe GbE Family Controller    Up
Wi-Fi      Intel Wireless Adapter                Up
```

### Langkah 3: Aktifkan DHCP IPv4

Jika nama adapter adalah `Ethernet`:

``` powershell
Set-NetIPInterface -InterfaceAlias "Ethernet" -AddressFamily IPv4 -Dhcp Enabled
```

### Langkah 4: Atur DNS agar mengikuti DHCP

``` powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddresses
```

### Langkah 5: Minta lease baru

``` powershell
ipconfig /release "Ethernet"
ipconfig /renew "Ethernet"
```

### Langkah 6: Verifikasi

``` powershell
Get-NetIPConfiguration -InterfaceAlias "Ethernet"
```

Jika nama adapter berbeda, ganti `Ethernet` dengan nama yang ditampilkan
oleh `Get-NetAdapter`.

------------------------------------------------------------------------

## 6. Verifikasi Alamat IP Sesuai Segmen

Setelah DHCP berhasil, bandingkan hasil `ipconfig` dengan tabel berikut.

| Lokasi laptop    | IPv4 yang diharapkan          | Subnet mask       | Default gateway |
|------------------|-------------------------------|-------------------|-----------------|
| RhodesIsland     | `192.191.0.10–192.191.0.254`  | `255.255.255.0`   | `192.191.0.1`   |
| Ursus            | `192.191.1.10–192.191.1.254`  | `255.255.255.0`   | `192.191.1.1`   |
| Laterano         | `192.191.2.10–192.191.2.126`  | `255.255.255.128` | `192.191.2.1`   |
| Yan client biasa | `192.191.2.135–192.191.2.158` | `255.255.255.224` | `192.191.2.129` |

Contoh jika laptop terhubung ke LAN RhodesIsland:

``` text
IPv4 Address . . . . . . . . . : 192.191.0.10
Subnet Mask  . . . . . . . . . : 255.255.255.0
Default Gateway . . . . . . . : 192.191.0.1
DHCP Enabled . . . . . . . . . : Yes
```

Alamat aktual tidak harus selalu `.10`. Windows dapat memperoleh alamat
lain selama masih berada di pool DHCP segmen tersebut.

------------------------------------------------------------------------

## 7. Uji Koneksi dari Windows

Setelah alamat IP didapatkan, lakukan pengujian berurutan.

### 7.1 Ping gateway lokal

Contoh untuk RhodesIsland:

``` cmd
ping -n 3 192.191.0.1
```

Sesuaikan alamat gateway jika laptop berada di segmen lain.

### 7.2 Uji koneksi ke SRV-Yan

``` cmd
ping -n 3 192.191.2.130
```

Jika firewall sudah diterapkan, ICMP ke SRV-Yan seharusnya diizinkan
dari seluruh ruang.

### 7.3 Uji DNS internal

``` cmd
nslookup www.netics.org 192.191.2.130
```

Hasil yang diharapkan menunjukkan:

``` text
Name:    www.netics.org
Address: 192.191.2.130
```

Uji juga DNS melalui konfigurasi yang diterima dari DHCP:

``` cmd
nslookup www.netics.org
```

### 7.4 Uji DNS eksternal

``` cmd
nslookup google.com 192.191.2.130
```

Hasilnya harus menampilkan satu atau beberapa alamat IP hasil resolusi.

### 7.5 Uji website

Pada Windows 10/11 yang memiliki `curl`:

``` cmd
curl -I http://www.netics.org
```

Hasil yang diharapkan adalah respons HTTP seperti:

``` text
HTTP/1.1 200 OK
```

Untuk melihat isi halaman:

``` cmd
curl http://www.netics.org
```

Atau buka browser dan kunjungi `http://www.netics.org`.

### 7.6 Uji port layanan jika diperlukan

Buka PowerShell:

``` powershell
Test-NetConnection 192.191.2.130 -Port 80
Test-NetConnection 192.191.2.130 -Port 22
```

Interpretasi:

- `TcpTestSucceeded : True` berarti koneksi TCP ke port tersebut
  berhasil.
- `TcpTestSucceeded : False` berarti koneksi gagal; periksa firewall,
  service, dan hasil pengujian lainnya.

Untuk pengujian SSH sesuai policy:

- Dari RhodesIsland, TCP port 22 boleh melewati firewall.
- Dari Laterano atau Ursus, TCP port 22 menuju SRV-Yan harus diblokir.
- Jika SSH server belum berjalan, koneksi dari RhodesIsland bisa tetap
  gagal di sisi service. Periksa counter firewall dan status SSH server
  sebelum menyimpulkan firewall salah.

------------------------------------------------------------------------

## 8. Jika DHCP Windows Tidak Berhasil

### Kasus 1: Mendapat alamat `169.254.x.x`

Alamat `169.254.x.x` adalah alamat otomatis Windows ketika laptop tidak
berhasil memperoleh alamat dari DHCP Server.

Yang harus diperiksa:

1.  Pastikan kabel Ethernet terpasang dengan benar.

2.  Pastikan adapter Ethernet berstatus **Connected**.

3.  Pastikan laptop terhubung ke port LAN router yang benar.

4.  Pastikan interface router aktif.

5.  Pastikan DHCP Server pada router berstatus aktif.

6.  Pastikan pool DHCP masih memiliki alamat yang tersedia.

7.  Jalankan ulang:

    ``` cmd
    ipconfig /release
    ipconfig /renew
    ```

### Kasus 2: `DHCP Enabled` menunjukkan `No`

Artinya adapter kemungkinan masih menggunakan IP statis.

Perbaiki melalui:

1.  `Windows + R` → `ncpa.cpl`.
2.  Klik kanan Ethernet → Properties.
3.  Internet Protocol Version 4 (TCP/IPv4).
4.  Pilih **Obtain an IP address automatically**.
5.  Pilih **Obtain DNS server address automatically**.
6.  Klik OK, lalu jalankan `ipconfig /renew`.

### Kasus 3: Adapter Ethernet tidak muncul

- Periksa apakah laptop memiliki port Ethernet atau menggunakan
  USB-to-Ethernet adapter.
- Periksa Device Manager → Network adapters.
- Pastikan driver adapter sudah terpasang.
- Periksa kabel dan port switch/router.

### Kasus 4: DHCP Client service Windows tidak berjalan

Periksa melalui PowerShell:

``` powershell
Get-Service Dhcp
```

Jika statusnya `Stopped`, buka PowerShell sebagai Administrator dan
coba:

``` powershell
Start-Service Dhcp
```

Jika perintah gagal, periksa konfigurasi service dan kebijakan Windows
yang berlaku. Jangan mengubah registry atau menonaktifkan service sistem
secara sembarangan.

### Kasus 5: IP sudah benar, tetapi tidak bisa ping gateway

Periksa:

- Apakah IP berada pada subnet yang benar?
- Apakah default gateway sesuai tabel?
- Apakah kabel masuk ke interface router yang benar?
- Apakah interface router aktif?
- Apakah IP router sudah dikonfigurasi?
- Apakah ada firewall atau konfigurasi bridge yang mengganggu?

### Kasus 6: IP dan gateway benar, tetapi domain tidak bisa dibuka

Jalankan:

``` cmd
ipconfig /all
nslookup www.netics.org
nslookup www.netics.org 192.191.2.130
ipconfig /flushdns
```

Jika query langsung ke `192.191.2.130` berhasil tetapi query biasa
gagal, periksa apakah DHCP Server sudah membagikan DNS `192.191.2.130`,
lalu jalankan `ipconfig /renew`.

------------------------------------------------------------------------

## 9. Catatan Khusus: Laptop Manajemen Backbone Bukan DHCP Client LAN

Dalam praktikum, ada satu laptop yang digunakan untuk mengelola R1, R2,
dan R3 melalui switch backbone.

Laptop manajemen tersebut **tidak menggunakan DHCP pool LAN**. Gunakan
IP statis sesuai rancangan:

| Pengaturan      | Nilai                                     |
|-----------------|-------------------------------------------|
| IP address      | `192.191.2.164`                           |
| Subnet mask     | `255.255.255.224`                         |
| Default gateway | Kosongkan untuk akses manajemen lokal     |
| DNS             | Tidak wajib untuk akses router melalui IP |

Dengan begitu laptop manajemen dapat mengakses:

``` text
R1 = 192.191.2.161
R2 = 192.191.2.162
R3 = 192.191.2.163
```

**Jangan menjalankan `ipconfig /release` atau mengaktifkan DHCP pada
adapter backbone laptop manajemen** setelah IP statis `.164` disetel,
karena tindakan tersebut dapat menghapus konfigurasi IP yang diperlukan
untuk mengakses router.

Jika laptop memiliki dua adapter jaringan, misalnya Ethernet untuk
backbone dan Wi-Fi untuk internet, pastikan konfigurasi dilakukan pada
adapter yang benar.

------------------------------------------------------------------------

## 10. Catatan Khusus: Windows Host yang Menjalankan VM SRV-Yan

Jika kelompok menggunakan laptop Windows untuk menjalankan VM Ubuntu
sebagai SRV-Yan:

1.  Windows adalah sistem host.
2.  Ubuntu adalah sistem guest/VM yang menjalankan BIND dan NGINX.
3.  Network adapter VM harus menggunakan mode **Bridged Adapter**.
4.  Pilih adapter Ethernet fisik Windows yang terhubung ke R3 `ether1`.
5.  Alamat DHCP static lease harus memakai **MAC address interface
    jaringan VM Ubuntu**, bukan MAC address adapter Windows host.
6.  VM Ubuntu harus mendapatkan `192.191.2.130/27` dari DHCP static
    lease.

Pada Ubuntu VM, cari MAC address:

``` bash
ip link show
```

Lalu gunakan MAC tersebut pada R3:

``` routeros
/ip dhcp-server lease add address=192.191.2.130 mac-address=AA:BB:CC:DD:EE:FF server=dhcp-yan comment="Static SRV-Yan"
```

Ganti MAC contoh dengan MAC aktual VM.

> **Jangan menggunakan MAC Windows host sebagai static lease SRV-Yan**
> jika yang harus memperoleh alamat tetap adalah VM Ubuntu.

------------------------------------------------------------------------

## 11. Checklist Client Windows

- [ ] Kabel Ethernet terhubung ke port LAN yang benar.
- [ ] Adapter Ethernet berstatus Connected.
- [ ] IPv4 disetel ke **Obtain an IP address automatically**.
- [ ] DNS disetel ke **Obtain DNS server address automatically**.
- [ ] `ipconfig /all` menunjukkan `DHCP Enabled: Yes`.
- [ ] IPv4 berada pada rentang subnet yang benar.
- [ ] Default gateway sesuai dengan segmen.
- [ ] Laptop berhasil ping gateway.
- [ ] Laptop berhasil ping SRV-Yan jika policy firewall sudah
  diterapkan.
- [ ] `nslookup www.netics.org` berhasil.
- [ ] Website `http://www.netics.org` dapat dibuka.
- [ ] Pengujian firewall sesuai dengan asal client (RhodesIsland, Ursus,
  atau Laterano).

------------------------------------------------------------------------

## 12. Ringkasan Perintah yang Perlu Diingat

Jika sedang praktikum dan ingin cepat meminta IP DHCP di Windows, buka
Command Prompt dan jalankan:

``` cmd
ipconfig /all
ipconfig /release
ipconfig /renew
ipconfig /all
```

Kemudian uji:

``` cmd
ping -n 3 192.191.0.1
nslookup www.netics.org
curl -I http://www.netics.org
```

Ganti alamat gateway `192.191.0.1` sesuai LAN tempat laptop terhubung.

**Kesimpulan:** `udhcpc` tidak perlu dijalankan di Windows. Padanan
praktisnya adalah mengatur IPv4 ke otomatis dan menggunakan
`ipconfig /renew` untuk meminta lease DHCP dari MikroTik.

------------------------------------------------------------------------

**Dokumen pendamping:** `PANDUAN-FINAL-PRAKTIKUM-JARKOM.md`  
**Akhir dokumen — panduan DHCP Client Windows 10/11.**
