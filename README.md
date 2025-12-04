**RPL Pertemuan 3 – Implementasi MVC dengan Java & MySQL**

Repository ini berisi penerapan konsep MVC (Model–View–Controller) dalam Java menggunakan JDBC untuk koneksi database MySQL.
Program ini memungkinkan pengguna melakukan operasi CRUD (Create, Read, Update, Delete) terhadap data mahasiswa.

**Struktur MVC**

**1. Model – ModelMahasiswa**

Berfungsi menyimpan struktur data mahasiswa, meliputi:

id

npm

nama

semester

ipk

Model ini juga memiliki constructor dan getter-setter.

**2. Controller – MahasiswaController**

Mengatur logika program dan menjadi jembatan antara View dengan DAO.
Fungsi utama controller:

Menampilkan daftar mahasiswa

Menambah mahasiswa

Mengupdate mahasiswa

Menghapus mahasiswa

Mengecek koneksi database

Mengatur flow data ke View

Controller memanggil method milik MahasiswaDAO.

**3. DAO (Data Access Object) – MahasiswaDAO**

Bertanggung jawab penuh pada interaksi ke database MySQL.

Fitur DAO meliputi:

Menghubungkan Java dengan MySQL

Menambah data mahasiswa

Mengambil seluruh data mahasiswa

Mengupdate data berdasarkan ID

Menghapus data mahasiswa

Menutup koneksi

**4. View – MahasiswaView**

Berfungsi menampilkan menu ke pengguna dan menerima input dari Scanner.

Menu utama:

Tampilkan Semua Mahasiswa

Tambah Mahasiswa

Update Mahasiswa

Hapus Mahasiswa

Cek Koneksi Database

Keluar
