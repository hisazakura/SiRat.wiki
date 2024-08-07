Aplikasi ini didesain untuk mempermudah pembuatan rapor dengan sedikit merubah data dan memperbanyak otomasi. Walaupun begitu, aplikasi ini juga didesain untuk dapat diubah-ubah sehingga dapat dengan mudah mengikuti perubahan kurikulum.
Dalam pembuatan rapor, aplikasi mengandalkan tiga file utama yaitu file data, format, dan template. 
# File Template
File template adalah file yang berisi kondisi awal ketika rapor dibuat. Secara sederhana, template akan disalin dan ditempel di folder santri saat pengguna membuat rapor dengan template tersebut. Perlu dicatat bahwa mengubah file template TIDAK merubah file data yang telah dibuat.
# File Data
File data adalah file yang berisi nilai-nilai santri. File data berbentuk tabel dengan baris pertama merupakan judul kolom. File ini akan digunakan oleh file format sebagai sumber data untuk variabel yang ada di dalam file format.
# File Format
File format adalah file HTML yang mengandung variabel-variabel yang digunakan untuk membentuk rapor. Variabel akan mengambil nilai dari file data yang terasosiasi. 
## Variabel
File format mendukung variabel dengan menggunakan tanda kurung kurawal `{}` untuk menandai variabel yang akan diisi. Format pengambilan data dari spreadsheet adalah `{"Nama Sheet"."Judul Kolom"[baris]}`. Perlu dicatat bahwa perhitungan baris mulai dari 0 bukan 1.
### Contoh
Jika dalam spreadsheet terdapat sheet bernama `Identitas Santri` dengan tabel seperti berikut:

| **Nama**      | **Tempat Tanggal Lahir** | **Jenis Kelamin** | **Agama** | **Alamat**                     |
| ------------- | ------------------------ | ----------------- | --------- | ------------------------------ |
| Rehan Saputra | Pati, 26 Desember 2004   | Laki-Laki         | Islam     | Jl. Sitimulyo No.78, Sitimulyo |

Maka:
- Variabel `{"Identitas Santri"."Nama"[0]}` akan diubah menjadi `Rehan Saputra`
- Variabel `{"Identitas Santri"."Jenis Kelamin"[0]}` akan diubah menjadi `Laki-Laki`.
## Fungsi
Format rapor mendukung penggunaan fungsi yang memudahkan pengolahan data dari spreadsheet. Fungsi-fungsi ini digunakan dengan sintaks `{NAMAFUNGSI(variabel, argumen tambahan)}`. Berikut adalah beberapa fungsi yang didukung dan cara penggunaannya:

|Nama Fungsi|Keterangan|
|---|---|
|SUMACROSS|Menghitung jumlah nilai seluruh kelas. Fungsi ini mengumpulkan data dari semua santri dengan template yang sama.|
|AVGACROSS|Menghitung rata-rata nilai seluruh kelas. Fungsi ini juga mengumpulkan data dari semua santri dengan template yang sama.|
|SPELL|Mengubah angka menjadi teks terbilang (hanya mendukung bilangan cacah).|
|EQ|Mengubah nilai berdasarkan perbandingan. Mendukung 3 atau 4 argumen: (variabel, pembanding, nilai jika sama, nilai jika berbeda).|
|GRADE|Mengubah nilai angka menjadi nilai huruf (A, B, C, K).|
|REVERSE|Membalik urutan karakter dalam nilai.|
|ARABIC|Membalik nilai dan angka sesuai aturan penulisan bahasa Arab (khusus untuk halaman Yanbua).|
### Contoh
Misalnya, dalam spreadsheet terdapat sheet bernama `Muatan Unggulan 1` dengan tabel seperti berikut:

|Mapel|KKM|Nilai|
|---|---|---|
|Bahasa Arab|70|92|
|Praktik Wudhu|70|92|

Maka, penggunaan fungsi dalam format dapat dilakukan sebagai berikut:
- Variabel `{GRADE("Muatan Unggulan 1"."Nilai"[0])}` akan mengubah nilai menjadi `A`.
- Variabel `{EQ("Muatan Unggulan 1"."Nilai"[0],92,Lulus,Tidak Lulus)}` akan mengubah nilai menjadi `Lulus`.