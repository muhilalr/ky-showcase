# KY-Showcase Web Portal

> **KodingYuk! Student Portfolio Gallery** — Platform galeri karya siswa yang interaktif dan profesional.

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

## 🔌 Menghubungkan ke API Nyata

Ganti implementasi di `lib/utils/mock_api.dart`:

```dart
// Ganti MockApi.fetchProjects() dengan:
import 'package:http/http.dart' as http;
import 'dart:convert';

static Future<List<ProjectModel>> fetchProjects() async {
  final response = await http.get(
    Uri.parse('https://kodingyuk.id/api/v1/showcase'),
  );
  if (response.statusCode == 200) {
    final data = jsonDecode(response.body);
    return (data['data'] as List)
        .map((item) => ProjectModel.fromJson(item))
        .toList();
  }
  throw Exception('Failed to load projects');
}
```

---

## 🎨 Design System

| Token        | Value             | Keterangan       |
| ------------ | ----------------- | ---------------- |
| `primary`    | `#6C63FF`         | Electric violet  |
| `secondary`  | `#FF6B6B`         | Coral red (like) |
| `accent`     | `#43E97B`         | Neon green       |
| `gold`       | `#FFD166`         | Master level     |
| `bgDark`     | `#0F0F1A`         | Background utama |
| Font Display | Space Grotesk     | Judul & angka    |
| Font Body    | Plus Jakarta Sans | Teks & deskripsi |

### Level Colors

- 🌱 **Explorer** → `#43E97B` (Green)
- ⚡ **Builder** → `#6C63FF` (Violet)
- 🎮 **Creator** → `#FF6B6B` (Coral)
- 🚀 **Master** → `#FFD166` (Gold)

---

## 📦 Dependencies

| Package                 | Versi   | Kegunaan                          |
| ----------------------- | ------- | --------------------------------- |
| `provider`              | ^6.1.1  | State management                  |
| `go_router`             | ^13.2.0 | Routing & clean URL               |
| `cached_network_image`  | ^3.3.1  | Efisiensi loading gambar          |
| `youtube_player_iframe` | ^5.1.1  | Embed YouTube video               |
| `google_fonts`          | ^6.2.1  | Space Grotesk + Plus Jakarta Sans |
| `shimmer`               | ^3.0.0  | Loading skeleton                  |

---

## 🗺️ Roadmap (Fitur Lanjutan)

- [ ] Integrasi Firebase / Odoo backend
- [ ] Search bar dengan autocomplete
- [ ] Sort by: Terbaru / Terpopuler
- [ ] Share to WhatsApp langsung
- [ ] Admin dashboard untuk upload karya
- [ ] Halaman profil siswa
- [ ] PWA support dengan offline mode
