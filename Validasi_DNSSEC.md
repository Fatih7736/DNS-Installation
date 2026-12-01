## Validasi DNSSEC

DNSSEC (*Domain Name System Security Extensions*) membantu resolver memeriksa keaslian dan integritas data DNS melalui tanda tangan digital. Pada BIND9, opsi `dnssec-validation` mengatur apakah resolver memvalidasi jawaban DNS yang diterimanya.

### 1. Aktifkan validasi DNSSEC

Pada file `/etc/bind/named.conf.options`, gunakan:

```text
dnssec-validation auto;
```

Untuk konfigurasi proyek ini, gunakan `auto` sebagai pengganti `no`. Nilai `no` menonaktifkan validasi DNSSEC, sedangkan `auto` mengaktifkannya dan memakai *trust anchor* root yang dikelola BIND9 secara otomatis.

> **Penting:** Pengaturan ini mengaktifkan validasi pada proses recursive resolution. Pengaturan ini **tidak otomatis menandatangani zona lokal** `fatihmahardika.xyz` yang didefinisikan pada `named.conf.local`. Zona lokal yang belum ditandatangani tidak otomatis menjadi zona DNSSEC hanya karena `dnssec-validation auto` sudah aktif.

Simpan perubahan, lalu periksa konfigurasi dan muat ulang layanan:

```bash
named-checkconf -z
systemctl restart bind9
systemctl status bind9
```

Pastikan `named-checkconf -z` tidak menampilkan error dan layanan BIND9 aktif.

### 2. Uji validasi DNSSEC untuk domain publik

Gunakan `dig` untuk mengirim query ke DNS server lokal. Contoh berikut menggunakan IP server pada dokumentasi ini (`192.168.10.23`); sesuaikan jika IP server berubah.

```bash
dig @192.168.10.23 cloudflare.com A +dnssec
```

Periksa bagian `flags` pada hasil. Jika jawaban berhasil divalidasi oleh resolver, biasanya terdapat flag `ad` (*Authenticated Data*), contohnya:

```text
;; flags: qr rd ra ad; QUERY: 1, ANSWER: ...
```

Flag `ad` merupakan indikator bahwa resolver menandai data jawaban sebagai tervalidasi. Opsi `+dnssec` meminta informasi DNSSEC dalam jawaban; keberadaan record `RRSIG` saja **bukan** bukti bahwa resolver telah memvalidasi tanda tangannya.

### 3. Uji respons terhadap domain dengan DNSSEC tidak valid

Domain `www.dnssec-failed.org` digunakan sebagai contoh pengujian kegagalan validasi DNSSEC. Jalankan:

```bash
dig @192.168.10.23 www.dnssec-failed.org A
```

Jika validasi DNSSEC berjalan dan domain uji masih menyajikan rantai tanda tangan yang tidak valid, resolver seharusnya menolak jawabannya dengan status `SERVFAIL`.

Sebagai pemeriksaan pembanding, jalankan query dengan pemeriksaan DNSSEC dinonaktifkan hanya untuk query tersebut:

```bash
dig @192.168.10.23 www.dnssec-failed.org A +cd
```

Pada pengujian yang berhasil, query pembanding ini dapat memperoleh jawaban `NOERROR`, sementara query normal memperoleh `SERVFAIL`. Opsi `+cd` dipakai untuk diagnosis, bukan sebagai konfigurasi permanen.

### 4. Batasan pengujian pada zona lokal proyek

Perintah di atas menguji validasi jawaban dari domain publik melalui resolver BIND9. Pengujian tersebut tidak membuktikan bahwa zona lokal `fatihmahardika.xyz` sudah ditandatangani DNSSEC.

Untuk memeriksa zona lokal, jalankan pengujian DNS biasa:

```bash
dig @192.168.10.23 fatihmahardika.xyz A
dig @192.168.10.23 fatihmahardika.xyz SOA
```

Jika tujuan proyek berikutnya adalah membuat zona publik `fatihmahardika.xyz` tervalidasi DNSSEC, diperlukan proses penandatanganan zona dan publikasi record DS yang sesuai pada zona induk melalui pengelola domain. Itu merupakan pekerjaan terpisah dari mengaktifkan `dnssec-validation auto` pada resolver.

### 5. Jika hasil pengujian tidak sesuai

- Pastikan baris `dnssec-validation auto;` berada di dalam blok `options`.
- Pastikan tidak ada error sintaks dengan `named-checkconf -z`.
- Pastikan klien benar-benar mengirim query ke `192.168.10.23`, bukan ke DNS lain.
- Pastikan server dapat mengakses jaringan yang diperlukan untuk resolusi DNS dan waktu sistem sudah benar.
- Periksa log layanan dengan `journalctl -u bind9 -e`.
- Jika query domain uji tidak lagi menghasilkan pola `SERVFAIL` dan `NOERROR` seperti di atas, jangan langsung menyimpulkan DNSSEC gagal; periksa kembali kondisi domain uji dan konfigurasi resolver.

**Referensi:**
- [BIND 9 Documentation — DNSSEC Guide](https://bind9.readthedocs.io/en/stable/dnssec-guide.html)
- [BIND 9 Documentation — Advanced Features: Configuring Servers for DNSSEC](https://bind9.readthedocs.io/en/stable/advanced.html)
