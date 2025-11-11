# Aplikasi Form Input Data Mahasiswa

Aplikasi Flutter dengan desain modern dan clean yang mendemonstrasikan cara passing data antar halaman.

## Deskripsi Aplikasi

Aplikasi ini terdiri dari 2 halaman:

1. **Halaman Form Input** - Untuk mengisi data mahasiswa (Nama, NIM, Tahun Lahir)
2. **Halaman Display Data** - Untuk menampilkan data yang telah diinput

## Cara Kerja Passing Data dari Page 1 ke Page 2

### 1. Persiapan Data di Halaman Pertama (FormPage)

Di halaman pertama, kita menggunakan `TextEditingController` untuk menangkap input dari user:

```dart
final _namaController = TextEditingController();
final _nimController = TextEditingController();
final _tahunLahirController = TextEditingController();
```

### 2. Proses Passing Data dengan Navigator.push

Ketika tombol "Simpan" ditekan, data dikirim ke halaman kedua menggunakan `Navigator.push()`:

```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (context) => DisplayPage(
      nama: _namaController.text,
      nim: _nimController.text,
      tahunLahir: _tahunLahirController.text,
    ),
  ),
);
```

**Penjelasan:**
- `Navigator.push()` digunakan untuk berpindah ke halaman baru
- `MaterialPageRoute` mendefinisikan route atau jalur navigasi
- Di dalam `builder`, kita membuat instance `DisplayPage` dan **melewatkan data melalui constructor**
- Data yang dikirim: `_namaController.text`, `_nimController.text`, dan `_tahunLahirController.text`

### 3. Menerima Data di Halaman Kedua (DisplayPage)

Halaman kedua menerima data melalui constructor dengan parameter yang diperlukan:

```dart
class DisplayPage extends StatelessWidget {
  final String nama;
  final String nim;
  final String tahunLahir;

  const DisplayPage({
    super.key,
    required this.nama,
    required this.nim,
    required this.tahunLahir,
  });
  
  // ... build method untuk menampilkan data
}
```

**Penjelasan:**
- `DisplayPage` adalah `StatelessWidget` karena hanya menampilkan data yang sudah fix
- Parameter `nama`, `nim`, dan `tahunLahir` diterima melalui constructor
- Keyword `required` memastikan data harus dikirim saat membuat instance `DisplayPage`
- Data ini kemudian bisa langsung digunakan di dalam method `build()` untuk ditampilkan di UI

### 4. Kembali ke Halaman Pertama

Untuk kembali ke halaman sebelumnya, gunakan:

```dart
Navigator.pop(context);
```

## Konsep Penting

### Passing Data Melalui Constructor

Ini adalah cara paling sederhana dan umum untuk passing data di Flutter:

✅ **Kelebihan:**
- Sederhana dan mudah dipahami
- Type-safe (data memiliki tipe yang jelas)
- Cocok untuk data yang tidak terlalu kompleks

❌ **Keterbatasan:**
- Data hanya bisa diakses di halaman tujuan langsung
- Tidak cocok untuk data yang perlu diakses di banyak halaman

### Alternatif Metode Passing Data

Untuk aplikasi yang lebih kompleks, bisa menggunakan:
- **Named Routes dengan arguments**
- **State Management** (Provider, Riverpod, Bloc, dll)
- **Shared Preferences** (untuk data persistent)
- **Database** (SQLite, Hive, dll)

## Fitur UI Modern

Aplikasi ini menggunakan desain modern dengan berbagai fitur visual:

### 🎨 Design Elements
- **Gradient Background**: Menggunakan kombinasi warna Indigo → Purple → Pink yang smooth
- **Glass Morphism**: Card dengan background blur dan transparansi
- **Rounded Corners**: Semua elemen menggunakan border radius untuk tampilan yang lebih soft
- **Shadows & Elevation**: Box shadow yang natural untuk depth perception
- **Hero Animation**: Smooth transition icon antara halaman

### 🎯 UI Components
1. **Modern Form Fields**
   - Gradient icon container di setiap field
   - Filled background dengan subtle border
   - Focus state dengan color highlight
   - Proper spacing dan padding

2. **Gradient Buttons**
   - Button dengan gradient background
   - Shadow effect untuk depth
   - Ripple effect saat ditekan
   - Icon + Text combination

3. **Data Cards**
   - Card dengan gradient icon untuk setiap data
   - Typography hierarchy yang jelas
   - Subtle border dan background

### 🌈 Color Palette
- Primary: `#6366F1` (Indigo)
- Secondary: `#8B5CF6` (Purple)
- Accent: `#EC4899` (Pink)
- Background: White dengan subtle gray fills
- Text: Dark gray untuk contrast yang optimal

## Cara Menjalankan Aplikasi

1. Pastikan Flutter sudah terinstall
2. Clone atau download project ini
3. Buka terminal di folder project
4. Jalankan perintah:
   ```bash
   flutter pub get
   flutter run
   ```

## Struktur Kode

```
lib/
└── main.dart
    ├── MyApp (Root Widget)
    ├── FormPage (Halaman 1 - Form Input)
    └── DisplayPage (Halaman 2 - Tampil Data)
```
