# KY-Showcase Web Portal

> **Menampilkan portofolio karya terbaik siswa KodingYuk! (Scratch, Roblox, Python, dll) secara interaktif dan profesional sebagai alat marketing utama.**

---

## 🚀 Cara Menjalankan

### Prerequisites

- Flutter SDK ≥ 3.0.0
- Chrome browser (untuk web dev)

### Setup & Run

```bash
# 1. Masuk ke folder proyek
cd ky_showcase

# 2. Install dependencies
flutter pub get

# 3. Jalankan di browser
flutter run -d chrome

# 4. Build untuk production
flutter build web --release
```

---

## 📁 Struktur Proyek

```
lib/
├── main.dart                    # Entry point, MultiProvider setup
├── models/
│   └── project_model.dart       # Data model ProjectModel + enum Level/MediaType
├── providers/
│   └── showcase_provider.dart   # State management (filter, like, load)
├── router/
│   └── app_router.dart          # GoRouter configuration
├── screens/
│   ├── home_screen.dart         # Halaman utama (gallery)
│   ├── project_detail_screen.dart # Detail proyek + YouTube embed
│   └── not_found_screen.dart    # 404 page
├── widgets/
│   ├── hero_header.dart         # Header dengan stats
│   ├── filter_bar.dart          # Filter level dengan animasi
│   ├── masonry_grid.dart        # Pinterest-style grid layout
│   ├── project_card.dart        # Card with like + share buttons
│   ├── lightbox_viewer.dart     # Image modal/lightbox
│   └── level_badge.dart         # Level indicator badge
└── utils/
    ├── app_theme.dart           # Warna, typography, konstanta
    └── mock_api.dart            # Mock API data (9 proyek)
```

---

## ✨ Fitur yang Sudah Diimplementasikan

### 1. Responsive Masonry Grid

- Layout Pinterest-style dengan tinggi card yang bervariasi
- **Mobile** (< 600px): 1 kolom
- **Tablet** (600–900px): 2 kolom
- **Desktop** (> 900px): 3 kolom

### 2. Filter Category

- Filter: Semua | Explorer (🌱) | Builder (⚡) | Creator (🎮) | Master (🚀)
- Animasi hover + press pada setiap chip
- Warna unik per level

### 3. Media Viewer

- **Image** → Lightbox/Modal dengan animasi scale + fade
- **Video** → Navigate ke detail page dengan YouTube iframe embed
- Keyboard support (ESC untuk menutup lightbox)

### 4. Interaction System

- ❤️ **Like (Optimistic UI)**: Angka berubah langsung, sinkronisasi ke API di background
- Rollback otomatis jika API gagal
- 🔗 **Share**: Copy link ke clipboard + Snackbar feedback

### 5. Routing

- `/` → Home gallery
- `/showcase/:id` → Detail proyek
- 404 page untuk route tidak dikenal

---

## 📦 Dependencies

| Package                 | Kegunaan                          |
| ----------------------- | --------------------------------- |
| `provider`              | State management                  |
| `go_router`             | Routing & clean URL               |
| `cached_network_image`  | Efisiensi loading gambar          |
| `youtube_player_iframe` | Embed YouTube video               |
| `google_fonts`          | Space Grotesk + Plus Jakarta Sans |
| `shimmer`               | Loading skeleton                  |

---
