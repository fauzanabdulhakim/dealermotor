# Motor Bike Deal (`dealermotor`) — Katalog Motor Honda & Simulasi Kredit

[![Flutter](https://img.shields.io/badge/Flutter-Material%203-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.1.0-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
[![Architecture](https://img.shields.io/badge/Architecture-Clean%20%2B%20MVVM-success)](lib/)
[![Flutter CI](https://github.com/fauzanabdulhakim/dealermotor/actions/workflows/ci.yml/badge.svg)](https://github.com/fauzanabdulhakim/dealermotor/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Aplikasi multi-platform berbasis **Flutter (Material 3)** untuk menelusuri katalog sepeda motor Honda, memeriksa spesifikasi teknis akurat di seluruh 26 model per kategori, menghitung **simulasi kredit** secara interaktif, dan mengirim draf konsultasi pemesanan langsung ke **WhatsApp Sales**.

Dibangun menggunakan **Clean Architecture (`core`, `data`, `domain`, `presentation`)** dan pola **MVVM (`Provider` + `ChangeNotifier`)** dengan **85 automated unit & widget test** serta integrasi **GitHub Actions CI**.

---

## Fitur Utama

- **Splash Screen Animasi**: Transisi *fade* + *scale* mulus menuju halaman beranda katalog.
- **Beranda Katalog Responsif**:
  - **Carousel Banner Promosi**: 4 banner promosi *auto-play* (4 detik) dengan indikator titik terisolasi menggunakan `ValueNotifier<int>` untuk mencegah *rebuild* layar penuh.
  - **Filter 4 Kategori & Pencarian Real-time**: Menjelajahi **26 model motor** dengan kotak pencarian adaptif (inline di AppBar pada layar `>= 768 dp` dan di bawah AppBar pada layar mobile) serta dukungan *pull-to-refresh*.
  - **Grid Responsif**: Menyesuaikan jumlah kolom otomatis sesuai lebar layar (2 kolom `< 600 dp`, 3 kolom `600–799 dp`, 4 kolom `>= 800 dp`).
- **Detail Produk Adaptif**:
  - Tata letak 1 kolom vertikal pada perangkat sempit dan *split-view* 2 kolom (rasio 5:6) pada layar `>= 600 dp`.
  - **Galeri Varian Warna**: `CarouselSlider` interaktif dengan transisi `Hero` pada gambar utama dan *disk caching* via `cached_network_image`.
  - **Tabel Spesifikasi Dinamis**: Tab spesifikasi per kategori (`Mesin`, `Rangka & Kaki-kaki` / `Rangka`, `Dimensi & Berat`, `Kapasitas`, `Kelistrikan`, serta `Baterai & Pengisian Daya` khusus motor listrik **EM1 e:**) dengan data teknis akurat untuk seluruh 26 model.
- **Kalkulator Simulasi Kredit Interaktif (`CreditCalculatorService`)**:
  - Slider Uang Muka (DP) **20%–70%** (kelipatan 5%).
  - Pilihan tenor **11, 23, 29, atau 35 bulan**.
  - Perhitungan bunga flat indikatif **8% / tahun** dengan pemformatan mata uang Rupiah (`id_ID`).
- **Konsultasi Sales via WhatsApp**: Menyusun otomatis pesan Bahasa Indonesia berisi nama model, varian warna yang dipilih, harga OTR, DP, tenor, dan estimasi cicilan bulanan, lalu membuka `wa.me` via `url_launcher` lengkap dengan umpan balik `SnackBar` apabila aplikasi WhatsApp gagal dibuka.

---

## Daftar Katalog Motor (26 Model)

| Kategori | Jumlah | Daftar Model |
|---|---|---|
| **Matic** | 9 | BeAT, BeAT Street, Genio, Scoopy, Vario 125, Vario 160, PCX 160, ADV 160, Forza |
| **Sport** | 11 | CB150 Verza, Sonic 150R, CB150R Streetfire, CB150X, CRF150L, CBR150R, CBR250RR, CRF250L, ST125 Dax, Monkey, CRF250 RALLY |
| **Cub** | 5 | Revo, Supra X 125 FI, GTR 150, Supercub C125, CT125 |
| **EV** | 1 | EM1 e: |

---

## Arsitektur Proyek

```mermaid
flowchart TB
    subgraph Presentation["Presentation Layer (MVVM)"]
        Views["Views: HomeView, DetailView"]
        Widgets["Widgets: PromoCarousel, MotorGrid, MotorCard, CreditSimulation"]
        VMs["ViewModels (ChangeNotifier + Provider): HomeViewModel, DetailViewModel"]
    end

    subgraph Domain["Domain Layer"]
        Models["Immutable Entities: Motor, BannerPromo, CreditSimulation, MotorCategory"]
        RepoInt["Contract: MotorRepository"]
        Service["Service: CreditCalculatorService"]
    end

    subgraph Data["Data Layer"]
        RepoImpl["MotorRepositoryImpl"]
        DS["LocalMotorDataSource (In-Memory Static Catalog)"]
    end

    subgraph Core["Core"]
        Theme["AppTheme (Material 3)"]
        Utils["CurrencyFormatter (id_ID)"]
    end

    Views --> Widgets
    Views --> VMs
    VMs --> RepoInt
    VMs --> Service
    RepoImpl -.implements.-> RepoInt
    RepoImpl --> DS
    Presentation --> Core
    Domain --> Core
```

### Rumus Simulasi Kredit (`CreditCalculatorService`)
- `DP = round(Harga OTR × Persentase DP)` *(20%–70%)*
- `Pokok Pinjaman = Harga OTR - DP`
- `Total Bunga = round(Pokok Pinjaman × (8% × Tenor / 12))`
- `Angsuran / Bulan = round((Pokok Pinjaman + Total Bunga) / Tenor)`

---

## Tech Stack & Dependensi

| Kategori | Detail |
|---|---|
| **Framework & Bahasa** | Flutter (Material 3 via `material_ui: ^1.10.0`), Dart (`>=3.1.0 <4.0.0`; `pubspec.lock` memakai Flutter `>=3.47.0` / Dart `>=3.13.0`) |
| **State Management & DI** | `provider: ^6.1.2` (`MultiProvider`, `ChangeNotifier`) |
| **UI & Media** | `material_ui: ^1.10.0`, `cached_network_image: ^4.0.6`, `carousel_slider: ^5.1.2` |
| **Utilitas & Integrasi** | `intl: ^0.20.3`, `url_launcher: ^6.3.1` |
| **Linting & Testing** | `flutter_lints: ^6.0.0`, `flutter_test` (**14 berkas uji, 85 unit & widget test**), GitHub Actions CI |
| **Target Platform** | Android, iOS, Web, Windows, macOS, Linux (`com.fauzanabdulhakim.dealermotor`) |

---

## Prasyarat & Cara Menjalankan

### Prasyarat
- **Flutter SDK** channel `stable` (`>=3.47.0` agar selaras dengan `material_ui` dan `pubspec.lock`).
- Browser **Google Chrome** (untuk Web) atau toolchain Android/iOS/Desktop sesuai target.
- **Koneksi internet aktif** saat runtime untuk memuat gambar produk dan banner dari CDN eksternal.

### Instalasi & Eksekusi
```bash
# 1. Clone repositori
git clone https://github.com/fauzanabdulhakim/dealermotor.git
cd dealermotor

# 2. Unduh dependensi
flutter pub get

# 3. Jalankan pada Web (Chrome) atau perangkat lain
flutter run -d chrome
# atau: flutter run
```

### Konfigurasi Nomor WhatsApp Sales
- Aplikasi ini tidak memerlukan database maupun berkas `.env` (data katalog disimpan lokal secara *in-memory* pada `LocalMotorDataSource`).
- Nomor WhatsApp tujuan saat ini bersifat *placeholder* (`6281234567890`) di `lib/presentation/viewmodels/detail_view_model.dart` dan dapat diubah sesuai nomor sales Anda sebelum proses build.

### Analisis Kode & Pengujian Otomatis
```bash
# Analisis statis (0 issues)
flutter analyze

# Menjalankan 85 unit & widget test beserta cakupan kode
flutter test --coverage
```

---

## Keterbatasan yang Diketahui (*Known Limitations*)

1. **Katalog Statis In-Memory & Nomor WhatsApp Placeholder**: Daftar 26 model motor, harga OTR, serta suku bunga flat 8%/tahun bersifat indikatif demonstrasi (tersimpan secara *in-memory* pada `LocalMotorDataSource`). Nomor WhatsApp sales default (`6281234567890`) merupakan *placeholder* yang perlu diganti sebelum rilis produksi.
2. **Scaffolding Native Legacy Android & Web**: Konfigurasi Android Gradle (`AGP 7.3.0`, `Gradle 7.5`, *debug signing* pada build rilis) serta pemuat lama `web/index.html` perlu dimigrasi ke konfigurasi Flutter modern apabila membangun paket rilis produksi Android/Web pada Flutter SDK terbaru.

---

## Lisensi & Disclaimer

Kode sumber repositori ini dilisensikan di bawah **MIT License** — lihat berkas [LICENSE](LICENSE) untuk detail lengkap.

> **Disclaimer Non-Afiliasi & Merek Dagang**:
> Aplikasi ini adalah proyek **independen untuk tujuan portofolio dan edukasi**, tidak berafiliasi dengan, disponsori oleh, atau disetujui secara resmi oleh **Honda Motor Co., Ltd.** maupun **PT Astra Honda Motor (AHM)**. Lisensi **MIT** hanya berlaku untuk kode sumber dalam repositori ini. Seluruh merek dagang "Honda", nama produk, serta aset gambar yang direferensikan dari CDN eksternal tetap merupakan hak milik pemegang merek dan hak cipta masing-masing.
