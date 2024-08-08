SiRat merupakan aplikasi pembuat rapor TPQ otomatis dengan format yang dapat diubah-ubah. SiRat mengedepankan kenyamanan mengisi data rapor dengan mengotomasi pengisian data-data yang redundan.
# Meluncurkan Aplikasi
1. Pada folder instalasi, tekan dua kali file `Sirat.exe` untuk meluncurkan aplikasi.
2. Saat aplikasi berjalan, diharapkan terdapat 2 jendela yang terbuka, yaitu jendela `SiRat` dan jendela [[ChromeDriver]]. Jika jendela [[ChromeDriver]] tidak terbuka, maka kemungkinan [[ChromeDriver]] masih dalam tahap inisialisasi atau terdapat kesalahan. Baca [[Troubleshooting]].
3. Anda siap menggunakan aplikasi SiRat
# Menambah Santri Baru
1. Buka aplikasi SiRat
2. Pada bagian kiri bawah, tekan tombol `Tambah Santri Baru`
3. Sebuah jendela baru akan muncul. Isilah nama santri kemudian tekan tombol `Tambah Santri Baru`
4. Daftar santri akan diperbarui dengan santri baru
# Menambah Rapor Baru pada Santri
1. Buka aplikasi SiRat
2. Pilih santri pada daftar santri
3. Pada bagian kiri bawah, tekan tombol `Buat Rapor Baru`
4. Sebuah jendela baru akan muncul dengan daftar template rapor yang dapat dibuat. Pilih template rapor dan klik `Buat Rapor Baru`
5. Daftar santri akan diperbarui dengan rapor baru pada santri yang dipilih
# Melihat Pratinjau Rapor
1. Buka aplikasi SiRat
2. Pilih rapor pada daftar santri
3. Jika [[ChromeDriver]] aktif, maka panel tengah akan menampilkan pratinjau rapor secara otomatis.
# Mengubah Nilai Rapor
## Melalui SiRat
1. Buka aplikasi SiRat
2. Pilih rapor pada daftar santri
3. Pada bagian kanan bawah, tekan tombol `Buka File` 
4. File akan terbuka menggunakan aplikasi default untuk membuka file spreadsheet dan dapat diubah melalui aplikasi tersebut
## Secara Manual
1. Pada folder instalasi, buka folder `data`
2. Pada folder `data`, buka folder dengan nama santri yang ditujukan
3. Buka file spreadsheet rapor yang ingin diubah
# Mengekspor atau Print Rapor
## Melalui SiRat
1. Buka aplikasi SiRat
2. Pilih rapor pada daftar santri
3. Pada bagian kanan bawah, tekan tombol `Ekspor/Print Rapor`
4. Jika [[ChromeDriver]] aktif, maka file PDF rapor akan otomatis terbuka menggunakan aplikasi default untuk membuka file PDF dan dapat di-print melalui aplikasi tersebut
## Secara Manual
1. Buka aplikasi SiRat
2. Pilih rapor pada daftar santri
3. Buka folder instalasi tanpa menutup SiRat
4. Buka folder `format`
5. Pada folder `format`, cari nama rapor yang ingin di-print (biasanya diawali ~$)
6. Buka file tersebut menggunakan aplikasi browser yang dimiliki (seperti Chrome, Firefox, atau Microsoft Edge)
7. Print laman tersebut menggunakan browser
# Menambah atau Mengubah Template
Template adalah file spreadsheet awal yang digunakan saat membuat rapor. Template ini terdiri dari tabel-tabel yang terpisah dalam setiap sheet. Meskipun template dapat diisi secara bebas, penting untuk menjaga strukturnya agar memudahkan penyesuaian format jika terjadi perubahan. Lihat [[Cara Kerja Aplikasi Ini]].
1. Pada folder instalasi, buka folder `template`
2. Buka file spreadsheet template yang ingin diubah atau buat file spreadsheet baru jika ingin menambahkan
# Menambah atau Mengubah Format
Format adalah file HTML yang akan mengambil data dari spreadsheet untuk digunakan sebagai bentuk utama rapor. Format ini biasanya berisi variabel yang nantinya diisi dengan data dari spreadsheet. Lihat [[Cara Kerja Aplikasi Ini]].
1. Pada folder instalasi, buka folder `format`
2. Buka file HTML format yang ingin diubah atau buat file HTML baru jika ingin menambahkan
# Mengubah Rapor Jadi
Rapor yang sudah diekspor menjadi PDF akan sulit diubah, namun jika Anda ingin merubah rapor khusus satu santri terdapat cara alternatif yaitu dengan mengubah data dari HTML yang dibuat sebelum konversi menjadi PDF.
1. Buka aplikasi SiRat
2. Pilih rapor pada daftar santri
3. Buka folder instalasi tanpa menutup SiRat
4. Buka folder `format`
5. Pada folder `format`, cari nama rapor yang ingin diubah (biasanya diawali ~$)
6. Ubah rapor kemudian print menggunakan browser