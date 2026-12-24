# Srifoton-Project-2026

**sigma mail** — proyek game yang dikembangkan untuk **Srifoton Project 2026** menggunakan **Godot Engine 4.7**.

> **Status:** tahap awal (setup proyek). Repositori saat ini berisi konfigurasi dasar Godot dan scene utama dengan kerangka antarmuka monitor; logika permainan belum diimplementasikan.

## Tentang Proyek

Berdasarkan struktur scene `main.tscn`, arah permainan yang sedang disiapkan adalah **pengalaman mengelola/memoderasi layar monitor**: pemain melihat daftar berita pada panel `NewsFeed` lalu mengambil keputusan melalui tombol **Approve** atau **Censor**. Seluruh alur tersebut masih berupa kerangka UI dan akan diisi logikanya pada tahap pengembangan berikutnya.

## Fitur

### Tersedia saat ini
- [x] Proyek Godot 4.7 dengan renderer Forward Plus
- [x] Resolusi viewport 1920×1080 dengan mode stretch `canvas_items` (aspect `expand`)
- [x] Physics engine 3D menggunakan Jolt Physics
- [x] Scene utama `main.tscn` beserta kerangka UI monitor:
  - `MonitorUI` (`Control`) — lapisan UI layar monitor
  - `MonitorFrame` (`PanelContainer`) — bingkai monitor
  - `ScreenMargin` (`MarginContainer`) — margin layar
  - `ScreenVbox` (`VBoxContainer`) — tata letak vertikal isi layar
  - `HeaderLabel` (`Label`) — judul layar
  - `NewsFeed` (`RichTextLabel`) — area tampilan berita
  - `ButtonContainer` (`HBoxContainer`) — wadah tombol aksi
  - `ApproveButton` (`Button`) dan `CensorButton` (`Button`) — tombol keputusan

### Rencana pengembangan
- [ ] Logika permainan: menampilkan berita dan memproses aksi Approve/Censor
- [ ] Konten berita dan mekanisme penilaian
- [ ] Skrip GDScript untuk UI, alur permainan, dan manajemen data
- [ ] Efek suara, musik, dan aset visual tambahan

## Teknologi

| Komponen | Keterangan |
| --- | --- |
| Engine | Godot Engine 4.7 |
| Renderer | Forward Plus |
| Fisika | Jolt Physics (3D) |
| Driver grafis (Windows) | Direct3D 12 (`d3d12`) |
| Bahasa skrip | GDScript (untuk tahap pengembangan berikutnya) |

## Struktur Proyek

```text
Srifoton-Project-2026/
├── project.godot        # Konfigurasi proyek Godot
├── main.tscn            # Scene utama (kerangka UI monitor)
├── icon.svg             # Ikon aplikasi
├── icon.svg.import      # Metadata impor ikon
├── .editorconfig        # Standar editor (UTF-8)
├── .gitattributes       # Normalisasi akhir baris (LF)
└── .gitignore           # Mengabaikan folder .godot/ dan /android/
```

### Pohon Scene `main.tscn`

```text
Main (Node2D)
└── MonitorUI (Control)
    └── MonitorFrame (PanelContainer)
        └── ScreenMargin (MarginContainer)
            └── ScreenVbox (VBoxContainer)
                ├── HeaderLabel (Label)
                ├── NewsFeed (RichTextLabel)
                └── ButtonContainer (HBoxContainer)
                    ├── ApproveButton (Button)
                    └── CensorButton (Button)
```

## Prasyarat

- [Godot Engine 4.7](https://godotengine.org/) (sesuai `config/features` di `project.godot`)
- Git

## Cara Menjalankan

1. Clone repositori:
   ```bash
   git clone https://github.com/MingguBinAhad/Srifoton-Project-2026.git
   cd Srifoton-Project-2026
   ```
2. Buka Godot, pilih **Import**, arahkan ke file `project.godot`, lalu klik **Import & Edit**.
   Alternatif dari terminal (jika `godot` tersedia di PATH):
   ```bash
   godot --path .
   ```
3. Tekan **F5** (atau tombol **Play**) untuk menjalankan proyek.

## Panduan Kontribusi

1. Buat branch baru dari `main`, misalnya `git checkout -b fitur/nama-fitur`.
2. Lakukan perubahan dan commit dengan pesan yang jelas.
3. Push branch dan buka **Pull Request** ke branch `main`.
4. Pastikan file mengikuti `.editorconfig` (UTF-8) dan `.gitattributes` (akhir baris LF).

## Lisensi

Repositori ini belum memiliki file lisensi. Seluruh hak dan kepemilikan proyek berada pada tim **MingguBinAhad**.
