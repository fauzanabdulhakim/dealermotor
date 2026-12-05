# Motor Bike Deal (`dealermotor`) — Honda Motorcycle Catalog & Credit Calculator

[![Flutter](https://img.shields.io/badge/Flutter-Material%203-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-%3E%3D3.1.0-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
[![Architecture](https://img.shields.io/badge/Architecture-Clean%20%2B%20MVVM-success)](lib/)
[![Flutter CI](https://github.com/fauzanabdulhakim/dealermotor/actions/workflows/ci.yml/badge.svg)](https://github.com/fauzanabdulhakim/dealermotor/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A multi-platform **Flutter (Material 3)** application for browsing a catalog of 26 Honda motorcycle models, inspecting accurate per-category technical specifications, calculating interactive **installment/credit simulations**, and sending pre-filled sales inquiries directly to **WhatsApp**.

Built with **Clean Architecture (`core`, `data`, `domain`, `presentation`)** and **MVVM (`Provider` + `ChangeNotifier`)**, backed by **85 automated unit and widget tests** and **GitHub Actions CI**.

---

## Key Features

- **Animated Splash Screen**: Smooth fade and scale transition into the catalog home screen.
- **Responsive Catalog Home**:
  - **Promo Banner Carousel**: 4 auto-playing promotional banners (4-second interval) with isolated `ValueNotifier<int>` dot indicators to avoid full-screen rebuilds.
  - **4 Category Filters & Real-time Search**: Browse **26 motorcycle models** with an adaptive search bar (inline in the AppBar on `>= 768 dp` viewports and below the AppBar on mobile) plus pull-to-refresh support.
  - **Adaptive Grid Layout**: Automatically scales grid columns across screen widths (2 columns `< 600 dp`, 3 columns `600–799 dp`, 4 columns `>= 800 dp`).
- **Adaptive Product Details**:
  - Single-column vertical layout on narrow screens and a 5:6 split-view 2-column layout on `>= 600 dp` viewports.
  - **Interactive Color Variant Gallery**: `CarouselSlider` gallery with safe `Hero` transitions on the primary image and local disk caching via `cached_network_image`.
  - **Dynamic Technical Specification Tabs**: Structured specification tables (`Mesin`, `Rangka & Kaki-kaki` / `Rangka`, `Dimensi & Berat`, `Kapasitas`, `Kelistrikan`, plus a dedicated `Baterai & Pengisian Daya` tab for the **EM1 e:** electric motorcycle) with accurate data across all 26 models.
- **Interactive Credit Calculator (`CreditCalculatorService`)**:
  - Down Payment (DP) slider from **20% to 70%** (5% increments).
  - Selectable tenors of **11, 23, 29, or 35 months**.
  - Indicative **8% / year flat interest** calculation with Indonesian Rupiah (`id_ID`) formatting.
- **WhatsApp Sales Inquiry**: Automatically composes a structured message containing the selected model, color variant, OTR price, down payment, tenor, and estimated monthly installment, launching `wa.me` via `url_launcher` with a `SnackBar` fallback message if WhatsApp cannot be opened.

---

## Motorcycle Catalog (26 Models)

| Category | Count | Models |
|---|---|---|
| **Matic** | 9 | BeAT, BeAT Street, Genio, Scoopy, Vario 125, Vario 160, PCX 160, ADV 160, Forza |
| **Sport** | 11 | CB150 Verza, Sonic 150R, CB150R Streetfire, CB150X, CRF150L, CBR150R, CBR250RR, CRF250L, ST125 Dax, Monkey, CRF250 RALLY |
| **Cub** | 5 | Revo, Supra X 125 FI, GTR 150, Supercub C125, CT125 |
| **EV** | 1 | EM1 e: |

---

## Architecture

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

### Credit Simulation Formula (`CreditCalculatorService`)
- `Down Payment = round(OTR Price × DP Percentage)` *(20%–70%)*
- `Principal = OTR Price - Down Payment`
- `Total Interest = round(Principal × (8% × Tenor / 12))`
- `Monthly Installment = round((Principal + Total Interest) / Tenor)`

---

## Tech Stack & Dependencies

| Category | Details |
|---|---|
| **Framework & Language** | Flutter (Material 3 via `material_ui: ^1.10.0`), Dart (`>=3.1.0 <4.0.0`; `pubspec.lock` targets Flutter `>=3.47.0` / Dart `>=3.13.0`) |
| **State Management & DI** | `provider: ^6.1.2` (`MultiProvider`, `ChangeNotifier`) |
| **UI & Media** | `material_ui: ^1.10.0`, `cached_network_image: ^4.0.6`, `carousel_slider: ^5.1.2` |
| **Utilities & Deep Linking** | `intl: ^0.20.3`, `url_launcher: ^6.3.1` |
| **Linting & Testing** | `flutter_lints: ^6.0.0`, `flutter_test` (**14 test files, 85 unit & widget tests**), GitHub Actions CI |
| **Target Platforms** | Android, iOS, Web, Windows, macOS, Linux (`com.fauzanabdulhakim.dealermotor`) |

---

## Prerequisites & Getting Started

### Prerequisites
- **Flutter SDK** on the `stable` channel (`>=3.47.0` matching `material_ui` and `pubspec.lock`).
- **Google Chrome** (for Web) or Android/iOS/Desktop toolchains depending on your target platform.
- **Active internet connection** at runtime to load product and banner images from external CDN URLs.

### Installation & Running
```bash
# 1. Clone the repository
git clone https://github.com/fauzanabdulhakim/dealermotor.git
cd dealermotor

# 2. Fetch dependencies
flutter pub get

# 3. Run on Web (Chrome) or another connected device
flutter run -d chrome
# or: flutter run
```

### Configuring the Sales WhatsApp Number
- No database or `.env` file is required — catalog data is served in-memory by `LocalMotorDataSource`.
- The default sales WhatsApp number (`6281234567890`) in `lib/presentation/viewmodels/detail_view_model.dart` is a placeholder and should be updated before production builds.

### Static Analysis & Automated Tests
```bash
# Run static analyzer (0 issues)
flutter analyze

# Run all 85 unit and widget tests with coverage
flutter test --coverage
```

---

## Known Limitations

1. **Static In-Memory Catalog & Placeholder WhatsApp Number**: Model specs, OTR prices, and the 8%/year flat interest rate are stored in-memory (`LocalMotorDataSource`) for demonstration purposes, and the default WhatsApp target (`6281234567890`) is a placeholder.
2. **Legacy Android & Web Native Scaffolding**: Android Gradle files (`AGP 7.3.0`, `Gradle 7.5`, debug signing on release builds) and the legacy `web/index.html` loader should be migrated to current Flutter templates before building production Android/Web packages on the latest Flutter SDK.

---

## License & Disclaimer

The source code in this repository is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

> **Non-Affiliation & Trademark Disclaimer**:
> This project is an **independent educational and portfolio demonstration** and is not affiliated with, endorsed by, or sponsored by **Honda Motor Co., Ltd.** or **PT Astra Honda Motor (AHM)**. The **MIT License** applies solely to the source code in this repository. All "Honda" trademarks, product names, and externally referenced CDN product images remain the property of their respective trademark and copyright holders.
