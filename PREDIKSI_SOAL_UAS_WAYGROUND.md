# 🎯 Prediksi Soal UAS Administrasi Server — Format Wayground (Minggu 1–12)

> **Total Soal:** 60 Soal (42 Soal Fokus Inti UAS Minggu 9–12 + 18 Soal Fondasi & Integrasi Minggu 1–5)  
> **Karakteristik Ujian Wayground (sebelumnya Quizizz):**
> - Soal cepat berbatas waktu (umumnya 20–45 detik/soal), urutan soal & opsi sering diacak.
> - Mengombinasikan **Pilihan Ganda (Single Choice)**, **Pilihan Ganda Kompleks (Multi-Select)**, **Benar/Salah (True/False)**, **Isian Singkat (Fill-in-the-Blank)**, dan **Analisis Potongan Konfigurasi / Error Log**.
> - **Tips Cepat:** Fokus hafalkan *perbedaan kunci* (mis. Apache vs Nginx, NFS vs Samba, Logical vs Physical backup, T1 vs T2), *jebakan sintaks* (titik FQDN, spasi `/etc/exports`, trailing slash `Maildir/`), *kode error* (`ERROR 1698`, `1142`, `502`, `554`), dan *port default*.

---

## 🌐 BAGIAN A — DNS Server & BIND9 (Minggu 9) [10 Soal]

### Soal 1 (Pilihan Ganda — Jebakan Sintaks Zone File)
Seorang mahasiswa menulis record berikut di file `/etc/bind/db.kel05` dengan `$ORIGIN kel05.lab.`:
```dns
app   IN   CNAME   www.kel05.lab
```
Saat diuji dengan `dig`, hasil resolusi mengembalikan `NXDOMAIN` atau mengarah ke `www.kel05.lab.kel05.lab.`. Apa penyebab utamanya?
- A. Tipe record seharusnya `A`, bukan `CNAME`
- B. Tidak ada tanda titik (`.`) di akhir nama FQDN `www.kel05.lab`
- C. Serial SOA belum dinaikkan sebelum reload
- D. Paket `dnsutils` belum terpasang di server
> **Kunci: B**  
> **Pembahasan:** Di zone file BIND9, nama tanpa titik di akhir dianggap relatif sehingga `$ORIGIN` (`kel05.lab.`) otomatis ditempelkan di belakangnya.

### Soal 2 (Pilihan Ganda — Resource Record)
Resource Record DNS manakah yang digunakan untuk memetakan **alamat IP menjadi nama domain** pada *reverse zone* (`in-addr.arpa`)?
- A. `A`
- B. `NS`
- C. `PTR`
- D. `SOA`
> **Kunci: C**  
> **Pembahasan:** `PTR` (*Pointer Record*) digunakan pada reverse zone (mis. `56.168.192.in-addr.arpa`) untuk resolusi IP → nama domain (`dig -x`).

### Soal 3 (Pilihan Ganda — Reverse Zone)
Untuk subnet lab `192.168.56.0/24`, bagaimana penulisan nama reverse zone yang benar di `/etc/bind/named.conf.local`?
- A. `192.168.56.in-addr.arpa`
- B. `56.168.192.in-addr.arpa`
- C. `0.56.168.192.in-addr.arpa`
- D. `56.168.192.arpa.in-addr`
> **Kunci: B**  
> **Pembahasan:** Reverse zone IPv4 membalik urutan oktet network (3 oktet pertama untuk `/24`) diikuti `.in-addr.arpa`.

### Soal 4 (Pilihan Ganda — SOA Record)
Anda menambahkan record baru di primary DNS server lalu menjalankan `rndc reload`, namun secondary DNS server tidak pernah mengambil perubahan zone tersebut. Field SOA manakah yang kemungkinan besar lupa Anda ubah?
- A. `refresh`
- B. `retry`
- C. `serial`
- D. `minimum`
> **Kunci: C**  
> **Pembahasan:** Field `serial` (format `YYYYMMDDNN`) adalah penanda versi zone. Jika tidak dinaikkan, secondary server menganggap zone tidak berubah.

### Soal 5 (Pilihan Ganda — Keamanan DNS)
Mengapa menuliskan `allow-recursion { any; };` di `/etc/bind/named.conf.options` sangat berbahaya pada server DNS?
- A. Membuat DNS tidak bisa menjawab domain lokalnya sendiri
- B. Menjadikan server sebagai *open resolver* yang rentan disalahgunakan untuk serangan **DDoS amplification**
- C. Menonaktifkan validasi DNSSEC secara otomatis
- D. Membuka celah transfer seluruh isi zone via AXFR
> **Kunci: B**  
> **Pembahasan:** *Open resolver* menerima query rekursif dari siapa pun dan membalas paket jauh lebih besar ke IP korban yang dipalsukan (*DDoS amplification*). Mitigasinya: `allow-recursion { trusted; };` dan **RRL**.

### Soal 6 (Benar / Salah — Miskonsepsi DNSSEC)
**Pernyataan:** *Mengaktifkan DNSSEC (`dnssec-validation auto`) di BIND9 akan mengenkripsi seluruh trafik query DNS antara client dan server sehingga tidak bisa disadap di jaringan.*
- A. Benar
- B. Salah
> **Kunci: B (Salah)**  
> **Pembahasan:** DNSSEC memberikan **tanda tangan kriptografis** untuk mencegah spoofing/cache poisoning, **BUKAN mengenkripsi trafik**. Enkripsi trafik DNS dilakukan oleh **DoT** (*DNS over TLS*) atau **DoH** (*DNS over HTTPS*).

### Soal 7 (Pilihan Ganda — Ubuntu 22.04+ & systemd BIND9)
Di Ubuntu 22.04+, perintah `sudo systemctl enable bind9` gagal dengan pesan *"refusing to operate on alias name"*. Nama unit service asli yang benar adalah...
- A. `bind`
- B. `dnsd`
- C. `named`
- D. `resolved`
> **Kunci: C**  
> **Pembahasan:** Di Ubuntu 22.04+, nama unit asli daemon BIND9 adalah `named`, sedangkan `bind9` hanyalah alias.

### Soal 8 (Pilihan Ganda — Troubleshooting `dig`)
Saat menguji DNS server dengan `dig @192.168.56.10 www.kel05.lab` dari VM client, muncul status `REFUSED`. Penyebab paling mungkin adalah...
- A. File zone memiliki kesalahan sintaks fatal
- B. IP client berada di luar daftar `acl "trusted"` atau `listen-on` tidak mencakup IP server
- C. Domain menggunakan akhiran `.local`
- D. Record `www` belum ditulis di zone file
> **Kunci: B**  
> **Pembahasan:** `REFUSED` berarti server menolak melayani query dari IP client tersebut (cek ACL & `listen-on`). Kesalahan sintaks zone memunculkan `SERVFAIL`, nama tidak ada memunculkan `NXDOMAIN`.

### Soal 9 (Isian Singkat — Validasi Zone)
Perintah di BIND9 yang digunakan khusus untuk memeriksa validitas sintaks **file zone** (mis. `/etc/bind/db.kel05`) sebelum reload adalah `________________`.
> **Kunci: `named-checkzone`**  
> **Pembahasan:** `named-checkconf` memeriksa `named.conf*`, sedangkan `named-checkzone <zone> <file>` memeriksa isi file zone.

### Soal 10 (Pilihan Ganda Kompleks / Multi-Select — Pilih 2)
Manakah **DUA** pernyataan yang BENAR mengenai konfigurasi DNS BIND9?
- [ ] A. Domain `.local` sebaiknya dihindari untuk lab Linux karena bentrok dengan mDNS (`nss-mdns`)
- [ ] B. Flag `aa` pada output `dig` menandakan jawaban berasal dari *cache*, bukan otoritatif
- [ ] C. `forward only` cocok untuk server di balik firewall yang memblokir akses langsung ke root server
- [ ] D. `CNAME` boleh berdampingan dengan record `NS` dan `SOA` pada nama yang sama
> **Kunci: A dan C**  
> **Pembahasan:** Flag `aa` (*Authoritative Answer*) justru menandakan jawaban resmi otoritatif. `CNAME` tidak boleh berdampingan dengan record lain di nama yang sama.

---

## 📡 BAGIAN B — DHCP Server & Web Server (Minggu 10) [12 Soal]

### Soal 11 (Pilihan Ganda — Protokol DORA)
Urutan empat pesan pada proses memperoleh alamat IP secara otomatis di DHCP yang benar adalah...
- A. Offer → Discover → Ack → Request
- B. Discover → Offer → Request → Ack
- C. Request → Discover → Offer → Ack
- D. Discover → Request → Offer → Ack
> **Kunci: B**  
> **Pembahasan:** **DORA** = `DHCPDISCOVER` (broadcast) → `DHCPOFFER` → `DHCPREQUEST` (broadcast) → `DHCPACK`.

### Soal 12 (Pilihan Ganda — Port & Transport DHCP)
Protokol DHCP menggunakan protokol transport dan nomor port...
- A. TCP port 67 (server) dan 68 (client)
- B. UDP port 67 (server) dan 68 (client)
- C. UDP port 68 (server) dan 67 (client)
- D. TCP port 53 (server) dan 68 (client)
> **Kunci: B**  
> **Pembahasan:** DHCP memakai **UDP**: server mendengarkan di port **67**, client di port **68**.

### Soal 13 (Pilihan Ganda — Siklus Lease T1 & T2)
Sebuah DHCP server memberikan `default-lease-time 600;` (600 detik). Pada detik ke berapa client masuk fase **Renewing (T1)** (unicast ke server asal) dan **Rebinding (T2)** (broadcast ke server mana pun)?
- A. T1 = 150 detik, T2 = 450 detik
- B. T1 = 300 detik, T2 = 525 detik
- C. T1 = 300 detik, T2 = 600 detik
- D. T1 = 450 detik, T2 = 550 detik
> **Kunci: B**  
> **Pembahasan:** T1 terjadi pada **50%** waktu lease ($0.5 \times 600 = 300\text{ s}$), dan T2 terjadi pada **87,5%** waktu lease ($0.875 \times 600 = 525\text{ s}$).

### Soal 14 (Pilihan Ganda — Troubleshooting `isc-dhcp-server`)
Saat menjalankan `isc-dhcp-server`, muncul error `"No subnet declaration for enp0s8"` dan service gagal start. Apa penyebab utamanya?
- A. File `/var/lib/dhcp/dhcpd.leases` penuh
- B. Interface `enp0s8` pada server DHCP belum memiliki **IP statis** yang cocok dengan blok `subnet` di `dhcpd.conf`
- C. Client belum menjalankan perintah `dhclient -r`
- D. Parameter `authoritative;` lupa ditulis
> **Kunci: B**  
> **Pembahasan:** Server DHCP wajib memiliki IP statis pada subnet yang dilayaninya dan interface terdaftar di `INTERFACESv4` (`/etc/default/isc-dhcp-server`).

### Soal 15 (Pilihan Ganda — DHCP Reservation)
Dalam `/etc/dhcp/dhcpd.conf`, Anda ingin memberikan IP tetap `192.168.56.50` untuk printer berdasarkan alamat MAC menggunakan blok `host printer {}`. Jika pool dinamis adalah `range 192.168.56.100 192.168.56.200;`, manakah praktik yang benar?
- A. `fixed-address` harus diletakkan **di dalam** `range` agar ikut diperbarui lease-nya
- B. `fixed-address` harus diletakkan **di luar** `range` agar tidak bentrok dengan pool dinamis
- C. `fixed-address` tidak memerlukan `hardware ethernet`
- D. Reservation hanya bisa dilakukan jika `authoritative;` dinonaktifkan
> **Kunci: B**  
> **Pembahasan:** Alamat IP *reservation* (`fixed-address`) wajib berada di luar `range` dinamis agar server tidak memberikannya ke client lain.

### Soal 16 (Pilihan Ganda — Keamanan DHCP)
Seorang penyerang membanjiri jaringan dengan ribuan paket `DHCPDISCOVER` menggunakan alamat MAC palsu hingga seluruh IP dalam pool habis (*DHCP starvation*). Mitigasi paling tepat di switch adalah...
- A. Mengaktifkan DNSSEC
- B. Mengaktifkan **Port Security** (membatasi jumlah MAC per port switch)
- C. Menurunkan `default-lease-time` menjadi 10 detik
- D. Menghapus opsi `option routers`
> **Kunci: B**  
> **Pembahasan:** **DHCP starvation** dimitigasi dengan **Port Security** (limit MAC/port), sedangkan **Rogue DHCP server** dimitigasi dengan **DHCP Snooping**.

### Soal 17 (Pilihan Ganda — Apache vs Nginx)
Perbedaan arsitektur dan fitur yang tepat antara **Apache HTTP Server** dan **Nginx** adalah...
- A. Apache berbasis *event-driven asynchronous*, sedangkan Nginx berbasis *proses/thread*
- B. Nginx mendukung konfigurasi per direktori lewat `.htaccess`, sedangkan Apache tidak
- C. Nginx berbasis *event-driven asynchronous* dengan konsumsi memori per koneksi rendah dan **tidak mendukung `.htaccess`**, sedangkan Apache mendukung `.htaccess`
- D. Keduanya dapat listen secara bersamaan di port 80 pada IP yang sama tanpa konflik
> **Kunci: C**  
> **Pembahasan:** Nginx memakai model *event-driven asynchronous* (memori rendah, sangat cepat untuk static & reverse proxy, tanpa `.htaccess`), sementara Apache memakai MPM (prefork/worker/event) dan mendukung `.htaccess`.

### Soal 18 (Pilihan Ganda — Name-Based Virtual Host)
Dua situs (`app.kel05.lab` dan `admin.kel05.lab`) berjalan di satu server dengan IP yang sama (`192.168.56.10:80`). Bagaimana web server membedakan situs mana yang diminta oleh browser client?
- A. Dari alamat MAC client
- B. Dari header HTTP **`Host`** yang dikirim client (dan **SNI** untuk HTTPS)
- C. Dari nomor port sumber client
- D. Dari isi file `/etc/hosts` di server
> **Kunci: B**  
> **Pembahasan:** *Name-based Virtual Hosting* membedakan situs lewat header HTTP `Host` (dicocokkan dengan `ServerName` di Apache atau `server_name` di Nginx).

### Soal 19 (Pilihan Ganda — Reverse Proxy & Troubleshooting 502)
Nginx dikonfigurasi sebagai reverse proxy (`proxy_pass http://127.0.0.1:8000;`). Saat client mengakses `http://proxy.kel05.lab/`, Nginx mengembalikan **`502 Bad Gateway`**. Penyebab paling mungkin adalah...
- A. Sertifikat HTTPS belum dipasang di port 443
- B. Aplikasi backend di `127.0.0.1:8000` belum berjalan atau alamat/port `proxy_pass` salah
- C. Header `X-Real-IP` lupa dikonfigurasi
- D. File `index.html` tidak ditemukan di `/var/www/html`
> **Kunci: B**  
> **Pembahasan:** `502 Bad Gateway` terjadi ketika reverse proxy (Nginx) gagal menghubungi server backend tujuan (`127.0.0.1:8000`).

### Soal 20 (Pilihan Ganda — Reverse Proxy Headers)
Di blok `location /` reverse proxy Nginx, mengapa kita perlu menambahkan `proxy_set_header X-Real-IP $remote_addr;` dan `X-Forwarded-For`?
- A. Agar Nginx bisa melakukan kompresi gzip
- B. Agar backend mengetahui **alamat IP asli client**, bukan selalu melihat IP `127.0.0.1` milik Nginx
- C. Agar backend bisa langsung menerima koneksi HTTPS tanpa SSL termination
- D. Agar Nginx otomatis memilih algoritma `least_conn`
> **Kunci: B**  
> **Pembahasan:** Karena koneksi ke backend berasal dari Nginx (`127.0.0.1`), header `X-Real-IP` dan `X-Forwarded-For` meneruskan informasi IP asli client ke aplikasi backend.

### Soal 21 (Pilihan Ganda — Analisis Log Access dengan `awk`)
Perhatikan satu baris access log format *combined* berikut:
```text
192.168.56.1 - - [09/Nov/2026:10:15:32 +0700] "GET / HTTP/1.1" 200 21 "-" "curl/8.5.0"
```
Untuk menghitung jumlah request per **HTTP status code**, kolom `awk` manakah yang dicetak (`awk '{print $X}'`)?
- A. `$1`
- B. `$4`
- C. `$9`
- D. `$10`
> **Kunci: C**  
> **Pembahasan:** Pada format *combined*, `$1` = IP client, `$4` = timestamp, **`$9` = HTTP status code (`200`)**, `$10` = ukuran byte (`21`).

### Soal 22 (Isian Singkat — Validasi Nginx & Apache)
Perintah untuk menguji validitas sintaks konfigurasi **Nginx** sebelum melakukan reload adalah `________________` (tulis tanpa `sudo`).
> **Kunci: `nginx -t`**  
> **Pembahasan:** Untuk Nginx gunakan `nginx -t`; untuk Apache gunakan `apache2ctl configtest`.

---

## 📂 BAGIAN C — File Sharing (NFS & Samba) & Mail Server (Minggu 11) [10 Soal]

### Soal 23 (Pilihan Ganda — Jebakan Spasi di `/etc/exports`)
Seorang admin menulis baris berikut di `/etc/exports` (perhatikan ada **spasi** sebelum kurung buka):
```text
/srv/nfs_share   192.168.56.0/24 (rw,sync,no_subtree_check)
```
Apa dampak fatal dari spasi tersebut?
- A. NFS server menolak start karena syntax error
- B. Subnet `192.168.56.0/24` hanya mendapat akses **read-only**, sedangkan **SEMUA host (`*`)** di jaringan mendapat akses **`rw`**!
- C. Opsi `root_squash` otomatis berubah menjadi `all_squash`
- D. Direktori hanya bisa di-mount lewat NFSv3
> **Kunci: B**  
> **Pembahasan:** Di `/etc/exports`, spasi memisahkan entri client! Jadi `192.168.56.0/24` tanpa opsi mendapat default (`ro`), dan `(rw,...)` tanpa nama host dianggap berlaku untuk **semua host (`*`)**!

### Soal 24 (Pilihan Ganda — Opsi Squash NFS)
Pada NFS export, opsi default **`root_squash`** berfungsi untuk...
- A. Memberikan hak root penuh kepada semua user biasa di client
- B. Memetakan user `root` dari client menjadi user tidak berhak istimewa (`nobody`) di server demi keamanan
- C. Mengompresi file sebelum dikirim lewat jaringan
- D. Memblokir seluruh akses mount dari client berbasis Windows
> **Kunci: B**  
> **Pembahasan:** `root_squash` (default) melindungi server agar `root` di mesin client tidak otomatis menjadi `root` di direktori server. Sebaliknya, `no_root_squash` membiarkan root client tetap root di server.

### Soal 25 (Pilihan Ganda — Jebakan UID/GID di NFS)
Pada NFS (`sec=sys`), user `budi` di server memiliki UID `1001` dan memiliki file `laporan.txt` (`-rw-r--r--`). Di mesin client, user `siti` kebetulan juga memiliki UID `1001`. Apa yang terjadi saat Siti mengakses mount NFS tersebut?
- A. Akses Siti ditolak karena namanya berbeda dengan Budi
- B. Siti terlihat sebagai pemilik `laporan.txt` dan **dapat mengubah/menghapus** file milik Budi karena NFS hanya memeriksa angka UID
- C. Server otomatis mengubah pemilik file menjadi `nobody`
- D. Mount NFS langsung terputus oleh kernel
> **Kunci: B**  
> **Pembahasan:** NFS (`sec=sys`) mengirim angka UID/GID, bukan username. Solusinya: samakan UID lewat LDAP/FreeIPA, pakai `all_squash`, atau aktifkan NFSv4 + Kerberos (`sec=krb5`).

### Soal 26 (Pilihan Ganda — NFSv4 & `/etc/fstab`)
Manakah kombinasi port NFSv4 dan opsi wajib di `/etc/fstab` client agar boot tidak hang menunggu jaringan?
- A. Port `445/tcp` dan opsi `noatime`
- B. Port `2049/tcp` dan opsi **`_netdev`**
- C. Port `111/udp` dan opsi `usrquota`
- D. Port `2049/udp` dan opsi `defaults` saja
> **Kunci: B**  
> **Pembahasan:** NFSv4 cukup menggunakan satu port `2049/tcp` (stateful), dan `_netdev` di `/etc/fstab` memerintahkan sistem menunggu jaringan siap sebelum me-mount filesystem jaringan.

### Soal 27 (Pilihan Ganda — Izin Efektif & User Samba)
Anda membuat share Samba `[public]` dengan `read only = no` dan `guest ok = yes`, namun saat client guest mencoba menulis file tetap muncul `Permission denied`. Selain itu, saat user baru `smbuser` mencoba login ke `[private]`, muncul `NT_STATUS_LOGON_FAILURE`. Apa penyebab kedua masalah tersebut secara berurutan?
- A. Port 139 tertutup; dan `nmbd` belum dijalankan
- B. Permission direktori Linux tidak mengizinkan user **`nobody`** menulis; dan user belum didaftarkan dengan **`smbpasswd -a smbuser`**
- C. `browseable = no` diaktifkan; dan SMB1 belum diaktifkan
- D. Firewall memblokir port 2049; dan `testparm` belum dijalankan
> **Kunci: B**  
> **Pembahasan:** Izin efektif Samba = irisan `smb.conf` **DAN** permission Linux. Password Samba disimpan terpisah di `tdbsam`, sehingga wajib didaftarkan via `smbpasswd -a`.

### Soal 28 (Pilihan Ganda — Arsitektur Mail Server)
Dalam alur pengiriman dan pembacaan email (`MUA → MTA → MDA → Maildir → IMAP/POP3 → MUA`), peran **Postfix** dan **Dovecot** secara berturut-turut adalah...
- A. Postfix sebagai MUA, Dovecot sebagai MTA
- B. Postfix sebagai **MTA** (SMTP), Dovecot sebagai **IMAP/POP3 server**
- C. Postfix sebagai IMAP server, Dovecot sebagai DNS resolver
- D. Keduanya hanya berjalan di port 25/tcp
> **Kunci: B**  
> **Pembahasan:** **Postfix** adalah MTA (*Mail Transfer Agent*, menerima & mengirim via SMTP port 25/587), sedangkan **Dovecot** menyajikan isi `Maildir` ke client via IMAP (143/993) atau POP3 (110/995).

### Soal 29 (Pilihan Ganda — Postfix `main.cf` & Open Relay)
Manakah konfigurasi Postfix berikut yang **SANGAT BERBAHAYA** karena mengubah server menjadi **open relay** yang dapat dipakai spammer seluruh dunia?
- A. `home_mailbox = Maildir/`
- B. `mydestination = $myhostname, localhost, $mydomain`
- C. `mynetworks = 0.0.0.0/0`
- D. `inet_protocols = ipv4`
> **Kunci: C**  
> **Pembahasan:** `mynetworks` menentukan IP mana yang boleh me-relay email ke domain luar tanpa autentikasi. Mengisinya dengan `0.0.0.0/0` mengizinkan seluruh internet me-relay lewat server Anda!

### Soal 30 (Pilihan Ganda — Format `Maildir/` vs `mbox`)
Di `/etc/postfix/main.cf`, tertulis `home_mailbox = Maildir/` (dengan garis miring di akhir). Mengapa tanda `/` tersebut sangat penting dan apa keunggulan `Maildir` dibanding `mbox`?
- A. Tanpa `/`, Postfix menganggapnya format **`mbox`** (satu berkas besar rawan korup & butuh *file lock*), sedangkan **`Maildir`** menyimpan satu berkas per email (`new/cur/tmp`) tanpa lock
- B. Tanpa `/`, Postfix menolak menjalankan layanan SMTP di port 25
- C. `Maildir` menggunakan satu file terkompresi, sedangkan `mbox` memakai folder
- D. Tanda `/` hanya berpengaruh pada POP3, tidak pada IMAP
> **Kunci: A**  
> **Pembahasan:** Trailing slash `/` menandakan format `Maildir` (1 file per email, tanpa lock, modern). Tanpa `/`, Postfix menyimpannya ke 1 berkas tunggal format `mbox`.

### Soal 31 (Pilihan Ganda — Keamanan Email Internet)
Pasangan mekanisme keamanan email internet dan fungsinya yang PALING TEPAT adalah...
- A. **SPF** = enkripsi jalur SMTP; **TLS** = kebijakan penolakan spam
- B. **SPF** = TXT record daftar server pengirim resmi; **DKIM** = tanda tangan digital header; **DMARC** = kebijakan (`none`/`quarantine`/`reject`) jika SPF/DKIM gagal
- C. **DKIM** = menentukan prioritas mail server; **DMARC** = menggantikan fungsi MX record
- D. **IMAP** = mencegah spoofing domain pengirim
> **Kunci: B**  
> **Pembahasan:** TLS (enkripsi jalur), SPF (TXT daftar server pengirim sah), DKIM (tanda tangan kriptografis header + public key TXT), DMARC (kebijakan & laporan jika SPF/DKIM gagal).

### Soal 32 (Benar / Salah — Protokol Mail)
**Pernyataan:** *Pada protokol email, **POP3** (port 110/995) menyimpan email tetap tersinkron di server untuk banyak perangkat, sedangkan **IMAP** (port 143/993) mengunduh email lalu menghapusnya dari server.*
- A. Benar
- B. Salah
> **Kunci: B (Salah)**  
> **Pembahasan:** Terbalik! **IMAP** (143/993) menjaga email & folder tetap tersinkron di server (cocok multi-perangkat), sedangkan **POP3** (110/995) mengunduh email ke client dan biasanya menghapusnya dari server.

---

## 🗄️ BAGIAN D — Database Server: MariaDB & PostgreSQL (Minggu 12) [10 Soal]

### Soal 33 (Pilihan Ganda — Arsitektur & Port MariaDB vs PostgreSQL)
Perbedaan mendasar antara **MariaDB/MySQL** dan **PostgreSQL** yang benar adalah...
- A. MariaDB memakai 1 proses per koneksi (port 5432); PostgreSQL memakai 1 proses banyak thread (port 3306)
- B. MariaDB memakai **1 proses banyak thread (port 3306)**; PostgreSQL memakai **1 proses per koneksi (port 5432)** dan mendukung tipe **`JSONB`** yang bisa di-index
- C. Keduanya memakai port default 3306 dan file `pg_hba.conf`
- D. MariaDB tidak mendukung sifat ACID
> **Kunci: B**  
> **Pembahasan:** MariaDB/MySQL = 1 proses banyak thread, TCP 3306; PostgreSQL = 1 proses per koneksi, TCP 5432, kepatuhan SQL sangat tinggi, `JSONB` terindeks, PostGIS.

### Soal 34 (Pilihan Ganda — Troubleshooting `ERROR 1698` MariaDB)
Di Ubuntu Server, user biasa menjalankan `mysql -u root -p` lalu muncul error:
```text
ERROR 1698 (28000): Access denied for user 'root'@'localhost'
```
Mengapa hal ini terjadi dan bagaimana cara login root yang benar?
- A. Service `mariadb` sedang mati — jalankan `systemctl start mariadb`
- B. Root MariaDB di Ubuntu default memakai autentikasi **`unix_socket`** (verifikasi identitas user Linux root), sehingga harus login dengan **`sudo mysql`**
- C. Port 3306 diblokir oleh UFW
- D. Password root sudah kedaluwarsa karena `chage`
> **Kunci: B**  
> **Pembahasan:** Plugin `unix_socket` hanya mengizinkan user Linux `root` (via `sudo mysql`) masuk sebagai root MariaDB tanpa perlu menyimpan password di mana pun.

### Soal 35 (Pilihan Ganda — `bind-address` & `ERROR 2002/2003`)
Anda sudah membuat akun `'app_ro'@'192.168.56.%'` dengan `GRANT SELECT`, tetapi saat VM client mencoba konek via `mysql -h 192.168.56.10 -u app_ro -p`, muncul `ERROR 2002/2003: Can't connect to server`. Apa yang paling mungkin terlupa?
- A. `bind-address` di `50-server.cnf` masih `127.0.0.1` (atau port 3306 masih diblokir `ufw`)
- B. Character set database bukan `utf8mb4`
- C. User belum diberi hak `GRANT OPTION`
- D. File `/etc/hosts` di server belum diedit
> **Kunci: A**  
> **Pembahasan:** Akses database berlapis: `bind-address` & firewall → `'user'@'host'` → `GRANT`. Default `bind-address = 127.0.0.1` hanya menerima koneksi lokal.

### Soal 36 (Pilihan Ganda — Least Privilege & `ERROR 1142`)
Saat menguji akun aplikasi `'app_user'@'localhost'` dengan perintah `DROP TABLE produk;`, MariaDB menampilkan:
```text
ERROR 1142 (42000): DROP command denied to user 'app_user'@'localhost' for table `app_kel05`.`produk`
```
Apa arti dari output tersebut dalam konteks keamanan database?
- A. Database sedang korup dan harus segera di-restore
- B. Konfigurasi gagal karena `app_user` seharusnya punya `ALL PRIVILEGES`
- C. **Keberhasilan** — ini membuktikan prinsip **least privilege** bekerja karena akun aplikasi tidak boleh mengubah/menghapus skema tabel
- D. `app_user` harus login lewat IP `127.0.0.1`, bukan `localhost`
> **Kunci: C**  
> **Pembahasan:** Akun aplikasi cukup diberi `SELECT, INSERT, UPDATE, DELETE`. Penolakan `ERROR 1142` saat mencoba `DROP` adalah bukti *least privilege* berjalan!

### Soal 37 (Pilihan Ganda — PostgreSQL `pg_hba.conf`)
Manakah pernyataan yang BENAR mengenai konfigurasi autentikasi PostgreSQL di `pg_hba.conf`?
- A. Baris dibaca dari bawah ke atas, dan metode `trust` sangat direkomendasikan untuk produksi
- B. Baris dibaca **dari atas ke bawah (baris pertama yang cocok dipakai)**, dan metode password ter-hash modern yang direkomendasikan adalah **`scram-sha-256`**
- C. Metode `peer` dipakai untuk koneksi remote TCP antar VM
- D. Setelah mengubah `pg_hba.conf`, tidak perlu melakukan reload PostgreSQL
> **Kunci: B**  
> **Pembahasan:** `pg_hba.conf` dievaluasi *first-match* dari atas ke bawah. Gunakan `scram-sha-256` untuk koneksi host, `peer` untuk lokal, dan JANGAN pernah gunakan `trust`.

### Soal 38 (Pilihan Ganda — Logical vs Physical Backup)
Kapan Anda sebaiknya memilih **Physical Backup** (`LVM snapshot`, `mariabackup`, `pg_basebackup`) dibandingkan **Logical Backup** (`mysqldump`, `pg_dump`)?
- A. Saat melakukan migrasi lintas versi DBMS atau lintas sistem operasi
- B. Saat mengelola **database berukuran sangat besar** yang membutuhkan **kecepatan restore sangat tinggi (RTO rendah)** pada versi & OS yang sama
- C. Saat ingin membaca dan mengedit isi backup secara manual menggunakan editor teks
- D. Saat hanya ingin mem-backup satu tabel kecil dalam format SQL teks
> **Kunci: B**  
> **Pembahasan:** Logical backup (SQL) portabel lintas versi/OS tapi restore lebih lambat. Physical backup menyalin file disk mentah sehingga restore sangat cepat untuk DB besar (syarat: versi/OS sama).

### Soal 39 (Pilihan Ganda — `pg_dump` & `pg_dumpall`)
Anda mem-backup database PostgreSQL menggunakan `pg_dump -Fc app_kel05 > app.dump` lalu me-restore-nya ke server baru yang masih kosong. Mengapa akun `app_user` dan `app_ro` tidak ikut ter-restore?
- A. Karena format `-Fc` tidak terkompresi
- B. Karena **`pg_dump` hanya mem-backup satu database dan tidak menyimpan role/user global** — Anda juga perlu **`pg_dumpall --globals-only`**
- C. Karena `pg_restore` hanya berjalan untuk MariaDB
- D. Karena `peer` authentication menghapus role otomatis
> **Kunci: B**  
> **Pembahasan:** Role/user di PostgreSQL bersifat cluster-wide (global), sehingga harus ikut disimpan dengan `pg_dumpall --globals-only`.

### Soal 40 (Pilihan Ganda — Script Backup Cron & `pipefail`)
Perhatikan potongan script `/usr/local/bin/db_backup.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail
mysqldump --single-transaction --all-databases \
  | gzip > "$BACKUP_DIR/all_$(date +%F).sql.gz"
```
Apa fungsi penting dari **`set -o pipefail`** pada baris pipe `mysqldump | gzip` di atas?
- A. Mempercepat proses kompresi `gzip` hingga 2 kali lipat
- B. Memastikan jika **`mysqldump` gagal**, exit code gagal tetap terdeteksi dan **tidak tertutupi oleh `gzip` yang sukses** (mencegah file backup 0 byte diam-diam)
- C. Mengenkripsi file `.sql.gz` dengan SHA-256
- D. Menghapus otomatis file backup lebih tua dari 7 hari
> **Kunci: B**  
> **Pembahasan:** Tanpa `pipefail`, bash hanya melihat exit code perintah terakhir di pipe (`gzip` = 0 sukses), padahal `mysqldump` gagal dan menghasilkan arsip kosong.

### Soal 41 (Pilihan Ganda — Aturan 3-2-1, RPO & RTO)
Sebuah perusahaan menjadwalkan backup database setiap **6 jam sekali**, dan hasil *restore drill* menunjukkan butuh waktu **15 menit** untuk memulihkan layanan penuh. Nilai **RPO** dan **RTO** sistem tersebut adalah...
- A. RPO = 15 menit, RTO = 6 jam
- B. RPO = 6 jam, RTO = 15 menit
- C. RPO = 24 jam, RTO = 7 hari
- D. RPO = 3 salinan, RTO = 2 media
> **Kunci: B**  
> **Pembahasan:** **RPO** (*Recovery Point Objective*) = batas maksimal data yang boleh hilang (jarak antar backup = 6 jam). **RTO** (*Recovery Time Objective*) = batas waktu layanan mati hingga pulih (durasi restore = 15 menit).

### Soal 42 (Isian Singkat — Perintah `psql` & Performa)
Pada output `EXPLAIN SELECT * FROM produk WHERE nama = 'Mouse';`, hasil **`type: ALL`** menandakan query melakukan *full table scan*. Setelah dibuat index (`CREATE INDEX`), tipe akses berubah menjadi `ref`. Sementara itu, perintah untuk membuat backup database PostgreSQL yang terkompresi & mendukung restore selektif per tabel menggunakan flag `pg_dump` yaitu `________________`.
> **Kunci: `-Fc`** (atau `--format=custom`)  
> **Pembahasan:** `-Fp` = plain `.sql`, **`-Fc`** = custom `.dump` (terkompresi, restore selektif via `pg_restore -t`), `-Fd` = directory paralel.

---

## 🏗️ BAGIAN E — Fondasi & Integrasi Lintas Minggu (Minggu 1–5) [18 Soal]

### Soal 43 (Pilihan Ganda — Cloud Model NIST, Minggu 1)
Sebuah tim developer ingin fokus menulis kode aplikasi web tanpa harus mengurus instalasi OS server, patching kernel, maupun runtime — mereka memakai **Vercel** atau **Heroku**. Model layanan cloud ini menurut NIST SP 800-145 adalah...
- A. IaaS
- B. **PaaS**
- C. SaaS
- D. On-Premise
> **Kunci: B**  
> **Pembahasan:** **IaaS** (VM/network — AWS EC2, user urus OS ke atas), **PaaS** (runtime & DB siap — Heroku/Vercel/App Engine, user fokus aplikasi), **SaaS** (siap pakai — Gmail/Notion).

### Soal 44 (Pilihan Ganda — On-Premise vs Cloud, Minggu 1)
Perbedaan model biaya dan skalabilitas antara **On-Premise** dan **Cloud** yang benar adalah...
- A. On-Premise = OPEX & elastis cepat; Cloud = CAPEX & vertikal terbatas
- B. On-Premise = **CAPEX** (investasi awal besar) & skalabilitas terbatas kapasitas lokal; Cloud = **OPEX** (bayar sesuai pakai) & elastis cepat
- C. Keduanya memakai CAPEX dengan kendali penuh 100% di sisi pengguna
- D. Cloud tidak memiliki model *shared responsibility*
> **Kunci: B**  
> **Pembahasan:** On-Prem = CAPEX + kendali penuh; Cloud = OPEX + elastis + *shared responsibility*.

### Soal 45 (Pilihan Ganda — Etika Profesi & Keamanan Modern, Minggu 1)
Prinsip keamanan modern yang menyatakan *"tidak ada jaringan yang dianggap tepercaya secara default; setiap permintaan akses harus diverifikasi secara eksplisit"* disebut...
- A. Least Privilege
- B. **Zero Trust**
- C. GitOps
- D. Observability
> **Kunci: B**  
> **Pembahasan:** **Zero Trust** meniadakan asumsi jaringan internal aman; setiap akses diverifikasi eksplisit.

### Soal 46 (Pilihan Ganda — Distro & Package Manager, Minggu 2)
Pasangan keluarga distribusi Linux dan *package manager* bawaannya yang SALAH adalah...
- A. Debian / Ubuntu → `apt` / `dpkg`
- B. RHEL / Rocky Linux / AlmaLinux → `dnf` / `rpm`
- C. SUSE / openSUSE → `zypper` / `rpm`
- D. Ubuntu Server → `pacman`
> **Kunci: D**  
> **Pembahasan:** `pacman` adalah package manager keluarga **Arch Linux**, bukan Ubuntu (Debian family → `apt`/`dpkg`).

### Soal 47 (Pilihan Ganda — Urutan Boot & GRUB2, Minggu 2)
Anda ingin menambahkan parameter boot kernel pada Ubuntu Server. Bagaimana prosedur mengubah konfigurasi GRUB2 yang BENAR?
- A. Edit langsung `/boot/grub/grub.cfg` lalu reboot
- B. Edit **`/etc/default/grub`**, lalu jalankan **`sudo update-grub`** agar `/boot/grub/grub.cfg` di-generate ulang
- C. Edit `/etc/fstab` lalu jalankan `sudo mount -a`
- D. Edit `/etc/netplan/01-netcfg.yaml` lalu jalankan `sudo netplan apply`
> **Kunci: B**  
> **Pembahasan:** Jangan pernah edit `/boot/grub/grub.cfg` langsung karena akan tertimpa saat update kernel. Edit `/etc/default/grub`, lalu `update-grub` (Debian/Ubuntu) atau `grub2-mkconfig` (RHEL).

### Soal 48 (Pilihan Ganda — Berkas Identitas & UID, Minggu 3)
Di Linux, hash password pengguna dan informasi kedaluwarsa password disimpan secara aman (hanya bisa dibaca `root`) pada berkas...
- A. `/etc/passwd`
- B. **`/etc/shadow`**
- C. `/etc/group`
- D. `/etc/sudoers`
> **Kunci: B**  
> **Pembahasan:** `/etc/passwd` dapat dibaca semua user (`644`), sedangkan hash password disimpan di `/etc/shadow` (`640`/`000`).

### Soal 49 (Pilihan Ganda — Jebakan Permission Direktori, Minggu 3)
Sebuah direktori `/srv/docs` memiliki permission `744` (`drwxr--r--`) milik `root:root`. Ketika user biasa mencoba menjalankan `ls /srv/docs` atau `cd /srv/docs`, perintah gagal. Mengapa?
- A. Direktori membutuhkan bit **`w`** agar bisa dibaca dengan `ls`
- B. Untuk masuk (`cd`) dan mengakses metadata berkas di direktori, bit **`r` saja tidak cukup — dibutuhkan bit `x` (execute)** juga (sehingga umumnya `755`)
- C. User biasa wajib menjadi anggota grup `sudo`
- D. Direktori belum dipasang ACL
> **Kunci: B**  
> **Pembahasan:** Pada direktori: `r` = list nama, `w` = tambah/hapus file di dalamnya, **`x` = masuk (`cd`) & akses metadata**. Tanpa `x`, `ls` tetap gagal!

### Soal 50 (Pilihan Ganda — Special Permission Bits & Integrasi Samba, Minggu 3 & 11)
Anda menjalankan perintah `sudo chmod 2770 /srv/samba_private` pada folder kolaborasi tim. Apa fungsi angka **`2`** di depan `770`?
- A. **Sticky bit** — hanya pemilik file yang bisa menghapus file miliknya
- B. **SetUID** — semua file di dalamnya berjalan sebagai root
- C. **SetGID** — setiap berkas baru yang dibuat di direktori tersebut otomatis **mewarisi grup pemilik direktori**
- D. Mengaktifkan ACL otomatis pada direktori
> **Kunci: C**  
> **Pembahasan:** `4###` = setuid (`u+s`), **`2###` = setgid (`g+s`)**, `1###` = sticky bit (`o+t`, seperti `/tmp` `drwxrwxrwt`).

### Soal 51 (Pilihan Ganda — `sudoers` & PAM, Minggu 3)
Mengapa administrator WAJIB menggunakan perintah `visudo` saat mengedit `/etc/sudoers` atau `/etc/sudoers.d/*`?
- A. Karena `nano` tidak bisa membuka file teks di `/etc`
- B. Karena **`visudo` memvalidasi sintaks sebelum menyimpan**, mencegah kesalahan ketik yang bisa membuat admin terkunci dari akses `sudo`
- C. Karena `visudo` otomatis mengenkripsi file sudoers
- D. Karena `visudo` langsung merestart daemon `sshd`
> **Kunci: B**  
> **Pembahasan:** Validasi sintaks oleh `visudo` (atau `visudo -c`) mencegah file sudoers rusak yang menyebabkan semua akses `sudo` gagal.

### Soal 52 (Pilihan Ganda — PAM Control Flags, Minggu 3)
Dalam tumpukan modul PAM (`/etc/pam.d/`), apa perbedaan antara control flag **`required`** dan **`requisite`** ketika sebuah modul gagal?
- A. Keduanya langsung menghentikan evaluasi seketika
- B. **`required`** tetap melanjutkan evaluasi modul berikutnya lalu akhirnya menolak; sedangkan **`requisite`** langsung berhenti dan menolak seketika
- C. `required` selalu menerima login; `requisite` hanya mencatat log
- D. `requisite` hanya dipakai untuk tipe `session`
> **Kunci: B**  
> **Pembahasan:** `required` = gagal lanjut evaluasi tapi akhirnya tolak (menyembunyikan modul mana yg gagal); `requisite` = gagal langsung stop; `sufficient` = berhasil langsung terima.

### Soal 53 (Pilihan Ganda — Status Proses & Sinyal, Minggu 4)
Sebuah proses aplikasi macet. Sinyal apakah yang SEHARUSNYA dikirim terlebih dahulu agar proses sempat membersihkan diri (menutup file/lock dengan bersih), dan sinyal apakah yang hanya dipakai sebagai pilihan terakhir (darurat)?
- A. `SIGKILL (9)` dulu, baru `SIGTERM (15)`
- B. **`SIGTERM (15)`** dulu (default `kill`), baru **`SIGKILL (9)`** jika membandel
- C. `SIGHUP (1)` dulu, baru `SIGCONT (18)`
- D. `SIGSTOP (19)` dulu, baru `SIGINT (2)`
> **Kunci: B**  
> **Pembahasan:** Selalu coba `SIGTERM (15)` terlebih dahulu (~10 detik). `SIGKILL (9)` membunuh paksa tanpa kesempatan cleanup (berisiko korup data/lock). `SIGHUP (1)` untuk reload config.

### Soal 54 (Pilihan Ganda — Status Proses Zombie vs Uninterruptible Sleep, Minggu 4)
Saat menjalankan `ps aux`, Anda melihat banyak proses berstatus **`D`** dan beberapa berstatus **`Z`**. Arti masing-masing status tersebut adalah...
- A. `D` = Daemon aktif, `Z` = Zero priority
- B. **`D` = Uninterruptible Sleep** (menunggu I/O hardware/disk, tidak bisa di-signal); **`Z` = Zombie** (proses anak sudah mati tapi induk belum memanggil `wait()`)
- C. `D` = Stopped oleh debugger, `Z` = Sedang berjalan di CPU
- D. `D` = Deleted, `Z` = Tidur menunggu timer
> **Kunci: B**  
> **Pembahasan:** Proses status `D` sering menandakan bottleneck disk/NFS hang (tidak mempan `kill -9`), sedangkan `Z` (defunct) menunggu parent melakukan reaping (`wait()`).

### Soal 55 (Pilihan Ganda — `systemd` Unit File & Timer, Minggu 4)
Setelah membuat unit file baru `/etc/systemd/system/diskcheck.service` (dengan `Type=oneshot`) dan `diskcheck.timer`, perintah WAJIB apa yang harus dijalankan sebelum `systemctl enable --now diskcheck.timer`?
- A. `sudo systemctl reload diskcheck.timer`
- B. **`sudo systemctl daemon-reload`**
- C. `sudo update-grub`
- D. `sudo systemctl isolate timers.target`
> **Kunci: B**  
> **Pembahasan:** Aturan emas `systemd`: selalu jalankan `sudo systemctl daemon-reload` setiap kali membuat/mengubah unit file agar systemd membaca ulang definisinya.

### Soal 56 (Pilihan Ganda — Membaca Sintaks `crontab`, Minggu 4 & 12)
Baris crontab berikut:
```cron
30 2 * * 1-5 /usr/local/bin/db_backup.sh
```
Akan menjalankan `/usr/local/bin/db_backup.sh` pada waktu...
- A. Setiap hari pukul 02:30 dari tanggal 1 sampai 5 setiap bulan
- B. Setiap **Senin sampai Jumat pukul 02:30**
- C. Setiap 30 menit sekali antara jam 02:00 sampai 05:00
- D. Setiap hari Minggu pukul 02:30
> **Kunci: B**  
> **Pembahasan:** Format 5 field: `menit(30) jam(2) tgl(*) bulan(*) hari-per-minggu(1-5 = Senin–Jumat; 0/7 = Minggu)`.

### Soal 57 (Pilihan Ganda — MBR vs GPT & Filesystem, Minggu 5)
Manakah pasangan karakteristik **GPT** dan filesystem **`xfs`** yang BENAR?
- A. GPT maks 4 partisi primary & 2 TiB; `xfs` bisa di-shrink secara online
- B. **GPT mendukung hingga 128 partisi, ukuran hingga 8 ZiB, dan punya 2 salinan tabel + CRC**; sedangkan **`xfs` sangat baik untuk file besar tetapi TIDAK bisa di-shrink (hanya grow)**
- C. GPT hanya untuk BIOS legacy; `xfs` adalah default Ubuntu Server
- D. GPT tidak kompatibel dengan LVM; `xfs` di-resize menggunakan `resize2fs`
> **Kunci: B**  
> **Pembahasan:** GPT (UEFI, 128 partisi, 8 ZiB, 2 copy + CRC). `xfs` sangat cepat untuk DB/file besar, diperbesar dengan `xfs_growfs <mountpoint>`, dan **tidak bisa diperkecil (shrink)**.

### Soal 58 (Pilihan Ganda — Urutan LVM Grow vs Shrink, Minggu 5)
Anda ingin **memperbesar** Logical Volume `ext4` (`/dev/vgdata/lv_data`) secara online sebesar `+1G`, dan di kasus lain ingin **mengecilkan** LV `ext4` tersebut. Urutan langkah yang BENAR adalah...
- A. Grow: `resize2fs` dulu lalu `lvextend`; Shrink: `lvreduce` dulu lalu `resize2fs`
- B. **Grow:** **`lvextend`** dulu lalu **`resize2fs`** (online OK); **Shrink:** `umount` → `e2fsck -f` → perkecil filesystem (**`resize2fs`**) dulu baru **`lvreduce`**
- C. Baik grow maupun shrink dapat dilakukan online tanpa `umount`
- D. Gunakan `pvextend` lalu `mkfs.ext4`
> **Kunci: B**  
> **Pembahasan:** Grow = perbesar wadah (LV) dulu, baru isinya (FS). Shrink = wajib `umount` + `e2fsck`, perkecil isinya (FS) dulu baru wadahnya (LV) agar data tidak terpotong!

### Soal 59 (Pilihan Ganda — RAID Level & Redundansi, Minggu 5)
Sebuah server menyimpan data penting dengan **4 buah disk identik @ 2 TB**. Admin memilih **RAID 6** agar mampu menahan kegagalan hingga **2 disk sekaligus**. Berapa minimal disk untuk RAID 5 dan RAID 6, serta apakah RAID menggantikan kebutuhan backup?
- A. Minimal 2 disk untuk RAID 5, 3 disk untuk RAID 6; dan RAID sudah menggantikan backup
- B. Minimal **3 disk untuk RAID 5** (tahan 1 disk), **4 disk untuk RAID 6** (tahan 2 disk); dan **RAID BUKAN pengganti backup**
- C. Minimal 4 disk untuk RAID 5, 6 disk untuk RAID 6; RAID mencegah efek `rm -rf`
- D. RAID 0 memiliki redundansi 1 disk terbaik
> **Kunci: B**  
> **Pembahasan:** RAID 0 (min 2, 0 redundansi), RAID 1 (min 2, tahan 1, 50%), RAID 5 (min 3, tahan 1), RAID 6 (min 4, tahan 2), RAID 10 (min 4, mirror+stripe). **RAID melindungi dari disk failure, BUKAN `rm -rf` atau korupsi logis!**

### Soal 60 (Pilihan Ganda — Verifikasi `/etc/fstab` & Kuota Disk, Minggu 5)
Setelah menambahkan entri UUID baru dan opsi `usrquota,grpquota` di `/etc/fstab`, perintah apa yang WAJIB dijalankan **sebelum reboot** untuk memastikan tidak ada kesalahan sintaks yang menyebabkan server masuk *emergency mode*?
- A. `sudo fsck -a`
- B. **`sudo mount -a`**
- C. `sudo blkid --verify`
- D. `sudo repquota -a`
> **Kunci: B**  
> **Pembahasan:** `sudo mount -a` langsung menguji seluruh baris `/etc/fstab` tanpa reboot. Jika ada error, segera perbaiki sebelum mesin direstart!

---

## 🏆 Checklist Strategi Cepat Ujian di Wayground

1. **Jangan terkecoh kata-kata ekstrem:**
   - *"RAID menggantikan backup"* → **SALAH!**
   - *"DNSSEC mengenkripsi trafik DNS"* → **SALAH!** (Enkripsi = DoT/DoH)
   - *"XFS bisa di-shrink"* → **SALAH!** (Hanya grow)
   - *"`browseable = no` di Samba melarang user mengakses share"* → **SALAH!** (Hanya menyembunyikan dari list, tetap bisa diakses jika tahu namanya)
   - *"`ERROR 1142` saat user aplikasi `DROP TABLE` berarti konfigurasi gagal"* → **SALAH!** (Justru bukti *least privilege* berhasil!)
2. **Hafal cepat 4 pasangan angka/persen favorit soal:**
   - DHCP: UDP **67** (server) / **68** (client); **T1 = 50%**, **T2 = 87,5%**.
   - Mail: SMTP **25** / **587** (STARTTLS) / **465** (TLS); IMAP **143** / **993**; POP3 **110** / **995**.
   - File Sharing: NFSv4 **2049/tcp**; Samba **445/tcp**.
   - DB: MariaDB **3306** (thread); PostgreSQL **5432** (proses).
3. **Latih kecepatan membaca sintaks** lewat aplikasi web interaktif di folder `latihan-uas-wayground/index.html`!
