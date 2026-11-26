# SurvivalDataBank — AVS (Hayatta Kalma ve Devam Ettirme Projesi)

[🇹🇷 Türkçe](#türkçe) | [🇬🇧 English](#english)

---

## Türkçe

**SurvivalDataBank (AVS)**; internet bağlantısına, harici API'lere veya yüksek donanımlı sunuculara ihtiyaç duymadan, tamamen çevrimdışı (offline-first) ve düşük donanımlı cihazlarda çalışmak üzere tasarlanmış yerel bir ansiklopedi ve coğrafi veri bankasıdır.

Sistem; yüzeysel internet özetleri yerine akut tıp ve travmatoloji, klinik farmakoloji, UNDAC/INSARAG ve GEA standartlarında enkaz altı arama-kurtarma doktrinleri, yenilebilir/tıbbi botanik veri setleri (`pfaf_plants.csv`) ve saha mühendisliği protokollerini yerel **SQLite** veritabanı ile **PMTiles** tabanlı çevrimdışı harita katmanlarında birleştirir.

### Mimari ve Dizin Yapısı

Proje; Node.js ve Python veri derleme betiklerinden oluşan bir içerik hattı ile statik ön yüz ve WebAssembly harita bileşenlerinden oluşur:

```text
SurvivalDataBank/
├── assets/
│   ├── css/                  # Arayüz stil dosyaları
│   ├── images/               # Kategori ve makale görselleri (.webp vb.)
│   ├── js/                   # İstemci tarafı uygulama, arama ve harita mantığı
│   └── wasm/                 # WebAssembly modülleri (SQLite / harita çözümleme)
├── data/
│   ├── database.sqlite       # Derlenen ana SQLite veritabanı (encyclopedia tablosu)
│   └── *.json                # Veritabanına aktarılan yapılandırılmış içerik dosyaları
├── maps/                     # Çevrimdışı vektör/raster harita verileri (PMTiles)
├── models/                   # Veri şemaları ve yapılandırma modelleri
├── build_db.js               # data/*.json dosyalarını okuyup data/database.sqlite inşa eden ana betik
├── build_db.py               # Alternatif Python veritabanı oluşturma betiği
├── create_advanced_db.js     # Gelişmiş veritabanı şema/indeks oluşturucu
├── database.sqlite           # Kök dizin yedek/çalışma veritabanı dosyası
├── download_map_tiles.js     # Çevrimdışı harita karolarını indirme betiği (Node.js)
├── download.py               # Çevrimdışı harita/veri indirme betiği (Python)
├── index.html                # Uygulama ana giriş noktası
├── package.json              # Node.js bağımlılıkları (sqlite3 vb.)
├── pfaf_plants.csv           # Plants For A Future (PFAF) botanik veri seti
├── sifirla.js                # Ansiklopedi tablosunu haritaya dokunmadan sıfırlayan betik
├── tablolari_goster.js       # Veritabanındaki mevcut tabloları listeleyen kontrol betiği
└── update_db.js              # Mevcut veritabanı kayıtlarını güncelleyen betik
```

### Veritabanı Şeması (`encyclopedia`)

`build_db.js` çalıştırıldığında `data/database.sqlite` içerisinde `encyclopedia` tablosu aşağıdaki şemayla oluşturulur:

| Kolon | Veri Tipi | Açıklama |
| :--- | :--- | :--- |
| `id` | `INTEGER PRIMARY KEY AUTOINCREMENT` | Benzersiz kayıt kimliği |
| `category` | `TEXT NOT NULL` | Sol menü ana kategorisi (ör. *Akut Travma ve Enkaz Altı Yönetimi*) |
| `sub_category` | `TEXT` | Alt kategori başlığı |
| `title` | `TEXT NOT NULL` | Makale, ilaç veya saha protokolü başlığı |
| `content` | `TEXT NOT NULL` | Teknik, klinik veya operasyonel tam metin |
| `image_path` | `TEXT` | `assets/images/...` altındaki ilgili görsel yolu |
| `tags` | `TEXT` | Çevrimdışı arama ve filtreleme için virgülle ayrılmış anahtar kelimeler |
| `severity` | `INTEGER DEFAULT 1` | Kritik önem / tehlike derecesi (`1` - `5`) |

### Kurulum ve Çalıştırma

#### 1. Gereksinimler
* **Node.js** (LTS sürümü)
* **Python 3** (isteğe bağlı; `build_db.py` ve `download.py` betikleri için)

#### 2. Depoyu Klonlama ve Bağımlılıkları Yükleme
```bash
git clone [https://github.com/askinozpolatAI/SurvivalDataBank.git](https://github.com/askinozpolatAI/SurvivalDataBank.git)
cd SurvivalDataBank
npm install
```

#### 3. İçerik JSON Dosyalarını Hazırlama
`data/` dizini altına aşağıdaki şemaya uygun `.json` dosyaları ekleyin:

```json
[
  {
    "category": "Akut Travma ve Enkaz Altı Yönetimi",
    "sub_category": "Sismik Çöküş ve Saha Operasyonları",
    "title": "Enkaz Altı Hayatta Kalma ve Mücadele Doktrini",
    "content": "Operasyonel, klinik ve saha protokolü tam metni...",
    "image_path": "assets/images/travma/enkaz_alti_doktrini.webp",
    "tags": "enkaz, deprem, insarag, gea, crush sendromu, k9",
    "severity": 5
  }
]
```

#### 4. Veritabanını İnşa Etme ve Doğrulama
Proje kök dizininde derleme betiğini çalıştırın:

```bash
node build_db.js
```

Tabloların doğru şekilde oluştuğunu doğrulamak için:

```bash
node tablolari_goster.js
```

> **Önemli Not:** `build_db.js` çalıştırıldığında mevcut `data/database.sqlite` dosyasını silip (`fs.unlinkSync`) `data/*.json` dosyalarından sıfırdan yeniden üretir. Harita (`maps/`) verilerine dokunmadan yalnızca içerikleri sıfırlamak için `sifirla.js`, artımlı güncelleme yapmak için `update_db.js` betiğini kullanın.

### İçerik Standartları

* **Tavizsiz Teknik Derinlik:** Tüm medikal, farmakolojik ve mühendislik kayıtları; miligram dozajları, kontrendikasyonlar, ölümcül hata uyarıları ve saha uygulama adımlarını eksiksiz içermelidir.
* **Çevrimdışı Uyumluluk:** Dış ağ bağlantısı gerektiren CDN veya harici görsel bağlantıları kullanılmamalı, tüm medya varlıkları `assets/images/` dizininde yerel olarak barındırılmalıdır.

---

## English

**SurvivalDataBank (AVS)** is an offline-first, serverless local encyclopedia and geospatial databank engineered to operate on low-spec hardware without internet connectivity or external cloud dependencies.

Instead of superficial web summaries, the platform consolidates field-tested operational protocols—covering acute trauma, clinical pharmacology, UNDAC/INSARAG & GEA collapsed-structure survival doctrines, edible/medicinal botany (`pfaf_plants.csv`), and survival engineering—into a local **SQLite** database paired with **PMTiles** offline mapping.

### Architecture & Directory Structure

The project combines a Node.js/Python data compilation pipeline with a static frontend and WebAssembly modules:

```text
SurvivalDataBank/
├── assets/
│   ├── css/                  # UI stylesheets
│   ├── images/               # Category and article visual assets (.webp, etc.)
│   ├── js/                   # Client-side application, search, and map logic
│   └── wasm/                 # WebAssembly binaries (SQLite / map rendering)
├── data/
│   ├── database.sqlite       # Compiled primary SQLite database (encyclopedia table)
│   └── *.json                # Structured content modules ingested into SQLite
├── maps/                     # Offline vector/raster map tiles (PMTiles)
├── models/                   # Data schemas and configuration models
├── build_db.js               # Primary script reading data/*.json to build data/database.sqlite
├── build_db.py               # Alternative Python database builder
├── create_advanced_db.js     # Advanced database schema/index builder
├── database.sqlite           # Root-level working/backup SQLite database file
├── download_map_tiles.js     # Offline map tile downloader (Node.js)
├── download.py               # Offline map/data downloader (Python)
├── index.html                # Application entry point
├── package.json              # Node.js dependencies (sqlite3, etc.)
├── pfaf_plants.csv           # Plants For A Future (PFAF) botanical dataset
├── sifirla.js                # Resets the encyclopedia table without touching map assets
├── tablolari_goster.js       # Utility script to inspect active SQLite tables
└── update_db.js              # Incremental database update script
```

### Database Schema (`encyclopedia`)

Running `build_db.js` initializes `data/database.sqlite` with the `encyclopedia` table structured as follows:

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER PRIMARY KEY AUTOINCREMENT` | Unique record identifier |
| `category` | `TEXT NOT NULL` | Primary navigation category |
| `sub_category` | `TEXT` | Sub-category grouping |
| `title` | `TEXT NOT NULL` | Article, drug, or field protocol title |
| `content` | `TEXT NOT NULL` | Full clinical, technical, or operational documentation |
| `image_path` | `TEXT` | Relative local path under `assets/images/...` |
| `tags` | `TEXT` | Comma-separated keywords for offline search and indexing |
| `severity` | `INTEGER DEFAULT 1` | Criticality / hazard rating (`1` to `5`) |

### Installation & Build Pipeline

#### 1. Prerequisites
* **Node.js** (LTS recommended)
* **Python 3** (optional; required only for `build_db.py` and `download.py`)

#### 2. Clone Repository & Install Dependencies
```bash
git clone [https://github.com/askinozpolatAI/SurvivalDataBank.git](https://github.com/askinozpolatAI/SurvivalDataBank.git)
cd SurvivalDataBank
npm install
```

#### 3. Prepare Content JSON Files
Place valid JSON arrays inside the `data/` directory following this schema:

```json
[
  {
    "category": "Acute Trauma & Collapsed Structure Management",
    "sub_category": "Seismic Collapse & Field Operations",
    "title": "Collapsed Structure Survival & Rescue Doctrine",
    "content": "Full operational, clinical, and field protocol text...",
    "image_path": "assets/images/travma/enkaz_alti_doktrini.webp",
    "tags": "rubble, earthquake, insarag, gea, crush syndrome, k9",
    "severity": 5
  }
]
```

#### 4. Build & Verify the Database
Execute the build script from the repository root:

```bash
node build_db.js
```

Verify that the tables are properly created:

```bash
node tablolari_goster.js
```

> **Note:** `build_db.js` removes any existing `data/database.sqlite` (`fs.unlinkSync`) and rebuilds it cleanly from all `data/*.json` files. Use `sifirla.js` to wipe only encyclopedia entries while preserving `maps/`, or `update_db.js` for incremental updates.

### Content & Asset Standards

* **Actionable Depth:** Medical, pharmacological, and engineering entries must specify exact dosages, physiological mechanisms, contraindications, fatal error warnings, and step-by-step field procedures.
* **Strict Offline Independence:** Do not reference external CDNs or remote image URLs inside `content` or `image_path`; all assets must reside locally under `assets/images/`.
