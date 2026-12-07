# 📘 Draf Belajar UAS — Administrasi Server (Minggu 1 – Minggu 12)

> **Cakupan Analisis:** Seluruh file materi (Bahan Ajar & Slide) dari **Minggu 1 s.d. Minggu 12** (*Minggu 13 tidak disertakan sesuai permintaan*).  
> **Catatan RPS (Minggu 1):** Komponen **EAS/UAS (bobot 25%)** menekankan **CPMK3–CPMK5** — sehingga materi **Minggu 9–12 (DNS, DHCP, Web Server, File Sharing, Mail, Database)** adalah **prioritas tertinggi**, sementara **Minggu 1–5** menjadi fondasi teknis & soal integrasi (mis. `systemd`, `cron`, `permission`/`setgid`, `LVM snapshot`, `/etc/fstab`).

---

## 🎯 Peta Prioritas Belajar UAS

| Prioritas | Minggu | Topik Utama | Bobot Peluang di UAS |
| :--- | :--- | :--- | :--- |
| 🔥 **WAJIB KUASAI** | **Minggu 9** | DNS Server (BIND9), Record, Zone, Keamanan DNS | Sangat Tinggi |
| 🔥 **WAJIB KUASAI** | **Minggu 10** | DHCP (DORA, Lease, ISC DHCP) & Web Server (Apache, Nginx, Reverse Proxy, Log) | Sangat Tinggi |
| 🔥 **WAJIB KUASAI** | **Minggu 11** | File Sharing (NFS, Samba) & Mail Server (Postfix, Dovecot, SPF/DKIM/DMARC) | Sangat Tinggi |
| 🔥 **WAJIB KUASAI** | **Minggu 12** | Database Server (MariaDB, PostgreSQL, Privilege, Backup/Restore, 3-2-1, RPO/RTO) | Sangat Tinggi |
| ⭐ **FONDASI & INTEGRASI** | **Minggu 4–5** | Proses, `systemd`, `cron`/`at`/Timer, Partisi, `/etc/fstab`, LVM, RAID, Quota | Sedang–Tinggi |
| ⭐ **FONDASI & KONSEP** | **Minggu 1–3** | Peran Sysadmin, Cloud vs On-Prem, GRUB2, `apt`/`dnf`, User/Grup, Permission, ACL, `sudo`, PAM | Sedang |

---

## ⚡ Cheat Sheet Super Cepat (Hafalan Wajib Wayground)

### 1. Tabel Port Penting

| Layanan / Protokol | Port & Transport | Catatan Penting |
| :--- | :--- | :--- |
| **SSH** | `22/tcp` | Remote management headless server |
| **DNS** | `53/udp` & `53/tcp` | UDP untuk query biasa; TCP untuk AXFR/respons besar |
| **DHCP** | `67/udp` (Server), `68/udp` (Client) | Broadcast `0.0.0.0:68 → 255.255.255.255:67` |
| **HTTP / HTTPS** | `80/tcp` / `443/tcp` | Web server (Apache/Nginx) |
| **NFS** | `2049/tcp` (v4), `+111` rpcbind (v3) | NFSv4 hanya butuh 1 port (2049/tcp) |
| **Samba (SMB)** | `445/tcp` (`139` NetBIOS lama) | SMB2/SMB3 modern; SMB1/CIFS dimatikan (WannaCry) |
| **SMTP** | `25/tcp` | MTA ↔ MTA (relay antar server) |
| **SMTP Submission** | `587/tcp` (STARTTLS), `465/tcp` (Implicit TLS) | MUA → MTA dengan autentikasi |
| **IMAP** | `143/tcp` / `993/tcp` (TLS) | Email tetap di server, folder tersinkron |
| **POP3** | `110/tcp` / `995/tcp` (TLS) | Unduh ke client, biasanya dihapus dari server |
| **MariaDB / MySQL** | `3306/tcp` | Unix socket: `/run/mysqld/mysqld.sock` |
| **PostgreSQL** | `5432/tcp` | Unix socket: `/var/run/postgresql/.s.PGSQL.5432` |

### 2. Tabel File Konfigurasi & Perintah Validasi (Sering Keluar!)

| Layanan | File Konfigurasi Utama | Perintah Validasi Sintaks | Log / Verifikasi |
| :--- | :--- | :--- | :--- |
| **GRUB2** | `/etc/default/grub` (JANGAN edit `grub.cfg` langsung) | `sudo update-grub` (Debian/Ubuntu) | `grub2-mkconfig` (RHEL) |
| **Netplan** | `/etc/netplan/*.yaml` | `sudo netplan apply` | `ip a`, `ip -br link` |
| **sudoers** | `/etc/sudoers`, `/etc/sudoers.d/*` | `sudo visudo` / `sudo visudo -c` | `/var/log/auth.log` |
| **systemd Unit** | `/etc/systemd/system/*.service` | `sudo systemctl daemon-reload` | `journalctl -u <unit>` |
| **Mounting** | `/etc/fstab` (6 field) | `sudo mount -a` (WAJIB sebelum reboot) | `df -hT`, `lsblk`, `blkid` |
| **BIND9 (DNS)** | `/etc/bind/named.conf.{options,local}` | `named-checkconf`, `named-checkzone` | `dig @IP`, `journalctl -u named` |
| **ISC DHCP** | `/etc/dhcp/dhcpd.conf`, `/etc/default/isc-dhcp-server` | `sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf` | `/var/lib/dhcp/dhcpd.leases` |
| **Apache2** | `/etc/apache2/sites-available/*.conf` | `sudo apache2ctl configtest` | `apache2ctl -S`, `/var/log/apache2/` |
| **Nginx** | `/etc/nginx/sites-available/*` | `sudo nginx -t` | `/var/log/nginx/error.log` |
| **NFS** | `/etc/exports` | `sudo exportfs -ra` & `exportfs -v` | `showmount -e`, `nfsstat -m` |
| **Samba** | `/etc/samba/smb.conf` | `testparm -s` | `smbclient -L`, `/var/log/samba/log.smbd` |
| **Postfix** | `/etc/postfix/main.cf` | `sudo postfix check`, `postconf -n` | `mailq`, `/var/log/mail.log` |
| **Dovecot** | `/etc/dovecot/conf.d/10-{mail,auth}.conf` | `sudo doveconf -n` | `ss -tlnp \| grep 143` |
| **MariaDB** | `/etc/mysql/mariadb.conf.d/50-server.cnf` | `sudo mysqld --print-defaults` | `journalctl -u mariadb` |
| **PostgreSQL** | `/etc/postgresql/16/main/{postgresql,pg_hba}.conf` | `sudo systemctl reload postgresql` | `/var/log/postgresql/` |

---

## 📚 BAGIAN I — MATERI INTI UAS (MINGGU 9 – MINGGU 12)

---

### 🌐 Minggu 9: DNS Server dengan BIND9

#### 1. Konsep & Hierarki DNS
- **DNS** = sistem penamaan hierarkis terdistribusi (pohon terbalik):  
  **Root (`.`)** (13 identitas server `a–m`, ICANN/IANA) → **TLD** (`.com`, `.id`, dikelola Verisign/PANDI) → **Second-Level Domain / SLD** (`upnyk.ac.id`) → **Subdomain** (`www`, `mail`).
- **Recursive Resolver** vs **Authoritative Server**:
  - **Recursive Resolver** (mis. DNS ISP, `8.8.8.8`, `1.1.1.1`): menerima query client, menelusuri `root → TLD → otoritatif`, menyimpan hasil di **cache** sesuai **TTL**.
  - **Authoritative Server** (mis. `ns1.kelXX.lab`): memiliki jawaban resmi atas suatu zone (ditandai **flag `aa`** pada `dig`), tidak melakukan rekursi untuk client luar.
- **4 Mode BIND9**: *Authoritative*, *Caching resolver*, *Forwarding*, dan *Hybrid* (otoritatif lokal + resolver subnet lab).

#### 2. Resource Record (RR) Wajib Hafal
| Tipe | Fungsi | Contoh |
| :--- | :--- | :--- |
| **`A`** | Nama domain → **IPv4** | `www IN A 192.168.56.10` |
| **`AAAA`** | Nama domain → **IPv6** | `www IN AAAA 2001:db8::10` |
| **`CNAME`** | Alias ke nama kanonik (**tidak boleh** berdampingan dengan record lain di nama yg sama) | `app IN CNAME www.kelXX.lab.` |
| **`MX`** | Mail server + **prioritas** (angka lebih kecil = prioritas lebih tinggi) | `@ IN MX 10 mail.kelXX.lab.` |
| **`TXT`** | Teks bebas (SPF, DKIM, DMARC, verifikasi domain) | `@ IN TXT "v=spf1 mx -all"` |
| **`NS`** | Nameserver otoritatif zone (harus punya A record / glue) | `@ IN NS ns1.kelXX.lab.` |
| **`SOA`** | Metadata zone (harus **record pertama**) | `@ IN SOA ns1... admin... (...)` |
| **`PTR`** | **IP → Nama** (dipakai di Reverse Zone) | `10 IN PTR ns1.kelXX.lab.` |

#### 3. Jebakan Nomor 1 di Zone File
- **Titik di akhir nama (FQDN vs Relatif)**:
  - Diakhiri titik (`www.kelXX.lab.`) = **FQDN** (dipakai apa adanya).
  - Tanpa titik (`www.kelXX.lab`) = **relatif** → `$ORIGIN` ditambahkan otomatis menjadi `www.kelXX.lab.kelXX.lab.` → gejala `NXDOMAIN`!
  - `@` = merujuk ke nama zone itu sendiri (`$ORIGIN`).
  - Email admin di SOA: `admin@kelXX.lab` ditulis `admin.kelXX.lab.` (`@` diganti titik).
- **5 Field SOA**:
  1. `serial` (`YYYYMMDDNN`): **WAJIB dinaikkan** tiap perubahan, kalau lupa maka secondary server tidak akan transfer zone baru!
  2. `refresh`: interval secondary memeriksa perubahan ke primary.
  3. `retry`: interval mencoba ulang jika refresh gagal.
  4. `expire`: batas waktu secondary tetap melayani jika primary mati.
  5. `minimum`: TTL untuk **negative caching** (jawaban `NXDOMAIN`).
- **Reverse Zone**: Subnet `192.168.56.0/24` → zone **`56.168.192.in-addr.arpa`** (oktet dibalik). Dipakai untuk troubleshooting, log, dan anti-spam mail server.
- **Hindari `.local`**: dicadangkan untuk **mDNS (`nss-mdns`)**, gunakan `.lab`.
- **Unit systemd di Ubuntu 22.04+**: nama unit asli adalah **`named`** (`bind9` hanya alias, sehingga `systemctl enable bind9` gagal!).

#### 4. Konfigurasi, Validasi, Testing & Keamanan DNS
- **Alur wajib**: `edit` → `naikkan serial` → `named-checkconf` / `named-checkzone` → `systemctl reload named` (atau `rndc reload`) → cek log `journalctl -u named` → uji `dig`.
- **Forwarding**:
  - `forward first`: coba forwarder dulu, jika gagal fallback ke rekursi dari root.
  - `forward only`: selalu lewat forwarder (cocok di balik firewall yang blokir akses root server).
- **Perintah Testing**:
  - `dig @192.168.56.10 www.kelXX.lab` (status `NOERROR` = sukses, `NXDOMAIN` = tidak ada, `SERVFAIL` = zone gagal muat/sintaks salah, `REFUSED` = ditolak ACL/listen-on).
  - `dig -x 192.168.56.10` (reverse lookup PTR), `dig +trace` (telusuri root → TLD → otoritatif).
- **Keamanan DNS**:
  - **Cache poisoning** → Mitigasi: **DNSSEC** (tanda tangan kriptografis + chain of trust; **CATATAN PENTING:** DNSSEC mencegah spoofing, **TIDAK mengenkripsi trafik** — enkripsi itu tugas **DoT/DoH**!).
  - **Open resolver DDoS amplification** → JANGAN pernah `allow-recursion { any; }`! Batasi via `acl "trusted"` + **RRL** (*Response Rate Limiting*).
  - **Zone transfer abuse (AXFR)** → `allow-transfer { none; };` atau gunakan **TSIG** (*Transaction Signature* dengan shared key).
  - **Subdomain takeover** → Audit `CNAME` yang menggantung (dangling).

---

### 📡 Minggu 10: DHCP Server & Web Server (Apache & Nginx)

#### A. DHCP Server (ISC DHCP)
- **Parameter yang dibagikan**: IP address, Subnet mask, Default gateway (`option routers`), DNS server (`option domain-name-servers`), Domain name, Lease time.
- **Protokol DORA** (UDP Client port **68** ↔ Server port **67**):
  1. **`DHCPDISCOVER`** (Broadcast `0.0.0.0:68 → 255.255.255.255:67`): Client mencari DHCP server.
  2. **`DHCPOFFER`**: Server menawarkan IP + konfigurasi.
  3. **`DHCPREQUEST`** (Broadcast): Client menerima tawaran 1 server (broadcast agar server lain tahu tawarannya ditolak).
  4. **`DHCPACK`**: Server mengonfirmasi sewa IP resmi.
  - *Catatan*: Karena berbasis broadcast, client & server harus dalam **1 broadcast domain (subnet)**, atau router di antaranya menjalankan **DHCP Relay (`ip helper-address`)**.
- **Siklus Lease** (contoh lease = 600 detik):
  - **Bound** (`0%–50%`): IP dipakai normal.
  - **T1 / Renewing (`50%` = 300s)**: Client kirim `DHCPREQUEST` **unicast** ke server asal.
  - **T2 / Rebinding (`87,5%` = 525s)**: Jika T1 gagal, client kirim **broadcast** ke server mana pun.
  - **100% (600s) tanpa ACK**: IP dilepas, ulangi DORA dari awal.
- **Pesan DHCP Lain**:
  - `DHCPNAK`: Server menolak request (IP salah subnet/kedaluwarsa; dikirim oleh server `authoritative`).
  - `DHCPRELEASE`: Client melepas IP sukarela (`dhclient -r`).
  - `DHCPDECLINE`: Client menolak IP karena terdeteksi konflik (sudah dipakai host lain).
  - `DHCPINFORM`: Client ber-IP statis hanya meminta parameter lain (mis. DNS).
- **Konfigurasi ISC DHCP** (*EOL 2022, penerusnya **ISC Kea***):
  - **Server DHCP WAJIB ber-IP statis!** Jika tidak, gagal start dengan pesan `"No subnet declaration for enp0s8"`.
  - Batasi interface di `/etc/default/isc-dhcp-server` → `INTERFACESv4="enp0s8"`.
  - Di `/etc/dhcp/dhcpd.conf`: wajib diakhiri **titik koma (`;`)**.
  - **Reservation (`host {}`)**: IP tetap berdasarkan MAC (`hardware ethernet` + `fixed-address`). **PENTING:** `fixed-address` harus diletakkan **di LUAR `range`** agar tidak bentrok dengan pool dinamis!
  - Di VirtualBox lab: **matikan DHCP bawaan VirtualBox** (default `.100`, pool `.101–.254`) agar tidak bentrok.
  - Validasi: `sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf`, lihat lease di `/var/lib/dhcp/dhcpd.leases`, pantau paket `sudo tcpdump -ni enp0s8 port 67 or port 68`.
- **Keamanan DHCP**:
  - **Rogue DHCP server** (membagikan gateway/DNS palsu → MITM) → Mitigasi: **DHCP Snooping** di switch (port trusted).
  - **DHCP Starvation** (ribuan DISCOVER MAC palsu habiskan pool) → Mitigasi: **Port Security** (batasi jumlah MAC per port).

#### B. Web Server (Apache vs Nginx, Virtual Host, Reverse Proxy, Log)
- **Header `Host`**: Kunci **Name-based Virtual Hosting** (banyak situs berbagi 1 IP). Web server mencocokkan header `Host` dengan `ServerName` (Apache) atau `server_name` (Nginx). Untuk HTTPS pada 1 IP dengan banyak domain, dimungkinkan oleh **SNI** (*Server Name Indication*).
- **Status Code HTTP**: `2xx` sukses (`200 OK`), `3xx` redirect, `4xx` kesalahan client (`404 Not Found`), `5xx` kesalahan server (**`502 Bad Gateway`** = backend reverse proxy belum jalan / salah alamat `proxy_pass`).
- **Perbandingan Apache vs Nginx**:
  | Aspek | Apache HTTP Server | Nginx |
  | :--- | :--- | :--- |
  | **Arsitektur** | Proses/thread (MPM prefork, worker, event) | **Event-driven, asynchronous** |
  | **Memori/koneksi** | Lebih tinggi | **Rendah** |
  | **Konten statis** | Cukup cepat | **Sangat cepat** |
  | **Konten dinamis** | Modul internal (`mod_php`, `mod_wsgi`) | Diteruskan ke backend (`PHP-FPM`, `Gunicorn`) |
  | **`.htaccess`** | **Didukung** (per direktori) | **Tidak didukung** (konfigurasi terpusat) |
  | **Reverse proxy** | Lewat `mod_proxy` | **Bawaan, sangat efisien** |
  - *Pola produksi umum*: **Nginx di depan** (TLS, static files, reverse proxy) + **Apache / App Server di belakang**.
- **Apache di Ubuntu**:
  - Edit file di `/etc/apache2/sites-available/`, aktifkan dengan `a2ensite` (membuat symlink ke `sites-enabled/`), nonaktifkan default dengan `a2dissite 000-default.conf`.
  - Validasi: `apache2ctl configtest`, lihat daftar vhost: `apache2ctl -S`.
  - Jika Host tidak cocok: dilayani oleh vhost pertama (urutan abjad di `sites-enabled`).
- **Nginx & Reverse Proxy**:
  - Aktivasi symlink manual (`ln -s /etc/nginx/sites-available/... /etc/nginx/sites-enabled/`), validasi `sudo nginx -t`.
  - Apache dan Nginx **tidak bisa bersamaan listen di port 80** (stop salah satu atau pindahkan ke port lain seperti 8080).
  - **Forward Proxy vs Reverse Proxy**: Forward proxy bekerja atas nama **CLIENT** keluar ke internet; Reverse proxy bekerja atas nama **SERVER** di depan backend.
  - **5 Manfaat Reverse Proxy**: *SSL Termination*, *Load Balancing*, *Keamanan* (backend hanya bind di loopback `127.0.0.1`), *Caching*, *Satu Pintu*.
  - **Header Reverse Proxy Wajib**:
    - `proxy_set_header Host $host;` (backend tahu domain diminta)
    - `X-Real-IP $remote_addr;` (IP client asli)
    - `X-Forwarded-For $proxy_add_x_forwarded_for;` (rantai IP proxy)
    - `X-Forwarded-Proto $scheme;` (`http`/`https` asli client)
  - **Load Balancing (`upstream`)**: Algoritma `round-robin` (default), `least_conn`, `ip_hash` (client sama → backend sama).
  - **HTTPS di Lab**: **Let's Encrypt tidak bisa dipakai untuk domain `.lab`** karena butuh domain publik terverifikasi internet → gunakan *self-signed* (`openssl req -x509`) dan uji dengan `curl -k`.
  - **Uji Virtual Host tanpa DNS**: `curl -H "Host: app.kelXX.lab" http://192.168.56.10/` atau `curl --resolve admin.kelXX.lab:80:192.168.56.10 http://admin.kelXX.lab/`.
- **Analisis Access Log (Format Combined)**:
  - `192.168.56.1 - - [09/Nov/2026:10:15:32 +0700] "GET / HTTP/1.1" 200 21 "-" "curl/8.5.0"`
  - Kolom `awk` default: `$1` = IP client, `$4` = waktu, **`$9` = status code**, `$10` = ukuran byte. Dengan delimiter kutip `-F'"'`: `$6` = User-Agent.

---

### 📂 Minggu 11: File Sharing (NFS & Samba) & Mail Server (Postfix + Dovecot)

#### A. File Sharing: NFS vs Samba
- **3 Model File Sharing**: Client–Server (NFS, Samba), Sinkronisasi P2P (Syncthing), Object Storage via HTTP API (MinIO, AWS S3).
- **NFS (Network File System — Native Linux/Unix)**:
  - **NFSv3 vs NFSv4**: v3 *stateless*, butuh `rpcbind` (111) + port dinamis `mountd`; **v4 *stateful*, satu port `2049/tcp`, dukung Kerberos**. Cek versi: `nfsstat -m`.
  - Konfigurasi di **`/etc/exports`**: `<path> <client>(<opsi>)` → **WAJIB TANPA SPASI sebelum tanda kurung!**
    - *Jebakan Fatal*: `192.168.56.0/24 (rw)` (pakai spasi) = subnet tersebut jadi `read-only` DAN **SEMUA host (`*`)** dapat akses `rw`!
  - Terapkan perubahan: `sudo exportfs -ra`, cek aktif: `sudo exportfs -v`.
  - **Opsi Export**:
    - `sync` (tulis ke disk dulu baru balas — aman) vs `async` (cache — cepat tapi berisiko).
    - `no_subtree_check` (rekomendasi modern).
    - **`root_squash`** (default): root di client dipetakan ke `nobody` di server (aman!).
    - **`no_root_squash`**: root di client tetap punya hak root di server (berbahaya jika client disusupi!).
    - **`all_squash`**: semua user dipetakan ke `nobody` (atau `anonuid`/`anongid`).
  - **Mount Client**: paket `nfs-common`, cek export `showmount -e <IP>`. Di `/etc/fstab` wajib pakai opsi **`_netdev`** (tunggu jaringan siap saat boot) dan perhatikan `soft` vs `hard` (default).
  - **Jebakan UID/GID**: NFS (`sec=sys`) mengirim **angka UID/GID**, bukan nama user! Jika `budi=1001` di server dan `siti=1001` di client, Siti bisa mengubah berkas Budi. **Solusi**: samakan UID (LDAP/FreeIPA), gunakan `all_squash`, atau NFSv4 + Kerberos (`sec=krb5`).

- **Samba (SMB — Lintas Platform Windows/macOS/Linux)**:
  - Autentikasi **terpisah** dari password login Linux (database `tdbsam`). **User Linux harus ada dulu** (`useradd -M -s /usr/sbin/nologin smbuser`), lalu daftarkan dengan **`sudo smbpasswd -a smbuser`** (lihat daftar: `pdbedit -L`).
  - Daemon: **`smbd`** (layanan berkas & printer, port `445/tcp`) dan **`nmbd`** (NetBIOS lama, port `139`).
  - **CIFS = dialek lama SMB1** → dinonaktifkan default karena celah **WannaCry (2017)**; gunakan SMB2/SMB3.
  - Konfigurasi `/etc/samba/smb.conf`, validasi dengan **`testparm -s`**.
  - `browseable = no`: disembunyikan dari daftar share, **tapi tetap bisa diakses** jika tahu namanya!
  - **Aturan Emas Izin Samba**: **Izin efektif = izin `smb.conf` DAN permission Linux** (irisan/paling ketat). Guest (`guest ok = yes`) baru bisa menulis jika direktori Linux-nya bisa ditulis oleh `nobody`.
  - Akses dari Linux: `smbclient -L //IP -N` (anonim), `smbclient //IP/private -U smbuser`, atau `mount -t cifs`. Catatan: Windows 10/11 modern memblokir login guest tanpa autentikasi.

#### B. Mail Server (Postfix + Dovecot)
- **Alur & 4 Komponen Arsitektur Mail**:
  `MUA Pengirim` → (*SMTP 25/587*) → **`MTA` (Postfix/Exim)** → **`MDA` (Postfix local/Dovecot LDA)** → `~/Maildir` → **`IMAP/POP3 Server` (Dovecot)** → (*IMAP 143/993*) → `MUA Penerima`.
  - Antar domain: MTA pengirim cari **MX record** domain tujuan di DNS, lalu kirim ke MTA tujuan via **SMTP port 25**.
- **Protokol & Port**:
  - **SMTP `25`**: MTA ↔ MTA.
  - **SMTP Submission `587` (STARTTLS)** / **`465` (Implicit TLS)**: MUA → MTA dengan autentikasi.
  - **IMAP `143` / `993` (TLS)**: Email tetap di server, folder tersinkron lintas perangkat.
  - **POP3 `110` / `995` (TLS)**: Email diunduh ke client, biasanya dihapus dari server.
  - *Beda STARTTLS vs Implicit TLS*: STARTTLS dimulai polos lalu dinaikkan ke TLS; port `465/993/995` terenkripsi TLS sejak awal.
- **Postfix (`/etc/postfix/main.cf`)**:
  - `myorigin`: domain yang ditempel ke alamat tanpa domain.
  - **`mydestination`**: daftar domain yang dianggap **LOKAL** (dikirim ke mailbox server ini). Jika domain tujuan tidak ada di sini → dianggap **relay**.
  - **`mynetworks`**: subnet/IP yang boleh me-relay tanpa autentikasi. **JANGAN PERNAH isi `0.0.0.0/0`** → server jadi **Open Relay** (surga spammer)! Jika ditolak: **`554 5.7.1 Relay access denied`**.
  - **`home_mailbox = Maildir/`**: **garis miring (`/`) di akhir WAJIB** untuk format `Maildir`; tanpa garis miring berarti format lama `mbox`!
  - **Maildir vs mbox**: `Maildir` = 1 berkas per pesan (`new/ cur/ tmp/`), **tanpa file lock**, default modern; `mbox` = 1 berkas besar, butuh file lock, rawan korup.
  - Operasional Postfix: `postfix check`, `postconf -n`, `mailq` (lihat antrian), `postqueue -f` (paksa kirim ulang), `postsuper -d ALL` (hapus semua antrian), `/var/log/mail.log`.
- **Dovecot (IMAP/POP3)**:
  - `mail_location = maildir:~/Maildir` di `10-mail.conf` (**harus cocok** dengan `home_mailbox` Postfix).
  - Login memakai akun Linux via **PAM**.
  - Default Dovecot **menolak login plaintext tanpa TLS** dari IP lain (`Plaintext authentication disallowed`) → khusus lab diatur `disable_plaintext_auth = no` di `10-auth.conf`. Cek config: `doveconf -n`.
- **4 Pilar Keamanan Mail Internet**:
  1. **TLS**: enkripsi jalur pengiriman (STARTTLS/465) & baca (993).
  2. **SPF** (TXT record): daftar server mana yang berhak mengirim email atas nama domain (`v=spf1 mx -all`).
  3. **DKIM** (TXT record): tanda tangan kriptografis di header email (public key di `sel._domainkey`).
  4. **DMARC** (TXT record `_dmarc`): kebijakan bila SPF/DKIM gagal (`p=none`, `p=quarantine`, `p=reject`) + alamat laporan.

---

### 🗄️ Minggu 12: Database Server (MariaDB & PostgreSQL)

#### 1. Konsep & Perbandingan DBMS
- **4 Sifat Database Server**: Persisten, Konkurensi, **ACID** (*Atomicity, Consistency, Isolation, Durability*), Kontrol Akses.
- **4 Tipe Database**: Relasional/RDBMS (MariaDB, MySQL, PostgreSQL), Document (MongoDB), Key-Value (Redis), Graph (Neo4j).
- **MariaDB/MySQL vs PostgreSQL**:
  | Aspek | MariaDB / MySQL | PostgreSQL |
  | :--- | :--- | :--- |
  | **Arsitektur Koneksi** | **1 proses, banyak thread** | **1 proses per koneksi** |
  | **Port TCP Default** | **`3306`** | **`5432`** |
  | **Pengatur Alamat Dengar** | `bind-address` (`50-server.cnf`) | `listen_addresses` (`postgresql.conf`) |
  | **Autentikasi Root Lokal** | `unix_socket` (`sudo mysql`) | `peer` (`sudo -u postgres psql`) |
  | **JSON** | Tipe `JSON` | **`JSONB`** (bisa di-index) |
  | **Connection Pooler** | `ProxySQL` | `PgBouncer` |
  | **Auto Increment** | `INT AUTO_INCREMENT` | `INT GENERATED ALWAYS AS IDENTITY` |

#### 2. Instalasi Aman, Akses Berlapis & Privilege
- **Akses Berlapis**: `bind-address` & Firewall UFW (siapa bisa terhubung) → `'user'@'host'` / `pg_hba.conf` (siapa bisa login) → `GRANT` (apa yang boleh dilakukan).
- **MariaDB `unix_socket`**: Di Ubuntu, root MariaDB login lewat identitas root Linux (`sudo mysql`). Jika user biasa menjalankan `mysql -u root -p` akan muncul **`ERROR 1698 (28000): Access denied`**.
- **`bind-address`**: Default `127.0.0.1` (hanya lokal). Untuk diakses VM lain di lab, ubah ke `192.168.56.10` + buka UFW subnet lab. **Hindari `0.0.0.0`**! Jika masih `127.0.0.1`, koneksi remote gagal dengan **`ERROR 2002/2003`**.
- **Akun `'user'@'host'`**: `'app'@'localhost'` (Unix socket) dan `'app'@'%'` (host mana pun) adalah **DUA AKUN TERPISAH** (password & privilege bisa berbeda). Gunakan `utf8mb4` (4-byte penuh, dukung emoji), bukan `utf8` lama (3-byte).
- **Least Privilege & Error Code**:
  - `app_user` cukup `SELECT, INSERT, UPDATE, DELETE` (tanpa `CREATE/DROP/ALTER`!).
  - `app_ro` cukup `SELECT` saja.
  - **`USAGE`** = hanya bisa login, tanpa hak apa pun (hak awal akun baru dibuat).
  - **`ERROR 1142 (42000): DROP/INSERT command denied`** = **bukan bug**, melainkan **bukti bahwa least privilege bekerja!**
  - **`ERROR 1045`** = host tidak cocok atau password salah.
- **PostgreSQL Khusus**:
  - Perintah `psql`: `\l` (list DB), `\c` (connect/pindah DB), `\dt` (list tabel), `\du` (list role), `\q` (keluar).
  - **`pg_hba.conf`**: **dibaca dari atas ke bawah; baris pertama yang cocok dipakai**. Metode: `peer` (lokal, user Linux = nama role), **`scram-sha-256`** (hash modern — rekomended), **`trust`** (tanpa password — **JANGAN dipakai!**).
  - Error `psql: Peer authentication failed` saat login sebagai `app_user` → tambahkan **`-h localhost`** agar memakai aturan `host` (`scram-sha-256`), bukan `local` (`peer`).
  - Tabel baru di PostgreSQL tidak otomatis mewarisi `GRANT ON ALL TABLES` → butuh **`ALTER DEFAULT PRIVILEGES`**.

#### 3. Backup, Restore Drill, Otomasi & Performa
- **Logical vs Physical Backup**:
  | Aspek | Logical (`mysqldump`, `pg_dump`) | Physical (`LVM snapshot`, `mariabackup`, `pg_basebackup`) |
  | :--- | :--- | :--- |
  | **Isi** | Perintah SQL (`CREATE`, `INSERT`) | Salinan berkas data mentah di disk |
  | **Portabilitas** | **Tinggi** (lintas versi & platform) | Rendah (versi/OS harus sama) |
  | **Kecepatan Restore** | Lebih lambat (SQL diputar ulang) | **Sangat cepat** (salin berkas) |
  | **Cocok untuk** | DB kecil–menengah, migrasi | DB besar, restore cepat |
- **Opsi Penting Backup**:
  - MariaDB: `mysqldump --single-transaction --routines --triggers app_kelXX > file.sql` (konsisten tanpa lock panjang di InnoDB, ikut simpan stored procedure & trigger).
  - PostgreSQL `pg_dump`: `-Fp` (plain `.sql`, restore via `psql`), **`-Fc`** (custom `.dump`, terkompresi & bisa restore selektif per tabel via `pg_restore -t`), `-Fd` (directory, bisa paralel). **PENTING:** `pg_dump` **tidak menyimpan role/user** → wajib jalankan juga **`pg_dumpall --globals-only`**!
- **Restore Drill**: *"Backup yang belum pernah diuji restore dianggap tidak ada."* Gunakan perintah `time` saat restore untuk mengukur gambaran **RTO**.
- **Otomasi Script + Cron**:
  - Permission script: `chmod 700` (milik root).
  - **`set -euo pipefail`**: wajib ada di script bash backup agar jika `mysqldump` gagal, tidak tertutupi oleh `gzip` yang sukses (menghasilkan file backup `0 byte`!).
  - Di crontab langsung, karakter **`%` harus di-escape (`\%`)** karena cron mengartikan `%` sebagai newline!
  - Kredensial paling aman untuk cron lokal MariaDB: **`unix_socket`** (tanpa password tersimpan di mana pun) > `~/.my.cnf` (`chmod 600`) > password di script (PALING BERBAHAYA).
  - Retensi 7 hari: `find "$BACKUP_DIR" -name 'all_*.sql.gz' -mtime +7 -delete`.
- **Aturan Backup 3-2-1 & Metrik Bencana**:
  - **3** salinan data (1 produksi + 2 backup), **2** media berbeda (mis. disk server + NAS/object storage), **1** di luar lokasi (*offsite*/cloud).
  - **RPO (*Recovery Point Objective*)**: berapa banyak data maksimal yang boleh hilang (= jarak antar backup).
  - **RTO (*Recovery Time Objective*)**: berapa lama layanan boleh mati (= durasi restore).
- **Dasar Performa**:
  - `EXPLAIN SELECT ...`: `type: ALL` (full table scan — lambat) vs `type: ref` dengan `key: idx_...` (pakai index — cepat). Index mempercepat pencarian (`WHERE`, `JOIN`, `ORDER BY`), tapi menambah biaya saat menulis (`INSERT`/`UPDATE`).
  - Parameter memori: MariaDB (`innodb_buffer_pool_size`, `max_connections`), PostgreSQL (`shared_buffers`, `work_mem`).

---

## 🏗️ BAGIAN II — FONDASI & MATERI INTEGRASI (MINGGU 1 – MINGGU 5)

### 🖥️ Minggu 1: Pengantar Administrasi Server & Infrastruktur
- **Server** = hardware/software penyedia layanan via jaringan; 4 ciri utama: *Dedicated*, *Always-on (24/7)*, *Multi-user*, *Remote-managed (headless/SSH)*. Hardware server-grade: **ECC RAM, RAID, PSU redundan**.
- **Siklus Hidup**: `Rancang → Instalasi → Konfigurasi → Operasi → Pemeliharaan → Monitoring → Hardening`.
- **Peran Sysadmin**: Operasional (install, user, service, patch, firewall, backup, runbook) vs Strategis (kapasitas, arsitektur, hardening, optimasi, incident response/post-mortem, SLA/regulasi).
- **8 Etika Profesi**: Kerahasiaan, Privasi (*need-to-know*), Integritas (terdokumentasi/terlacak), Transparansi, **Least Privilege** (hak akses minimum), Kepatuhan (UU PDP, GDPR, ISO 27001), Tanggung Jawab, Pengembangan Diri.
- **On-Premise vs Cloud (NIST SP 800-145)**:
  - **On-Prem**: **CAPEX** (investasi awal besar), kendali penuh, lokasi data pasti, skalabilitas terbatas lokal.
  - **Cloud**: **OPEX** (pay-as-you-go), elastis cepat, *shared responsibility*.
  - **IaaS** (VM/storage/network, user kelola OS ke atas — AWS EC2, GCP Compute) | **PaaS** (runtime & DB siap, fokus aplikasi — Heroku, Vercel, App Engine) | **SaaS** (aplikasi siap pakai — Gmail, Notion, GitHub).
  - **Tren Modern**: Kontainerisasi (Docker/K8s), **IaC** (Terraform, Ansible), GitOps/DevOps, Observability (Prometheus, Grafana), **Zero Trust** (tidak ada jaringan tepercaya, semua diverifikasi).

### 🐧 Minggu 2: Instalasi Linux Server, GRUB2 & Manajemen Paket
- **Varian Server vs Desktop**: Server headless/CLI, footprint kecil, fokus stabilitas/LTS, installer berbasis teks (**Subiquity** di Ubuntu, **Anaconda** di Rocky/RHEL).
- **4 Keluarga Distro & Package Manager**:
  - **Debian** (`apt`/`dpkg`): Ubuntu Server LTS (5 thn, ESM 10 thn), Debian Stable.
  - **Red Hat** (`dnf`/`rpm`): RHEL, Rocky Linux, AlmaLinux (pengganti CentOS).
  - **SUSE** (`zypper`/`rpm`) | **Arch** (`pacman`).
- **Pre-Install**: Unduh ISO resmi (pilih LTS) → cek integritas **SHA-256** (`sha256sum` Linux, `Get-FileHash -Algorithm SHA256` Windows) + tanda tangan GPG → buat media bootable (`dd` di Linux hati-hati `of=` salah hapus disk!).
- **Partisi Minimal LVM**: `/boot/efi` (512 MB FAT32 — wajib UEFI), `/boot` (1 GB ext4), `/` (10–20 GB ext4/xfs), `/home` (sisa), `swap` (1–2 GB).
- **Urutan Boot Linux**: `Firmware (BIOS/UEFI) → Boot Loader (GRUB2) → Kernel → init (systemd) → Login`.
  - Edit GRUB2 **hanya di `/etc/default/grub`**, lalu jalankan `sudo update-grub` (Ubuntu) atau `grub2-mkconfig -o /boot/grub2/grub.cfg` (RHEL).
- **4 Kategori Repository Ubuntu**: `main` (free, resmi Canonical), `universe` (free, komunitas), `restricted` (non-free, didukung Canonical), `multiverse` (non-free, lisensi terbatas). Untuk service inti (`ssh`, `nginx`), utamakan paket native (`apt`/`dnf`) daripada `snap`.

### 🔐 Minggu 3: User, Grup, Permission, ACL, sudo & PAM
- **Rentang UID**: `0` = root, `1–999` = system/service (`www-data`, `mysql`), `1000+` = regular user.
- **4 Berkas Identitas**: `/etc/passwd` (7 field: `user:x:UID:GID:GECOS:home:shell`, 644), `/etc/shadow` (hash password & kedaluwarsa, 640/000 hanya root), `/etc/group`, `/etc/gshadow`.
- **Perintah User/Grup**: `useradd -m -s /bin/bash` (low-level, untuk skrip) vs `adduser` (interaktif); `usermod -aG` (tambah grup sekunder — WAJIB `-a` agar grup lama tidak terhapus! Efektif setelah re-login atau `newgrp`); `usermod -L/-U` (lock/unlock); `userdel -r` (hapus + home); `chage -M 90 -m 7 -W 7 -E <tgl>` (kebijakan password).
- **Permission `rwx`**: Pada direktori, `r` saja tidak cukup untuk `ls` — butuh **`x`** juga (makanya direktori umumnya `755`, bukan `744`). Oktal: `r=4, w=2, x=1`.
- **Special Permission Bits**:
  - **`setuid` (`4###` / `u+s`)**: file dieksekusi sebagai **owner** (mis. `/usr/bin/passwd` `-rwsr-xr-x`). Audit keamanan: `find / -perm -4000 -type f`.
  - **`setgid` (`2###` / `g+s`)**: pada direktori (mis. `2770`), **file baru otomatis mewarisi grup direktori** (dipakai di shared folder & Samba!).
  - **`sticky bit` (`1###` / `o+t`)**: pada direktori (mis. `/tmp` `drwxrwxrwt`), **hanya pemilik file (atau root) yang bisa menghapus file** di dalamnya.
- **ACL**: Untuk izin granular banyak user/grup pada 1 berkas (`setfacl -m u:sari:rw`, `-x` hapus, `-d` default direktori, `getfacl`). Ditandai karakter **`+`** di akhir permission `ls -l`.
- **`sudo` & `sudoers`**: SELALU edit dengan **`visudo`** (validasi sintaks mencegah terkunci). Format: `who host=(runas) NOPASSWD: /path/absolut`. Grup admin: **`sudo`** (Debian/Ubuntu) vs **`wheel`** (RHEL/Rocky).
- **PAM (Pluggable Authentication Modules)**: Konfigurasi di `/etc/pam.d/`.
  - 4 Tipe: `auth` (verifikasi identitas), `account` (cek validitas/jam/expired), `password` (ubah kredensial), `session` (setup/teardown sesi).
  - 4 Control Flag: **`required`** (gagal lanjut evaluasi tapi akhirnya tolak), **`requisite`** (gagal langsung berhenti), **`sufficient`** (berhasil langsung terima), **`optional`**.

### ⚙️ Minggu 4: Proses, `systemd` & Penjadwalan (`cron`, `at`, Timer)
- **Konsep Proses**: Program = pasif di disk; Proses = aktif di memori (terdiri dari *Text, Data, Heap, Stack*). Disimpan di **PCB** (*Process Control Block*).
  - **Zombie (`Z`/defunct)**: proses anak sudah mati (`exit()`), tapi induk belum memanggil `wait()`.
  - **Orphan**: induk mati duluan, anak diadopsi oleh `systemd` (**PID 1**).
- **Status Proses Linux**: `R` (Running/Runnable), `S` (Interruptible Sleep), **`D` (Uninterruptible Sleep — tunggu I/O disk, tidak bisa di-signal!)**, `Z` (Zombie), `T` (Stopped/Traced).
- **Sinyal Penting**: **`SIGTERM (15)`** = default berhenti bersih (coba ini DULU!), **`SIGKILL (9)`** = paksa mati tidak bisa ditolak (darurat, risiko korup!), **`SIGINT (2)`** = Ctrl-C, **`SIGHUP (1)`** = reload config tanpa restart, `SIGSTOP (19)` / `SIGCONT (18)`.
- **Prioritas**: `nice`/`renice` rentang **`-20` (tertinggi)** sampai **`+19` (terendah)**; hanya **root** yang bisa menurunkan nilai (menaikkan prioritas).
- **`systemd` & Unit File**:
  - 7 tipe unit: `.service`, `.socket`, `.timer`, `.target`, `.mount`, `.device`, `.path`.
  - Override admin di `/etc/systemd/system/` (prioritas tertinggi, jangan edit `/lib/systemd/system/`). **Aturan emas**: setelah edit unit file, WAJIB jalankan **`sudo systemctl daemon-reload`**!
  - `After=` hanya mengatur **urutan**, bukan dependensi; dependensi memakai `Requires=` (wajib) / `Wants=` (opsional).
  - Type Service: `simple` (default foreground), `forking` (daemon klasik), **`oneshot`** (selesai lalu exit — dipakai bersama **Timer**!), `notify`, `idle`.
  - **Runlevel ↔ Target**: `0`=`poweroff.target`, `1/S`=`rescue.target`, `2,3,4`=`multi-user.target` (default server CLI), `5`=`graphical.target` (GUI), `6`=`reboot.target`.
- **Penjadwalan Tugas**:
  - **`cron`** (berulang): 5 field (`menit[0-59] jam[0-23] tgl[1-31] bulan[1-12] hari[0-7, 0/7=Minggu]`) + perintah (WAJIB **path absolut** karena `PATH` minim!). Contoh: `*/5 * * * *` (tiap 5 menit), `0 2 * * *` (tiap hari 02:00), `0 9 * * 1-5` (Senin–Jumat 09:00), `@reboot`.
  - **`at`** (sekali jalan): butuh daemon `atd`. Perintah: `at 23:00`, `atq` (lihat antrian), `atrm <no>` (hapus).
  - **`systemd Timer`** (modern): sepasang file nama sama (`.service` bertipe `oneshot` + `.timer` dengan `OnCalendar=` atau `OnBootSec=`/`OnUnitActiveSec=` + `Persistent=true` untuk catch-up job terlewat saat mati). Keunggulan: log otomatis ke `journald`, akurasi detik, dukung dependensi. Cek: `systemctl list-timers`.

### 💾 Minggu 5: Penyimpanan (Partisi, Filesystem, Mounting, LVM, RAID, Quota)
- **Hierarki Storage**: `Physical device (/dev/vdb) → Partisi/PV → VG → LV/RAID (/dev/md0) → Filesystem (ext4/xfs) → Mount point (/srv/data)`.
- **MBR vs GPT**:
  - **MBR (DOS)**: maks **4 primary** (atau 3+1 extended), maks **~2 TiB**, 1 salinan tabel, BIOS/Legacy.
  - **GPT (GUID)**: maks **128 partisi**, maks **8 ZiB**, **2 salinan + CRC**, UEFI (rekomendasi semua disk baru).
- **Filesystem**: `ext4` (default stabil, journaling, bisa grow & shrink), **`xfs`** (default RHEL, file besar & paralel, **TIDAK bisa di-shrink — hanya grow!**), `btrfs` (CoW, snapshot, compression), `zfs` (RAID-Z, enterprise). `fsck` **HARUS dijalankan saat filesystem di-unmount!**
- **Mounting & `/etc/fstab`**: 6 field (`<device/UUID> <mount> <type> <options> <dump> <pass>`). Pass: `0`=skip, `1`=root, `2`=lainnya. Gunakan **UUID** (`blkid`) agar aman dari pergeseran nama device, dan **WAJIB uji `sudo mount -a` sebelum reboot** (salah = emergency mode!). Jika `umount` busy, cek dengan `lsof +D` atau `fuser -vm`.
- **LVM (`PV → VG → LV`)**:
  - Buat: `pvcreate` → `vgcreate` → `lvcreate`.
  - **Grow Online**: perbesar LV dulu (`lvextend -L +1G` atau `-l +100%FREE`), lalu perbesar FS (`resize2fs` untuk ext4 / `xfs_growfs <mountpoint>` untuk xfs).
  - **Shrink (HANYA ext4)**: `umount` → `e2fsck -f` → perkecil FS dulu (`resize2fs ... 2G`) → baru `lvreduce`!
  - **LVM Snapshot (`lvcreate -s`)**: *copy-on-write* titik waktu — bisa dipakai untuk **backup physical database yang konsisten**!
- **RAID Software (`mdadm`)**:
  - **RAID 0** (min 2 disk, striping, **0 redundansi**, 1 mati = semua hilang).
  - **RAID 1** (min 2 disk, mirror, tahan 1 disk, kapasitas **50%**).
  - **RAID 5** (min 3 disk, striping+parity, tahan **1 disk**).
  - **RAID 6** (min 4 disk, double parity, tahan **2 disk**).
  - **RAID 10** (min 4 disk, mirror+stripe, cepat & andal, kapasitas **50%**).
  - **Miskonsepsi Klasik**: **RAID BUKAN backup!** (`rm -rf` langsung tersalin ke semua disk).
  - Perintah: `mdadm --create`, cek `/proc/mdstat`, simpan ke `/etc/mdadm/mdadm.conf` + `update-initramfs -u`, simulasi gagal `-f` → hapus `-r` → tambah pengganti `-a`.
- **Kuota Disk**: tambah `usrquota,grpquota` di `/etc/fstab` → `mount -o remount` → `quotacheck -cugm` → `quotaon -vug`. Atur: `edquota` (soft limit = peringatan, hard limit = batas mutlak, `edquota -t` = grace period), laporan: `repquota -ug`.
