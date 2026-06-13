# PRD Modul 1 - Auth & User Onboarding

## 1. Informasi Modul

**Nama Modul:** Auth & User Onboarding
**Produk:** Tarkeeb MVP v1.0
**Platform:** Website Mobile-First
**Stack:** Laravel + Blade + Tailwind CSS + Alpine.js + PostgreSQL
**Prioritas:** High
**Status:** Draft PRD Modul 1

---

## 1A. UI/UX Direction

Modul Auth & User Onboarding harus dirancang dengan pendekatan mobile-first.

### Prinsip UI

* Tampilan login, register, landing page, dashboard awal, dan modal Placement Test harus dioptimalkan untuk layar mobile.
* Desain tidak wajib optimal untuk desktop.
* Semua tombol utama harus mudah ditekan dengan jari.
* Form input harus memiliki ukuran yang nyaman untuk mobile.
* CTA utama harus terlihat jelas tanpa user harus berpikir terlalu lama.
* Layout menggunakan pola satu kolom.
* Hindari layout desktop seperti sidebar, tabel lebar, atau multi-column layout.

### Target Tampilan

Target utama tampilan adalah browser mobile dengan lebar layar sekitar:

```text
360px - 430px
```

### Perilaku Desktop

Jika user membuka website melalui desktop:

* Sistem tetap boleh menampilkan layout mobile.
* Tidak perlu membuat layout desktop khusus.
* Tampilan boleh dibatasi dalam container mobile-width di tengah layar.
* Desktop tidak menjadi prioritas UX pada MVP.

### Rekomendasi Developer

Developer disarankan menggunakan pendekatan:

```text
mobile-first CSS
```

dengan Tailwind CSS.

Contoh pendekatan layout:

```text
max-w-md mx-auto min-h-screen
```

Artinya halaman tetap terasa seperti aplikasi mobile meskipun dibuka melalui browser desktop.

---

## 2. Objective

Modul Auth & User Onboarding bertujuan untuk menyediakan alur awal pengguna dalam mengakses Tarkeeb, mulai dari landing page, registrasi, login, masuk ke dashboard, hingga diarahkan untuk mengikuti Placement Test sebelum dapat mengakses fitur pembelajaran.

Modul ini menjadi pintu masuk utama seluruh pengalaman belajar Tarkeeb.

---

## 3. User Role

### Guest

User yang belum login.

### Registered User

User yang sudah memiliki akun dan login ke sistem.

### Admin

User internal yang memiliki akses ke admin panel.

---

## 4. User Story

### US-001 - Register Manual

Sebagai guest, saya ingin membuat akun menggunakan nama, email, dan password agar saya dapat mengakses dashboard Tarkeeb.

### US-002 - Login Manual

Sebagai registered user, saya ingin login menggunakan email dan password agar saya dapat melanjutkan proses belajar.

### US-003 - Login dengan Google

Sebagai guest atau registered user, saya ingin login menggunakan akun Google agar proses masuk ke aplikasi lebih cepat.

### US-004 - Masuk Dashboard Setelah Register

Sebagai user baru, saya ingin langsung masuk ke dashboard setelah registrasi agar saya dapat melihat tampilan awal aplikasi.

### US-005 - Modal Placement Test

Sebagai user baru yang belum mengikuti Placement Test, saya ingin mendapatkan arahan untuk mengikuti Placement Test agar sistem dapat menentukan akses materi saya.

### US-006 - Pembatasan Akses Sebelum Placement Test

Sebagai sistem, saya ingin membatasi akses fitur belajar bagi user yang belum mengikuti Placement Test agar alur pembelajaran tetap sesuai dengan rancangan Tarkeeb.

---

## 5. User Flow

### 5.1 Flow Register Manual

```text id="bh9ndk"
Landing Page
↓
Klik Register
↓
Isi Nama, Email, Password
↓
Submit Register
↓
Validasi Data
↓
Akun Dibuat
↓
Login Otomatis
↓
Masuk Dashboard
↓
Modal Wajib Placement Test Muncul
```

---

### 5.2 Flow Login Manual

```text id="j6n34d"
Landing Page
↓
Klik Login
↓
Isi Email dan Password
↓
Submit Login
↓
Validasi Kredensial
↓
Masuk Dashboard
↓
Jika Belum Placement Test:
    Modal Placement Test Muncul
Jika Sudah Placement Test:
    Dashboard Normal Ditampilkan
```

---

### 5.3 Flow Login dengan Google

```text id="bw3vdi"
Landing Page
↓
Klik Login dengan Google
↓
Redirect ke Google
↓
User memilih akun Google
↓
Google mengirim data user
↓
Sistem mengecek email
↓
Jika email sudah terdaftar:
    Login user
Jika email belum terdaftar:
    Buat akun baru otomatis
↓
Masuk Dashboard
↓
Jika Belum Placement Test:
    Modal Placement Test Muncul
```

---

### 5.4 Flow Akses Menu Belajar Sebelum Placement Test

```text id="s0senf"
User Login
↓
Belum Placement Test
↓
User klik menu belajar / materi / quiz / community jika dibatasi
↓
Sistem menampilkan modal Placement Test
↓
User diarahkan klik tombol Mulai Placement Test
```

---

## 6. Functional Requirements

### FR-001 - Landing Page

Sistem harus menyediakan landing page yang dapat diakses oleh guest.

Landing page minimal menampilkan:

* Nama produk Tarkeeb
* Deskripsi singkat produk
* Preview fitur utama
* CTA Register
* CTA Login

---

### FR-002 - Register Manual

Sistem harus menyediakan fitur register menggunakan:

* Nama
* Email
* Password

Validasi:

* Nama wajib diisi
* Email wajib diisi
* Email harus valid
* Email harus unik
* Password wajib diisi
* Password minimal 8 karakter

Setelah register berhasil:

* User otomatis login
* User diarahkan ke dashboard
* Modal Placement Test muncul

---

### FR-003 - Login Manual

Sistem harus menyediakan fitur login menggunakan:

* Email
* Password

Jika email dan password valid:

* User masuk ke dashboard

Jika tidak valid:

* Sistem menampilkan pesan error

---

### FR-004 - Login dengan Google

Sistem harus menyediakan login menggunakan akun Google.

Jika email Google belum terdaftar:

* Sistem membuat akun baru
* Nama user diambil dari akun Google
* Email user diambil dari akun Google
* Password lokal boleh dikosongkan atau diisi random secara internal
* User otomatis login

Jika email Google sudah terdaftar:

* Sistem langsung login ke akun yang sesuai

---

### FR-005 - Dashboard Setelah Login

Setelah login, user diarahkan ke dashboard.

Dashboard untuk user yang belum placement test harus tetap dapat ditampilkan, tetapi akses belajar dibatasi.

Dashboard minimal menampilkan:

* Sapaan user
* Status Placement Test
* Tombol Mulai Placement Test
* Preview progress kosong
* Menu navigasi utama

---

### FR-006 - Modal Wajib Placement Test

Jika user belum mengikuti Placement Test, sistem harus menampilkan modal saat user masuk dashboard.

Isi modal:

```text id="hh9utx"
Selamat datang di Tarkeeb.

Sebelum mulai belajar, silakan ikuti Placement Test terlebih dahulu agar kami dapat menyesuaikan akses materi dengan kemampuan awal Anda.

[Mulai Test]
```

Modal memiliki tombol:

* Mulai Test

Tombol Mulai Test mengarahkan user ke halaman Placement Test.

---

### FR-007 - Pembatasan Akses Sebelum Placement Test

Jika user belum mengikuti Placement Test, sistem harus membatasi akses ke fitur belajar.

Menu yang dibatasi:

* Materi
* Bab
* Grammar Tree
* Quiz
* Assessment

Jika user klik menu tersebut, sistem menampilkan modal Placement Test.

---

### FR-008 - Status Placement Test User

Sistem harus menyimpan status apakah user sudah mengikuti Placement Test atau belum.

Contoh status:

```text id="txpvzc"
placement_test_completed = true / false
```

Default untuk user baru:

```text id="spk3ye"
false
```

Setelah Placement Test selesai:

```text id="jer19j"
true
```

---

### FR-009 - Logout

Sistem harus menyediakan fitur logout.

Setelah logout:

* Session user dihapus
* User diarahkan ke landing page atau halaman login

---

## 7. Business Rules

### BR-001 - Guest Tidak Bisa Mengakses Materi

Guest hanya dapat mengakses landing page dan preview fitur.

Guest tidak dapat mengakses:

* Dashboard
* Materi
* Grammar Tree
* Quiz
* Assessment
* Community

---

### BR-002 - User Baru Wajib Placement Test

Setiap user baru wajib mengikuti Placement Test sebelum dapat mengakses fitur belajar.

---

### BR-003 - Tidak Ada Verifikasi Email di MVP

Pada MVP v1, sistem tidak melakukan verifikasi email.

Email verification akan dipertimbangkan pada versi berikutnya.

---

### BR-004 - Google Login Diizinkan

User dapat register/login menggunakan akun Google.

---

### BR-005 - Placement Test Tidak Dapat Dilewati

User belum dapat memulai pembelajaran sebelum menyelesaikan Placement Test.

---

### BR-006 - Dashboard Tetap Dapat Diakses Sebelum Placement Test

User tetap dapat masuk dashboard setelah register/login, tetapi fitur pembelajaran akan terkunci sampai Placement Test selesai.

---

## 8. Edge Cases

### EC-001 - Email Sudah Terdaftar Saat Register Manual

Jika user register manual menggunakan email yang sudah terdaftar, sistem menampilkan pesan:

```text id="pqhwl9"
Email sudah digunakan.
```

---

### EC-002 - Login dengan Google Menggunakan Email yang Sudah Terdaftar Manual

Jika user sebelumnya register manual, lalu login menggunakan Google dengan email yang sama, sistem harus menghubungkan login Google ke akun yang sama.

---

### EC-003 - User Menutup Modal Placement Test

Jika user menutup modal Placement Test, dashboard tetap tampil, tetapi akses belajar tetap terkunci.

Jika user klik menu belajar, modal Placement Test muncul kembali.

---

### EC-004 - User Langsung Mengakses URL Materi

Jika user belum Placement Test dan mencoba membuka URL materi secara langsung, sistem harus mengalihkan atau menampilkan modal Placement Test.

---

### EC-005 - User Logout Sebelum Placement Test

Jika user logout sebelum Placement Test selesai, status placement_test_completed tetap false.

Saat login kembali, modal Placement Test muncul lagi.

---

### EC-006 - Google Login Gagal

Jika login Google gagal, sistem menampilkan pesan error dan mengarahkan user kembali ke halaman login.

---

## 9. Acceptance Criteria

### AC-001 - Register Manual Berhasil

Given user berada di halaman register
When user mengisi nama, email valid, dan password valid
Then akun berhasil dibuat
And user otomatis login
And user diarahkan ke dashboard
And modal Placement Test muncul

---

### AC-002 - Register Email Duplikat Ditolak

Given email sudah terdaftar
When user mencoba register dengan email tersebut
Then sistem menolak registrasi
And sistem menampilkan pesan error

---

### AC-003 - Login Manual Berhasil

Given user sudah memiliki akun
When user memasukkan email dan password yang benar
Then user berhasil login
And user diarahkan ke dashboard

---

### AC-004 - Login Manual Gagal

Given user memasukkan email atau password salah
When user submit login
Then sistem menolak login
And sistem menampilkan pesan error

---

### AC-005 - Login Google Berhasil untuk User Baru

Given user belum memiliki akun
When user login dengan Google
Then sistem membuat akun baru
And user otomatis login
And user diarahkan ke dashboard
And modal Placement Test muncul

---

### AC-006 - Login Google Berhasil untuk User Lama

Given user sudah memiliki akun dengan email yang sama
When user login dengan Google
Then sistem login ke akun yang sama
And tidak membuat akun duplikat

---

### AC-007 - Modal Placement Test Muncul untuk User Baru

Given user belum menyelesaikan Placement Test
When user masuk dashboard
Then sistem menampilkan modal Placement Test

---

### AC-008 - Menu Belajar Terkunci Sebelum Placement Test

Given user belum menyelesaikan Placement Test
When user klik menu materi, bab, quiz, atau assessment
Then sistem tidak membuka halaman tersebut
And sistem menampilkan modal Placement Test

---

### AC-009 - User Tidak Bisa Akses URL Materi Langsung

Given user belum menyelesaikan Placement Test
When user membuka URL materi langsung
Then sistem memblokir akses
And user diarahkan ke dashboard atau halaman Placement Test

---

### AC-010 - User Setelah Placement Test Tidak Melihat Modal

Given user sudah menyelesaikan Placement Test
When user masuk dashboard
Then modal Placement Test tidak muncul
And user dapat mengakses materi sesuai hak aksesnya

---

### AC-011 - Tampilan Mobile-First

Given user membuka halaman landing page, register, login, atau dashboard melalui perangkat mobile
When halaman ditampilkan
Then layout harus nyaman digunakan pada layar mobile
And tombol utama mudah ditekan
And form input mudah diisi
And konten tidak melebar melebihi layar

---

### AC-012 - Desktop Tidak Menjadi Prioritas

Given user membuka website melalui desktop
When halaman ditampilkan
Then sistem boleh tetap menampilkan layout mobile
And sistem tidak wajib menyediakan layout desktop khusus
And fitur tetap dapat digunakan untuk testing dasar

---

## 10. Out of Scope

Fitur berikut tidak masuk dalam Modul Auth & User Onboarding MVP:

* Verifikasi email
* Reset password via email
* Two-factor authentication
* Login dengan Facebook
* Login dengan Apple
* Role permission kompleks
* Subscription check
* Payment-based access
* Profile customization lengkap
* Avatar upload
* Onboarding tutorial interaktif panjang

---

## 11. Data yang Dibutuhkan

Minimal data user yang dibutuhkan:

```text id="7n2frn"
id
name
email
password
google_id
placement_test_completed
competency_level
total_xp
current_level
current_streak
created_at
updated_at
```

Catatan:

Detail final struktur database akan dibahas pada dokumen Database Design.

---

## 12. Dependencies

Modul ini memiliki dependensi dengan:

* Modul Placement Test & Kompetensi
* Modul Dashboard
* Modul Learning Content
* Modul Role/Admin Panel

---

## 13. Notes for Developer

* Gunakan Laravel Auth sebagai fondasi.
* Google Login dapat menggunakan Laravel Socialite.
* Middleware diperlukan untuk mengecek status placement_test_completed.
* Middleware harus melindungi route pembelajaran.
* Dashboard tetap dapat diakses walaupun placement_test_completed masih false.
* Route materi, quiz, grammar tree, dan assessment harus dilindungi.
* Untuk MVP, email verification dimatikan.
