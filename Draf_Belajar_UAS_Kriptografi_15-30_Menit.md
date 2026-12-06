# Draf Belajar Cepat UAS Kriptografi (Sprint 15–30 Menit)

> **Sumber:** Analisis lengkap **Materi 1–9** (Tim Dosen Kriptografi, Informatika UPN Veteran Yogyakarta) + fokus pola soal UTS/Quiz (**Teori Inti + Enkripsi/Dekripsi: Caesar, Atbash [A=Z], Rail Fence, Vigenère**).

---

## Strategi Sprint Waktu (Pilih Sesuai Sisa Waktu)

| Mode | Durasi | Bagian yang Dibaca |
| :--- | :--- | :--- |
| **Mode Kilat** | **15 Menit** | Fokus **Tabel Perbandingan Wajib Hafal** (5 mnt) → **Inti Materi 5–9 (Pasca-UTS)** (6 mnt) → **Rumus & Trik 4 Cipher Wajib** (4 mnt) |
| **Mode Mantap** | **30 Menit** | Baca runtut **Materi 1–9** (15 mnt) → **Hafal Angka & Tokoh Penting** (5 mnt) → **Latihan di Web Interaktif** (10 mnt) |

---

## BAGIAN 1: INTI TEORI MATERI 1–9 (RINGKAS & PADAT)

### Materi 1 — Pengantar Kriptografi
- **Etimologi:** Bahasa Yunani *kryptós* (rahasia/tersembunyi) + *graphein* (menulis) = *secret writing*.
- **Definisi Lama:** Ilmu & seni menjaga kerahasiaan pesan dengan menyandikannya agar tidak dimengerti.
- **Definisi Baru (Bruce Schneier, 1996):** Ilmu dan seni menjaga **keamanan pesan** (*art and science to keep message secure*) — tidak hanya enkripsi, tapi juga integritas, otentikasi, dan anti-penyangkalan.
- **Terminologi Wajib:**
  - **Plainteks (*cleartext*):** Pesan asli yang dapat dibaca (teks, gambar, audio, video).
  - **Cipherteks (*kriptogram*):** Pesan hasil sandi; harus bisa dikembalikan ke plainteks.
  - **Enkripsi (*enciphering*):** $E_K(P) = C$ | **Dekripsi (*deciphering*):** $D_K(C) = P$ | Syarat wajib: $D_K(E_K(P)) = P$.
  - **Cipher vs Kode:** *Cipher* memakai aturan/fungsi matematis; *Kode* (*encoding/decoding*) memakai **buku kode (*codebook*)** / *lookup table*.
  - **Algoritma *Restricted* vs Modern:** *Restricted* merahasiakan algoritmanya (tidak cocok lagi). Kriptografi modern: **algoritma publik, kunci rahasia**.
  - **4 Komponen Sistem Kriptografi (*Cryptosystem*):** Algoritma kriptografi, Plainteks, Cipherteks, Kunci.
  - **Kriptologi** = **Kriptografi** (kriptografer — bekerja atas legitimasi pengirim/penerima) + **Kriptanalisis** (kriptanalis — memecahkan cipherteks tanpa kunci & tanpa legitimasi). *Persamaan:* keduanya sama-sama menerjemahkan cipherteks → plainteks.
- **4 Layanan Kriptografi (Langganan Soal!):**
  1. **Kerahasiaan (*Confidentiality*):** Isi pesan tak bisa dibaca pihak tak berhak.
  2. **Integritas Data (*Data Integrity*):** Pesan masih asli/utuh, tidak dimodifikasi selama pengiriman.
  3. **Otentikasi (*Authentication*):** Memastikan kebenaran pihak (*user authentication*) & sumber pesan (*data origin authentication*).
  4. **Anti-penyangkalan (*Non-repudiation*):** Mencegah pengirim menyangkal mengirim atau penerima menyangkal menerima.
- **Simetri vs Nirsimetri:**
  - **Kunci-Simetri (*Symmetric / Secret / Konvensional*):** Kunci enkripsi = dekripsi ($K$). Contoh: **DES, Rijndael (AES), Blowfish, IDEA, GOST, A5, Serpent, RC2/RC4/RC5**.
  - **Kunci-Nirsimetri (*Asymmetric / Kunci-Publik*):** Kunci enkripsi (publik, $K_1$) $\neq$ kunci dekripsi (privat, $K_2$). Analogi: **kotak surat terkunci**. Keuntungan: tidak perlu distribusi kunci privat, kunci publik boleh lewat saluran tak aman, jumlah kunci ditekan. Contoh: **RSA, ElGamal, Rabin, Diffie-Hellman, DSA**.
- **2 Aplikasi:** *Data Encryption on Motion* (saat dikirim: sinyal HP, PIN ATM, e-commerce, Pay TV) vs *Data Encryption at Rest* (saat disimpan: file teks, gambar, basisdata).

---

### Materi 2 — Sejarah & Serangan Kriptografi
- **Tokoh & Sejarah Penting:**
  - **Bangsa Mesir (4000 th lalu):** *Hieroglyph* non-standar.
  - **Tentara Sparta Yunani (400 SM):** **Scytale** (pita *papyrus* dililit pada silinder; kunci = diameter silinder).
  - **David Kahn (*The Codebreakers*):** 4 kelompok pengguna kriptografi: **Militer**, **Korp diplomatik**, ***Diarist***, ***Lovers***.
  - **Keagamaan:** Angka **"666"** (*Number of the Beast*) di Perjanjian Baru.
  - **Queen Mary of Scotland (Abad 17):** Dipancung setelah pesan rahasianya dipecahkan oleh **Thomas Phelippes**.
  - **Perang Dunia II:** Mesin **Enigma** (Nazi Jerman), dipecahkan Sekutu → memperpendek PD II.
  - **Al-Kindi (Abad IX):** Ilmuwan Arab penulis *Risalah fi Istikhraj al-Mu'amma*, penemu **analisis frekuensi** (dari frekuensi huruf Al-Quran).
- **3 Metode Penyadapan (*Eavesdropping*):**
  1. *Wiretapping* (sambungan hardware pada kabel komunikasi).
  2. *Electromagnetic eavesdropping* (saluran wireless: radio, microwave).
  3. *Acoustic eavesdropping* (menangkap gelombang suara manusia).
- **2 Jenis Serangan Utama:**
  1. **Exhaustive / Brute Force Attack:** Mencoba semua kemungkinan kunci (*trial and error*). Misal 8 karakter (angka 10 + huruf besar 26 + kecil 26 = 62) → $62^8$ kunci. Kunci 128-bit = $2^{128}$ (butuh $5{,}4 \times 10^{24}$ tahun pada $10^6$ percobaan/detik). **Solusi:** buat kunci panjang & sulit ditebak.
  2. **Analytical Attack:** Menganalisis kelemahan matematis algoritma (memecahkan persamaan matematis) → **lebih cepat** dari *exhaustive*. **Solusi:** buat fungsi matematis yang kompleks.
- **3 Kriteria Aman Secara Komputasi (*Computationally Secure*):**
  1. Persamaan matematis terlalu kompleks untuk dipecahkan secara analitik.
  2. **Biaya** memecahkan cipherteks > nilai informasi.
  3. **Waktu** memecahkan cipherteks > lama waktu kerahasiaan informasi.

---

### Materi 3 & 4 — Algoritma Kriptografi Klasik
- **Ciri Kriptografi Klasik:** Berbasis **karakter** (A–Z), pena & kertas, termasuk **kunci simetris**.
- **2 Kategori Besar:** **Cipher Substitusi** (mengganti huruf) dan **Cipher Transposisi / Permutasi** (mengubah posisi huruf).
- **4 Jenis Cipher Substitusi:**
  1. **Abjad-tunggal (*Monoalphabetic*):** 1 huruf plainteks → 1 huruf cipherteks tetap. Contoh: **Caesar Cipher** (Julius Caesar, default $k=3$; ASCII $\bmod 256$; **ROT13** $k=13$ dengan sifat $ROT13(ROT13(x))=x$ sehingga enkripsi = dekripsi), **Atbash Cipher** (A↔Z dibalik). Kelemahan: ruang kunci sangat kecil (Caesar cuma 26 kunci → mudah *exhaustive search*).
  2. **Substitusi Homofonik (*Homophonic*):** Enkripsi **satu-ke-banyak** (*one-to-many*), dekripsi **satu-ke-satu**. Tujuan: menyembunyikan statistik/frekuensi huruf (misal huruf E muncul 13% → diberi 13 pilihan homofon).
  3. **Abjad-majemuk (*Polyalphabetic*):** Tiap posisi huruf bisa memakai kunci/pergeseran berbeda; huruf plainteks sama tidak selalu jadi cipherteks sama. Contoh: **Vigenère Cipher** (dipublikasikan **Blaise de Vigenère** 1586, pertama digambarkan **Giovan Batista Belaso** 1553; dipakai *Confederate Army* di Perang Sipil AS; dipecahkan **Babbage & Kasiski**).
     - *3 Varian Vigenère:* **Full Vigenère** (tiap baris tabel permutasi acak), **Auto-Key** (kunci pendek disambung dengan plainteks), **Running-Key** (kunci sangat panjang dari teks bermakna seperti UUD 1945/proklamasi).
  4. **Substitusi Poligram (*Polygram*):** Blok huruf diganti blok huruf agar distribusi frekuensi menjadi datar (*flat*). Contoh: **Playfair Cipher** (ditemukan Sir Charles Wheatstone, dipromosikan Baron Lyon Playfair 1854; matriks $5 \times 5$ tanpa huruf **J** [diganti **I**], enkripsi pasangan huruf/**bigram**, pasangan kembar disisipi **Z**, jumlah ganjil ditambah **Z**; kelemahan: masih bisa dipecahkan lewat frekuensi pasangan huruf seperti TH, HE).
- **Affine Cipher:** Perluasan Caesar: $C \equiv mP + b \pmod n$ dengan $\text{PBB}(m, n)=1$ (relatif prima). Dekripsi: $P \equiv m^{-1}(C - b) \pmod n$. Caesar = kasus khusus saat $m=1$.
- **One-Time Pad (OTP):** Ditemukan **Major Joseph Mauborgne (1917)**. Panjang kunci = panjang pesan, benar-benar acak, **dipakai sekali lalu dihancurkan**. Secara teori ***unbreakable* (aman sempurna)** karena 1 cipherteks bisa didekripsi menjadi banyak plainteks bermakna berbeda. **Kelemahan:** hanya cocok pesan kecil, masalah penyimpanan & distribusi kunci (butuh saluran aman kedua yang mahal/lambat).
- **Cipher Transposisi (Permutasi):**
  - **Scytale:** Tulis horizontal per $k$ huruf, baca vertikal. Jika baris terakhir tidak penuh → **tambahkan padding huruf `Z`** agar tidak rusak saat dekripsi!
  - **Rail Fence:** Tulis zig-zag pada $k$ baris (*rail*), baca horizontal dari baris atas ke bawah.
  - **Route Cipher:** 6 pola dasar (*Orthogonal, Diagonal, Spiral, Crab Spiral, Orthogonal Boustrophedon, Diagonal Boustrophedon*).
- **Super-Enkripsi:** Menggabungkan **Substitusi + Transposisi** (misal Caesar lalu Rail Fence/Scytale). Saat dekripsi, **urutan dibalik**!

---

### Materi 5 — Algoritma Kriptografi Modern (Bit, XOR, Stream Cipher, LFSR)
- **Perbedaan Klasik vs Modern:** Klasik = mode **karakter**; Modern = mode **bit** (biner), tetap memakai ide substitusi & transposisi tapi jauh lebih rumit.
- **Operasi XOR ($\oplus$):** Penjumlahan modulo 2 (beda → `1`, sama → `0`).
  - $0 \oplus 0 = 0$, $0 \oplus 1 = 1$, $1 \oplus 0 = 1$, $1 \oplus 1 = 0$.
  - Hukum: $a \oplus a = 0$ | Komutatif: $a \oplus b = b \oplus a$ | Asosiatif: $a \oplus (b \oplus c) = (a \oplus b) \oplus c$.
  - Enkripsi: $C = P \oplus K$ | Dekripsi: $P = C \oplus K$.
- **Padding bits:** Penambahan bit di blok terakhir jika kurang → membuat ukuran hasil dekripsi bisa lebih besar dari plainteks awal.
- **Konversi Biner ↔ Hex (4 bit = 1 Hex):** `0000`=0 ... `1001`=9, `1010`=A(10), `1011`=B(11), `1100`=C(12), `1101`=D(13), `1110`=E(14), `1111`=F(15).
- **2 Kategori Berbasis Bit:**
  1. **Stream Cipher (Cipher Aliran):** Enkripsi bit per bit atau byte per byte memakai *keystream* ($c_i = p_i \oplus k_i$). Diperkenalkan **Vernam Cipher** (adopsi OTP ke bit).
  2. **Block Cipher (Cipher Blok):** Enkripsi blok per blok (misal 64-bit / 128-bit).
- **Keamanan Stream Cipher** bergantung total pada **Keystream Generator**:
  - Kasus 1: Keystream semua `0` → $C = P$ (tidak berarti).
  - Kasus 2: Keystream berulang periodik → seperti XOR sederhana (mudah dipecahkan).
  - Kasus 3: Keystream benar-benar acak (*truly random*) → sama dengan OTP (*unbreakable*).
- **LFSR (*Linear Feedback Shift Register*):** Contoh *keystream generator* (register geser $n$-bit + fungsi umpan balik XOR). Periode maksimum = $2^n - 1$ (nilai awal tidak boleh semua `0`).
- **3 Serangan pada Stream Cipher (Sering Keluar!):**
  1. **Known-plaintext attack:** Punya potongan $P$ & $C$ → langsung dapat kunci: $K = P \oplus C$.
  2. **Ciphertext-only / Keystream reuse attack:** Kunci $K$ sama dipakai 2× → $C_1 \oplus C_2 = P_1 \oplus P_2$ ($K$ hilang!), lalu diterka pakai statistik.
  3. **Flip-bit attack:** Membalik 1 bit cipherteks (0↔1) → mengubah tepat 1 bit di plainteks (tanpa perlu tahu kunci, cukup tahu posisi bit! Contoh: `$00010,00` jadi `$10010,00`).
- **Aplikasi Stream Cipher:** Aliran data kontinu (komunikasi antar komputer, suara GSM) karena kesalahan 1 bit tidak merambat ke bit lain.

---

### Materi 6 — Block Cipher & 4 Mode Operasi
| Mode | Rumus / Cara Kerja | Kelebihan | Kelemahan & Penjalaran Error |
| :--- | :--- | :--- | :--- |
| **ECB** (*Electronic Code Book*) | $C_i = E_K(P_i)$ (tiap blok independen) | Akses acak (cocok **basisdata**), error 1 bit hanya rusak 1 blok itu saja | Blok plainteks sama → cipherteks sama (rentan analisis statistik & manipulasi buang/tukar blok) |
| **CBC** (*Cipher Block Chaining*) | $C_i = E_K(P_i \oplus C_{i-1})$, $C_0 = IV$ | Blok plainteks sama → cipherteks **berbeda** (lebih aman dari ECB) | Enkripsi: error 1 bit $P_i$ merambat ke semua blok berikut. Dekripsi: error 1 bit $C_i$ merusak blok $P_i$ & 1 bit yg sama di $P_{i+1}$ |
| **CFB** (*Cipher Feedback*) | Enkripsi unit $< m$ bit (misal CFB 8-bit) pakai *shift register* (antrian); $C_i = P_i \oplus E_K(C_{i-1})$ | Block cipher bekerja seperti **stream cipher** (mengatasi blok belum lengkap pada komunikasi data) | Error 1 bit plainteks merambat pada enkripsi |
| **OFB** (*Output Feedback*) | Mirip CFB, tapi yang diumpanbalikkan ke antrian adalah **output enkripsi antrian** (bukan $C_i$) | **TIDAK ada penjalaran error** (error 1 bit hanya rusak 1 bit yg bersangkutan) → cocok **suara & video** | Rentan manipulasi bit jika tanpa integritas |

---

### Materi 7 — Contoh Implementasi Algoritma Modern
- **Stream Cipher Modern:**
  - **RC4 (*Ron's Code / Rivest Cipher*):** Karya **Ron Rivest (1987)**; bocor 1994 → nama tidak resmi **ARCFOUR** (hindari *trademark*). Bekerja per **byte** (bukan bit), larik permutasi $S_0..S_{255}$ + indeks $i, j$. Terdiri dari 2 tahap: **KSA** (*Key-Scheduling Algorithm*) dan **PRGA** (*Pseudo-Random Generation Algorithm*). Pernah dipakai di **SSL, WEP, WPA**; **dilarang di TLS sejak Februari 2015** (rentan *flip-bit* & *stream attack*). Cocok enkripsi citra & field database karena ukuran $C = P$.
  - **A5:** Enkripsi percakapan seluler **GSM** (Eropa, buatan Perancis). Versi: **A5/1** (kuat, Eropa) & **A5/2** (ekspor, lebih lemah). 1 frame = **228 bit** tiap 4,6 ms; kunci eksternal **64 bit**. Terdiri dari **3 LFSR**: R1 (**19 bit**, clock bit 8), R2 (**22 bit**, clock bit 10), R3 (**23 bit**, clock bit 10) → $19+22+23=64$ bit. Register di-clock jika *middle bit* = **majority bit** (1 jika $\ge 2$ bernilai 1). Output = XOR 3 LFSR.
- **Block Cipher Modern:**
  - **DES (*Data Encryption Standard*):** IBM (1972) dari algoritma **Lucifer** (Horst Feistel), disetujui NBS/NSA. Nama algoritmanya: **DEA**. Blok **64 bit**, kunci eksternal 64 bit tapi **efektif 56 bit** (8 bit paritas dibuang; usul awal IBM 128 bit dikecilkan NSA). Tahap: **IP** → **16 putaran** ($K_1..K_{16}$ via PC-1, Left Shift, PC-2) → **$IP^{-1}$**. Rentan *brute force* ($2^{56}$) → dibuat **Double DES** ($E_{K2}(E_{K1}(P))$) & **Triple DES / 3DES** (3 kunci: Enkripsi **E–D–E**, Dekripsi **D–E–D**).
  - **AES (*Advanced Encryption Standard*) / Rijndael:** Lomba **NIST** pengganti DES; dipilih Okt 2000, ditetapkan Nov 2001. Berorientasi **byte** (matriks *state* $4 \times 4 = 16$ byte = **128 bit**).
    - **AES-128:** 10 putaran | **AES-192:** 12 putaran | **AES-256:** 14 putaran.
    - Proses: *Initial round* (`AddRoundKey`) → $N_r - 1$ putaran (`SubBytes`, `ShiftRows`, `MixColumns`, `AddRoundKey`) → *Final round* (`SubBytes`, `ShiftRows`, `AddRoundKey` — **tanpa `MixColumns`**!).
  - **GOST (*GOsudarstvenny STandard*):** Algoritma **Uni Soviet (1970)** sebagai alternatif DES. Blok **64 bit**, kunci **256 bit** (dibagi 8 sub-kunci 32 bit $K_1..K_8$), **32 putaran** (putaran 1–24: $K_1..K_8$ berulang 3×; putaran 25–32: dibalik $K_8..K_1$). **4 Beda GOST vs DES:** kunci lebih panjang (256 vs 56), putaran lebih banyak (32 vs 16), key schedule sederhana, permutasi geser sirkuler 11-bit.

---

### Materi 8 — Fungsi Hash (MD5 & SHA)
- **Definisi:** Mengompresi pesan $M$ ukuran sembarang → *message digest* / nilai hash $h = H(M)$ berukuran **tetap (*fixed*)**, **satu arah (*one-way / irreversible*)**, dan **tidak menggunakan kunci** (karena itu **tidak tepat disebut enkripsi**).
- **Nama Lain:** *Cryptographic checksum*, **MIC** (*Message Integrity Check*), **MDC** (*Manipulation Detection Code*).
- **3 Sifat Wajib Fungsi Hash:**
  1. **Collision resistance:** Sangat sukar mencari dua input $a \neq b$ agar $H(a) = H(b)$.
  2. **Preimage resistance:** Dari output $y$, sukar mencari input $a$ agar $H(a) = y$.
  3. **Second preimage resistance:** Diketahui input $a$ & $y = H(a)$, sukar mencari input lain $b$ agar $H(b) = y$.
- **Kolisi (*Collision*):** Dua string berbeda menghasilkan nilai hash sama → pertanda fungsi hash **tidak aman**.
- **3 Aplikasi Utama:** (1) **Menjaga integritas pesan** (ubah 1 bit saja → nilai hash berubah drastis), (2) **Menghemat waktu pengiriman** verifikasi arsip, (3) **Menormalkan panjang data** (menyimpan password di database agar panjang field seragam).
- **4 Langkah Pembuatan Digest (MD5 & SHA-1):** (1) *Padding bits* (`1` diikuti `0...0` hingga panjang $\equiv 448 \pmod{512}$), (2) Tambah 64-bit panjang pesan asli (jadi kelipatan 512 bit), (3) Inisialisasi penyangga (*buffer*), (4) Pengolahan blok 512-bit.
- **Perbandingan Algoritma Hash:**
  - **MD5** (Ron Rivest, perbaikan MD4): Digest **128 bit** (4 buffer 32-bit: A, B, C, D), blok **512 bit**, **4 putaran**. Kolisi ditemukan **Dobbertin (1996)**.
  - **SHA-1** (NIST/NSA, berbasis MD4, dipakai bersama DSS): Digest **160 bit** (5 buffer 32-bit: A, B, C, D, E), blok **512 bit**, **80 putaran**. Kolisi penuh ditemukan **Wang dkk. (Feb 2005)** ($2^{69}$ operasi).
  - **SHA-2:** SHA-224/256 (blok 512 bit, 64 putaran) & SHA-384/512 (blok 1024 bit, 80 putaran) — aman (tidak ada kolisi di materi).
  - **SHA-3 (Keccak):** Panjang digest sembarang. **WHIRLPOOL:** 512 bit.

---

### Materi 9 — Steganografi & Watermarking
- **Pengantar (*Prisoner's Problem*):** Alice & Bob dipenjara diawasi sipir Fred. Jika dienkripsi, Fred curiga; jika disembunyikan di pesan wajar (*steganografi*), Fred tidak curiga.
- **Etimologi:** *steganos* = tulisan tersembunyi (*covered writing*).
- **Sejarah:** Kepala budak dibotaki (**Herodotus, 440 SM**), *invisible ink* (sari buah, susu, cuka → dipanaskan).
- **4 Properti Steganografi:**
  1. *Embedded message / hiddentext* (pesan rahasia)
  2. *Cover-object / covertext* (wadah penyembunyi)
  3. *Stego-object / stegotext* (wadah yg sudah berisi pesan rahasia)
  4. *Stego-key* (kunci penyisipan & ekstraksi)
- **3 Kriteria Steganografi Bagus:** ***Imperceptible*** (tak terpersepsi), ***Fidelity*** (mutu cover tak jauh berubah), ***Recovery*** (bisa diekstrak kembali). *(Robustness bukan prioritas utama steganografi).*
- **2 Teknik:** *Spatial (time) domain* (ubah byte/pixel langsung, contoh **LSB**) & *Transform domain* (ubah ranah frekuensi, contoh **DCT**).
- **Metode LSB (*Least Significant Bit*):** Mengganti bit paling kanan (LSB) tiap byte (perubahan $\pm 1$ dari 256 warna tidak terlihat mata).
  - **Rumus Kapasitas Citra 24-bit (RGB = 3 byte/pixel):**
    $$\text{Kapasitas (byte)} = \frac{\text{Lebar} \times \text{Tinggi} \times 3}{8}$$
    *Contoh slide:* $256 \times 256$ px → $65.536 \times 3 = 196.608$ byte → $196.608 / 8 = \mathbf{24.576\text{ byte}}$.
  - Agar lebih aman, posisi byte dipilih acak memakai **PRNG** dengan *seed* = ***stego-key***.
- **Steganalisis** (deteksi keberadaan pesan): **Subjektif/Visual** (*Enhanced LSB*) & **Statistik/Matematis** (uji *chi-square*, *RS-analysis*).
- **Watermarking:** Menyisipkan identitas pemilik ke media (*Paper watermarking* untuk uang/paspor, sejarah Fabriano Italia Abad 13; *Digital watermarking* untuk citra/audio/video/teks/software).
  - **Fragile Watermarking:** Rusak jika dimanipulasi → untuk **integritas/keaslian (*tamper proofing*)**, disisipkan di **domain spasial**.
  - **Robust Watermarking:** Tahan kompresi, *cropping*, *resizing* → untuk **hak cipta (*copyright*) & kepemilikan**, disisipkan di **domain transform/frekuensi (misal DCT)**.
  - **6 Aplikasi:** *Ownership identification, Proof of ownership, Content authentication (tamper proofing), Transaction tracking/fingerprinting, Copy/piracy control, Broadcast monitoring*.

#### Tabel Pembeda WAJIB HAFAL: Kriptografi vs Steganografi vs Watermarking
| Aspek | Kriptografi | Steganografi | Watermarking |
| :--- | :--- | :--- | :--- |
| **Fokus Utama** | Menyembunyikan **isi (*content*)** pesan | Menyembunyikan **keberadaan (*existence*)** pesan | Melindungi **hak cipta (*copyright*) / keaslian** media |
| **Kecurigaan** | Mencurigakan (*conspicuous*) | Tidak mencurigakan (*inconspicuous*) | Tidak merusak kualitas media |
| **Syarat Utama** | Kunci & algoritma kuat | Sulit dideteksi + **kapasitas besar** | **Sulit dihapus (*robust*)**, kapasitas bukan utama |
| **Komunikasi** | Umum | ***Point-to-point*** | ***One-to-many*** |
| **Peran Media** | — | Media penampung tak bermakna (*meaningless*) | Media penampung justru **objek yang diproteksi** |

---

## BAGIAN 2: CHEAT SHEET ENKRIPSI & DEKRIPSI (POLA UTS & QUIZ)

### Tabel Indeks Alfabet (Wajib Tulis di Kertas Buram Saat Ujian!)
```
Indeks :  0  1  2  3  4  5  6  7  8  9 10 11 12
Huruf  :  A  B  C  D  E  F  G  H  I  J  K  L  M
          ↕  ↕  ↕  ↕  ↕  ↕  ↕  ↕  ↕  ↕  ↕  ↕  ↕   <-- Pasangan ATBASH (A=Z)!
Huruf  :  Z  Y  X  W  V  U  T  S  R  Q  P  O  N
Indeks : 25 24 23 22 21 20 19 18 17 16 15 14 13
```
*(Trik super cepat: Tulis A–M dari kiri ke kanan, lalu lanjutkan N–Z dari **kanan ke kiri** di bawahnya! Langsung dapat indeks 0–25 SEKALIGUS tabel Atbash A↔Z!)*

---

### 1. Caesar Cipher (Geser $k$)
- **Enkripsi:** $C = (P + k) \bmod 26$
- **Dekripsi:** $P = (C - k) \bmod 26$ *(jika hasil negatif, cukup tambah 26)*
- **ROT13:** Kasus khusus $k = 13$ → Enkripsi dan Dekripsi caranya **sama**!
- **Contoh Cepat:** Plainteks `UPN`, $k = 3$
  - `U`(20) + 3 = 23 (`X`) | `P`(15) + 3 = 18 (`S`) | `N`(13) + 3 = 16 (`Q`) → **`XSQ`**
  - Dekripsi `B`(1) dengan $k = 3$: $1 - 3 = -2 \rightarrow -2 + 26 = 24$ (`Y`).

---

### 2. Atbash Cipher (Dibalik A=Z)
- **Rumus:** $C = 25 - P$ (Enkripsi dan Dekripsi **identik** / involusi!)
- **Trik:** Cukup lihat pasangan atas-bawah di tabel A–M / Z–N di atas!
- **Contoh Cepat:** Plainteks `KRIPTO`
  - `K`↔`P`, `R`↔`I`, `I`↔`R`, `P`↔`K`, `T`↔`G`, `O`↔`L` → **`PIRKGL`**
  - Dekripsi `PIRKGL` → lakukan hal yang sama → **`KRIPTO`**.

---

### 3. Rail Fence Cipher (Zig-Zag $k$ Baris)
- **Enkripsi:** Hapus spasi (sesuai aturan soal), tulis huruf secara **zig-zag turun-naik** pada $k$ baris, lalu **baca mendatar** dari Baris 1 ke Baris $k$.
- **Contoh Enkripsi:** `KRIPTOGRAFI` (11 huruf), $k = 3$:
  ```
  Baris 1: K . . . T . . . A . .   → KTA
  Baris 2: . R . P . O . R . F .   → RPORF
  Baris 3: . . I . . . G . . . I   → IGI
  ```
  Cipherteks = **`KTARPORFIGI`**.
- **Trik Dekripsi Rail Fence (Anti-Bingung!):**
  1. Hitung panjang cipherteks ($N$), lalu buat **pola zig-zag kosong** dengan tanda `*` sepanjang $N$ kolom dan $k$ baris.
  2. Isi tanda `*` dengan huruf cipherteks **baris demi baris dari atas ke bawah**.
  3. Baca hasilnya mengikuti **jalur zig-zag** → langsung ketemu plainteks!

---

### 4. Vigenère Cipher (Kunci Kata Berulang)
- **Enkripsi:** $C_i = (P_i + K_i) \bmod 26$
- **Dekripsi:** $P_i = (C_i - K_i + 26) \bmod 26$
- **Langkah:** Tulis plainteks, tulis kunci berulang di bawahnya, ubah ke angka (0–25), jumlahkan (enkripsi) atau kurangkan (dekripsi) lalu $\bmod 26$.
- **Contoh Cepat:** Plainteks `AMAN`, Kunci `KEY` → kunci berulang `KEYK`:
  - `A`(0) + `K`(10) = 10 (`K`)
  - `M`(12) + `E`(4) = 16 (`Q`)
  - `A`(0) + `Y`(24) = 24 (`Y`)
  - `N`(13) + `K`(10) = 23 (`X`)
  - Hasil = **`KQYX`**.
- **Dekripsi `KQYX` dengan `KEYK`:**
  - `K`(10) - `K`(10) = 0 (`A`) | `Q`(16) - `E`(4) = 12 (`M`) | `Y`(24) - `Y`(24) = 0 (`A`) | `X`(23) - `K`(10) = 13 (`N`) → **`AMAN`**.

---

### 5. Bonus Kilat: Super-Enkripsi (Jaga-Jaga Jika Keluar!)
- Jika soal bilang **"Enkripsi dengan Caesar lalu Rail Fence"**:
  - Enkripsi: Plainteks → Caesar → Rail Fence → Cipherteks.
  - Dekripsi: Cipherteks → **Dekripsi Rail Fence dulu** → **Dekripsi Caesar** → Plainteks! *(Urutan selalu dibalik!)*

---

## BAGIAN 3: CHECKLIST ANGKA & TOKOH LANGGANAN UAS (HAFALKAN 2 MENIT!)

- **Angka Wajib:**
  - Caesar default: **$k = 3$** | ROT13: **$k = 13$** | Total kunci Caesar: **26**.
  - Playfair: Matriks **$5 \times 5$** (25 huruf, tanpa **J**).
  - LFSR $n$-bit periode maks: **$2^n - 1$**.
  - **A5:** 3 LFSR (**19, 22, 23 bit** = 64 bit), frame **228 bit** tiap 4,6 ms.
  - **DES:** Blok **64 bit**, kunci eksternal 64 bit (**efektif 56 bit**, 8 bit paritas), **16 putaran**.
  - **AES:** Blok **128 bit** (state $4 \times 4$ byte), kunci **128/192/256 bit** → **10 / 12 / 14 putaran**.
  - **GOST:** Blok **64 bit**, kunci **256 bit** (8 sub-kunci 32 bit), **32 putaran**, geser sirkuler **11-bit**.
  - **MD5:** Digest **128 bit** (4 buffer A–D), blok 512 bit, **4 putaran**.
  - **SHA-1:** Digest **160 bit** (5 buffer A–E), blok 512 bit, **80 putaran**.
  - **Padding MD5 & SHA-1:** Kongruen **448 (mod 512)** + **64 bit** panjang pesan = kelipatan **512 bit**.
- **Tokoh Wajib:**
  - **Bruce Schneier (1996):** Definisi baru kriptografi.
  - **Al-Kindi (Abad IX):** Penemu analisis frekuensi (*Risalah fi Istikhraj al-Mu'amma*).
  - **Thomas Phelippes:** Pemecah pesan Queen Mary of Scotland.
  - **Blaise de Vigenère (1586) & Giovan Batista Belaso (1553):** Vigenère Cipher (dipecahkan **Babbage & Kasiski**).
  - **Sir Charles Wheatstone & Baron Lyon Playfair (1854):** Playfair Cipher.
  - **Major Joseph Mauborgne (1917):** One-Time Pad (OTP).
  - **Horst Feistel:** Algoritma Lucifer (cikal bakal DES).
  - **Ron Rivest:** Pembuat **RC4** (1987) & **MD4/MD5**.
  - **Dobbertin (1996):** Penemu kolisi MD5 | **Wang dkk. (2005):** Penemu kolisi SHA-1.
  - **Herodotus (440 SM):** Kisah steganografi kepala budak.
