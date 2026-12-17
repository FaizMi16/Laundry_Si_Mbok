# Skrip Video Demo — Laundry Si Mbok

| | |
| --- | --- |
| **Versi aplikasi** | [isi — sama dengan `version` di app.json / versi build APK] |
| **Tanggal build APK** | [isi tanggal build dari dashboard EAS] |
| **Durasi target** | 5–10 menit (rekomendasi pengajaran, bukan angka rubrik; yang dinilai adalah kelengkapan alur dan kejelasan narasi). Skrip ini ±8 menit |
| **Perangkat rekam** | [isi — mis. HP Android merek/tipe] |
| **Perekam layar** | [isi — mis. perekam layar bawaan HP] |
| **Nama file video** | `video-demo-laundrysimbok-v[versi].mp4` |

> Video mengikuti user guide (`docs/USER-GUIDE.md`): urutan adegan sama dengan urutan panduan, supaya penonton
> bisa mengikuti panduan sambil menonton. Rekam dari **APK hasil build EAS di HP**, bukan dari Expo Go:
> perilaku rilis (termasuk login Google tanpa Expo Go) hanya terlihat di APK.

## Checklist sebelum merekam

- [ ] APK yang terpasang adalah hasil build TERBARU (tanggal build dicatat di atas)
- [ ] Data yang tampil adalah data REAL dari Supabase, bukan data uji sisa latihan
- [ ] Dua akun demo siap: [isi — nama peran saja: pelanggan dan admin; JANGAN tulis kata sandi di dokumen ini]
- [ ] Akun Google penguji sudah siap dan sudah dicoba sekali sebelum merekam
- [ ] Email untuk uji Lupa kata sandi siap dibuka di HP yang sama (kode datang dalam hitungan detik; coba sekali dulu)
- [ ] Kolom kata sandi tetap tersamar: jangan ketuk ikon mata di depan kamera
- [ ] Notifikasi dimatikan; tidak ada email/nama/nomor pribadi orang lain yang terlihat di layar
- [ ] Internet stabil, baterai cukup, suara jelas

## Adegan

### 1. Pembuka (±0:30)
**Layar:** layar utama HP lalu ikon aplikasi Laundry-Si-Mbok dibuka.
**Narasi:** "Ini aplikasi Laundry Si Mbok, layanan laundry antar-jemput untuk UMKM di Sunyaragi, Cirebon. Pelanggan memesan dari HP, admin gerai mengelola pesanan. Aplikasi ini adalah APK hasil build EAS versi [versi] tanggal [tanggal], berjalan langsung di HP, bukan lewat Expo Go."

### 2. Login pelanggan (±1:00) — User Guide bagian 3
**Layar:** layar perkenalan, lalu layar Login.
**Narasi:** "Login memakai Supabase Auth. Saya masuk dengan email dan kata sandi." Masuk sebagai pelanggan, tunjukkan beranda. "Ada juga login dengan Google." Keluar sebentar dan tunjukkan **Masuk dengan Google**: pilih akun penguji, tunjukkan kembali ke beranda tanpa Expo Go.

### 3. Beranda dan rekomendasi (±0:45) — bagian 4.1
**Layar:** Beranda, geser **Rekomendasi untukmu**, lalu **Pilih layanan**.
**Narasi:** "Rekomendasi layanan dihitung dari riwayat pesanan saya dan popularitas layanan. Ini aturan penghitungan di dalam aplikasi. Model TFLite sudah dilatih, tetapi belum dijalankan di aplikasi, jadi saya tidak menyebutnya sebagai inferensi on-device." (Katakan apa adanya.)

### 4. Membuat pesanan (±1:00) — bagian 4.2
**Layar:** ketuk **+**, pilih layanan, **Jemput & antar**, alamat, jadwal, catatan, **Pesan sekarang**.
**Narasi:** "Total harga belum dihitung karena cucian ditimbang di gerai." Tunjukkan pesanan muncul di tab **Pesanan**.

### 5. Memantau pesanan dan profil (±0:45) — bagian 4.3 dan 4.5
**Layar:** buka **Detail pesanan** (status timeline). Lalu Profil: **Alamat tersimpan**, **Mode gelap**.
**Narasi:** "Status pesanan tampil bertahap dari Pesanan diterima sampai Selesai. Di Profil saya bisa mengelola alamat, metode pembayaran, dan tampilan."

### 6. Lupa kata sandi (±1:00) — bagian 3
**Layar:** Keluar, ketuk **Lupa kata sandi?**, isi email, **Kirim kode**, buka email berisi kode, kembali ke aplikasi, isi kode dan kata sandi baru.
**Narasi:** "Pemulihan kata sandi memakai kode yang dikirim ke email. Pesan sukses sama untuk semua email, sehingga email terdaftar tidak bisa ditebak. Setelah diganti, saya masuk lagi dengan kata sandi baru."

### 7. Admin: dasbor dan kelola pesanan (±1:30) — bagian 4.6 dan 4.7
**Layar:** masuk sebagai admin, **Dasbor**, tab **Pesanan**, buka pesanan yang tadi dibuat pelanggan.
**Narasi:** "Admin diarahkan otomatis ke dasbor karena perannya di database adalah admin. Pesanan dari pelanggan tadi muncul di sini. Saya isi berat cucian, ketuk **Simpan berat & hitung total**, **Tandai sudah dibayar**, lalu majukan status." Tunjukkan perubahan terlihat di akun pelanggan jika waktu cukup.

### 8. Layanan dan pelanggan (±0:45) — bagian 4.8 dan 4.9
**Layar:** tab **Layanan**: tambah satu layanan, matikan tombol tampil; tab **Pelanggan**: buka satu detail.
**Narasi:** "Katalog layanan dikelola admin dan tersimpan di database. Foto layanan disimpan di Supabase Storage."

### 9. Bukti keamanan dan database (±0:30, opsional)
**Layar:** dashboard Supabase, tabel `pesanan` (data pribadi disamarkan) atau halaman Policies.
**Narasi:** "Data dibatasi per akun dengan Row Level Security: pelanggan hanya melihat pesanannya sendiri, admin melihat semua."

### 10. Penutup dan keterbatasan (±0:45)
**Layar:** kembali ke Beranda atau Dasbor.
**Narasi:** "Yang sudah berjalan: login email dan Google, lupa kata sandi, pesanan, katalog, dasbor admin, dan build APK. Yang belum atau terbatas: rekomendasi masih berbasis aturan, belum model TFLite di perangkat; login Google masih mode pengujian sehingga hanya akun penguji; sesi login belum disimpan di SecureStore; belum ada pembaruan otomatis (OTA). Terima kasih."

## Setelah merekam
- Tonton ulang seluruh video, cek audio, dan potong bagian yang kosong.
- Pastikan tidak ada kata sandi atau data pribadi yang terlihat.
- Pastikan versi dan tampilan di video cocok dengan APK yang sama dengan panduan. Bila tidak cocok, rekam ulang adegan yang berbeda.
