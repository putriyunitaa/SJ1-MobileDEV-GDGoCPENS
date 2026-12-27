# Study Jam #01 — Mobile Flutter (GDGoC PENS)

Repositori pengumpulan tugas **Study Jam #01: Hello Flutter! — Learn Once, Build for Every Platform**.

## Identitas Peserta

- **Nama**: Putri Norma Yunita
- **Program Studi**: IT
- **Semester**: 3
- **Minat**: Mobile, Backend

## Preview Aplikasi

![Preview Aplikasi Profil](screenshots/profil-app.png)

## Struktur Repositori

```text
SJ1-MobileDEV-GDGoCPENS/
├── latihan_dart/
│   ├── halo.dart
│   ├── main.dart
│   └── profil.dart
├── profil_app/         # Proyek aplikasi Flutter lengkap
├── screenshots/
│   └── profil-app.png
└── README.md
```

## Perubahan yang Dilakukan

- Memperbarui data profil pada `profil_app/lib/profil.dart` (`nama`, `programStudi`, `semester`, `minat`).
- Mendesain ulang tampilan utama pada `profil_app/lib/main.dart` dengan layout kartu profil minimalis (latar `#F5F4F0`, aksen slate navy `#1F3A5F`, monogram inisial, baris info, dan tag minat).
- Menyesuaikan constraint Dart SDK pada `profil_app/pubspec.yaml` ke `^3.11.4`.
- Menyusun struktur folder `latihan_dart/`, `profil_app/`, `screenshots/`, dan `README.md`.

## Cara Menjalankan Proyek

```bash
git clone https://github.com/putriyunitaa/SJ1-MobileDEV-GDGoCPENS.git
cd SJ1-MobileDEV-GDGoCPENS/profil_app
flutter pub get
flutter run
```

Untuk menjalankan di Chrome (jika web sudah diaktifkan):

```bash
flutter create --platforms=web .
flutter run -d chrome
```
