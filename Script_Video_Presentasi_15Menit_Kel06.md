# Script & Command Video Presentasi Proyek Akhir (Target: 13–14 Menit, Maks. 15 Menit)

**Kelompok:** Kelompok 06 — S1 Informatika, UPN Veteran Yogyakarta  
**Tema:** Infrastruktur Web Server Perpustakaan Digital (**PustakaKu** — `lib.kel06.lab`)  
**Server:** `srv1` (`192.168.56.6` Host-Only | `100.112.21.25` Tailscale)

---

## Persiapan Sebelum Klik "Record" (WAJIB)
1. **Buka 4 Tab Browser:**
   - Tab 1: Slide `Slide_Presentasi_Kel06.pptx` (Fullscreen / Slide 1)
   - Tab 2: `https://lib.kel06.lab` (kondisi sudah *logout* di halaman Masuk)
   - Tab 3: `http://192.168.56.6:3000` (Grafana sudah login & terbuka Dashboard `1860`)
   - Tab 4: `http://192.168.56.6:9090/alerts` (Prometheus Alerts)
2. **Buka 2 Jendela Terminal (font diperbesar agar jelas di video):**
   - **Terminal 1 (VM SSH):** sudah login `kel06@srv1`
   - **Terminal 2 (PowerShell Windows):** untuk uji DNS, SSH gagal (Fail2Ban), & akses Samba
3. **Pastikan 1 file PDF contoh** (misal `modul_linux.pdf`) siap di folder Windows untuk disalin ke `\\192.168.56.6\ebooks`.
4. **Pastikan tidak ada password/key yang terlihat** saat membuka file repositori/dokumentasi.

---

## SEGMEN 1 — Pembukaan, Skenario & Arsitektur (00:00 – 02:30 | 2,5 Menit)
**Tampilan:** Slide 1 → Slide 2 → Slide 3 → Slide 4

### Naskah Bicara
> *[Slide 1]* "Selamat pagi/siang/sore Bapak/Ibu dosen. Kami dari **Kelompok 06** yang beranggotakan **[Sebutkan nama seluruh anggota]**. Hari ini kami akan mempresentasikan dan mendemonstrasikan langsung Proyek Akhir Administrasi Server dengan tema **Infrastruktur Web Server Perpustakaan Digital — PustakaKu** pada domain **`kel06.lab`**."
>
> *[Slide 2]* "Skenario nyata yang kami layani adalah sistem perpustakaan digital kampus. Sistem ini memiliki dua peran utama: **Admin** yang login dengan password terenkripsi *bcrypt* untuk menambah buku, memperbarui stok secara *real-time*, dan mendaftarkan member baru; serta **Member** yang dapat masuk cepat tanpa password menggunakan nama terdaftar atau nomor member (`MBR-xxxx`) untuk melihat buku yang bisa dipinjam dan sisa stoknya. Selain itu, pustakawan dapat mengunggah koleksi *e-book* PDF melalui layanan *file sharing* Samba yang langsung terintegrasi ke portal web."
>
> *[Slide 3–4]* "Secara arsitektur, kami menggunakan VM **Ubuntu Server 24.04 LTS** (`srv1`) dengan skema dual-NIC: interface Host-Only **`192.168.56.6`** sesuai ketentuan LK agar tetap berjalan *offline* saat demo, serta **Tailscale (`100.112.21.25`)** dengan *Subnet Router* `192.168.56.0/24` agar seluruh anggota kelompok dapat berkolaborasi dari rumah. Kami menerapkan opsi `--accept-dns=false --ssh=false` pada Tailscale supaya tidak bentrok dengan BIND9 dan seluruh koneksi SSH tetap diawasi OpenSSH serta Fail2Ban. Di atas server ini berjalan 4 layanan inti terintegrasi: **BIND9**, **Nginx HTTPS**, **MariaDB** dengan user *least privilege*, dan **Samba**, yang dilengkapi **Hardening**, **Monitoring Prometheus–Grafana**, **Backup 3-2-1 & DR**, serta **Automasi Ansible**."

---

## SEGMEN 2 — Demo Live 4 Layanan Inti & Integrasi (02:30 – 06:00 | 3,5 Menit)
**Tampilan:** Terminal 2 (PowerShell) → Browser Tab 2 (`https://lib.kel06.lab`) → File Explorer → Terminal 1 (VM)

### Command & Aksi
**1. Uji DNS BIND9 (PowerShell Windows & VM):**
```powershell
# Di PowerShell Windows:
Resolve-DnsName lib.kel06.lab
```
```bash
# Di Terminal VM:
dig @192.168.56.6 lib.kel06.lab +short
dig @192.168.56.6 -x 192.168.56.6 +short
```

**2. Uji Redirect HTTP → HTTPS & Web PustakaKu (Browser Tab 2):**
- Ketik `http://lib.kel06.lab` → otomatis redirect 301 ke `https://lib.kel06.lab`.
- Klik tab **Admin** → login dengan **`ADM-01`** + password admin.
- Klik **Tambah Buku** → tambahkan 1 buku (misal `Filosofi Teras`, stok `3`).
- Klik tombol **`+` / `-`** pada salah satu buku (tunjukkan stok langsung berubah di MariaDB & tercatat di *Aktivitas Terbaru*).
- Klik **Tambah Member** → daftarkan member baru (misal `Sinta Wijaya`, kode `MBR-1027`).
- Klik **Ganti Peran** → di tab **Member**, masukkan `MBR-1027` (tanpa password) → klik **Masuk sebagai Member**.
- Tunjukkan member hanya melihat buku berstok `> 0` beserta sisa stoknya (*read-only*).

**3. Uji Integrasi Samba → Web (File Explorer Windows):**
- Buka `\\192.168.56.6\ebooks`, login `staf_perpus`, salin `modul_linux.pdf` ke dalam folder.
- *Refresh* halaman `https://lib.kel06.lab` → tunjukkan `modul_linux.pdf` langsung muncul di bagian **Koleksi Digital / E-Book**.

**4. Bukti Database *Least Privilege* (Terminal VM):**
```bash
# Cek status 4 layanan inti aktif:
systemctl is-active named mariadb nginx smbd

# Buktikan user aplikasi (perpus_app) DITOLAK saat mencoba DROP TABLE:
mysql -u perpus_app -p'PasswordPerpus06!' perpustakaan_db -e "DROP TABLE buku;"
```
*(Catatan saat rekam: boleh jalankan tanpa mengetik password terlihat di layar dengan `-p` lalu ketik manual, atau tunjukkan hanya output `ERROR 1142 (42000): DROP command denied`.)*

### Naskah Bicara
> "Sekarang kita masuk ke demo langsung keempat layanan inti. Pertama, resolusi DNS melalui BIND9: `lib.kel06.lab` meresolve ke `192.168.56.6`, termasuk *reverse lookup* PTR-nya. Kedua, saat kita mengakses `http://lib.kel06.lab`, Nginx otomatis mengalihkan ke **HTTPS**. Di sini saya masuk sebagai **Admin** dengan password yang diverifikasi *bcrypt* di MariaDB. Admin bisa menambah judul buku baru, mengubah stok secara *real-time*, dan mendaftarkan member baru `MBR-1027`. Ketika saya ganti peran menjadi **Member**, member baru tersebut bisa langsung masuk tanpa password dan hanya melihat buku yang tersedia beserta stoknya. Ketiga, layanan pilihan kami yaitu **Samba**: ketika pustakawan mengunggah file PDF ke `\\192.168.56.6\ebooks` dengan akun `staf_perpus`, file tersebut otomatis terbaca oleh `www-data` dan tampil di portal web. Keempat, untuk keamanan database, aplikasi memakai user `perpus_app` ber-privilege minimal — terbukti saat dicoba perintah `DROP TABLE`, MariaDB langsung menolak dengan `ERROR 1142: DROP command denied`."

---

## SEGMEN 3 — Demo Keamanan & Hardening + Trigger Stress Awal (06:00 – 08:30 | 2,5 Menit)
**Tampilan:** Terminal 1 (VM) & Terminal 2 (PowerShell)

> **TRIK WAKTU VIDEO:** Tepat di awal segmen ini, nyalakan `stress` di background agar 2 menit kemudian (saat masuk Segmen 4 Monitoring) alert `HighCPUUsage` sudah merah **Firing** tanpa perlu menunggu!

### Command & Aksi
**1. Mulai simulasi beban CPU di background (Terminal VM):**
```bash
nohup stress --cpu "$(nproc)" --timeout 210s >/dev/null 2>&1 &
```

**2. Tunjukkan Firewall UFW Default Deny & Konfigurasi SSH Key-Only (Terminal VM):**
```bash
sudo ufw status verbose
cat /etc/ssh/sshd_config.d/99-hardening.conf
```

**3. Uji Penolakan Password & Blokir Fail2Ban (PowerShell Windows → Terminal VM):**
```powershell
# Di PowerShell Windows (jalankan 3-4 kali cepat):
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password penyerang@192.168.56.6
```
```bash
# Di Terminal VM — tunjukkan IP terblokir Fail2Ban:
sudo fail2ban-client status sshd

# Buka blokir lagi setelah terlihat di video:
sudo fail2ban-client set sshd unbanip 192.168.56.1
```

### Naskah Bicara
> "Selanjutnya adalah aspek **Keamanan dan Hardening**. Sambil menyiapkan simulasi beban untuk segmen monitoring nanti, mari kita lihat firewall UFW. Kebijakan bawaannya adalah **`default deny incoming`**, sehingga hanya port yang benar-benar diperlukan yang dibuka, dengan pembatasan subnet khusus untuk Samba, Monitoring, dan Docker. Pada konfigurasi OpenSSH, kami menonaktifkan `PermitRootLogin` dan `PasswordAuthentication`, sehingga login hanya diterima menggunakan **SSH Key**. Sekarang saya simulasikan percobaan *brute-force* tanpa kunci dari host Windows sebanyak tiga kali — langsung ditolak dengan `Permission denied (publickey)`. Saat kita cek `fail2ban-client status sshd`, terlihat IP penyerang `192.168.56.1` otomatis masuk ke **`Banned IP list`**. Pengujian ini sepenuhnya dilakukan pada server milik kelompok kami sendiri."

---

## SEGMEN 4 — Demo Monitoring & Alerting (08:30 – 10:30 | 2 Menit)
**Tampilan:** Terminal 1 (VM) → Browser Tab 3 (Grafana) → Browser Tab 4 (Prometheus Alerts)

### Command & Aksi
**1. Verifikasi Stack Docker & Target Prometheus (Terminal VM):**
```bash
sudo docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
cat /opt/monitoring/alert.rules.yml
```
**2. Pindah ke Browser Tab 3 (Grafana `http://192.168.56.6:3000`):**
- Tunjukkan Dashboard **Node Exporter Full (ID 1860)** — sorot grafik **CPU Busy** yang melonjak mendekati 100%, serta metrik RAM dan Disk.

**3. Pindah ke Browser Tab 4 (Prometheus `http://192.168.56.6:9090/alerts`):**
- *Refresh* halaman → tunjukkan 3 rule (`HighDiskUsage > 80%`, `HighCPUUsage > 90% for 2m`, `ServerDown`), dengan **`HighCPUUsage` berstatus merah (`Firing`)** akibat simulasi `stress` tadi!

### Naskah Bicara
> "Masuk ke bagian **Monitoring dan Alerting**. Kami menjalankan **Prometheus** dan **Grafana** menggunakan Docker Compose yang mengambil metrik dari **Node Exporter** di host `192.168.56.6:9100`. Di file `alert.rules.yml`, kami menetapkan aturan peringatan dasar yaitu penggunaan Disk di atas 80%, beban CPU di atas 90% berkelanjutan selama 2 menit, dan deteksi server *down*. Di dashboard Grafana terlihat grafik CPU melonjak mendekati 100% akibat simulasi lonjakan trafik masa UAS tadi, dan di halaman Prometheus Alerts status **`HighCPUUsage`** sudah otomatis berubah menjadi merah atau **`Firing`**."

---

## SEGMEN 5 — Demo Backup 3-2-1, Disaster Recovery & Automasi (10:30 – 13:00 | 2,5 Menit)
**Tampilan:** Terminal 1 (VM) → Browser Tab 2 (`https://lib.kel06.lab`)

### Command & Aksi
**1. Tunjukkan Skrip Backup (`set -euo pipefail`), Cron Harian & Jalankan Backup:**
```bash
head -n 25 /usr/local/bin/backup_perpus.sh
cat /etc/cron.d/backup-perpus
sudo /usr/local/bin/backup_perpus.sh
sudo ls -lh /var/backups/perpustakaan/
```

**2. Simulasi Bencana (`DROP TABLE buku`) & Uji Restore Live (DR):**
```bash
# Hapus tabel buku (simulasi insiden):
sudo mysql perpustakaan_db -e "DROP TABLE buku;"
```
- *Refresh* singkat Tab `https://lib.kel06.lab` → tunjukkan web gagal menampilkan katalog buku.
```bash
# Jalankan pemulihan sesuai Runbook & ukur waktu RTO:
LATEST_DB=$(sudo bash -c 'ls -t /var/backups/perpustakaan/db_perpustakaan_*.sql.gz | head -n 1')
echo "Memulihkan dari: $LATEST_DB"
time sudo bash -c "zcat '$LATEST_DB' | mysql perpustakaan_db"
```
- *Refresh* kembali Tab `https://lib.kel06.lab` → seluruh data buku kembali normal!

**3. Demo Automasi Idempoten (Playbook Ansible):**
```bash
cd ~/ansible-kel06
ansible-playbook -i inventory.ini setup_perpus.yml --ask-become-pass
```
*(Tunjukkan output `PLAY RECAP: ok=5 changed=0 unreachable=0 failed=0`.)*

### Naskah Bicara
> "Berikutnya adalah **Backup, Disaster Recovery, dan Automasi**. Skrip backup kami menggunakan `set -euo pipefail` tanpa *hardcode* password dan dijadwalkan otomatis setiap hari pukul 02.00 melalui cron. Kami menerapkan **aturan 3-2-1**: data *live* di server, arsip lokal terkompresi di `/var/backups/perpustakaan` dengan rotasi 7 hari, serta salinan *offsite* yang dikirim ke perangkat anggota lain melalui jaringan terenkripsi Tailscale. Kami menetapkan target **RPO 24 jam** dan **RTO 30 menit**.
>
> Sekarang kita lakukan uji **Disaster Recovery** secara langsung: saya simulasikan insiden tabel `buku` terhapus, dan saat web di-*refresh* katalog gagal dimuat. Mengikuti langkah di Runbook, kita pulihkan dari arsip terbaru menggunakan `zcat` ke MariaDB — proses selesai dalam waktu **kurang dari 1 detik**, jauh di bawah batas RTO 30 menit, dan seluruh katalog di web langsung kembali normal.
>
> Untuk **Automasi**, kami membuat playbook **Ansible** `setup_perpus.yml` yang memastikan seluruh paket inti, izin direktori, aturan UFW, dan 6 service utama selalu aktif. Terlihat pada *Play Recap* hasilnya **`ok=5, changed=0, failed=0`**, membuktikan playbook kami **idempoten**."

---

## SEGMEN 6 — Dokumentasi Teknis, Pembagian Kerja & Penutup (13:00 – 14:15 | 1,25 Menit)
**Tampilan:** PDF `Runbook_Perpustakaan_Kel06.pdf` (scroll singkat) → Slide 10

### Naskah Bicara
> *[Tunjukkan sekilas Runbook PDF]* "Seluruh konfigurasi ini telah kami dokumentasikan secara lengkap dalam **Runbook Teknis** yang mencakup diagram arsitektur, inventaris host dan port, SOP operasi harian, tabel *troubleshooting*, prosedur pemulihan bencana, serta *Change Log* — dan seluruh dokumen maupun repositori dipastikan bersih dari password maupun *private key*."
>
> *[Slide 10]* "Pembagian kerja di Kelompok 06 berjalan merata: **[Nama 1]** menangani VM, jaringan, Tailscale, dan BIND9; **[Nama 2]** menangani Nginx HTTPS, MariaDB, aplikasi PustakaKu, dan Samba; **[Nama 3]** menangani Hardening UFW, SSH, Fail2Ban, dan Ansible; serta **[Nama 4]** menangani Monitoring Prometheus–Grafana, Backup/DR, dan penyusunan dokumentasi. Demikian presentasi dan demo langsung dari Kelompok 06. Terima kasih atas perhatiannya, dan kami siap menjawab pertanyaan pada sesi tanya jawab."

---

## Checklist Cepat Sebelum Upload Video
- [ ] Total durasi video **≤ 15:00** (target ideal **13:30 – 14:30**).
- [ ] Seluruh layanan didemonstrasikan **live** (DNS, Web HTTPS Admin+Member, DB least-privilege, Samba, UFW, SSH key-only, Fail2Ban banned, Grafana+Alert Firing, Backup+Restore live, Ansible `changed=0`).
- [ ] Tidak ada password plaintext atau private key yang terlihat di repositori/dokumentasi.
- [ ] Suara jelas dan tiap anggota berkontribusi (jika rekam bergantian per segmen, tinggal bagi Segmen 1–6 antar anggota!).
