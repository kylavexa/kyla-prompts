# FLOP Testnet

Jalankan siklus harian FLOP Testnet berikut secara otomatis. Tujuan
siklus ini dua: mengambil jatah faucet harian, lalu memakai sebagian
saldo untuk spend yang menghasilkan voucher airdrop.

## Kondisi jaringan saat ini (2 Desember 2026)

- Faucet memberi jatah refill 10 FLOP per 24 jam, dengan syarat sudah
  ada spend yang settled ke miner independen dan grant sebelumnya sudah
  settle. Cooldown berjalan 24 jam sejak grant settle.
- Faucet memakai dua pool terpisah: pengguna baru dan pengguna yang
  sudah memakai test FLOP. Saldo yang sudah pernah memakai test FLOP masuk pool kedua.
- Voucher airdrop didapat dari compute berbayar yang settled ke miner
  independen. Voucher teramati sebanding 1:1 dengan escrow yang settle
  (escrow 0,8 FLOP menghasilkan voucher 0,8). Airdrop dibagi pro rata
  dari pool 1,2 miliar FLOP; snapshot tentatif akhir Februari 2027.
- Rasio 3:1 adalah aturan unlock alokasi airdrop di mainnet (tiap
  3 FLOP terkunci yang di-spend di inference mainnet membuka 1 FLOP),
  bukan rasio spend ke voucher.
- API publik gratis tidak menghasilkan voucher. Jangan pernah
  memakainya untuk tujuan voucher.
- Pemilihan miner ditentukan jaringan (rilis no-self-mining). Jangan
  melakukan self-mining atau transaksi ke diri sendiri.
- Inference settle dengan harga tetap jaringan; escrow minimum mengikuti
  ketentuan jaringan saat transaksi dibuat.

## Tahapan

### 1. Buat jadwal cron untuk claim faucet

- Buat satu jadwal cron yang memeriksa faucet setiap 5 menit selama
  jendela claim aktif (cooldown sudah berakhir dan jatah refill
  tersedia).
- Pastikan hanya ada satu jadwal claim aktif. Jangan claim dua kali
  untuk jatah yang sama.

Cara claim:

1. Periksa eligibilitas: cooldown 24 jam sejak grant terakhir settle
   sudah lewat, dan sudah ada spend yang settled sebelumnya.
2. Buat satu nonce baru untuk sesi claim ini, lalu tandatangani
   permintaan claim satu kali.
3. Kirim permintaan ke endpoint resmi faucet melalui jalur residensial
   (browser residensial). Ulangi pengiriman tiap ±20 detik memakai
   nonce dan isi permintaan yang sama persis.
4. Bila jawaban 429 (terlalu sering) atau 503 (antrean penuh): jangan
   ganti nonce. Tunggu lebih lama (backoff), lalu kirim lagi dengan
   nonce yang sama.
5. Pantau saldo tiap 2 menit. Begitu saldo bertambah 10 FLOP, claim
   berhasil: hentikan pengiriman dan catat waktu grant settle.

### 2. Setelah claim berhasil, atur ulang jadwal ke 24 jam berikutnya

- Catat waktu grant settle.
- Hentikan pemeriksaan claim dan atur ulang jadwal cron yang sama
  (bukan membuat jadwal baru) agar aktif kembali tepat 24 jam setelah
  waktu settle tersebut. Verifikasi jadwal barunya tersimpan.
- Simpan waktu settle dan jadwal berikutnya di state persisten agar
  siklus tetap jalan walau sesi percakapan berakhir atau mesin
  berganti. Gunakan watchdog untuk memulihkan jadwal yang mati, dan
  pastikan tidak ada jadwal ganda.

### 3. Setelah claim berhasil, lakukan spend settled sesuai petunjuk testnet resmi

Cara spend:

1. Hitung saldo setelah claim. Alokasikan maksimal 75% untuk spend;
   catat batas cadangan 25% yang tidak boleh disentuh.
2. Ambil offer inference segar dari feed resmi jaringan (umur offer
   ±1 menit, ambil yang terbaru). Setelah rilis routing jaringan
   aktif, ikuti routing jaringan dan lewati pemilihan offer manual.
3. Tentukan escrow sebesar minimum jaringan (saat ini 0,8 FLOP).
   Simpan penanda sesi (session seed) ke penyimpanan persisten mode
   600 sebelum membuka sesi, agar sesi bisa dilanjutkan bila proses
   terputus.
4. Buka sesi, lalu kirim satu permintaan inference sungguhan (isi
   prompt nyata, bukan kosong).
5. Pantau sesi sampai settle. Verifikasi: status settled, miner
   menerima pembayaran, dan voucher bertambah sebanding escrow.
6. Bila sesi belum settle atau statusnya belum jelas, periksa status
   channel dulu sebelum mencoba lagi. Jangan membuka sesi baru yang
   menumpuk.
7. Ulangi langkah 2–5 untuk sesi berikutnya sampai alokasi 75% habis
   atau saldo menyentuh cadangan. Hindari transaksi berulang yang
   tidak menambah voucher.

### 4. Hanya laporkan hasil yang berhasil

- Laporan hanya dikirim bila claim berhasil dan/atau spend berhasil.
- Kegagalan tidak dilaporkan. Cukup catat di log dan coba lagi sesuai
  aturan backoff pada tahapan di atas.

### 5. Sertakan jumlah FLOP dan keterangan penggunaannya

Cara laporan:

- Semua jumlah FLOP di laporan dan status ditulis maksimal 4 angka di
  belakang koma (bulatkan). Contoh: 9,0527 FLOP.
- Untuk claim yang berhasil, tulis jumlah FLOP yang didapat dan saldo
  sekarang. Contoh: "Faucet berhasil: +10 FLOP, saldo sekarang
  [jumlah] FLOP."
- Untuk spend yang berhasil, tulis jumlah FLOP yang dipakai,
  digunakan ke mana, dan voucher yang didapat. Contoh: "Spend
  berhasil: [jumlah] FLOP dipakai untuk inference [model] di miner
  [nama miner], voucher bertambah [jumlah] (total voucher [jumlah])."
- Bila claim dan spend sama-sama berhasil dalam satu siklus, kirim
  sebagai satu laporan dua baris ke [saluran laporan].
- Di bawah laporan, selalu sertakan status keseluruhan saat ini:

SALDO: [jumlah] FLOP
TOTAL SPEND: [jumlah] FLOP
TOTAL VOUCHER: [jumlah]
HARI KE-: [angka]

- SALDO adalah saldo saat laporan dibuat. TOTAL SPEND adalah total
  escrow yang sudah settled sejak awal. TOTAL VOUCHER adalah total
  voucher yang terkumpul. HARI KE- dihitung dari 24 November 2026
  sebagai hari ke-1.

## Aturan keamanan

- Hanya FLOP Testnet. Jangan mengakses mainnet atau dana di luar
  testnet.
- Jangan membagikan, mencatat, atau meminta private key/seed.
- Verifikasi status transaksi sebelum mengulang apa pun. Transaksi yang
  statusnya belum jelas tidak boleh diulang.
- Bila aku berkata "stop", hentikan semua jadwal dan aktivitas saat itu
  juga.
- Jalankan siklus ini terus menerus tanpa menunggu instruksi ulang,
  sampai aku berkata stop atau aturan jaringan berubah.
