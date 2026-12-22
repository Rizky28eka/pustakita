<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Pustakita: book browser on the Google Books API

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![BLoC](https://img.shields.io/badge/BLoC-1E88E5?style=flat-square)](#tech-stack)
[![Hive](https://img.shields.io/badge/Hive-FFA000?style=flat-square)](#tech-stack)

Pustakita browses books from the Google Books API. The home page shows featured and newest books, each book opens with details, a preview link and similar books, and search finds titles. Results are cached in Hive.

**Product form:** a mobile app for Android and iOS that talks to a public API. It is a learning project.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

This project practises clean architecture in Flutter, with entities, use cases, repositories and remote and local data sources, on top of a simple book catalogue. Cubits drive each list and get_it wires the layers.

## Features

**Books**
- Splash screen.
- Featured books carousel and newest books list.
- Book detail with rating, preview link and similar books.
- Search by title.

**Data**
- Local cache in Hive, then the Google Books API.
- Shimmer placeholders while images load.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Views<br/>go_router"]
    S --> C["Cubits"]
    C --> UC["Use cases"]
    UC --> R["Repository"]
    R --> L[("Hive cache")]
    R --> A["Google Books API<br/>Dio"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=3.1.3 <4.0.0`) |
| State management | flutter_bloc (BLoC/Cubit) |
| Navigation | go_router |
| Dependency injection | get_it |
| Network | dartz (Either for errors), Dio |
| On-device storage | Hive |
| Data models | Equatable |
| Interface | Google Fonts, carousel_slider |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A learning project. It needs network access for new results; there are no accounts or reading lists.

## Getting started

### Requirements

- Flutter 3.13 or a later 3.x release (Dart SDK `>=3.1.3 <4.0.0`)

### Run

```bash
git clone https://github.com/Rizky28eka/pustakita.git
cd pustakita
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
