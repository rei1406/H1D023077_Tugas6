# Aplikasi Form Input Data Mahasiswa

## Identitas
Nama        : Eko Susilo  
NIM         : H1D23077  
Shift awal  : B  
Shift baru  : D  

## Cara Kerja Passing Data Antar Halaman

Aplikasi ini mengirim data dari halaman pertama (FormPage) ke halaman kedua (DisplayPage) menggunakan **constructor parameter**. Pertama, data dari form input (Nama, NIM, Tahun Lahir) diambil menggunakan `TextEditingController`. Kemudian saat tombol "Simpan" ditekan, data tersebut dikirim melalui `Navigator.push()` dengan melewatkan parameter ke constructor `DisplayPage`. Di halaman kedua, class `DisplayPage` menerima data melalui constructor dengan parameter `required` (nama, nim, tahunLahir), sehingga data dapat langsung ditampilkan di UI. Metode ini sederhana, type-safe, dan cocok untuk passing data sederhana antar 2 halaman.

![Tampilan Halaman 1](./ss_tugas_6_halaman1.jpg)
![Tampilan Halaman 2](./ss_tugas_6_halaman2.jpg)