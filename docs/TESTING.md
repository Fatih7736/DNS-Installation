# DNS Server Testing & Validation

Dokumen ini berisi prosedur pengujian dan validasi DNS Server
menggunakan BIND9 pada lingkungan Proxmox LXC dengan Ubuntu/Debian.

Tujuan pengujian adalah memastikan layanan DNS berjalan dengan baik,
konfigurasi valid, resolusi nama domain berfungsi, serta validasi DNSSEC
pada resolver berjalan sebagaimana mestinya.

> **Catatan:** Sesuaikan alamat IP, nama domain, dan nama interface
> dengan konfigurasi lingkungan lab masing-masing.

------------------------------------------------------------------------

## 1. Testing Environment

  Komponen           Keterangan
  ------------------ --------------------------
-   Virtualization:     Proxmox VE
-   Container:          Proxmox LXC
-   Operating System:   Ubuntu / Debian
-   Software:           BIND9
-   DNS Server IP:      `192.168.10.23`
-   Domain:             `fatihmahardika.xyz`
-   DNS Protocol:       UDP/TCP 53
-   DNSSEC:             `dnssec-validation auto`

## 2. Service Status Validation

Memastikan layanan BIND9 berjalan dengan normal.

``` bash
sudo systemctl status bind9
```

Memeriksa apakah layanan aktif:

``` bash
sudo systemctl is-active bind9
```

**Expected Result:**

``` text
active
```

Memeriksa apakah BIND9 berjalan setelah sistem dinyalakan ulang:

``` bash
sudo systemctl is-enabled bind9
```

## 3. Configuration Validation

Sebelum melakukan pengujian resolusi, periksa konfigurasi BIND9.

### 3.1 Check Main Configuration

``` bash
sudo named-checkconf
```

### 3.2 Check Zone Configuration

``` bash
sudo named-checkconf -z
```

### 3.3 Check Forward Zone

``` bash
sudo named-checkzone fatihmahardika.xyz /etc/bind/db.fatihmahardika
```

### 3.4 Check Reverse Zone

``` bash
sudo named-checkzone 10.168.192.in-addr.arpa /etc/bind/db.192
```

**Expected Result:**

``` text
OK
```

Periksa bahwa nama zona dan lokasi file sesuai dengan konfigurasi
aktual.

## 4. DNS Forward Lookup Testing

Forward Lookup digunakan untuk menerjemahkan nama domain menjadi alamat
IP.

Pengujian dilakukan menggunakan `nslookup` dan `dig`.

### 4.1 Using nslookup

``` bash
nslookup fatihmahardika.xyz 192.168.10.23
```

``` bash
nslookup www.fatihmahardika.xyz 192.168.10.23
```

### 4.2 Using dig

``` bash
dig @192.168.10.23 fatihmahardika.xyz A
```

``` bash
dig @192.168.10.23 www.fatihmahardika.xyz A
```

**Expected Result:**

-   Status DNS menunjukkan `NOERROR`.
-   Bagian ANSWER SECTION menampilkan alamat IPv4 yang sesuai.
-   Server yang digunakan adalah DNS Server lokal.

## 5. DNS Reverse Lookup Testing

Reverse Lookup digunakan untuk menerjemahkan alamat IP menjadi nama
domain menggunakan record PTR.

``` bash
nslookup 192.168.10.23 192.168.10.23
```

Atau menggunakan `dig`:

``` bash
dig @192.168.10.23 -x 192.168.10.23
```

**Expected Result:**

-   Status DNS menunjukkan `NOERROR`.
-   Bagian ANSWER SECTION menampilkan record PTR.
-   Nama domain sesuai dengan konfigurasi reverse zone.

## 6. DNS Record Validation

Memeriksa record DNS yang tersedia pada domain lokal.

### 6.1 SOA Record

``` bash
dig @192.168.10.23 fatihmahardika.xyz SOA
```

### 6.2 NS Record

``` bash
dig @192.168.10.23 fatihmahardika.xyz NS
```

### 6.3 A Record

``` bash
dig @192.168.10.23 www.fatihmahardika.xyz A
```

**Expected Result:**

Setiap query menampilkan record yang sesuai dengan konfigurasi zona DNS.

## 7. DNSSEC Validation Testing

Bagian ini menguji kemampuan resolver BIND9 dalam memvalidasi DNSSEC
untuk domain publik.

**Penting:** Pengujian ini tidak membuktikan bahwa zona lokal
`fatihmahardika.xyz` telah ditandatangani DNSSEC. Penandatanganan zona
lokal membutuhkan konfigurasi tambahan.

Pastikan konfigurasi BIND9 mengaktifkan:

``` conf
dnssec-validation auto;
```

### 7.1 Test Valid DNSSEC Domain

``` bash
dig @192.168.10.23 isc.org A +dnssec
```

**Expected Result:**

-   Status `NOERROR`.
-   Flag `ad` muncul pada header respons apabila resolver berhasil
    memvalidasi data tersebut.

Flag `ad` berarti Authenticated Data.

### 7.2 Test DNSSEC Failure Domain

``` bash
dig @192.168.10.23 dnssec-failed.org A +dnssec
```

**Expected Result:**

-   Respons biasanya menunjukkan `SERVFAIL` apabila validasi DNSSEC
    aktif dan kegagalan autentikasi terdeteksi.

### 7.3 Independent Validation Using delv

``` bash
delv @192.168.10.23 isc.org A +cd
```

**Expected Result:**

Keluaran menunjukkan bahwa data berhasil divalidasi, misalnya
`fully validated`.

`delv` melakukan validasi DNSSEC secara mandiri. Opsi `+cd` meminta
resolver tidak melakukan pemeriksaan DNSSEC pada query tersebut.

## 8. DNS Port Validation

Memastikan layanan DNS mendengarkan pada port yang sesuai.

``` bash
sudo ss -tulpn | grep ':53'
```

DNS menggunakan:

-   UDP port 53 untuk sebagian besar query DNS.
-   TCP port 53 untuk kebutuhan DNS tertentu, termasuk respons besar dan
    zone transfer.

## 9. DNS Log Monitoring

Memeriksa log layanan BIND9 untuk menemukan kesalahan konfigurasi atau
masalah resolusi.

### 9.1 View DNS Logs

``` bash
sudo journalctl -u bind9
```

### 9.2 View Recent Logs

``` bash
sudo journalctl -u bind9 -n 50
```

### 9.3 Monitor Logs in Real Time

``` bash
sudo journalctl -u bind9 -f
```

Perhatikan pesan kesalahan, kegagalan pemuatan zona, dan masalah
layanan.

## 10. Testing Results

Gunakan tabel berikut untuk mencatat hasil pengujian aktual.

  No.   Test Scenario           Expected Result     Actual Result
  ----- ----------------------- ------------------- ---------------
  1     BIND9 Service Status    Active              Pending
  2     Configuration Check     No errors           Pending
  3     Forward Lookup          NOERROR             Pending
  4     Reverse Lookup          NOERROR             Pending
  5     SOA Record              Record returned     Pending
  6     NS Record               Record returned     Pending
  7     DNSSEC Valid Domain     AD flag             Pending
  8     DNSSEC Failure Domain   SERVFAIL            Pending
  9     DNS Port                Port 53 listening   Pending

> Ganti `Pending` dengan hasil pengujian yang benar-benar kamu peroleh.
> Jangan menganggap expected result sebagai bukti bahwa pengujian telah
> berhasil.

## 11. Troubleshooting

  -----------------------------------------------------------------------
  Problem                 Possible Cause          Suggested Action
  ----------------------- ----------------------- -----------------------
  BIND9 inactive          Service failure         Check
                                                  `journalctl -u bind9`

  SERVFAIL                DNS resolution or       Inspect BIND9 logs and
                          validation failure      DNSSEC configuration

  NXDOMAIN                Record does not exist   Check zone file

  Connection timed out    Network or firewall     Check connectivity and
                          issue                   port 53

  REFUSED                 Query not permitted     Check ACL and query
                                                  permissions

  Reverse lookup failed   PTR record incorrect    Check reverse zone
  -----------------------------------------------------------------------

## 12. Test Evidence

Simpan bukti pengujian untuk dokumentasi dan portofolio.

Direkomendasikan untuk menyertakan:

-   Screenshot status layanan BIND9.
-   Screenshot hasil `named-checkconf -z`.
-   Screenshot Forward Lookup.
-   Screenshot Reverse Lookup.
-   Screenshot hasil pengujian DNSSEC.
-   Screenshot monitoring log BIND9.

Hindari menyertakan alamat IP publik, kredensial, private key, atau
informasi sensitif lainnya.

## 13. Conclusion

Pengujian DNS Server dilakukan untuk memastikan bahwa layanan BIND9
dapat berjalan dengan baik dan mampu menangani permintaan resolusi DNS.

Validasi mencakup konfigurasi layanan, Forward Lookup, Reverse Lookup,
pemeriksaan record DNS, DNSSEC, serta monitoring log.

Hasil akhir pengujian harus didasarkan pada bukti aktual dari lingkungan
lab.

------------------------------------------------------------------------

**Project:** DNS Server Installation & Configuration\
**Platform:** Proxmox LXC\
**DNS Software:** BIND9\
**Documentation:** FatihMahardika
