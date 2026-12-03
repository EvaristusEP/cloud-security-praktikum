Praktikum 3 -- Cloud IAM (1): Identity Provider dan Federation
A. Menjalankan dan Mengonfigurasi Keycloak
1. Tujuan Praktikum
Praktikum ini bertujuan untuk memahami penggunaan Keycloak sebagai
Identity Provider (IdP) untuk mengelola identitas dan autentikasi
pengguna. Konfigurasi yang dilakukan meliputi menjalankan Keycloak,
membuat realm, membuat role, membuat user, mengatur role mapping, serta
mengaktifkan autentikasi multifaktor menggunakan OTP.
2. Menjalankan Container Keycloak
Keycloak dijalankan menggunakan Docker Desktop melalui terminal Ubuntu
(WSL2).
Perintah yang digunakan:
``` bash
docker run -d --name keycloak-tokonusa \
  -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin12345 \
  quay.io/keycloak/keycloak:latest start-dev
```
Memeriksa container:
``` bash
docker ps
```
Container Keycloak berhasil berjalan dan dapat diakses melalui port
`8080`.
Keycloak Container Running
![Keycloak Container](screenshots/keycloak-container-running.png)
3. Mengakses Keycloak Administration Console
Keycloak Administration Console dapat diakses melalui browser pada
alamat:
``` text
http://localhost:8080
```
Login menggunakan akun administrator yang digunakan saat menjalankan
container.
Keycloak Administration Console
![Keycloak Administration](screenshots/keycloak-admin-console.png)
4. Membuat Realm TokoNusa
Realm digunakan sebagai ruang untuk mengelola pengguna, role, dan
konfigurasi autentikasi. Pada praktikum ini, realm yang digunakan adalah
`tokonusa`.
Keycloak Realm TokoNusa
![Keycloak Realm TokoNusa](screenshots/keycloak-realm-tokonusa.png)
5. Membuat Role
Pada realm `tokonusa`, dibuat beberapa role untuk membedakan hak akses
pengguna.
Role yang dibuat:
Role       Keterangan
---
`admin`    Administrator
`cs`       Customer service
`gudang`   Bagian gudang
Selain role tersebut, Keycloak juga menampilkan beberapa role bawaan
seperti `offline_access` dan `uma_authorization`.
Keycloak Realm Roles
![Keycloak Realm Roles](screenshots/keycloak-realm-roles.png)
6. Membuat User
User dibuat melalui menu Users pada realm `tokonusa`.
Data user yang dibuat:
Atribut      Nilai
---
Username     `budi.admin`
Email        `budi.admin@tokonusa.local`
First name   `Budi`
Last name    `Admin`
Keycloak Users
![Keycloak Users](screenshots/keycloak-users.png)
7. Mengatur Role Mapping
Role mapping digunakan untuk memberikan role kepada user. Pada user
`budi.admin`, role `admin` telah ditambahkan. Keycloak juga menampilkan
`default-roles-tokonusa`.
Keycloak User Role Mapping
![Keycloak User Role](screenshots/keycloak-user-role-mapping.png)
8. Mengaktifkan Multi-Factor Authentication (MFA)
Akun `budi.admin` diminta melakukan konfigurasi OTP melalui tindakan
wajib Configure OTP. OTP digunakan sebagai lapisan autentikasi
tambahan selain username dan password.
Tahapan konfigurasi: 1. Login menggunakan akun `budi.admin`. 2. Ikuti
permintaan Configure OTP. 3. Hubungkan akun dengan aplikasi
authenticator yang mendukung TOTP. 4. Masukkan kode sekali pakai yang
dihasilkan aplikasi authenticator. 5. Klik Submit untuk
menyelesaikan konfigurasi.
QR code, secret key, dan kode OTP merupakan informasi rahasia. Informasi
tersebut tidak disertakan dalam dokumentasi maupun screenshot.
Keycloak OTP Configuration
![Keycloak OTP Configuration](screenshots/keycloak-configure-otp.png)
9. Memverifikasi Login Setelah OTP
Setelah konfigurasi OTP selesai, login kembali menggunakan akun
`budi.admin` dan selesaikan proses autentikasi. Halaman akun Keycloak
dapat dibuka setelah proses login berhasil.
Keycloak OTP Login Verified
![Keycloak OTP Login](screenshots/keycloak-otp-login-verified.png)
---
B. Hasil Praktikum
Keycloak berhasil dijalankan menggunakan Docker Desktop dan dapat
diakses melalui browser pada alamat `http://localhost:8080`.
Realm `tokonusa` berhasil dibuat. Di dalam realm tersebut tersedia role
`admin`, `cs`, dan `gudang`. User `budi.admin` juga berhasil dibuat dan
diberikan role `admin` melalui fitur role mapping.
Konfigurasi OTP/TOTP berhasil diselesaikan sehingga akun `budi.admin`
dapat digunakan untuk login dengan autentikasi tambahan.
---
C. Analisis
Keycloak berfungsi sebagai Identity Provider yang menyediakan
pengelolaan identitas dan autentikasi secara terpusat. Realm digunakan
untuk memisahkan konfigurasi suatu lingkungan, sedangkan role digunakan
untuk mengelompokkan hak akses pengguna.
Role mapping menghubungkan user dengan role yang sesuai. Dengan
demikian, hak akses dapat dikelola berdasarkan tugas pengguna, misalnya
administrator, customer service, dan bagian gudang.
Penggunaan OTP/TOTP menambahkan lapisan keamanan pada proses login.
Apabila username dan password diketahui pihak lain, autentikasi tambahan
tetap diperlukan untuk menyelesaikan proses masuk.
---
D. Kesimpulan
Pada praktikum ini, Keycloak berhasil dijalankan menggunakan Docker
Desktop dan dikonfigurasi sebagai Identity Provider untuk lingkungan
TokoNusa.
Realm `tokonusa` berhasil dibuat, role `admin`, `cs`, dan `gudang`
tersedia, serta user `budi.admin` berhasil dibuat dan diberikan role
`admin`. Konfigurasi OTP/TOTP juga berhasil diselesaikan dan login akun
dapat diverifikasi.
Praktikum ini memberikan pemahaman mengenai pengelolaan identitas
pengguna, pembagian hak akses menggunakan role, serta penerapan
autentikasi multifaktor untuk meningkatkan keamanan proses login.
