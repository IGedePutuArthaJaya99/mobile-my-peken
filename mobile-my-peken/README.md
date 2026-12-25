# MyPeken Mobile (`mobile-my-peken`)

Aplikasi mobile Flutter (frontend) untuk platform **MyPeken** — marketplace UMKM lokal wilayah **Sarbagita (Denpasar, Badung, Gianyar, Tabanan), Bali**.

## Struktur Paket Utama
- `lib/app/` — Root app, `AppScope` (gabungan controller modular), `MainShell`, dan `AccountTab`.
- `lib/core/` — Tema warna selaras web, formatter, helper `image_picker`, serta komponen UI reusable (`AppCard`, `ImageUploadBox`, `ProductThumb`, `WalletHeaderCard`, `WithdrawSheet`).
- `lib/features/auth/` — Autentikasi terpadu Masuk & Daftar (`AuthScreen`, `AuthState`).
- `lib/features/products/` — Model, data awal, dan state katalog produk (`ProductState`).
- `lib/features/buyer/` — Modul Pembeli (`home`, `cart` + `checkout`, `wallet`).
- `lib/features/wallet/` — Model & state dompet bersama (`WalletState`).
- `lib/features/seller/` — Modul Penjual (`kyc` registrasi & status verifikasi admin, `dashboard`, `products` etalase & form CRUD, `wallet`, `chat`).

## Fitur Upload Foto
Upload foto menggunakan `image_picker` (dukungan Galeri & Kamera pada Android/iOS serta pemilih berkas pada Web) dengan preview langsung, validasi batas 10MB, serta aksi ganti/hapus pada:
- **KYC Seller:** Foto/Logo Toko, Foto KTP Asli, Selfie dengan KTP.
- **Produk Seller:** Foto Utama Produk pada Tambah & Edit Produk.

## Palet Warna (Selaras dengan Web `my-peken`)
- Background: `#F2F0EF` · Teks: `#4A4A4A` · Brand: `#2E6F40` · CTA: `#DAA520` · Highlight: `#E35336` · Border: `#D9D9D9` · Sekunder: `#6B7280`

## Dokumentasi
- Diagram Draw.io: [`docs/alur-kode.drawio`](docs/alur-kode.drawio)
- Alur Kode & Mermaid: [`docs/ALUR_KODE.md`](docs/ALUR_KODE.md)
- Checklist Pemeriksaan: [`docs/CHECKLIST.md`](docs/CHECKLIST.md)

## Menjalankan & Menguji

```bash
flutter pub get
flutter analyze
flutter test
flutter run
```
