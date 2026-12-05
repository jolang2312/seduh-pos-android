# SeduhPos Android

Aplikasi mobile Point of Sale (POS) kedai kopi SeduhPos berbasis Kotlin & Fragments meliputi katalog produk, keranjang belanja, pesanan, struk digital, dan profil.

## Fitur Utama
- **Katalog & Detail Produk:** Menelusuri menu kopi dan melihat rincian produk.
- **Keranjang & Proses Pesanan:** Mengelola item di Cart hingga memantau status Orders & OrderDetail.
- **Struk Digital & Profil:** Menampilkan ringkasan struk pembayaran (Receeipt) dan profil pengguna.

## Tech Stack
- **Bahasa & Framework:** Kotlin, Android SDK (XML Layouts, Fragments)
- **Database / Backend:** Local / API Ready Integration
- **Autentikasi & Tools:** AndroidX Fragments, Material Components

## Struktur Projek
```text
SeduhPos3/
├── app/src/main/java/com/example/seduhpos/
│   ├── MainActivity.kt / Mainseduh.kt
│   ├── Cart.kt / productdetaail.kt
│   ├── Orders.kt / OrderDetail.kt / Receeipt.kt
│   └── Profile.kt
├── app/src/main/res/
└── build.gradle.kts
```

## Cara Menjalankan / Build
1. Buka folder projek menggunakan **Android Studio**.
2. Tunggu hingga proses **Gradle Sync** selesai mengunduh seluruh dependensi.
3. Pilih emulator Android atau perangkat fisik (USB Debugging aktif), lalu klik **Run (`Shift + F10`)** atau jalankan:
   ```bash
   ./gradlew assembleDebug
   ```
