# Alur Kode & Arsitektur `mobile-my-peken`

Diagram visual interaktif tersedia di [`docs/alur-kode.drawio`](alur-kode.drawio) (2 tab: *Alur Navigasi & Modul* dan *Arsitektur Modular & State*).

## 1. Alur Navigasi & Modul

```mermaid
flowchart TD
    Main["main.dart → MyPekenApp (AppScope)"] --> Shell["app/main_shell.dart → MainShell"]
    Shell -->|Masuk / Daftar| Auth["features/auth/screens/auth_screen.dart"]

    Shell -->|Mode Pembeli| Home["buyer/home/screens/home_screen.dart"]
    Shell -->|Mode Pembeli| Cart["buyer/cart/screens/cart_screen.dart"]
    Shell -->|Mode Pembeli| BWallet["buyer/wallet/screens/buyer_wallet_screen.dart"]
    Shell -->|Mode Pembeli| Account["app/account_tab.dart"]

    Home --> Detail["buyer/home/screens/product_detail_screen.dart"]
    Home --> Cart
    Detail --> Cart
    Cart --> Checkout["buyer/cart/screens/checkout_screen.dart"]
    BWallet --> Withdraw["core/widgets/wallet_widgets.dart"]

    Account -->|Buka Toko / KYC| KycReg["seller/kyc/screens/kyc_registration_screen.dart"]
    KycReg -->|Kirim KYC + Upload Foto| KycVer["seller/kyc/screens/kyc_verification_screen.dart"]
    KycVer -->|Disetujui Admin| SDash

    Shell -->|Mode Penjual| SDash["seller/dashboard/screens/seller_dashboard_screen.dart"]
    Shell -->|Mode Penjual| Etalase["seller/products/screens/etalase_screen.dart"]
    Shell -->|Mode Penjual| SWallet["seller/wallet/screens/seller_wallet_screen.dart"]
    Shell -->|Mode Penjual| SChat["seller/chat/screens/seller_chat_screen.dart"]

    Etalase --> ProdForm["seller/products/screens/product_form_screen.dart"]
    KycReg --> Upload["core/widgets/image_upload_box.dart"]
    ProdForm --> Upload
    SWallet --> Withdraw
```

## 2. Arsitektur Modular & State Management

```mermaid
flowchart LR
    subgraph Core["lib/core/"]
        Theme["theme/app_theme.dart"]
        Utils["utils/formatters.dart & image_picker_helper.dart"]
        Widgets["widgets/common_widgets, product_thumb, image_upload_box, wallet_widgets"]
    end

    subgraph Controllers["lib/app/app_scope.dart (AppControllers)"]
        AuthS["AuthState"]
        ProdS["ProductState"]
        CartS["CartState"]
        KycS["KycState"]
        WalletS["WalletState"]
        ChatS["ChatState"]
    end

    subgraph Features["lib/features/"]
        AuthUI["auth/"]
        BuyerUI["buyer/{home,cart,wallet}/"]
        SellerUI["seller/{kyc,dashboard,products,wallet,chat}/"]
    end

    Controllers -->|Listenable.merge + InheritedNotifier| Features
    Features -->|Aksi user| Controllers
    Core --> Features
```

## 3. Struktur Paket `lib/` (Feature-First)

| Direktori | Isi & Tanggung Jawab |
| :--- | :--- |
| `lib/main.dart` | Entry point aplikasi |
| `lib/app/` | `app_scope.dart`, `my_peken_app.dart`, `main_shell.dart`, `account_tab.dart` |
| `lib/core/theme/` | `app_theme.dart` — token warna identik web `my-peken` & `ThemeData` |
| `lib/core/utils/` | `formatters.dart`, `image_picker_helper.dart` (upload foto Galeri/Kamera <= 10MB) |
| `lib/core/widgets/` | `common_widgets.dart`, `product_thumb.dart`, `image_upload_box.dart`, `wallet_widgets.dart` |
| `lib/features/auth/` | `state/auth_state.dart`, `screens/auth_screen.dart` |
| `lib/features/products/` | `models/product_model.dart`, `data/product_seed.dart`, `state/product_state.dart` |
| `lib/features/buyer/home/` | `screens/home_screen.dart`, `screens/product_detail_screen.dart` |
| `lib/features/buyer/cart/` | `models/cart_item.dart`, `data/checkout_options.dart`, `state/cart_state.dart`, `utils/cart_guard.dart`, `widgets/cart_item_tile.dart`, `screens/cart_screen.dart`, `screens/checkout_screen.dart` |
| `lib/features/buyer/wallet/` | `models/refund_item.dart`, `data/buyer_wallet_seed.dart`, `screens/buyer_wallet_screen.dart` |
| `lib/features/wallet/` | `models/wallet_models.dart`, `state/wallet_state.dart` |
| `lib/features/seller/kyc/` | `models/kyc_submission.dart`, `data/kyc_options.dart`, `state/kyc_state.dart`, `screens/kyc_registration_screen.dart`, `screens/kyc_verification_screen.dart` |
| `lib/features/seller/dashboard/` | `screens/seller_dashboard_screen.dart` |
| `lib/features/seller/products/` | `screens/etalase_screen.dart`, `screens/product_form_screen.dart` |
| `lib/features/seller/wallet/` | `data/seller_wallet_seed.dart`, `screens/seller_wallet_screen.dart` |
| `lib/features/seller/chat/` | `models/chat_models.dart`, `data/chat_seed.dart`, `state/chat_state.dart`, `screens/seller_chat_screen.dart` |
