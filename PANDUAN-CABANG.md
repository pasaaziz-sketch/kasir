# Kasir & Stok — Multi-cabang

## Yang berubah
- **Menu dan harga sama untuk semua cabang. Stok dihitung per cabang.**
- **Ada tiga peran:**
  - **Pemilik:** melihat semua cabang, Dashboard gabungan, dan mengatur menu, harga, cabang, serta pengguna.
  - **Kepala cabang:** mengelola stok, pengeluaran, dan laporan cabangnya, termasuk membatalkan transaksi.
  - **Kasir:** berjualan di cabangnya dan melihat laporannya sendiri.
- **Tab Dashboard (khusus pemilik)** berisi:
  - total semua cabang;
  - tabel perbandingan antarcabang;
  - grafik omzet per hari;
  - menu terlaris;
  - daftar cabang.
  Ketuk salah satu cabang untuk membuka laporan lengkapnya.
- **Pilihan cabang di bagian atas (khusus pemilik):** pilih "Semua cabang" atau satu cabang. Semua tab akan mengikuti pilihan ini.
- **Struk mencetak nama dan alamat cabang.**

## Cara memasang (urutan ini penting)
1. **Firebase Console → Firestore Database → Rules:**
   - Ganti semua isinya dengan isi file `firestore.rules`.
   - Klik **Publish**.
2. **Firestore Database → Indexes → Composite → Create index.** Buat 2 index:
   - Collection `transaksi`: `cabangId` Ascending, `waktu` Descending.
   - Collection `pengeluaran`: `cabangId` Ascending, `waktu` Descending.

   Tunggu sampai statusnya "Enabled" (beberapa menit).
3. **GitHub, repo `kasir`, folder `public`:**
   - Upload `index.html` baru untuk mengganti file lama.
   - Commit.
4. **Buka website dan login sebagai pemilik.**
   - Akan muncul layar **"Buat cabang pertama"**.
   - Isi nama cabang yang sekarang dipakai (misalnya "Kampung Jembar Pusat").
   - Semua stok, transaksi, pengeluaran, dan akun kasir yang sudah ada akan otomatis dipindahkan ke cabang ini.
   - Lakukan langkah ini segera setelah upload. Sebelum langkah ini selesai, kasir hanya akan melihat pesan "Pemilik sedang menyiapkan cabang".
5. **Tambah cabang lain:** Dashboard → **+ Tambah cabang**.
6. **Isi stok cabang baru:**
   - Pilih cabang di bagian atas.
   - Buka tab Stok, lalu gunakan "+ Stok" atau Belanja stok.
7. **Buat akun Kepala cabang dan Kasir:**
   - Buka tab Pengguna → Tambah pengguna.
   - Pilih peran dan cabangnya.

Jika halaman masih menampilkan versi lama, tekan Ctrl+Shift+R (atau hapus cache di HP).
Jangan upload `data-awal.json` ke GitHub.
