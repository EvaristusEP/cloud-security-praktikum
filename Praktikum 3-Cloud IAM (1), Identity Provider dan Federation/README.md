Praktikum 3 -- Cloud IAM (1): Identity Provider dan Federation
1. Tujuan Praktikum
Praktikum ini menggunakan Keycloak sebagai Identity Provider (IdP) untuk
mengelola identitas dan akses pengguna. Kegiatan yang dilakukan meliputi
menjalankan Keycloak, membuat realm dan role, membuat user, memetakan
role ke user, serta mengaktifkan autentikasi multifaktor (MFA)
menggunakan OTP/TOTP.
2. Lingkungan Praktikum
- Sistem operasi: Windows dengan WSL2 Ubuntu dan Docker Desktop
- Direktori kerja: ~/cloudsecurity
- Identity Provider: Keycloak 26.8.2
- URL Keycloak: http://localhost:8080
- Realm: tokonusa
3. Menjalankan Keycloak
Container dijalankan dalam mode development dengan perintah:
docker run -d --name keycloak-tokonusa \
  -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin12345 \
  quay.io/keycloak/keycloak:latest start-dev
Memeriksa container dan log:
docker ps --filter name=keycloak-tokonusa
docker logs --tail 30 keycloak-tokonusa
Buka Keycloak melalui http://localhost:8080.
Kredensial bootstrap di atas digunakan untuk praktikum lokal. Jangan
gunakan kata sandi contoh ini pada layanan produksi.

4. Konfigurasi Realm
Realm yang digunakan adalah tokonusa. Realm merupakan ruang terpisah
untuk mengelola pengguna, role, dan konfigurasi autentikasi.

Bukti: screenshots/keycloak-realm-tokonusa.png
5. Membuat Role
Role yang dibuat pada realm tokonusa:

  Role       Keterangan
  admin    Administrator
cs       Customer service
gudang   Bagian gudang

Keycloak juga menampilkan role bawaan seperti offline_access dan
uma_authorization; keduanya bukan role khusus yang dibuat untuk
pembagian tugas TokoNusa.

Bukti: screenshots/keycloak-realm-roles.png
6. Membuat User dan Role Mapping
User yang dibuat:

  Atribut      Nilai
  Username     budi.admin
Email        budi.admin@tokonusa.local
First name   Budi
Last name    Admin

Pada tab Role mapping, user budi.admin terlihat memiliki role
admin dan default-roles-tokonusa.

Bukti: - screenshots/keycloak-users.png -
screenshots/keycloak-user-role-mapping.png
7. Mengaktifkan MFA dengan OTP/TOTP
Akun budi.admin diminta melakukan konfigurasi OTP melalui tindakan
wajib Configure OTP. Pengaturan dilakukan dengan aplikasi
authenticator yang mendukung TOTP, misalnya Google Authenticator atau
Microsoft Authenticator.

Tahapan: 1. Masuk menggunakan akun budi.admin. 2. Ikuti permintaan
Configure OTP. 3. Tambahkan akun Keycloak ke aplikasi authenticator
dengan memindai QR code atau menggunakan metode alternatif yang
disediakan Keycloak. 4. Masukkan kode sekali pakai dari aplikasi
authenticator. 5. Kirim konfigurasi untuk menyelesaikan pendaftaran OTP.

Jangan menyertakan QR code, secret key, atau kode OTP pada README
maupun screenshot. Informasi tersebut bersifat rahasia.

Bukti: screenshots/keycloak-configure-otp.png
8. Verifikasi Login
Setelah OTP dikonfigurasi, lakukan login kembali menggunakan akun
budi.admin dan selesaikan verifikasi sesuai alur Keycloak. Halaman
akun Keycloak dan tampilan sesi aktif menjadi bukti bahwa login
berhasil.

Bukti: screenshots/keycloak-otp-login-verified.png
9. Daftar Screenshot
Simpan screenshot pada folder screenshots/ di dalam folder praktikum.
No. Bukti                             Nama file

  1 Container Keycloak berjalan       `keycloak-container-running.png`
  2 Keycloak Administration Console   `keycloak-admin-console.png`
  3 Realm `tokonusa`                  `keycloak-realm-tokonusa.png`
  4 Daftar role realm                 `keycloak-realm-roles.png`
  5 Daftar user                       `keycloak-users.png`
  6 Role mapping user                 `keycloak-user-role-mapping.png`
  7 Pengaturan OTP                    `keycloak-configure-otp.png`
  8 Login berhasil setelah OTP        `keycloak-otp-login-verified.png`
10. Hasil Praktikum
Keycloak berhasil dijalankan secara lokal menggunakan Docker. Realm
tokonusa berhasil dibuat, role admin, cs, dan gudang tersedia,
serta user budi.admin berhasil dibuat dan diberi role admin.
Pengguna juga menyelesaikan konfigurasi OTP/TOTP dan berhasil masuk
kembali ke halaman akun Keycloak.

Keycloak digunakan sebagai Identity Provider untuk pengelolaan identitas
dan autentikasi. Pembuatan realm, role, user, pemetaan role, dan OTP
telah dipraktikkan. Konfigurasi federasi dengan Identity Provider
eksternal tidak dicatat sebagai langkah yang telah dilakukan dalam
dokumentasi ini.
11. Kesimpulan
Keycloak menyediakan pengelolaan identitas terpusat melalui realm, user,
dan role. Role mapping membantu mengatur hak akses pengguna, sedangkan
OTP/TOTP menambahkan lapisan verifikasi saat autentikasi. Praktikum ini
menunjukkan alur dasar penggunaan Keycloak sebagai Identity Provider
pada lingkungan lokal.
