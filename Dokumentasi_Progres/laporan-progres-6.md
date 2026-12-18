# Laporan Progres 6

## Anggota Kelompok

1. Faiz Muzaki Irsyad (2488010047)
2. Tanu Hasyim (2488010011)
3. Nayla Rahman Farhanah (2488010026)
4. Mohammad Satria Dinilhaq (2488010064)

## Model AI On-Device di Aplikasi Mobile
Laporan ini berfokus pada penerapan fitur rekomendasi layanan berbasis model machine learning ke aplikasi mobile Laundry Si Mbok untuk membantu pengguna menemukan pilihan layanan yang lebih relevan secara cepat di halaman beranda.

1. Gambaran Fitur AI Rekomendasi Layanan
 * Tujuan fitur: mempermudah pengguna memilih layanan laundry (seperti cuci kiloan, cuci + setrika, satuan, atau dry clean) dengan menampilkan daftar rekomendasi teratas pada bagian "Rekomendasi untukmu" di HomeScreen.js tanpa harus menelusuri seluruh katalog terlebih dahulu.
 * Tampilan antarmuka (RecommendationCarousel): disajikan dalam bentuk carousel geser horizontal terpisah dari grid utama "Pilih layanan", lengkap dengan penanda peringkat, informasi tarif dan satuan yang diselaraskan (formatRupiah, price, unit), indikator titik (dots), serta akses cepat menuju halaman pemesanan.

2. Alur Pelatihan Model & Integrasi Aplikasi
 * Pelatihan & artefak model (k5_recommender): model dilatih dari dataset interaksi pengguna–layanan (user_id,item_id) melalui skrip pelatihan Python dan menghasilkan artefak model (model.tflite serta metrics.json) yang disimpan pada folder aset proyek.
 * Mekanisme peringkat & fallback di aplikasi: pada sisi aplikasi (recommender.js), urutan layanan disusun berdasarkan riwayat pesanan pengguna aktif (OrderContext) dan menggunakan fallback layanan populer/aktif (CatalogContext) ketika pengguna belum memiliki riwayat pesanan (cold-start) atau saat berjalan pada runtime yang tidak memuat modul native TFLite secara langsung.
 * Catatan teknis & kejujuran implementasi: karena modul native TFLite (react-native-fast-tflite) tidak tersedia di lingkungan Expo Go, pengujian di Expo Go berjalan menggunakan fallback logika JavaScript dengan pelabelan yang sesuai, sedangkan inferensi native TFLite mengacu pada development build yang mendukung modul tersebut.
 
3. Hasil di Aplikasi
Kalau ada bagian tertentu dari progres minggu ini yang ingin kamu tonjolkan lagi—misalnya jumlah data yang dipakai saat training atau skenario pengujian yang sempat dicoba—beri tahu saja supaya bisa disesuaikan.

### Hasil di aplikasi

![Hasil Foto](dokumentasi/Hasil_AI_foto.png)

![Hasil video](dokumentasi/Hasil_AI.gif)