# Checklist Pemeriksaan `mobile-my-peken`

Daftar pemeriksaan untuk memastikan struktur paket rapi per modul, fitur upload foto aktif, bebas bug, dan selaras dengan `my-peken` web.

## 1. Struktur Paket Modular (Feature-First)
- [x] Model, data awal (seed), state, dan screen dipisah per modul di `lib/features/`
- [x] Entry point dan shell aplikasi terpisah bersih di `lib/main.dart` dan `lib/app/` (`app_scope.dart`, `my_peken_app.dart`, `main_shell.dart`, `account_tab.dart`)
- [x] State terpecah per domain: `AuthState`, `ProductState`, `CartState`, `KycState`, `WalletState`, `ChatState`
- [x] Halaman KYC terpisah jelas: `KycRegistrationScreen` (form + upload) dan `KycVerificationScreen` (Menunggu Persetujuan Admin & Toko Aktif)
- [x] Halaman Produk Seller terpisah jelas: `EtalaseScreen` dan `ProductFormScreen`

## 2. Modul & Fitur Frontend
- [x] **Login & Register** (`AuthScreen`): input HP/email, tombol CTA emas saat terisi, login Google
- [x] **Beranda Pembeli** (`HomeScreen`): pilih lokasi Sarbagita, pencarian, banner promo, kategori, urutkan harga, grid produk
- [x] **Detail Produk** (`ProductDetailScreen`): galeri foto, varian, stok, info toko, ikuti toko, daftar & form tambah ulasan
- [x] **Keranjang & Checkout** (`CartScreen`, `CheckoutScreen`): guard login, single-seller cart, kurir, pembayaran, biaya layanan 1%
- [x] **Dompet Pembeli** (`BuyerWalletScreen`): saldo refund, daftar refund, tarik saldo (min. Rp10.000 & cek rekening >= 8 digit)
- [x] **KYC Seller & Verifikasi** (`KycRegistrationScreen`, `KycVerificationScreen`): validasi lengkap, status *Menunggu Persetujuan Admin* (tahap 2) → *Disetujui & Aktif* (tahap 3)
- [x] **Upload Foto Aktif** (`ImageUploadBox` + `image_picker`): aktif di Form KYC (Logo Toko, Foto KTP, Selfie KTP) dan Form Produk Seller (Foto Produk) dengan pilihan Galeri/Kamera, preview nyata, ganti/hapus, dan batas 10MB
- [x] **Dashboard, Etalase, Dompet Toko, Chat Seller**: metrik harian, CRUD + hide produk, rekap penjualan & pengeluaran bulanan (termasuk bulan pengeluaran baru), tarik dana terkunci, serta ruang chat interaktif

## 3. Kesesuaian Warna & Desain dengan Web `my-peken`
- [x] Background `#F2F0EF`, teks `#4A4A4A`, brand `#2E6F40`, CTA `#DAA520`, highlight `#E35336`, border `#D9D9D9`, abu `#6B7280`
- [x] Aset gambar lokal dari versi web (`dummy-banner-mypeken.png`, `google.png`, `Sakamoto.jpg`, `products/*.png`)

## 4. Audit Bug, DRY, KISS & Maintainability
- [x] Seluruh `TextEditingController` di halaman maupun modal bottom sheet di-`dispose()` dengan benar (bebas memory leak)
- [x] Reset form KYC juga me-reset nilai dropdown Bank & Kabupaten serta menghapus preview foto
- [x] Guard tombol **Beli** tidak membuka Checkout bila user membatalkan login atau dialog ganti toko
- [x] Pengeluaran bulan baru pada Dompet Toko otomatis tampil di rekap pendapatan bersih
- [x] Tidak ada backend/database — seluruh fitur murni frontend
- [x] `flutter analyze` lulus tanpa warning/error dan `flutter test` lulus 100% tanpa overflow layar mobile
