# User Guide — Laundry Si Mbok

| | |
| --- | --- |
| **Versi aplikasi** | [isi — sama dengan `version` di app.json (saat ini 1.0.0); tulis versi build terakhir] |
| **Tanggal build APK** | [isi tanggal build dari dashboard EAS] |
| **Kelompok** | Kelompok 4 |
| **Anggota** | Faiz Muzaki Irsyad (2488010047), Tanu Hasyim (2488010011), Nayla Rahma Farhanah (2488010026), Mohammad Satria Dinilhaq (2488010064) |
| **Mata kuliah** | Pemrograman Mobile |
| **Dosen** | Mohamad Firdaus, M.Kom |
| **Kampus** | Universitas Islam Negeri Siber Syekh Nurjati Cirebon |

> Panduan ini ditulis untuk APK versi di atas. Bila versi aplikasi berubah, periksa kembali langkah dan
> screenshot di bawah, jangan mengikuti panduan dari versi lama. Screenshot diambil dari aplikasi yang
> berjalan di perangkat, bukan dari mockup.

## Daftar Isi

1. Pengantar
2. Cara Instalasi
3. Akun & Peran
4. Panduan per Fitur
   - Pelanggan: 4.1 Beranda dan Rekomendasi, 4.2 Membuat Pesanan, 4.3 Memantau Pesanan, 4.4 Riwayat, 4.5 Profil
   - Admin: 4.6 Dasbor, 4.7 Kelola Pesanan, 4.8 Pelanggan, 4.9 Layanan, 4.10 Akun Admin
5. Troubleshooting
6. FAQ
7. Changelog

## 1. Pengantar

Laundry Si Mbok adalah aplikasi layanan laundry antar-jemput untuk UMKM Laundry Si Mbok (Sunyaragi, Kota
Cirebon). **Pelanggan** memesan cucian dari HP, memilih diantar sendiri atau dijemput kurir, lalu memantau
status cucian sampai selesai. **Admin** gerai melihat semua pesanan, menimbang cucian, mencatat pembayaran,
memajukan status pesanan, dan mengelola katalog layanan. Data dan login disimpan di Supabase.

Pengguna panduan ini: pelanggan laundry dan admin/pemilik gerai.

## 2. Cara Instalasi

1. Dapatkan APK dari tautan build di dashboard EAS: [isi — tautan unduhan APK terbaru].
2. Buka tautan itu di HP Android, lalu unduh file APK.
3. Ketuk file APK. Bila diminta, izinkan **Instal dari sumber tidak dikenal** untuk aplikasi peramban/penyimpanan yang dipakai, lalu ketuk **Instal**.
4. Buka aplikasi **Laundry-Si-Mbok**. Izin yang diminta saat pertama dibuka: [isi — catat dari APK yang benar-benar dipasang].
5. Aplikasi memerlukan **koneksi internet** untuk login dan memuat data.

Yang terlihat: layar pembuka (logo) lalu layar perkenalan "Urusan laundry, jadi lebih mudah".

![Layar perkenalan](screenshot/halaman-awal.jpeg)

Bila gagal: bila instalasi ditolak, hapus versi lama aplikasi lalu pasang ulang. Bila "Aplikasi tidak terpasang", unduh ulang APK (unduhan terputus).

## 3. Akun & Peran

Ada dua peran. Keduanya masuk lewat **layar Login yang sama**, lalu diarahkan sesuai perannya.

| Peran | Cara mendapat akun | Setelah masuk |
| --- | --- | --- |
| Pelanggan | Daftar sendiri di aplikasi (email + kata sandi, atau akun Google) | Beranda pelanggan (tab Beranda, Pesanan, Riwayat, Profil) |
| Admin | Dibuatkan oleh pengelola di database. **Tidak bisa dibuat lewat Daftar atau Google.** | Dasbor admin (tab Dasbor, Pesanan, Pelanggan, Layanan, Akun) |

**Mendaftar (pelanggan)**
1. Di layar Login, ketuk **Daftar** di bagian bawah. Layar "Buat akun" tampil.
2. Isi **Nama lengkap**, **Nomor HP**, **Email**, **Kata sandi**, dan **Konfirmasi kata sandi**.
3. Centang persetujuan **Syarat & Ketentuan** dan **Kebijakan Privasi**, lalu ketuk **Daftar**.
4. Bila akun langsung aktif, kamu masuk ke beranda. Bila muncul "Akun dibuat... verifikasi emailmu dulu", buka email dari Supabase (cek folder Spam), klik tautannya, lalu masuk lewat layar Login.
5. Alternatif: ketuk **Daftar dengan Google** (lihat "Masuk dengan Google" di bawah).

[isi — screenshot layar "Buat akun" tanpa kata sandi terlihat]

**Masuk dengan email**
1. Di layar Login, isi **Email** dan **Kata sandi**, lalu ketuk **Masuk**.
2. Pelanggan diarahkan ke Beranda, admin ke Dasbor.

[isi — screenshot layar Login tanpa kata sandi terlihat]

**Masuk dengan Google**
1. Di layar Login (atau Daftar), ketuk **Masuk dengan Google** / **Daftar dengan Google**.
2. Peramban terbuka. Pilih akun Google. Bila muncul halaman konfirmasi dari Expo, ketuk **Ya**.
3. Kamu kembali ke aplikasi dan masuk. Akun baru otomatis dibuatkan sebagai pelanggan.

> **Peringatan.** Aplikasi Google masih berstatus pengujian: hanya akun Google yang didaftarkan sebagai
> penguji yang bisa masuk. Akun Google tidak punya kata sandi aplikasi; untuk membuatnya, gunakan **Lupa kata sandi**.

**Lupa kata sandi**
1. Di layar Login, ketuk **Lupa kata sandi?**. Isi **Email**, lalu ketuk **Kirim kode**.
2. Buka email berjudul reset kata sandi (cek folder Spam). Salin **kode angka** di dalamnya.
3. Kembali ke aplikasi: isi **Kode dari email**, **Kata sandi baru**, dan **Konfirmasi kata sandi baru**, lalu ketuk **Ubah kata sandi**.
4. Setelah muncul "Berhasil", masuk dengan kata sandi baru.

Pesan setelah langkah 1 selalu sama untuk semua email, agar email terdaftar tidak bisa ditebak.

![Lupa kata sandi, langkah 1](screenshot/lupa-sandi.jpeg)

Bila gagal: lihat bagian Troubleshooting.

## 4. Panduan per Fitur

### 4.1 Beranda dan Rekomendasi (Pelanggan, termasuk Fitur AI)

**Tujuan:** melihat layanan yang tersedia dan rekomendasi layanan yang paling cocok untukmu.
**Prasyarat:** sudah masuk sebagai pelanggan; ada layanan aktif di katalog.

1. Setelah masuk, tab **Beranda** tampil di bilah bawah (ikon rumah).
2. Lihat sapaan "Halo, [namamu]" dan kartu **Laundry sekarang**. Ketuk tombol **+** untuk langsung membuat pesanan.
3. Geser bagian **Rekomendasi untukmu** ke samping. Setiap kartu menampilkan peringkat (mis. "#1 Paling Pas"), nama layanan, dan **Tarif layanan**. Ketuk **Pesan →** untuk memesan layanan itu.
4. Di bagian **Pilih layanan**, ketuk salah satu layanan (mis. Cuci + Setrika) untuk memesan.
5. Bagian **Pesanan aktif** menampilkan pesananmu yang sedang berjalan; ketuk **Lihat semua** untuk membuka tab Pesanan.

**Cara kerja rekomendasi:** urutan kartu dihitung dari layanan yang paling sering kamu pesan, ditambah layanan yang paling sering dipesan semua pelanggan. Bila kamu belum punya riwayat pesanan, yang tampil adalah layanan paling populer. Rekomendasi ini memakai aturan penghitungan di dalam aplikasi, bukan model yang dijalankan di HP (lihat FAQ).

![Beranda pelanggan](screenshot/dashboard-user.jpeg)

Bila gagal: bagian **Rekomendasi untukmu** tidak tampil bila belum ada layanan aktif atau data belum termuat; periksa internet lalu buka ulang aplikasi. [verifikasi di APK]

### 4.2 Membuat Pesanan (Pelanggan)

**Tujuan:** memesan layanan laundry antar-jemput.
**Prasyarat:** sudah masuk; ada layanan aktif.

1. Ketuk **+** pada kartu **Laundry sekarang**, atau ketuk **Pesan →** pada rekomendasi. Layar **Buat pesanan** tampil.
2. Di bagian **Layanan**, ketuk satu layanan (mis. Cuci + Setrika). Layanan yang dipilih berwarna biru.
3. Di bagian **Cara penyerahan**, pilih **Antar sendiri** (kamu membawa cucian ke gerai) atau **Jemput & antar** (kurir datang ke rumah).
4. Bila memilih Jemput & antar, isi **Alamat penjemputan** (atau pilih alamat tersimpan) dan atur **Jadwal jemput**. [verifikasi di APK: pilihan tanggal dan jam]
5. Isi **Catatan** bila perlu (mis. "pisahkan baju putih").
6. Ketuk **Pesan sekarang**.

Yang terlihat: layar menjelaskan bahwa jumlah dan total harga dihitung setelah cucianmu ditimbang di gerai. Pesanan baru muncul di tab **Pesanan** dengan total "Belum dihitung".

![Buat pesanan](screenshot/buat-pesanan.jpeg)

Bila gagal: bila muncul "Layanan belum tersedia", belum ada layanan yang bisa dipesan; coba lagi nanti. Bila tombol tidak merespons, periksa internet.

### 4.3 Memantau Pesanan (Pelanggan)

**Tujuan:** melihat status cucian yang sedang berjalan.
**Prasyarat:** sudah membuat minimal satu pesanan.

1. Ketuk tab **Pesanan** (ikon di bilah bawah). Layar **Pesanan saya** menampilkan pesanan aktif dengan bilah kemajuan dan status (mis. "Pesanan diterima").
2. Ketuk satu pesanan untuk membuka **Detail pesanan**.
3. Baca ringkasan (nomor pesanan, layanan, jumlah, penyerahan, total), lalu bagian **Status pesanan** yang menampilkan urutan: Pesanan diterima, Dijemput, Sedang dicuci, Diantar, Selesai. Langkah yang sudah lewat bertanda centang.

Yang terlihat: bila belum ada pesanan aktif, tampil "Belum ada pesanan aktif" dan tombol **Buat pesanan**; itu bukan error.

![Pesanan saya](screenshot/pesanan-saya.jpeg)

![Detail pesanan](screenshot/detail-pesanan-saya.jpeg)

Bila gagal: bila daftar kosong padahal sudah memesan, periksa internet dan masuk ulang.

### 4.4 Riwayat (Pelanggan)

**Tujuan:** melihat pesanan yang sudah selesai.

1. Ketuk tab **Riwayat**. Layar **Riwayat pesanan** menampilkan pesanan yang berstatus Selesai.
2. Ketuk satu pesanan untuk melihat detailnya.

Yang terlihat: bila belum ada, tampil "Belum ada riwayat" (bukan error).

![Riwayat](screenshot/riwayat.jpeg)

### 4.5 Profil (Pelanggan)

**Tujuan:** mengatur akun, alamat, pembayaran, notifikasi, tampilan, dan bantuan.
**Prasyarat:** sudah masuk. Ketuk tab **Profil**.

Layar Profil memuat kelompok **Akun** (Ubah profil, Alamat tersimpan, Metode pembayaran, Ubah kata sandi), **Preferensi** (Notifikasi, Mode gelap), **Dukungan** (Bantuan), dan tombol **Keluar**.

![Profil](screenshot/profil-user.jpeg)

**Ubah profil**
1. Ketuk **Ubah profil**. Ubah **Nama lengkap** atau **Nomor HP**. **Email** tidak bisa diubah karena menjadi identitas login.
2. Ketuk **Simpan perubahan**.

![Ubah profil](screenshot/ubah-profil.jpeg)

**Alamat tersimpan**
1. Ketuk **Alamat tersimpan**. Bila belum ada, tampil "Belum ada alamat".
2. Ketuk **Tambah alamat baru**. Pilih **Label alamat** (Rumah, Kantor, Kos, Lainnya), isi **Nama penerima**, **Nomor HP**, **Alamat lengkap**, dan **Catatan untuk kurir** (opsional).
3. Aktifkan **Jadikan alamat utama** bila perlu, lalu ketuk **Simpan alamat**.
4. Untuk mengubah, ketuk **Ubah** pada kartu alamat, lalu **Simpan perubahan**. Untuk menghapus, ketuk **Hapus**, lalu **Hapus** pada dialog "Hapus alamat?".

![Alamat tersimpan](screenshot/alamat-tersimpan.jpeg)

![Tambah alamat](screenshot/simpan-alamat.jpeg)

![Hapus alamat](screenshot/hapus-alamat.jpeg)

**Metode pembayaran**
1. Ketuk **Metode pembayaran**. Pilih satu: **Tunai**, **QRIS**, **E-Wallet**, atau **Transfer bank**.
2. Metode utama dipakai sebagai bawaan; kamu tetap bisa membayar dengan cara lain saat pesanan diantar. Aplikasi tidak menyimpan nomor kartu atau PIN.

![Metode pembayaran](screenshot/metode-pembayaran.jpeg)

**Notifikasi**
1. Ketuk **Notifikasi**. Nyalakan atau matikan **Status pesanan**, **Pengingat jemput**, **Promo & penawaran**, dan **Notifikasi email**.

![Notifikasi](screenshot/notifikasi.jpeg)

**Ubah kata sandi**
1. Ketuk **Ubah kata sandi**. Isi **Kata sandi saat ini**, **Kata sandi baru** (minimal 8 karakter), dan **Konfirmasi kata sandi baru**.
2. Ketuk **Ubah kata sandi**. Bila kata sandi saat ini salah, perubahan ditolak.

[isi — screenshot layar Ubah kata sandi tanpa kata sandi terlihat]

**Mode gelap:** nyalakan atau matikan tombol **Mode gelap** di kelompok Preferensi.

![Mode terang](screenshot/mode-terang.jpeg)

**Bantuan:** ketuk **Bantuan** untuk menghubungi gerai lewat **WhatsApp** atau **Email**, melihat **Jam layanan**, dan membaca **Pertanyaan umum**.

![Bantuan](screenshot/bantuan.jpeg)

**Keluar:** ketuk **Keluar**, lalu **Keluar** pada dialog "Keluar dari akun?". Kamu kembali ke layar Login dan perlu masuk lagi untuk melihat pesananmu.

![Keluar](screenshot/logout-user.jpeg)

Bila gagal: bila perubahan tidak tersimpan, tampil pesan galat; periksa internet lalu coba lagi.

### 4.6 Dasbor (Admin)

**Tujuan:** memantau kondisi gerai sekilas.
**Prasyarat:** masuk sebagai admin. Tab **Dasbor** tampil pertama.

1. Baca ringkasan atas: jumlah pesanan **Baru**, **Diproses**, dan **Selesai**.
2. Di **Report keuangan**, pilih **Semua** atau tahun (mis. **2026**). Kartu menampilkan **Pendapatan (lunas)**, **Belum dibayar**, jumlah **Pelanggan**, dan **Layanan aktif**.
3. Bagian **Pesanan baru** menampilkan pesanan terbaru; ketuk **Lihat semua** untuk membuka tab Pesanan.
4. Bagian **Jadwal jemput hari ini** menampilkan jemputan hari ini, atau "Tidak ada jadwal jemput".

Yang terlihat: angka 0 atau daftar kosong berarti belum ada transaksi pada periode itu, bukan error.

![Dasbor admin](screenshot/dasboard.jpeg)

### 4.7 Kelola Pesanan (Admin)

**Tujuan:** menimbang cucian, mencatat pembayaran, dan memajukan status pesanan.
**Prasyarat:** masuk sebagai admin; ada pesanan.

1. Ketuk tab **Pesanan**. Layar **Kelola pesanan** tampil dengan kolom pencarian dan filter status (**Semua**, **Baru**, **Diproses**, dan seterusnya).
2. Cari pesanan lewat nama, nomor pesanan, atau layanan, atau pilih filter. Tiap kartu menampilkan pelanggan, layanan, status, penyerahan, dan total.
3. Pada kartu, ketuk tautan aksi cepat (mis. **Tandai sudah dijemput**) untuk memajukan status langsung dari daftar.
4. Ketuk kartu untuk membuka **Detail pesanan**.
5. **Timbang:** isi **Berat cucian (kg)** (mis. 2.5), lalu ketuk **Simpan berat & hitung total**. Total (termasuk ongkos jemput) terhitung otomatis.
6. **Pembayaran:** setelah berat tersimpan, ketuk **Tandai sudah dibayar**. Tombol ini tidak aktif sebelum berat diisi. Untuk membatalkan, ketuk **Batalkan status lunas**; berat hanya bisa diubah setelah status lunas dibatalkan.
7. **Status:** ketuk tombol di bagian bawah (mis. **Tandai sudah dijemput**, **Tandai sudah diambil**) untuk maju ke status berikutnya. Urutannya: Pesanan diterima, Dijemput, Sedang dicuci, Diantar, Selesai. Untuk mundur satu langkah, ketuk **Kembalikan ke "[status sebelumnya]"**.
8. Bila pesanan sudah selesai, bagian bawah menampilkan "Pesanan sudah selesai" dan hanya tersedia tombol untuk mengembalikan status.
9. Di kartu pelanggan pada detail, ketuk **Telepon** atau **WhatsApp** untuk menghubungi pelanggan.

![Kelola pesanan](screenshot/pesanan1.jpeg)

![Detail pesanan admin, sebelum ditimbang](screenshot/detail-pesanan-2.jpeg)

![Detail pesanan admin, status berjalan](screenshot/detail-pesanan-1.jpeg)

![Detail pesanan admin, status](screenshot/detail-pesanan-3.jpeg)

Bila gagal: bila daftar kosong, coba filter **Semua**. Bila tombol tidak merespons, tunggu sampai selesai (jangan mengetuk dua kali) dan periksa internet.

### 4.8 Pelanggan (Admin)

**Tujuan:** melihat daftar pelanggan dan riwayat pesanan tiap pelanggan.

1. Ketuk tab **Pelanggan**. Cari lewat kolom **Cari nama atau nomor HP**.
2. Ketuk satu pelanggan untuk membuka **Detail pelanggan**: jumlah pesanan, pesanan aktif, total transaksi, dan **Riwayat pesanan**.
3. Ketuk satu pesanan di riwayat untuk membuka detailnya.

![Daftar pelanggan](screenshot/pelanggan.jpeg)

![Detail pelanggan](screenshot/detail-pelanggan-1.jpeg)

### 4.9 Layanan (Admin)

**Tujuan:** mengelola katalog layanan yang tampil ke pelanggan.

1. Ketuk tab **Layanan**. Layar **Kelola layanan** menampilkan semua layanan dengan harga dan tombol tampil/sembunyi.
2. **Menyembunyikan/menampilkan:** geser tombol di kanan layanan. Layanan yang dimatikan tidak tampil ke pelanggan.
3. **Menambah:** ketuk **+** di kanan atas. Isi **Nama layanan**, **Harga (Rp)**, pilih **Satuan** (Per kg atau Per pcs), isi **Deskripsi singkat**, atur **Tampilkan ke pelanggan**, dan tambahkan **Foto layanan (opsional)**. Ketuk **Tambah layanan**. Dialog "Berhasil" muncul.
4. **Mengubah:** ketuk layanan, ubah isinya, lalu ketuk **Simpan perubahan**. Dialog "Berhasil, Layanan sudah diperbarui." muncul.
5. **Menghapus:** ketuk ikon tong sampah, lalu **Hapus** pada dialog "Hapus layanan?".

![Kelola layanan](screenshot/layanan.jpeg)

![Tambah layanan](screenshot/tambah-layanan.jpeg)

![Ubah layanan](screenshot/ubah-layanan.jpeg)

![Hapus layanan](screenshot/hapus-layanan.jpeg)

Bila gagal: bila gagal menyimpan, tampil pesan galat; periksa internet dan pastikan masuk sebagai admin.

### 4.10 Akun Admin

1. Ketuk tab **Akun**. Layar menampilkan nama admin, ringkasan (Total pesanan, Aktif, Belum bayar), **Nomor HP**, **Ubah kata sandi**, **Jam layanan**, dan **Email gerai**.
2. Nyalakan **Mode gelap** bila perlu.
3. Untuk keluar, ketuk **Keluar**, lalu **Keluar** pada dialog "Keluar dari akun admin?".

![Akun admin](screenshot/profil-admin.jpeg)

![Keluar admin](screenshot/logout.jpeg)

## 5. Troubleshooting

Item di bawah berasal dari kendala yang benar-benar terjadi saat pengembangan. Perbaikan yang belum dicoba ditandai "belum teruji".

| Gejala | Penyebab yang paling mungkin | Perbaikan |
| --- | --- | --- |
| Alert "Gagal masuk: Email atau kata sandi salah." | Salah ketik; akun belum terdaftar; akun dibuat lewat Google (tidak punya kata sandi) | Periksa ejaan email (huruf kecil) dan kata sandi. Untuk akun Google, masuk lewat tombol Google atau buat kata sandi lewat **Lupa kata sandi** |
| Alert "Email belum diverifikasi. Cek kotak masuk emailmu." | Akun baru belum memverifikasi email | Buka email konfirmasi dari Supabase (cek Spam), klik tautannya, lalu masuk lagi. Bila email tidak datang, hubungi pengelola |
| "Pendaftaran gagal. Email atau nomor ini mungkin sudah dipakai." | Email sudah terdaftar, atau sisa data akun lama dengan email yang sama | Masuk dengan email itu, atau pakai email lain. Bila akun lama sudah dihapus, minta pengelola membersihkan data lamanya (teruji) |
| Login Google menampilkan "Terjadi kesalahan saat mencoba menyelesaikan proses masuk" | Perantara masuk Expo (dipakai saat uji di Expo Go) kehilangan data | Tutup layar itu dengan X, lalu ulangi dari awal. Di APK jalur ini tidak dipakai (belum teruji di APK) |
| Google menolak akun ("access blocked") | Aplikasi Google masih mode pengujian; akun belum didaftarkan sebagai penguji | Minta pengelola menambahkan email Google ke daftar penguji (belum teruji) |
| Kode reset kata sandi tidak masuk email | Email masuk ke Spam; pengiriman dibatasi per jam | Cek Spam, tunggu beberapa menit, lalu ketuk **Kirim ulang kode** |
| "Kode salah atau sudah kedaluwarsa" saat reset | Kode lama (setelah kirim ulang), salah ketik, atau terlalu lama | Pakai kode dari email terbaru dan masukkan segera |
| Daftar pesanan/layanan kosong atau tidak termuat | Tidak ada internet, atau sesi login sudah habis | Periksa internet, keluar lalu masuk lagi |
| Dasbor atau Riwayat menampilkan 0 / "Belum ada riwayat" | Belum ada transaksi pada periode itu; bukan error | Tidak perlu perbaikan; periksa filter periode |
| Tombol **Tandai sudah dibayar** tidak aktif | Berat cucian belum disimpan | Isi **Berat cucian (kg)**, ketuk **Simpan berat & hitung total** |

## 6. FAQ

**Apakah aplikasi butuh internet?** Ya. Login, pesanan, dan katalog layanan disimpan di Supabase, jadi semua fitur memerlukan koneksi internet.

**Siapa saja yang bisa memakai aplikasi ini?** Dua peran: pelanggan (memesan dan memantau cucian) dan admin (mengelola pesanan, pelanggan, dan layanan). Peran admin hanya bisa diberikan oleh pengelola di database.

**Di mana data saya disimpan?** Di Supabase (database dan autentikasi). Kata sandi disimpan sebagai hash oleh Supabase Auth dan tidak bisa dibaca. Aplikasi hanya menyimpan sesi login di perangkat; data pesanan dibatasi per akun.

**Apakah rekomendasi layanan memakai AI?** Rekomendasi dihitung dengan aturan di dalam aplikasi: layanan yang paling sering kamu pesan diberi bobot lebih tinggi, ditambah popularitas layanan di semua pesanan. Sebuah model TFLite sudah dilatih (folder `ai-models/k5_recommender`) tetapi belum dijalankan di aplikasi.

**Bagaimana cara memperbarui aplikasi?** Pasang APK versi baru. Belum ada pembaruan otomatis (OTA).

## 7. Changelog

| Versi | Tanggal | Perubahan |
| --- | --- | --- |
| 1.0.0 | [isi tanggal build] | Build pertama (preview/APK): login Supabase Auth (email, Google), lupa kata sandi, pesanan, katalog, dasbor admin, rekomendasi layanan |

Setiap build baru menambah satu baris di sini, dan panduan beserta screenshot diperiksa ulang pada commit yang sama.

---

## Catatan untuk tim (hapus bagian ini sebelum dikumpulkan)

- Tanda **[isi]** dan **[verifikasi di APK]** harus dibereskan: jalankan tiap langkah di APK terbaru, lalu hapus tandanya.
- Screenshot yang **menampilkan kata sandi dan harus diambil ulang**: `login-admin.jpeg`, `registrasi.jpeg`, `ubah-sandi.jpeg`, `ubah-sandi1.jpeg`, `ubah-sandi-user.jpeg`. Jangan dipakai di panduan, laporan, atau repo publik.
- Sensor email pada `profil-user.jpeg`, `ubah-profil.jpeg`, dan `profil-admin.jpeg` sebelum dikumpulkan.
- Banyak screenshot tampak diambil dari mode pengembangan (Expo Go). Ambil ulang dari APK hasil build terbaru bila memungkinkan, dan catat versi build-nya.
