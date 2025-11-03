<div align="center">
Made with ❤️ by Nurul Aisyah
</div>

## 👤 Profil Mahasiswa

| Atribut         | Keterangan            |
| --------------- | --------------------- |
| **Nama**        | Nurul Aisyah         |
| **NIM**         | 312310476             |
| **Kelas**       | TI.23.A.5             |
| **Mata Kuliah** | Pemrograman Visual |
| **Link Youtube** | https://youtu.be/VhA76W9E9sI |


# 📌 Tugas UTS
# 🍰 Cakecute — Deployment & Setup Guide

> Panduan instalasi & konfigurasi aplikasi **Cakecute**  
> Berbasis **IIS**, **MongoDB**, dan **SQL Server**

---

## 🧰 Prasyarat

Pastikan environment kamu sudah memiliki:

- **Windows + IIS (Internet Information Services)**
- **.NET Runtime / Hosting Bundle** (sesuai versi aplikasi)
- **Microsoft SQL Server + SSMS**
- **MongoDB**
- (Opsional) **Git** untuk clone project

---

#### ⚙️ 1. Setup Database

#### 🗄️ 2. SQL Server
Buat database baru atau restore dari file backup `.bak`:


#### 🌐 3. Deploy ke IIS
Buka IIS Manager

Tambahkan Application Pool

Name: CakecutePool

.NET CLR: sesuai versi aplikasi

Tambahkan Website / App

Physical path: C:\inetpub\wwwroot\cakecute

Binding: http — Port 8090

Gunakan App Pool: CakecutePool

Set permission folder (jalankan via Command Prompt Administrator):

bash
Salin kode
icacls "C:\inetpub\wwwroot\cakecute" /grant "IIS AppPool\CakecutePool":(OI)(CI)M /T
Jalankan website dan akses di browser:
👉 http://localhost:8090/app#/

#### 🗃️ 4. Backup & Restore
Jenis	Perintah
SQL Server	BACKUP DATABASE CakecuteDB TO DISK='C:\backup\Cakecute.bak'
MongoDB	mongodump --db cakecute_db -o C:\backup\

#### 🧾 5. Checklist Deploy
 .NET Hosting Bundle terinstall

 IIS App Pool & Site aktif (port 8090)

 Connection string sudah benar

 MongoDB & SQL Server aktif

 Aplikasi dapat diakses di
👉 http://localhost:8090/app#/

## 🖥️ Penjelasan Fungsi Setiap Tampilan UI Aplikasi

Berikut adalah penjelasan fungsi dari setiap tampilan (slide) pada aplikasi berbasis **MongoDB**, **SQL**, dan **IIS** yang berjalan di  
`http://localhost:8090/app#/`.

---

### 🖼️ 1. Halaman Login
<img width="1219" height="520" alt="image" src="https://github.com/user-attachments/assets/7cc75d59-3417-4ded-ae60-eb5882858a75" />


**Fungsi:**  
Halaman ini berfungsi sebagai **gerbang utama** bagi pengguna untuk masuk ke sistem.  
Pengguna harus memasukkan **username** dan **password** yang valid agar dapat mengakses aplikasi.  
Sistem akan memverifikasi kredensial ke database sebelum mengizinkan akses.

**Alur:**  
1. Pengguna membuka aplikasi di `http://localhost:8090/app#/`.
2. Mengisi kolom username dan password.
3. Jika benar → diarahkan ke halaman **Dashboard**.
4. Jika salah → muncul notifikasi “Username atau Password salah”.

---

### 🏠 2. Dashboard
<img width="1361" height="615" alt="image" src="https://github.com/user-attachments/assets/766eeb22-6acc-4ee4-8824-6aa78256fac1" />



**Fungsi:**  
Dashboard berfungsi sebagai **halaman utama setelah login berhasil**, tempat pengguna melihat ringkasan sistem dan mengakses menu lain.  
Dari sini, pengguna dapat masuk ke halaman **Role Management**, **User Management**, atau **Menu Management**.

**Alur:**  
- Sistem menampilkan menu navigasi di sidebar kiri.  
- Pengguna memilih modul yang ingin dikelola.  
- Biasanya admin akan masuk ke menu “Sistem Manager” untuk melakukan pengaturan.

---
### 👩‍💻 3. User Management
<img width="1023" height="528" alt="image" src="https://github.com/user-attachments/assets/37a70cda-170e-432f-b519-34f190562553" />

**Fungsi:**  
Digunakan untuk **mengelola data pengguna** sistem.  
Admin dapat membuat, mengedit, menonaktifkan, atau menghapus akun pengguna.

**Alur:**  
1. Admin menambahkan user baru dengan nama, email, password, dan role.  
2. Setiap user memiliki hak akses sesuai role yang dipilih.  
3. Admin dapat mencari dan memperbarui data user.  
4. User dapat dinonaktifkan tanpa dihapus permanen.

---

### ⚙️ 4. Role Management
<img width="1106" height="571" alt="image" src="https://github.com/user-attachments/assets/9ea5637a-e25b-425e-b496-32e3f50d5e29" />

**Fungsi:**  
Halaman ini digunakan untuk **mengatur peran (role)** di dalam sistem.  
Setiap role menentukan hak akses pengguna terhadap fitur tertentu.

**Alur:**  
1. Admin melihat daftar role yang sudah ada (misal: Admin, Developer, User).  
2. Dapat menambah role baru dan menentukan hak aksesnya.  
3. Role bisa diubah atau dihapus sesuai kebutuhan.  
4. Data role disimpan di database agar sistem tahu batas akses tiap pengguna.

---

### 🧩 5. Menu Management
<img width="1096" height="568" alt="image" src="https://github.com/user-attachments/assets/848e6bb8-517a-41b5-b95d-488c9c959c37" />

**Fungsi:**  
Berfungsi untuk **mengatur struktur menu aplikasi**, termasuk urutan, ikon, warna, dan hubungan antar menu (parent–child).

**Alur:**  
1. Sistem menampilkan daftar menu yang sudah ada.  
2. Admin dapat menambah menu baru (misal: Dashboard, Laporan, Pengaturan).  
3. Menentukan menu induk dan anak sesuai hierarki.  
4. Mengedit atau menghapus menu yang tidak diperlukan.

---

### 🧾 6. Menu Editor
<img width="1102" height="576" alt="image" src="https://github.com/user-attachments/assets/1c4cae3c-4238-4cb7-b72b-d14283a8bf4b" />

**Fungsi:**  
Digunakan untuk **menambahkan atau mengedit menu** dari halaman Menu Management.  
Merupakan **form input lanjutan** untuk menentukan detail menu seperti ikon, warna, dan status aktif.

**Alur:**  
1. Admin mengisi nama menu dan memilih ikon serta warna.  
2. Jika menu memiliki induk, dapat dipilih dari dropdown Parent Menu.  
3. Mengatur apakah menu aktif atau tidak.  
4. Setelah disimpan, menu baru langsung muncul di daftar Menu Management.

---

### 🔄 Alur Keseluruhan Sistem UI
1. **Login** → Akses awal pengguna ke sistem.  
2. **Dashboard** → Pusat navigasi utama.  
3. **User Management** → Atur data akun pengguna.
4. **Role Management** → Atur hak akses pengguna.   
5. **Menu Management** → Atur struktur navigasi aplikasi.  
6. **Menu Editor** → Tambah atau ubah menu baru.

---

<div align="center">
Made with ❤️ by Nurul Aisyah
</div>

📘 **Kesimpulan:**  
Semua tampilan saling terhubung dan membentuk sistem manajemen berbasis web yang terstruktur.  
Dengan pembagian halaman yang jelas, admin dapat dengan mudah mengatur pengguna, role, dan navigasi aplikasi secara efisien.

