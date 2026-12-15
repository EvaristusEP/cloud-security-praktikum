# Praktikum 3 – Cloud IAM (1): Identity Provider dan Federation

## A. Menjalankan dan Mengonfigurasi Keycloak

### 1. Tujuan Praktikum

Praktikum ini bertujuan untuk memahami konsep Identity and Access Management (IAM) menggunakan Keycloak sebagai Identity Provider (IdP). Keycloak digunakan untuk mengelola identitas pengguna, realm, role, serta autentikasi tambahan menggunakan One-Time Password (OTP).

### 2. Menjalankan Container Keycloak

Keycloak dijalankan menggunakan Docker Desktop melalui terminal Ubuntu (WSL2).

Perintah yang digunakan:

```bash
docker run -d --name keycloak-tokonusa \
  -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin12345 \
  quay.io/keycloak/keycloak:latest start-dev
```

Memeriksa container:

```bash
docker ps
```

Container `keycloak-tokonusa` berhasil berjalan dengan status `Up` dan port `8080` dipetakan ke host.

**Keycloak Container Running**

![Keycloak Container Running](screenshots/keycloak-container-running.png)

### 3. Mengakses Keycloak Administration Console

Keycloak Administration Console dapat diakses melalui browser pada alamat:

```text
http://localhost:8080
```

Login menggunakan akun administrator awal yang dibuat melalui konfigurasi environment container:

- Username: `admin`
- Password: `admin12345`

Setelah berhasil login, halaman Administration Console digunakan untuk mengelola konfigurasi Keycloak.

**Keycloak Administration Console**

![Keycloak Administration Console](screenshots/keycloak-admin-console.png)

### 4. Membuat Realm TokoNusa

Realm digunakan untuk memisahkan pengelolaan identitas dan konfigurasi autentikasi suatu aplikasi atau organisasi. Pada praktikum ini dibuat realm bernama `tokonusa`.

Realm `tokonusa` menjadi ruang pengelolaan pengguna dan role untuk simulasi sistem TokoNusa.

**Keycloak Realm TokoNusa**

![Keycloak Realm TokoNusa](screenshots/keycloak-realm-tokonusa.png)

---

## B. Mengelola Role dan Pengguna

### 1. Membuat Role

Role digunakan untuk membedakan hak akses pengguna berdasarkan tanggung jawabnya di dalam sistem. Pada realm `tokonusa`, role yang disiapkan adalah:

| No. | Role | Keterangan |
|---|---|---|
| 1 | `admin` | Administrator yang memiliki hak pengelolaan sistem. |
| 2 | `gudang` | Pengguna dengan tanggung jawab pada aktivitas gudang. |
| 3 | `cs` | Pengguna dengan tanggung jawab layanan pelanggan. |

Role tersebut dibuat melalui menu **Realm roles** pada Keycloak.

**Keycloak Realm Roles**

![Keycloak Roles](screenshots/keycloak-realm-roles.png)

### 2. Membuat Pengguna

Pengguna dibuat melalui menu **Users** pada realm `tokonusa`.

Akun pengguna yang dibuat untuk praktikum:

| Atribut | Nilai |
|---|---|
| Username | `budi.admin` |
| Email | `budi.admin@tokonusa.local` |
| First name | `Budi` |
| Last name | `Admin` |

Akun `budi.admin` digunakan sebagai contoh pengguna administrator pada sistem TokoNusa.

**Keycloak Users**

![Keycloak Users](screenshots/keycloak-users.png)

### 3. Menghubungkan Pengguna dengan Role

Setelah akun pengguna dibuat, role diberikan melalui tab **Role mapping** pada detail pengguna.

Pengguna `budi.admin` diberikan role `admin` agar akun tersebut memiliki peran administrator pada realm `tokonusa`.

**Keycloak User Role Mapping**

![Keycloak User Role Mapping](screenshots/keycloak-user-role-mapping.png)

---

## C. Mengaktifkan Multi-Factor Authentication (MFA)

### 1. Konfigurasi OTP

Keycloak menyediakan autentikasi tambahan menggunakan One-Time Password (OTP). OTP menambahkan faktor autentikasi selain username dan password.

Pada akun `budi.admin`, tindakan **Configure OTP** diaktifkan melalui pengaturan pengguna. Saat pengguna melakukan autentikasi, Keycloak meminta pengguna menghubungkan aplikasi authenticator.

Aplikasi authenticator yang dapat digunakan antara lain:

- Google Authenticator
- Microsoft Authenticator
- FreeOTP

QR Code dan secret key OTP bersifat rahasia dan tidak dicantumkan dalam dokumentasi.

### 2. Menyelesaikan Pengaturan OTP

Pengguna memindai QR Code menggunakan aplikasi authenticator, kemudian memasukkan kode OTP yang dihasilkan untuk menyelesaikan konfigurasi.

Setelah konfigurasi berhasil, pengguna dapat melanjutkan proses login dengan faktor autentikasi tambahan tersebut.

**Keycloak OTP Login Verification**

![Keycloak OTP Login Verification](screenshots/keycloak-otp-login-verified.png)

### 3. Memeriksa Aktivitas Perangkat

Keycloak menyediakan halaman **Device activity** pada Account Console untuk melihat sesi perangkat yang sedang atau pernah digunakan untuk mengakses akun.

Halaman ini dapat digunakan untuk memeriksa aktivitas sesi dan mengenali perangkat yang tidak dikenal.

---

## D. Kesimpulan

Pada praktikum ini, Keycloak berhasil dijalankan menggunakan Docker Desktop dan diakses melalui browser pada `http://localhost:8080`. Realm `tokonusa` dibuat sebagai ruang pengelolaan identitas untuk simulasi sistem TokoNusa.

Role `admin`, `gudang`, dan `cs` disiapkan untuk membedakan hak akses pengguna. Akun `budi.admin` dibuat dan diberikan role `admin`. Selain itu, konfigurasi OTP diterapkan sebagai faktor autentikasi tambahan pada akun pengguna.

Praktikum ini memberikan pemahaman mengenai fungsi Keycloak sebagai Identity Provider, pengelolaan identitas dan role, serta pentingnya Multi-Factor Authentication untuk meningkatkan keamanan proses login.

**Catatan:** Bagian Identity Provider dan pengelolaan identitas lokal telah didokumentasikan berdasarkan konfigurasi yang dilakukan. Konfigurasi federation dengan Identity Provider eksternal tidak dinyatakan selesai pada dokumentasi ini.
