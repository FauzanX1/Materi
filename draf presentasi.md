# Draf Presentasi — Eventra (Final Project GPS)

- **Judul Proyek:** Eventra — Location-Based Service & Geospatial Intelligence untuk Penemuan Event Publik Jakarta & Yogyakarta
- **Mata Kuliah:** Global Positioning System (GPS)
- **Tautan Slide Canva:** [Edit Canva](https://www.canva.com/d/sMir5oq4m5xu5uq) · [View Canva](https://www.canva.com/d/ENfD3RbW12a8klP)
- **Estimasi Total Durasi:** 6–8 menit (8 slide + live demo)

---

## 1. Naskah Presentasi Per Slide

### Slide 1 — Cover (±20 detik)
**Fokus di layar:** Tampilkan judul *Eventra*, subjudul LBS & GEOINT, serta daftar nama dan NIM anggota kelompok.

> "Selamat pagi/siang Bapak/Ibu dosen dan teman-teman sekalian. Kami dari kelompok **Eventra** akan mempresentasikan tugas akhir mata kuliah **Global Positioning System**, yaitu **Eventra: Location-Based Service & Geospatial Intelligence untuk Penemuan Event Publik di Jakarta Pusat dan Yogyakarta**. Sistem ini menggabungkan pencarian event berbasis lokasi, analisis kepadatan spasial menggunakan proyeksi UTM, serta validasi kehadiran berbasis *geofence* GPS 100 meter."

*(Lanjutkan dengan memperkenalkan nama dan NIM masing-masing anggota kelompok sesuai Slide 1.)*

---

### Slide 2 — Pendahuluan (±45 detik)
**Fokus di layar:** Tunjuk kartu statistik (`28` event & `6` kategori), lalu alur **Masalah → Solusi → Tujuan**.

> "Latar belakang proyek ini berangkat dari satu **masalah** sederhana: saat ini informasi event publik umumnya hanya disajikan sebagai daftar teks biasa tanpa konteks spasial. Akibatnya, pengguna sulit mengetahui event mana yang benar-benar paling dekat dari posisinya, mana yang sedang berlangsung saat itu juga, dan area mana yang paling ramai oleh aktivitas acara.
>
> Sebagai **solusi**, Eventra mengolah koordinat WGS84 dari setiap lokasi event menjadi data spasial aktif—mulai dari perhitungan jarak Haversine, penyaringan radius, pemetaan kepadatan berbasis grid metrik UTM, hingga verifikasi kehadiran atau *check-in* GPS dalam radius 100 meter.
>
> **Tujuan** kami adalah membangun sistem LBS dan GEOINT lintas platform—berbasis web dan Android melalui Capacitor—dengan dataset awal **28 event publik berkoordinat** di Jakarta Pusat dan Yogyakarta yang terbagi ke dalam **6 kategori** (*Community, Music, Tech, Food, Markets, Culture*)."

---

### Slide 3 — Metodologi: Data Spasial & Tech Stack (±1 menit)
**Fokus di layar:** Tunjuk 3 tahap metodologi di bagian atas (**Akuisisi → Penyimpanan → Penggunaan**), lalu sebut ringkas 6 komponen *tech stack* di bawah.

> "Secara metodologi, alur data spasial di Eventra terbagi menjadi tiga tahap utama:
> 1. **Akuisisi:** Data koordinat bersumber dari 28 event *seed* di Jakarta Pusat dan Yogyakarta, input koordinat venue oleh organizer, serta pembacaan posisi GPS perangkat pengguna secara langsung melalui Geolocation API browser maupun plugin native Capacitor 8.
> 2. **Penyimpanan:** Seluruh koordinat disimpan di database MySQL (`mysql2`) dengan presisi `DECIMAL(9,7)` untuk *latitude* dan `DECIMAL(10,7)` untuk *longitude*, dilengkapi indeks koordinat dan jadwal, serta tabel `rsvps` dan `check_ins` yang merekam telemetri GPS saat pengguna melakukan *check-in*.
> 3. **Penggunaan:** Backend Express 5 + TypeScript (dengan validasi Zod dan dokumentasi Swagger) melakukan komputasi jarak Haversine dan grid UTM lalu mengirimkannya dalam format standar **GeoJSON (RFC 7946)** untuk dirender secara interaktif di frontend React 19 + Vite menggunakan MapLibre GL JS 5."

---

### Slide 4 — Teknik Analisis Geospasial (±1 menit 15 detik)
**Fokus di layar:** Jelaskan 6 kartu teknik secara berurutan dari kiri atas ke kanan bawah.

> "Pada sistem ini, kami menerapkan enam teknik analisis geospasial utama:
> 1. **Jarak Haversine:** Menghitung jarak *great-circle* pada bola bumi (`R = 6.371,01 km`) antara posisi pengguna dan koordinat venue sebagai dasar filter jarak dan pengurutan event terdekat.
> 2. **Bounding Box & Filter Radius:** Query database dipersempit terlebih dahulu menggunakan *bounding box* koordinat WGS84, lalu disaring secara presisi dalam radius 1, 3, 5, atau 10 km dari posisi pengguna.
> 3. **Proyeksi UTM Zone 48S & 49S:** Untuk analisis kepadatan area dalam satuan meter yang seragam, koordinat geografis WGS84 ditransformasikan dengan proyeksi *Transverse Mercator* ke **EPSG:32748** untuk Jakarta Pusat dan **EPSG:32749** untuk Yogyakarta.
> 4. **Grid Density Metrik:** Event unik diagregasikan ke dalam sel grid berukuran 250 m, 500 m, atau 1.000 m dan diklasifikasikan menjadi 4 tingkat kepadatan dari *Low* hingga *Hotspot*.
> 5. **Geofence Check-In 100 m:** Untuk mencegah *check-in* fiktif maupun saat sinyal GPS buruk, server menerapkan validasi konservatif: `jarak + akurasi GPS ≤ 100 m`, akurasi perangkat `≤ 50 m`, dan usia bacaan posisi `≤ 60 detik`.
> 6. **Visualisasi Akurasi & Clustering:** Ketidakpastian posisi GPS perangkat ditampilkan sebagai poligon 64 titik di peta, sementara pada level *zoom* jauh marker event otomatis dikelompokkan (*clustering*) agar tampilan tetap rapi."

---

### Slide 5 — Hasil Analisis Spasial (±1 menit)
**Fokus di layar:** Tunjuk heatmap grid 4×4 di sebelah kiri, lalu 4 kartu KPI dan banner ringkasan area di sebelah kanan.

> "Berikut adalah hasil analisis spasial dari dataset Eventra saat ini:
> - Di sisi kiri terlihat visualisasi nyata **grid UTM Zone 49S berukuran 1×1 km** untuk area tengah Yogyakarta (`cellX 429–432`, `cellY 9136–9139`, arah utara di atas). Sel berwarna merah menunjukkan **hotspot** dengan kepadatan puncak **2 event** di area Malioboro, sel biru adalah zona aktif berisi 1 event, sedangkan sel hijau menandakan zona peluang yang belum memiliki event.
> - Dari total **28 event** (14 di Jakarta Pusat dan 14 di Yogyakarta), analisis dengan resolusi **500 m** menghasilkan **12 sel aktif di Jakarta Pusat (EPSG:32748)** dan **13 sel aktif di Yogyakarta (EPSG:32749)**, dengan kepadatan puncak **2 event per sel**.
> - Berdasarkan ringkasan area, konsentrasi event terpadat di Jakarta Pusat berada di **Cikini (4)** dan **Menteng (3)**, sedangkan di Yogyakarta berada di **Malioboro (4)** dan **Condongcatur (3)**."

---

### Slide 6 — Demo Aplikasi (±1,5–2 menit)
**Fokus di layar:** Bacakan pengantar berikut, lalu berpindah ke tampilan aplikasi Eventra yang sudah dibuka di browser.

> "Sekarang kami akan mendemokan aplikasi Eventra secara langsung melalui empat tahapan: eksplorasi peta, filter LBS, overlay kepadatan GEOINT, serta alur RSVP hingga pengujian *check-in* geofence 100 m."

#### Panduan Langkah Demo (Checklist saat Tampil)
1. **Explore Map (`/explore`):**
   - Tunjukkan peta interaktif MapLibre, coba perpindahan area cepat (**Jakarta Pusat** ↔ **Yogyakarta**), lalu aktifkan tombol **lokasi GPS saat ini** hingga lingkaran akurasi biru muncul di peta.
2. **Filter LBS:**
   - Buka panel kontrol/filter, pilih salah satu kategori, aktifkan **Happening Now** atau filter radius (`1–10 km`) untuk melihat event tersaring berdasarkan jarak.
3. **GEOINT Density:**
   - Aktifkan layer **GEOINT Density** dan ubah ukuran sel (`250 m` / `500 m` / `1.000 m`) untuk menampilkan grid GeoJSON berwarna serta ringkasan area terpadat.
4. **RSVP & Check-In Geofence 100 m:**
   - Login memakai akun demo user: `bintang@eventra.id` dengan password `Eventra123!` (akun demo lain: organizer `jogja.org@eventra.id`, admin `admin@eventra.id`).
   - Pilih salah satu event → klik **RSVP (Going)** → buka halaman/tab aktivitas untuk uji **Check-In**.
   - **Tips jika demo di dalam ruangan/kampus:** Bila posisi perangkat berada lebih dari 100 m dari lokasi event atau akurasi GPS > 50 m, server akan menolak *check-in* disertai laporan jarak efektif dan akurasi. Justru **tunjukkan respons tersebut** sebagai bukti bahwa aturan *geofence* server (`jarak + akurasi ≤ 100 m`) benar-benar aktif dan tidak bisa dilewati.

---

### Slide 7 — Kesimpulan & Pengembangan (±45 detik)
**Fokus di layar:** Tunjuk poin **Temuan** di kiri dan rencana **Pengembangan** di kanan.

> "Sebagai kesimpulan, penggunaan koordinat **WGS84** sangat efektif untuk kebutuhan LBS jarak dekat seperti perhitungan Haversine dan validasi *geofence* 100 m, sementara proyeksi **UTM Zone 48S dan 49S** diperlukan pada analisis GEOINT agar ukuran sel grid tetap seragam dalam satuan meter. Penggunaan tile vektor lokal untuk area Jakarta Pusat juga memastikan eksplorasi peta tetap stabil saat koneksi terbatas.
>
> Untuk pengembangan selanjutnya, Eventra dapat diperluas dengan fitur rute navigasi (misalnya melalui OSRM/Directions) beserta visualisasi batas lingkaran *geofence* 100 m di peta, mode simulasi GPS dan *check-in* hybrid **GPS + QR Code dinamis**, serta fitur ekspor GeoJSON/CSV dari grid GEOINT dan *time slider*."

---

### Slide 8 — Terima Kasih (±15 detik)
**Fokus di layar:** Tutup presentasi dengan tenang dan buka sesi tanya jawab.

> "Demikian presentasi tugas akhir **Eventra** dari kelompok kami. Terima kasih atas perhatian Bapak/Ibu dosen dan teman-teman sekalian. Kami persilakan apabila ada pertanyaan atau masukan."

---

## 2. Antisipasi Pertanyaan Penguji (Q&A)

1. **Mengapa syarat check-in memakai `jarak + akurasi <= 100 m`, bukan `jarak <= 100 m` saja?**
   > Karena sinyal GPS perangkat mobile memiliki margin kesalahan (*error margin*). Jika jarak terukur 85 m tetapi akurasi GPS ±40 m, posisi nyata pengguna bisa saja berada hingga 125 m di luar area. Menjumlahkan `jarak + akurasi <= 100 m` bersifat konservatif agar hanya pengguna yang benar-benar berada di dalam radius venue yang lolos, ditambah batas akurasi maksimal `50 m` dan usia bacaan posisi maksimal `60 detik` supaya data lokasi *cache* tidak dipakai ulang.

2. **Kenapa analisis kepadatan GEOINT memakai proyeksi UTM 48S & 49S, padahal Haversine memakai WGS84?**
   > Haversine bekerja langsung pada koordinat lintang-bujur WGS84 untuk menghitung jarak lengkung dua titik. Namun jika ingin membuat grid kepadatan area, satuan derajat tidak memiliki ukuran panjang yang seragam antara garis lintang dan bujur. Proyeksi UTM Zone 48S (`EPSG:32748`) dan Zone 49S (`EPSG:32749`) mengubah koordinat bumi ke bidang datar dalam satuan **meter**, sehingga tiap sel grid `250×250 m`, `500×500 m`, maupun `1.000×1.000 m` memiliki luas yang konsisten.

3. **Bagaimana mencegah satu event terhitung ganda di grid GEOINT dan mencegah RSVP melebihi kapasitas?**
   > Pada layanan GEOINT, seluruh event terpublikasi dideduplikasi terlebih dahulu berdasarkan ID event unik sebelum diagregasikan ke dalam sel UTM. Sementara untuk RSVP berkapasitas terbatas, penyimpanan dilakukan di dalam transaksi MySQL menggunakan penguncian baris (*row locking*) serta constraint unik per pengguna dan event.

4. **Mengapa proyek ini membagi dataset dan peta pada dua wilayah: Jakarta Pusat dan Yogyakarta?**
   > Wilayah **Jakarta Pusat** digunakan untuk menguji keandalan peta dengan tile vektor lokal (*offline bundled tiles*) saat koneksi terbatas, sedangkan **Yogyakarta** disiapkan untuk pengujian lapangan fitur *check-in* GPS 100 m secara nyata (termasuk fixture pengujian di sekitar kampus UPN "Veteran" Yogyakarta).

5. **Bagaimana jika pengguna menolak izin lokasi atau sinyal GPS tidak stabil?**
   > Pengguna tetap dapat menjelajahi peta, mencari event, dan memfilter berdasarkan area manual (**Jakarta Pusat** atau **Yogyakarta**). Khusus untuk fitur *check-in*, aplikasi menjalankan *foreground GNSS warm-up* dan tetap menolak *check-in* apabila izin ditolak, posisi lebih tua dari 60 detik, atau akurasi melebihi 50 meter.

---

## 3. Checklist Persiapan Sebelum Presentasi Besok

- [ ] Ganti teks placeholder `[Nama Anggota 1–3 (NIM)]` pada **Slide 1** di Canva.
- [ ] Hapus halaman template sisa (**Page 9–36**) di Canva agar slide langsung berhenti di Slide 8 (*Terima Kasih*).
- [ ] Nyalakan MySQL, jalankan backend (`backend/`) dan frontend sebelum maju, lalu siapkan tab `/explore` dan akun demo (`bintang@eventra.id` / `Eventra123!`).

---

## Additional: Penjelasan Istilah Teknis (Glosarium)

Bagian ini merangkum arti dari istilah-istilah teknis yang muncul pada slide dan naskah presentasi di atas agar mudah dipahami dan dijelaskan ulang apabila ditanya saat sesi tanya jawab.

### A. Konsep GPS, LBS & GEOINT

- **GPS (*Global Positioning System*):** Sistem navigasi berbasis satelit yang mengirimkan sinyal waktu dan posisi sehingga penerima di perangkat (HP/laptop) dapat menghitung koordinat lintang, bujur, serta estimasi akurasi posisinya di permukaan bumi.
- **GNSS (*Global Navigation Satellite System*):** Istilah umum yang mencakup seluruh sistem satelit navigasi global (tidak hanya GPS Amerika, tetapi juga GLONASS, Galileo, BeiDou, dll.) yang biasanya digabungkan oleh chip penerima modern di smartphone.
- **GNSS Warm-up (*Foreground GNSS Warm-up*):** Proses singkat menunggu penerima lokasi di perangkat mendapatkan bacaan koordinat yang cukup segar (*fresh*) dan akurat saat aplikasi aktif di layar depan (*foreground*) sebelum dikirim ke server untuk *check-in*.
- **LBS (*Location-Based Service*):** Layanan perangkat lunak yang memanfaatkan posisi geografis pengguna untuk memberikan informasi atau aksi yang relevan secara lokasi—di Eventra berupa pencarian event terdekat, filter radius, dan verifikasi *check-in* di tempat.
- **GEOINT (*Geospatial Intelligence*):** Analisis dan visualisasi data geografis yang dipadukan dengan informasi waktu dan aktivitas untuk membaca pola kewilayahan—di Eventra berupa pemetaan grid kepadatan event (*hotspot* vs zona sepi) menurut lokasi, kategori, dan waktu.
- **Geofence / Geofencing:** Batas virtual berbentuk area geografis tertentu (di Eventra berupa lingkaran radius **100 meter** di sekitar koordinat venue) yang dipakai untuk memvalidasi apakah pengguna sudah berada di lokasi acara atau belum.
- **Telemetri GPS:** Data teknis tambahan yang menyertai titik koordinat saat dikirim ke server, seperti tingkat akurasi meter (`accuracyMeters`), waktu pengambilan posisi, usia bacaan posisi (`positionAgeSeconds`), serta jarak terhitung ke venue.
- **Akurasi GPS (`accuracyMeters`):** Estimasi jari-jari ketidakpastian posisi (dalam meter) yang dilaporkan oleh perangkat. Semakin kecil angkanya (misalnya `8 m`), semakin percaya diri sistem bahwa posisi pengguna dekat dengan titik sebenarnya; Eventra membatasi maksimal `50 m` untuk *check-in*.
- **Usia Bacaan Posisi (`positionAgeSeconds`):** Selisih waktu antara saat koordinat direkam oleh GPS perangkat hingga saat dikirim ke server. Eventra membatasi maksimal `60 detik` agar lokasi lama (*cached*) tidak disalahgunakan.

### B. Sistem Koordinat, Proyeksi & Matematika Spasial

- **WGS84 (*World Geodetic System 1984*):** Sistem referensi geodetik standar global yang dipakai oleh GPS dan peta web modern, dengan koordinat berupa derajat *latitude* (lintang) dan *longitude* (bujur) di atas model ellipsoid bumi (`a = 6.378.137 m`, flattening `1 / 298,257223563`).
- **Latitude & Longitude:** Koordinat sudut pada permukaan bumi; *latitude* menyatakan posisi utara–selatan dari khatulistiwa (`-90°` s.d. `+90°`), sedangkan *longitude* menyatakan posisi barat–timur dari meridian utama (`-180°` s.d. `+180°`). Pada format GeoJSON dan MapLibre, urutannya ditulis `[longitude, latitude]`.
- **`DECIMAL(9,7)` & `DECIMAL(10,7)`:** Tipe kolom angka desimal eksak pada MySQL untuk menyimpan koordinat hingga 7 angka di belakang koma (presisi sekitar skala sentimeter) tanpa galat pembulatan *floating-point*. *Latitude* memakai 9 digit total (`±90.xxxxxxx`), sedangkan *longitude* memakai 10 digit total (`±180.xxxxxxx`).
- **Haversine (Rumus Haversine) & *Great-Circle Distance*:** Rumus trigonometri bola untuk menghitung jarak terpendek di permukaan lengkung bumi (*great-circle distance*) antara dua titik `(lat, lng)` menggunakan jari-jari bumi rata-rata (`R = 6.371.008,8 m` atau `6.371,01 km`).
- **Bounding Box:** Kotak batas geografis berbentuk persegi panjang (`minLat`, `maxLat`, `minLng`, `maxLng`) di sekitar posisi pengguna. Dipakai sebagai tahap penyaringan awal (*pre-filter*) di SQL karena jauh lebih cepat dibandingkan menghitung Haversine ke seluruh baris data terlebih dahulu.
- **Proyeksi UTM (*Universal Transverse Mercator*):** Sistem proyeksi peta yang memetakan permukaan lengkung bumi menjadi bidang datar dalam satuan **meter** (*easting* X dan *northing* Y), membagi bumi menjadi 60 zona selebar masing-masing 6° bujur dengan faktor skala meridian tengah `k0 = 0,9996`.
- **Transverse Mercator:** Jenis proyeksi silinder melintang yang menjadi dasar matematis sistem UTM, yaitu memproyeksikan ellipsoid WGS84 ke silinder yang menyinggung meridian tengah suatu zona untuk meminimalkan distorsi bentuk dan jarak lokal.
- **UTM Zone 48S (`EPSG:32748`) & UTM Zone 49S (`EPSG:32749`):** Kode standar sistem koordinat terproyeksi (*Spatial Reference System*) untuk belahan bumi selatan (`S`): **Zone 48S (`EPSG:32748`)** mencakup Jakarta Pusat (`102°E–108°E`), sedangkan **Zone 49S (`EPSG:32749`)** mencakup Yogyakarta (`108°E–114°E`).
- **Grid Density Metrik:** Teknik membagi wilayah peta ke dalam sel kotak berukuran seragam dalam meter (`250×250 m`, `500×500 m`, atau `1.000×1.000 m`) pada koordinat UTM, lalu menghitung jumlah event unik di dalam setiap sel untuk memetakan tingkat keramaian.
- **Hotspot & Zona Peluang:** Kategori interpretasi pada peta kepadatan GEOINT. **Hotspot** adalah sel grid dengan jumlah event tertinggi (seperti Cikini dan Malioboro yang mencapai puncak `2` event per sel 500 m), sedangkan **Zona Peluang** adalah sel dengan nilai `0` event yang berpotensi menjadi area penyelenggaraan event baru.
- **Poligon Geodesik 64 Titik:** Bentuk lingkaran akurasi GPS pada peta (`accuracyArea`) yang dibangun dari 64 titik sudut di sekeliling posisi pengguna (ditambah titik penutup ke titik awal) menggunakan perhitungan geodesik agar lingkaran tampak proporsional di peta.

### C. Peta Digital, Standar Data & Arsitektur Sistem

- **GeoJSON (RFC 7946):** Format pertukaran data geospasial berbasis JSON standar terbuka (RFC 7946) untuk merepresentasikan fitur geografis seperti titik (*Point* untuk marker event), poligon (*Polygon* untuk lingkaran akurasi & sel grid UTM), beserta properti atributnya.
- **Vector Tiles (`.pbfz`) & Bundled Offline Tiles:** Potongan data peta dalam bentuk vektor terkompresi (*Protocolbuffer Binary Format* / `.pbfz`) yang menyimpan geometri jalan, bangunan, dan label. Eventra membundel tile Jakarta Pusat pada *zoom* 13–14 secara lokal di `public/map/` sehingga peta dasar tetap tampil walau koneksi internet/tile eksternal terganggu.
- **MapLibre GL JS:** Library open-source berbasis WebGL untuk merender peta vektor interaktif dan layer GeoJSON secara mulus di browser.
- **Marker Clustering:** Teknik menggabungkan beberapa titik marker event yang letaknya berdekatan menjadi satu lingkaran angka ringkasan saat peta di-*zoom out* (zoom jauh), lalu memecahnya kembali menjadi marker individual saat di-*zoom in*.
- **OpenStreetMap Nominatim & Geocoding:** **Geocoding** adalah proses mengubah nama tempat atau alamat teks menjadi koordinat `(latitude, longitude)`. Pada data awal Yogyakarta di Eventra, pencocokan koordinat venue dibantu dengan layanan geocoding terbuka **Nominatim** dari OpenStreetMap.
- **OSRM (*Open Source Routing Machine*):** Mesin pencari rute perjalanan berbasis data OpenStreetMap yang disebut pada rencana pengembangan (Slide 7) untuk menambahkan fitur petunjuk arah menuju lokasi event.
- **Capacitor 8 & Geolocation Plugin:** Runtime lintas platform yang membungkus aplikasi web React + Vite (`dist/`) menjadi aplikasi mobile Android/iOS, sekaligus menjembatani akses ke GPS native perangkat melalui `@capacitor/geolocation`.
- **Row Locking & Transaksi SQL:** Mekanisme penguncian baris data di database MySQL (`FOR UPDATE` di dalam transaksi) saat memproses RSVP agar dua pengguna yang mendaftar bersamaan pada kuota terakhir tidak melebihi batas kapasitas acara.
- **Zod & Swagger / OpenAPI:** **Zod** adalah library validasi skema input request di backend TypeScript (termasuk rentang koordinat dan parameter filter), sedangkan **Swagger/OpenAPI** menghasilkan dokumentasi interaktif seluruh endpoint REST API di jalur `/api-docs`.
- **RSVP (*Répondez s'il vous plaît*):** Konfirmasi kehadiran pengguna pada suatu event (`going`). Di Eventra, memiliki status RSVP aktif merupakan syarat wajib sebelum pengguna dapat melakukan *check-in* GPS di lokasi acara (dibuka sejak 30 menit sebelum event dimulai hingga event berakhir).
