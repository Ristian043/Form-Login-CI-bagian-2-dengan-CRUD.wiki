# Membuat Aplikasi CRUD
***

### Aplikasi CRUD merupakan aplikasi yang dapat melakukan operasi (Create, Read, Update, dan Delete) data di basisdata.
### Pada minggu kemarin kita telah membuat Form Login Menggunakan CI yang mampu melakukan operasi Read dengan menampilkan isi dari tabel user pada database praktikum.
### Jadi kali ini kita hanya menambahkan operasi (Create, Update, dan Delete).
## Tugas kita saat ini:
### 1. Tambahkan link 'tambahdata'  untuk menampilkan form Menambahkan Data
### 2. Tambahkan peringatan (alert) "Apakah anda yakin untuk menghapus data?" ketika link Delete di klik seperti pada gambar di attachment 
### 3. Gabungkan dengan form login yang telah di kerjakan kemarin, setelah login berhasil, akan membuka halaman tampilan daftar user.

### Pertama kita buka aplikasi editor sublime text dan buka folder yang telah kita buat kemarin, namun saya memutuskan membuat yang baru dengan menyamakan isi dari aplikasi kemarin karena kemarin form login dengan ci sekarang dengan crud, nyalakan server lokal dengan mengaktifkan xampp dan mengetik di command line cd c:\xampp\htdocs\login-crud, kemudian c:\xampp\php\php spark serve

# A. Menambahkan Data Baru(Create)
### Untuk menambahkan data baru, kita akan membuat sebuah view dan fungsi baru pada
Contoller User.
## 1. Membuat file view dengan nama "view_tambah_data.php" yang berlokasi di "app/Views"
### ![1](https://user-images.githubusercontent.com/62328072/87669793-c60e3e00-c798-11ea-80a1-1906ebe98675.png)
## 2. Menambahkan fungsi "tambahdata" dan "save" pada controller "User.php" yang berlokasi di "app/Controllers"
### ![2](https://user-images.githubusercontent.com/62328072/87670340-c3601880-c799-11ea-8e93-7eddbd58700c.JPG)
## 3. Menambahkan fungsi saveUser pada file "M_user.php" yang berlokasi di "app/Models"
### ![3](https://user-images.githubusercontent.com/62328072/87671024-dde6c180-c79a-11ea-8810-394422cc6926.JPG)

# B. Update Data(Update)
## 1. Untuk mengupdate data, kita akan menambahkan link untuk memanggil form edit ke masing-masing baris data yang ditampilkan pada file "user_view.php" yang berlokasi di "app/Views"
### ![4](https://user-images.githubusercontent.com/62328072/87672897-decd2280-c79d-11ea-9565-121b3e050aa9.JPG)
## Link yang di tambahkan pada <a href untuk memanggil fungsi edit di controller user dengan parameter user_id
## 2. Kemudian kita menambahkan fungsi "edit" dan "update" di controller User. Fungsi edit untuk menampilkan form untuk mengedit data, dan fungsi update untuk mengupdate data dari form ke database.
### ![5](https://user-images.githubusercontent.com/62328072/87673273-7a5e9300-c79e-11ea-9977-0138808a1fba.JPG)
## 3. Selanjutnya kita membuat view "user_view_edit.php" untuk form edit data user
### ![6](https://user-images.githubusercontent.com/62328072/87674032-a29ac180-c79f-11ea-831d-a03357d6bcc1.jpg)
### ![6 2](https://user-images.githubusercontent.com/62328072/87674183-dd9cf500-c79f-11ea-8860-488e1270c62f.JPG)
## 4. Kemudian kita menambahkan fungsi "updateUser" pada "M_user.php" untuk dipanggil dari controller User ketika mengupdate data ke database.
### ![7](https://user-images.githubusercontent.com/62328072/87674401-25238100-c7a0-11ea-99cc-80812eb49121.JPG)

# C. Menghapus Data(Delete)
## 1. pertama kita menambahkan link untuk aksi "Delete" di tampilan utama "user_view.php"
### ![8](https://user-images.githubusercontent.com/62328072/87674815-babf1080-c7a0-11ea-89c4-177c48d103c6.JPG)
## 2. Kemudian pada "controller" User kita menambahkan fungsi "delete"
### ![9](https://user-images.githubusercontent.com/62328072/87675044-11c4e580-c7a1-11ea-8d20-0121c3d6e935.JPG)
## 3. Terakhir kita menambahkan fungsi "deleteUser" pada "M_user.php" untuk menghapus user berdasarkan id yang
dipilih pada link
### ![10](https://user-images.githubusercontent.com/62328072/87675231-4d5faf80-c7a1-11ea-8e44-9471a42b3378.JPG)

## selanjutnya kita masuk ke tahap penyelesaian tugas yang ada di atas:

## 1. Tambahkan link 'tambahdata'  untuk menampilkan form Menambahkan Data
### ![t1](https://user-images.githubusercontent.com/62328072/87677394-e7285c00-c7a3-11ea-9fbb-1a87fb039147.JPG)
### ![t2](https://user-images.githubusercontent.com/62328072/87677408-ea234c80-c7a3-11ea-9622-d01ff6e84731.JPG)
## sehingga tampilannya sebagai berikut:
### ![t3](https://user-images.githubusercontent.com/62328072/87677754-53a35b00-c7a4-11ea-8418-ff12ae90cb4b.JPG)
### ![t4](https://user-images.githubusercontent.com/62328072/87677867-72a1ed00-c7a4-11ea-9902-70ec11029e67.JPG)

## 2. Tambahkan peringatan (alert) "Apakah anda yakin untuk menghapus data?" ketika link Delete di klik seperti pada gambar di attachment
### ![t5](https://user-images.githubusercontent.com/62328072/87678549-4b97eb00-c7a5-11ea-8bcf-c08a076b15ff.JPG)
### ![t6](https://user-images.githubusercontent.com/62328072/87678956-c7923300-c7a5-11ea-8fd8-316e5db3c0b9.JPG)
### ![t7](https://user-images.githubusercontent.com/62328072/87679248-26f04300-c7a6-11ea-94c8-8ba2e76bdbe9.JPG)

## 3. Gabungkan dengan form login yang telah di kerjakan kemarin, setelah login berhasil, akan membuka halaman tampilan daftar user.
### ![t8](https://user-images.githubusercontent.com/62328072/87680294-6ff4c700-c7a7-11ea-87ad-735889620f97.JPG)
### ![t9](https://user-images.githubusercontent.com/62328072/87680304-7420e480-c7a7-11ea-9342-c0f947d220ef.JPG)
## dengan akun lainnya
### ![Capture](https://user-images.githubusercontent.com/62328072/87680660-e691c480-c7a7-11ea-831a-598bee9f9b5c.JPG)
### ![Capture1](https://user-images.githubusercontent.com/62328072/87680742-fc9f8500-c7a7-11ea-91e9-d21f7243cef7.JPG)

# Selesai :).....