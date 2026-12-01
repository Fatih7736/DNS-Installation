# Topologi Jaringan MikroTik -- Proxmox

## 1. Gambaran Umum

Topologi ini menggunakan **MikroTik RouterBOARD** sebagai router/gateway
utama, **MikroTik Cloud Smart Switch** sebagai switch distribusi,
**Laptop Admin** untuk administrasi jaringan, dan **PC Server Proxmox**
sebagai host virtualisasi.

### Diagram Topologi

``` mermaid
flowchart TD
    ISP((ISP / Internet))
    RB["MikroTik RouterBOARD<br/>Router, Gateway, Inter-VLAN Routing"]
    SW["MikroTik Cloud Smart Switch<br/>VLAN Switching"]
    ADMIN["Laptop Admin"]
    PVE["PC Server Proxmox"]

    ISP ---|"WAN"| RB
    RB ---|"Trunk: VLAN 1, 10, 20, 30"| SW
    SW ---|"Access: VLAN 1 (rencana)"| ADMIN
    SW ---|"Port server: tentukan VLAN atau trunk sesuai kebutuhan"| PVE
```

> **Catatan:** Diagram di atas merupakan rancangan awal. Port fisik,
> mode access/trunk, dan VLAN untuk PC Proxmox perlu disesuaikan dengan
> konfigurasi perangkat serta kebutuhan lab.

## 2. Rencana VLAN dan IP Address

  -----------------------------------------------------------------------------------
                VLAN ID Network / Subnet    Gateway               Keterangan
  --------------------- ------------------- --------------------- -------------------
                      1 `192.168.88.0/24`   `192.168.88.254/24`   VLAN 1 -- jaringan
                                                                  manajemen/default
                                                                  (sesuaikan
                                                                  kebijakan jaringan)

                     10 `192.168.10.0/24`   `192.168.10.1/24`     VLAN 10

                     20 `192.168.20.0/24`   `192.168.20.1/24`     VLAN 20

                     30 `192.168.30.0/24`   `192.168.30.1/24`     VLAN 30
  -----------------------------------------------------------------------------------

Setiap gateway di atas direncanakan berada pada interface VLAN di
MikroTik RouterBOARD. Pastikan alamat gateway tidak digunakan oleh
perangkat lain.

## 3. Peran Perangkat

  -----------------------------------------------------------------------
  Perangkat                           Peran
  ----------------------------------- -----------------------------------
  ISP                                 Menyediakan koneksi internet

  MikroTik RouterBOARD                Router utama, koneksi WAN, gateway
                                      VLAN, routing antar-VLAN, firewall,
                                      dan DHCP jika diperlukan

  MikroTik Cloud Smart Switch         Menghubungkan perangkat LAN dan
                                      meneruskan VLAN sesuai konfigurasi
                                      port

  Laptop Admin                        Administrasi router, switch, dan
                                      server

  PC Server Proxmox                   Host virtualisasi untuk menjalankan
                                      VM atau container
  -----------------------------------------------------------------------

## 4. Rencana Mode Port

  -----------------------------------------------------------------------
  Koneksi                 Mode yang direncanakan  VLAN
  ----------------------- ----------------------- -----------------------
  ISP ↔ RouterBOARD       WAN                     Sesuai konfigurasi ISP

  RouterBOARD ↔ Cloud     Trunk                   VLAN 1, 10, 20, 30
  Smart Switch                                    

  Switch ↔ Laptop Admin   Access (rencana)        VLAN 1

  Switch ↔ PC Proxmox     Belum ditentukan        Access untuk satu VLAN,
                                                  atau trunk jika Proxmox
                                                  akan menggunakan
                                                  beberapa VLAN
  -----------------------------------------------------------------------

**Penting untuk Proxmox:** jika host Proxmox atau VM/container perlu
terhubung ke beberapa VLAN, port switch yang menuju Proxmox umumnya
perlu dikonfigurasi sebagai trunk/tagged untuk VLAN yang dibutuhkan.
Konfigurasi VLAN-aware pada bridge Proxmox juga harus diselaraskan. Jika
hanya menggunakan satu VLAN, port access dapat menjadi pilihan yang
lebih sederhana.

## 5. Alur Koneksi

1.  Koneksi internet dari ISP masuk ke port WAN MikroTik RouterBOARD.
2.  RouterBOARD terhubung ke Cloud Smart Switch melalui link trunk.
3.  Link trunk membawa VLAN 1, 10, 20, dan 30.
4.  Cloud Smart Switch meneruskan trafik ke port perangkat berdasarkan
    VLAN yang ditetapkan.
5.  Laptop Admin digunakan untuk mengelola perangkat jaringan.
6.  PC Proxmox terhubung ke switch; VLAN dan mode port-nya ditetapkan
    sesuai jaringan yang akan digunakan oleh host, VM, atau container.

## 6. Hal yang Perlu Dikonfirmasi Sebelum Implementasi

-   [ ] Tentukan port fisik RouterBOARD yang digunakan untuk WAN dan
    trunk LAN.
-   [ ] Tentukan port switch untuk koneksi RouterBOARD, Laptop Admin,
    dan Proxmox.
-   [ ] Pastikan apakah VLAN 1 memang akan digunakan untuk manajemen
    atau hanya sebagai VLAN default.
-   [ ] Tentukan VLAN mana yang digunakan oleh host Proxmox.
-   [ ] Tentukan apakah VM/container Proxmox perlu mengakses satu VLAN
    atau beberapa VLAN.
-   [ ] Tentukan layanan DHCP untuk masing-masing VLAN (RouterBOARD atau
    server lain).
-   [ ] Buat aturan firewall untuk membatasi komunikasi antar-VLAN
    sesuai kebutuhan.
-   [ ] Uji gateway, DHCP, DNS, akses antar-VLAN, dan koneksi internet
    setelah konfigurasi.

## 7. Catatan Keamanan dan Dokumentasi

-   Gunakan kata sandi administrasi yang kuat dan unik.
-   Batasi akses manajemen RouterBOARD, switch, dan Proxmox hanya dari
    jaringan admin.
-   Jangan mengizinkan semua VLAN saling berkomunikasi tanpa kebutuhan
    yang jelas.
-   Simpan backup konfigurasi perangkat sebelum dan sesudah perubahan.
-   Dokumentasikan nomor port, VLAN tagged/untagged, alamat IP, dan
    perubahan konfigurasi.

------------------------------------------------------------------------

**Status dokumen:** Rancangan awal\
**Perangkat utama:** MikroTik RouterBOARD, MikroTik Cloud Smart Switch,
Laptop Admin, PC Server Proxmox\
**Catatan:** Detail penempatan VLAN pada setiap port masih perlu
disesuaikan dengan kondisi perangkat sebenarnya.
