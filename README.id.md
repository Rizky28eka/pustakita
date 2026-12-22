<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Pustakita: penjelajah buku dengan Google Books API

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![BLoC](https://img.shields.io/badge/BLoC-1E88E5?style=flat-square)](#tech-stack)
[![Hive](https://img.shields.io/badge/Hive-FFA000?style=flat-square)](#tech-stack)

Pustakita menjelajah buku dari Google Books API. Beranda menampilkan buku pilihan dan terbaru, tiap buku dibuka dengan detail, tautan pratinjau, dan buku serupa, dan pencarian menemukan judul. Hasilnya di-cache di Hive.

**Bentuk produk:** aplikasi seluler Android dan iOS yang memakai API publik. Ini proyek belajar.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Proyek ini melatih clean architecture di Flutter, dengan entity, use case, repository, serta sumber data remote dan lokal, di atas katalog buku yang sederhana. Cubit menggerakkan tiap daftar dan get_it menyambungkan lapisannya.

## Fitur

**Buku**
- Layar splash.
- Carousel buku pilihan dan daftar buku terbaru.
- Detail buku dengan rating, tautan pratinjau, dan buku serupa.
- Pencarian judul.

**Data**
- Cache lokal di Hive, lalu Google Books API.
- Placeholder shimmer saat gambar dimuat.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Tampilan<br/>go_router"]
    S --> C["Cubit"]
    C --> UC["Use case"]
    UC --> R["Repository"]
    R --> L[("Cache Hive")]
    R --> A["Google Books API<br/>Dio"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.3 <4.0.0`) |
| Manajemen state | flutter_bloc (BLoC/Cubit) |
| Navigasi | go_router |
| Dependency injection | get_it |
| Jaringan | dartz (Either for errors), Dio |
| Penyimpanan di perangkat | Hive |
| Model data | Equatable |
| Antarmuka | Google Fonts, carousel_slider |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek belajar. Butuh akses internet untuk hasil baru; belum ada akun atau daftar bacaan.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.3 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/pustakita.git
cd pustakita
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
