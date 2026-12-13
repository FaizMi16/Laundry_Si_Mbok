# Build APK Laundry Si Mbok dengan EAS (preview + production)

Isi paket (timpa ke proyek, path sama):
- `app.json`  -> sudah ada `android.package` = `com.laundrysimbok.app`
- `eas.json`  -> 3 profil (development, preview = APK, production = AAB). Taruh di folder `Laundry-Si-Mbok/`
- `src/store/AuthContext.js` -> login Google otomatis memilih jalur: Expo Go = proxy, APK = langsung ke aplikasi

Build TIDAK butuh Supabase. Yang dibutuhkan: akun Expo gratis (https://expo.dev/signup) + internet.

## Langkah (PowerShell, di folder `Laundry-Si-Mbok`)
1. Pasang dan masuk:
   ```
   npm i -g eas-cli
   eas login
   eas whoami
   ```
2. (Opsional, 1 menit) cek masalah sebelum build: `npx expo-doctor`
3. Simpan perubahan ke git (EAS mengemas proyek dari git):
   ```
   git add .
   git commit -m "siap build EAS"
   ```
4. Build APK untuk diuji:
   ```
   eas build -p android --profile preview
   ```
   Pertanyaan yang mungkin muncul:
   - "Create EAS project?" -> jawab Y
   - "Generate a new Android Keystore?" -> jawab Y
   Tunggu sampai selesai (antrean gratis bisa lama). Pantau lewat link di terminal atau expo.dev.
5. Setelah selesai, buka link/QR hasil build di HP, unduh APK, lalu instal
   (izinkan "Instal dari sumber tidak dikenal"). Hapus dulu aplikasi lama bila ada.
6. Uji TANPA Expo Go dan tanpa `npx expo start`: login email, daftar, pesanan, katalog,
   login Google, lupa kata sandi, dan matikan internet (harus ada pesan jelas, bukan crash).
7. Production (AAB) untuk bukti: ubah `"version": "1.0.0"` jadi `"1.1.0"` di app.json, commit, lalu
   ```
   eas build -p android --profile production
   ```
   Unduh file `.aab`, simpan sebagai bukti. JANGAN diunggah ke Play Store sebelum UAS selesai.

## Bukti yang dikumpulkan
- Screenshot halaman build selesai di expo.dev (menampilkan tanggal dan profil)
- APK terpasang di HP + video demo di HP (bukan Expo Go): login, pesanan, admin
- File `.aab` production
- Bila ada yang gagal: baris log + penjelasan jujur

## Bila ada masalah
| Gejala | Tindakan |
| --- | --- |
| Build gagal | Buka log build di expo.dev, baca error pertama yang merah; jangan build ulang tanpa perubahan (kuota 15 build/bulan) |
| Diminta commit | `git add .` lalu `git commit -m "build"`, ulangi perintah build |
| Login Google gagal di APK | Demo pakai login email dulu; Google di APK memakai scheme `laundrysimbok://` (Redirect URL sudah terdaftar di Supabase) |
| APK menampilkan versi lama | Build membekukan kode saat dimulai; build ulang setelah mengubah kode |
