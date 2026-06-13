# PRD Modul 8 - Admin Panel / CMS

## 1. Informasi Modul

**Nama Modul:** Admin Panel / CMS
**Produk:** Tarkeeb MVP v1.0
**Platform:** Website Admin Desktop-First
**Stack:** Laravel + Filament + PostgreSQL
**Prioritas:** High
**Status:** Draft PRD Modul 8

---

## 2. Objective

Modul Admin Panel / CMS bertujuan untuk menyediakan sistem pengelolaan internal agar admin dan tim materi dapat mengelola seluruh sumber daya aplikasi Tarkeeb tanpa harus bergantung penuh kepada programmer.

CMS digunakan untuk mengelola:

* User
* Tier
* Bab
* Materi
* Contoh kalimat
* Grammar Tree
* Placement Test
* Quiz materi
* Assessment akhir bab
* Community Q&A
* Tag
* Badge kontribusi
* Konfigurasi XP dan level jika diperlukan

Modul ini penting karena Tarkeeb sangat bergantung pada kualitas konten. Tanpa CMS, setiap perubahan materi, contoh, soal, dan Grammar Tree harus dilakukan langsung melalui database atau kode, yang tidak efisien untuk pengembangan dan validasi MVP.

---

## 3. UI/UX Direction

Admin Panel / CMS Tarkeeb dirancang dengan pendekatan desktop-first.

### Prinsip UI CMS

* CMS dioptimalkan untuk laptop dan desktop.
* CMS tidak wajib optimal untuk mobile.
* CMS boleh menggunakan tampilan tabel, filter, form panjang, tab, dan layout multi-column.
* CMS harus mengutamakan efisiensi input dan pengelolaan data.
* CMS tidak perlu mengikuti tampilan mobile-first frontend user.
* CMS menggunakan Filament sebagai admin panel Laravel.

### Alasan Desktop-First

CMS digunakan untuk mengelola data kompleks seperti:

* Materi panjang
* Banyak contoh kalimat
* Data kata per kata dalam Grammar Tree
* Soal dan pilihan jawaban
* Relasi antar kata
* Moderasi community

Aktivitas tersebut jauh lebih nyaman dilakukan menggunakan laptop atau desktop dibanding smartphone.

---

## 4. User Role CMS

### 4.1 Super Admin

Role tertinggi yang memiliki akses ke seluruh fitur CMS.

Hak akses:

* Mengelola user
* Mengelola role admin
* Mengelola seluruh konten
* Mengelola community
* Mengelola badge
* Mengelola konfigurasi sistem

---

### 4.2 Admin Konten / Tim Materi

Role yang bertugas mengelola konten pembelajaran.

Hak akses:

* Mengelola tier
* Mengelola bab
* Mengelola materi
* Mengelola contoh kalimat
* Mengelola Grammar Tree
* Mengelola Placement Test
* Mengelola quiz dan assessment

---

### 4.3 Moderator Community

Role yang bertugas menjaga community.

Hak akses:

* Melihat pertanyaan community
* Menyembunyikan pertanyaan
* Menghapus pertanyaan
* Melihat jawaban
* Menyembunyikan jawaban
* Menghapus jawaban
* Mengelola tag community jika diberi izin

---

## 5. User Story

### US-001 - Login ke CMS

Sebagai admin, saya ingin login ke CMS agar saya dapat mengelola data aplikasi.

### US-002 - Mengelola Materi

Sebagai tim materi, saya ingin membuat dan mengedit materi agar konten pembelajaran dapat diperbarui.

### US-003 - Mengelola Grammar Tree

Sebagai tim materi, saya ingin mengelola data Grammar Tree agar contoh kalimat dapat dianalisis secara visual oleh user.

### US-004 - Mengelola Soal

Sebagai tim materi, saya ingin mengelola soal Placement Test, quiz, dan assessment agar evaluasi user sesuai dengan kurikulum.

### US-005 - Mengelola Community

Sebagai moderator, saya ingin menyembunyikan atau menghapus konten community yang tidak sesuai agar community tetap relevan dan aman.

### US-006 - Mengelola Badge

Sebagai admin, saya ingin mengelola badge kontribusi agar sistem apresiasi community dapat disesuaikan.

### US-007 - Melihat Data User

Sebagai admin, saya ingin melihat data user agar saya dapat memantau pengguna aplikasi.

---

## 6. Scope CMS MVP

### Masuk MVP

CMS MVP mencakup pengelolaan:

1. Admin login
2. User
3. Tier
4. Bab
5. Materi
6. Example / contoh
7. Grammar Tree / example word
8. Placement Test question
9. Quiz
10. Question
11. Community question
12. Community answer
13. Tag community
14. Badge community
15. Basic XP/level configuration jika diperlukan

---

### Tidak Masuk MVP

Fitur berikut tidak masuk CMS MVP:

1. Analytics kompleks
2. Dashboard statistik mendalam
3. Audit log lengkap
4. Approval workflow bertingkat
5. Versioning konten
6. Preview konten real-time yang kompleks
7. Drag and drop Grammar Tree builder kompleks
8. Export/import massal
9. Multi-tenant admin
10. Payment/subscription management

---

## 7. Struktur Navigasi CMS

Struktur menu CMS yang disarankan:

```text
Dashboard
├── User Management
│   └── Users
│
├── Learning Content
│   ├── Tiers
│   ├── Chapters
│   ├── Lessons
│   ├── Examples
│   └── Grammar Nodes
│
├── Placement Test
│   └── Placement Questions
│
├── Quiz & Assessment
│   ├── Quizzes
│   └── Questions
│
├── Community
│   ├── Questions
│   ├── Answers
│   └── Tags
│
├── Gamification
│   ├── Badges
│   └── Level Rules
│
└── Settings
```

Catatan:

Untuk MVP, struktur menu dapat disederhanakan sesuai prioritas implementasi.

---

## 8. User Flow CMS

### 8.1 Flow Admin Login

```text
Admin membuka URL CMS
↓
Admin mengisi email dan password
↓
Sistem validasi akun admin
↓
Admin masuk ke dashboard CMS
```

---

### 8.2 Flow Tim Materi Membuat Materi

```text
Admin login ke CMS
↓
Buka menu Lessons
↓
Klik Create Lesson
↓
Pilih Chapter
↓
Isi judul materi
↓
Isi konten materi
↓
Atur urutan materi
↓
Atur XP reward
↓
Set status publish
↓
Save
```

---

### 8.3 Flow Tim Materi Membuat Example dan Grammar Tree

```text
Admin login ke CMS
↓
Buka menu Examples
↓
Buat example baru
↓
Pilih lesson induk
↓
Isi teks Arab
↓
Isi terjemahan
↓
Save
↓
Buka Grammar Nodes
↓
Tambahkan kata per kata
↓
Isi arti, kedudukan, i'rab, relasi, dan alasan
↓
Save
```

---

### 8.4 Flow Tim Materi Membuat Quiz

```text
Admin login ke CMS
↓
Buka menu Quizzes
↓
Buat quiz baru
↓
Pilih tipe quiz
↓
Hubungkan ke lesson atau chapter
↓
Isi judul, passing score, dan XP reward
↓
Save
↓
Buka Questions
↓
Tambahkan soal dan pilihan jawaban
↓
Tentukan jawaban benar
↓
Aktifkan soal
```

---

### 8.5 Flow Moderator Menyembunyikan Konten Community

```text
Moderator login ke CMS
↓
Buka menu Community Questions / Answers
↓
Cari konten yang bermasalah
↓
Klik Hide / Delete
↓
Konten tidak tampil kepada user biasa
```

---

## 9. Functional Requirements

### FR-001 - Admin Login

CMS harus memiliki halaman login khusus admin.

Admin login menggunakan:

* Email
* Password

Hanya user dengan role admin yang boleh mengakses CMS.

---

### FR-002 - CMS Dashboard

CMS harus memiliki dashboard awal.

Untuk MVP, dashboard cukup menampilkan ringkasan sederhana seperti:

* Jumlah user
* Jumlah materi
* Jumlah pertanyaan community
* Jumlah quiz

Dashboard statistik kompleks tidak wajib.

---

### FR-003 - Mengelola User

CMS harus menyediakan fitur melihat dan mengelola user.

Admin dapat:

* Melihat daftar user
* Melihat detail user
* Melihat email user
* Melihat status Placement Test
* Melihat kompetensi user
* Melihat total XP
* Melihat level user
* Melihat tanggal registrasi
* Menonaktifkan user jika diperlukan

Untuk MVP, admin tidak perlu mengedit seluruh data belajar user secara bebas kecuali benar-benar diperlukan.

---

### FR-004 - Mengelola Tier

CMS harus menyediakan fitur pengelolaan tier.

Admin dapat:

* Membuat tier
* Mengedit tier
* Mengatur urutan tier
* Mengaktifkan/nonaktifkan tier

Field minimal:

* Nama tier
* Slug
* Deskripsi
* Urutan
* Status aktif

---

### FR-005 - Mengelola Chapter / Bab

CMS harus menyediakan fitur pengelolaan bab.

Admin atau tim materi dapat:

* Membuat bab
* Mengedit bab
* Menentukan tier induk
* Mengatur urutan bab
* Mengisi deskripsi
* Mengatur status publish
* Menonaktifkan bab

Field minimal:

* Tier
* Judul bab
* Slug
* Deskripsi
* Urutan
* Status publish

---

### FR-006 - Mengelola Lesson / Materi

CMS harus menyediakan fitur pengelolaan materi.

Admin atau tim materi dapat:

* Membuat materi
* Mengedit materi
* Menentukan bab induk
* Mengisi konten materi
* Mengatur urutan materi
* Mengatur XP reward
* Mengatur status publish

Field minimal:

* Chapter
* Judul materi
* Slug
* Konten
* Urutan
* XP reward
* Status publish

---

### FR-007 - Rich Text / Markdown Editor Materi

CMS harus menyediakan editor untuk mengisi konten materi.

Untuk MVP, editor dapat berupa:

* Rich text editor bawaan Filament
* Markdown editor
* Textarea sederhana jika waktu pengembangan terbatas

Konten materi harus bisa menyimpan:

* Paragraf
* Heading sederhana
* List
* Teks Arab
* Teks Indonesia
* Penekanan teks sederhana

---

### FR-008 - Mengelola Example

CMS harus menyediakan fitur pengelolaan example.

Admin atau tim materi dapat:

* Membuat example
* Mengedit example
* Menentukan lesson induk
* Mengisi teks Arab
* Mengisi terjemahan
* Mengatur urutan example
* Mengatur status publish

Field minimal:

* Lesson
* Arabic text
* Translation
* Urutan
* Status publish

---

### FR-009 - Mengelola Grammar Node / Example Word

CMS harus menyediakan fitur pengelolaan Grammar Node.

Admin atau tim materi dapat:

* Menambahkan kata dari sebuah example
* Mengedit kata
* Mengatur urutan kata
* Mengisi arti
* Mengisi kedudukan
* Mengisi i'rab
* Menentukan relasi dengan kata lain
* Mengisi label hubungan
* Mengisi alasan i'rab
* Menentukan apakah kata dapat diklik

Field minimal:

* Example
* Word text
* Meaning
* Position index
* Grammar role
* I'rab
* Related word
* Relationship label
* I'rab reason
* Is clickable

---

### FR-010 - Mengelola Placement Test Question

CMS harus menyediakan fitur pengelolaan soal Placement Test.

Admin atau tim materi dapat:

* Membuat soal Placement Test
* Mengedit soal
* Menentukan tier soal
* Mengisi pertanyaan
* Mengisi pilihan jawaban
* Menentukan jawaban benar
* Mengatur status aktif

Field minimal:

* Tier soal
* Question text
* Option A
* Option B
* Option C
* Option D
* Correct option
* Status aktif

---

### FR-011 - Mengelola Quiz dan Assessment

CMS harus menyediakan fitur pengelolaan quiz dan assessment.

Admin atau tim materi dapat:

* Membuat quiz
* Mengedit quiz
* Menentukan tipe quiz
* Menghubungkan quiz ke materi atau bab
* Menentukan passing score
* Menentukan XP reward
* Mengatur urutan
* Mengatur status publish

Tipe quiz:

```text
lesson_quiz
chapter_assessment
```

---

### FR-012 - Mengelola Question Quiz / Assessment

CMS harus menyediakan fitur pengelolaan soal quiz dan assessment.

Admin atau tim materi dapat:

* Membuat soal
* Mengedit soal
* Menentukan quiz induk
* Mengisi pertanyaan
* Mengisi pilihan jawaban
* Menentukan jawaban benar
* Mengisi explanation opsional
* Mengatur urutan soal
* Mengatur status aktif

---

### FR-013 - Mengelola Community Question

CMS harus menyediakan fitur pengelolaan pertanyaan community.

Admin atau moderator dapat:

* Melihat daftar pertanyaan
* Melihat detail pertanyaan
* Menyembunyikan pertanyaan
* Menghapus pertanyaan secara soft delete
* Mengembalikan pertanyaan jika diperlukan

---

### FR-014 - Mengelola Community Answer

CMS harus menyediakan fitur pengelolaan jawaban community.

Admin atau moderator dapat:

* Melihat daftar jawaban
* Melihat detail jawaban
* Menyembunyikan jawaban
* Menghapus jawaban secara soft delete
* Mengembalikan jawaban jika diperlukan

---

### FR-015 - Mengelola Community Tag

CMS harus menyediakan fitur pengelolaan tag community.

Admin dapat:

* Membuat tag
* Mengedit tag
* Menentukan slug
* Mengisi deskripsi
* Mengaktifkan/nonaktifkan tag

---

### FR-016 - Mengelola Badge

CMS harus menyediakan fitur pengelolaan badge community.

Admin dapat:

* Membuat badge
* Mengedit badge
* Mengisi deskripsi badge
* Menentukan syarat minimal jawaban
* Menentukan syarat minimal helpful vote
* Mengaktifkan/nonaktifkan badge

---

### FR-017 - Mengelola Level Rule

CMS dapat menyediakan fitur pengelolaan level rule.

Admin dapat:

* Membuat level rule
* Mengedit required XP
* Mengatur label level

Untuk MVP, level rule juga boleh dibuat statis melalui seeder jika ingin mempercepat pengembangan.

---

### FR-018 - Search, Filter, dan Sort

CMS harus menyediakan fitur pencarian, filter, dan sorting pada data utama.

Minimal tersedia pada:

* User
* Bab
* Materi
* Example
* Grammar Node
* Quiz
* Question
* Community Question
* Community Answer

---

### FR-019 - Publish / Draft State

Konten pembelajaran harus memiliki status publish.

Konten yang belum siap dapat disimpan sebagai draft dan tidak tampil ke user biasa.

Berlaku untuk:

* Bab
* Materi
* Example
* Quiz
* Question jika diperlukan

---

### FR-020 - Validasi Konten

CMS harus melakukan validasi dasar sebelum data disimpan.

Contoh validasi:

* Judul wajib diisi
* Slug unik
* Urutan wajib angka
* Question wajib memiliki jawaban benar
* Quiz tidak boleh dipublish jika belum memiliki soal aktif
* Example tidak boleh dipublish jika belum memiliki teks Arab
* Materi tidak boleh dipublish jika konten kosong

---

## 10. Business Rules

### BR-001 - CMS Hanya untuk Admin Internal

CMS hanya dapat diakses oleh user internal yang memiliki role admin, tim materi, atau moderator.

---

### BR-002 - CMS Desktop-First

CMS dirancang untuk digunakan melalui desktop atau laptop.

Tampilan mobile untuk CMS tidak menjadi prioritas MVP.

---

### BR-003 - Filament Digunakan sebagai Admin Panel

CMS MVP menggunakan Filament untuk mempercepat pengembangan admin panel.

---

### BR-004 - Konten Draft Tidak Tampil ke User

Konten dengan status draft, unpublished, hidden, atau inactive tidak boleh tampil kepada user biasa.

---

### BR-005 - Soft Delete Lebih Disarankan

Data penting yang sudah memiliki relasi dengan progress user, quiz attempt, atau community sebaiknya tidak dihapus permanen.

Soft delete lebih disarankan untuk:

* Materi
* Example
* Quiz
* Question
* Community question
* Community answer

---

### BR-006 - Grammar Tree Diinput Manual

CMS tidak membuat Grammar Tree otomatis.

Tim materi menginput data Grammar Tree secara manual.

---

### BR-007 - Admin Tidak Perlu Mengubah Progress User Secara Bebas

Untuk MVP, admin tidak perlu diberi fitur edit progress user secara bebas agar menghindari kerusakan data belajar.

Jika dibutuhkan, perubahan data user dapat dilakukan oleh super admin secara terbatas.

---

### BR-008 - Role Permission Dibuat Sederhana

Untuk MVP, role permission cukup dibuat sederhana:

```text
Super Admin
Admin Konten / Tim Materi
Moderator Community
```

Role kompleks tidak diperlukan pada MVP.

---

### BR-009 - Data yang Dipublish Harus Valid

CMS harus mencegah konten yang belum lengkap dipublish jika data tersebut dapat menyebabkan error di frontend.

---

## 11. Edge Cases

### EC-001 - Admin Bukan Role Internal Membuka CMS

Jika user biasa mencoba membuka URL CMS, sistem harus menolak akses.

---

### EC-002 - Materi Dipublish Tanpa Konten

Jika admin mencoba publish materi tanpa konten, sistem menolak dan menampilkan validasi error.

---

### EC-003 - Quiz Dipublish Tanpa Soal

Jika admin mencoba publish quiz tanpa soal aktif, sistem menolak atau memberikan warning.

---

### EC-004 - Question Tanpa Jawaban Benar

Jika admin membuat soal tanpa jawaban benar, sistem menolak penyimpanan atau menolak publish.

---

### EC-005 - Grammar Node Berelasi dengan Kata yang Dihapus

Jika related word dinonaktifkan atau dihapus, sistem tidak boleh error.

---

### EC-006 - Bab Memiliki Progress User lalu Dinonaktifkan

Jika bab dinonaktifkan setelah user memiliki progress, data progress historis tetap harus aman.

---

### EC-007 - Moderator Menghapus Konten Community

Jika moderator menghapus pertanyaan atau jawaban, konten tidak tampil kepada user biasa tetapi tetap tersimpan sebagai data historis.

---

### EC-008 - Slug Duplikat

Jika admin membuat slug yang sudah digunakan, sistem harus menolak dan menampilkan pesan error.

---

## 12. Acceptance Criteria

### AC-001 - Admin Dapat Login ke CMS

Given user memiliki role admin
When user login melalui halaman CMS
Then sistem mengizinkan akses ke dashboard CMS

---

### AC-002 - User Biasa Tidak Dapat Mengakses CMS

Given user tidak memiliki role admin
When user membuka URL CMS
Then sistem menolak akses

---

### AC-003 - Admin Dapat Membuat Tier

Given admin masuk CMS
When admin membuat tier dengan data valid
Then tier berhasil tersimpan

---

### AC-004 - Admin Dapat Membuat Bab

Given admin masuk CMS
When admin membuat bab dengan data valid
Then bab berhasil tersimpan dan dapat dipublish

---

### AC-005 - Admin Dapat Membuat Materi

Given admin masuk CMS
When admin membuat materi dengan data valid
Then materi berhasil tersimpan dan dapat dipublish

---

### AC-006 - Materi Kosong Tidak Dapat Dipublish

Given admin membuat materi tanpa konten
When admin mencoba publish
Then sistem menolak publish dan menampilkan pesan validasi

---

### AC-007 - Admin Dapat Membuat Example

Given admin masuk CMS
When admin membuat example dengan teks Arab valid
Then example berhasil tersimpan pada materi terkait

---

### AC-008 - Admin Dapat Membuat Grammar Node

Given admin masuk CMS
When admin menambahkan kata, arti, kedudukan, i'rab, dan relasi
Then Grammar Node berhasil tersimpan dan dapat digunakan di frontend

---

### AC-009 - Admin Dapat Membuat Soal Placement Test

Given admin masuk CMS
When admin membuat soal Placement Test dengan data valid
Then soal berhasil tersimpan dan aktif sesuai statusnya

---

### AC-010 - Admin Dapat Membuat Quiz

Given admin masuk CMS
When admin membuat quiz dengan tipe lesson_quiz atau chapter_assessment
Then quiz berhasil tersimpan

---

### AC-011 - Quiz Tanpa Soal Tidak Dapat Dipublish

Given quiz belum memiliki soal aktif
When admin mencoba publish quiz
Then sistem menolak publish atau menampilkan warning wajib

---

### AC-012 - Admin Dapat Membuat Question

Given admin masuk CMS
When admin membuat question dengan pilihan jawaban dan jawaban benar
Then question berhasil tersimpan

---

### AC-013 - Moderator Dapat Menyembunyikan Pertanyaan

Given moderator masuk CMS
When moderator menyembunyikan pertanyaan community
Then pertanyaan tidak tampil kepada user biasa

---

### AC-014 - Moderator Dapat Menyembunyikan Jawaban

Given moderator masuk CMS
When moderator menyembunyikan jawaban community
Then jawaban tidak tampil kepada user biasa

---

### AC-015 - Admin Dapat Mengelola Badge

Given admin masuk CMS
When admin membuat atau mengedit badge
Then badge berhasil tersimpan dan dapat digunakan sistem

---

### AC-016 - CMS Nyaman Digunakan di Desktop

Given admin membuka CMS melalui laptop atau desktop
When admin membuka tabel data dan form input
Then CMS dapat digunakan dengan nyaman untuk mengelola konten

---

## 13. Out of Scope

Fitur berikut tidak masuk CMS MVP:

* Analytics dashboard kompleks
* Audit log detail
* Approval workflow bertingkat
* Version history konten
* Recycle bin lengkap
* Export/import data massal
* Bulk edit kompleks
* Drag and drop Grammar Tree builder
* Preview frontend real-time lengkap
* Subscription management
* Payment management
* Email campaign management
* Notification management
* Multi-tenant admin
* Mobile-optimized admin panel
* Advanced permission matrix

---

## 14. Data yang Dibutuhkan

Modul CMS menggunakan data dari modul-modul sebelumnya, yaitu:

* User
* Tier
* Chapter
* Lesson
* Example
* Grammar Node
* Placement Test Question
* Quiz
* Question
* Community Question
* Community Answer
* Community Tag
* Badge
* Level Rule

Untuk role admin, data tambahan yang mungkin dibutuhkan:

### Role

```text
id
name
created_at
updated_at
```

---

### User Role

```text
id
user_id
role_id
created_at
updated_at
```

Catatan:

Jika menggunakan package permission seperti Spatie Permission, struktur tabel dapat mengikuti package tersebut.

---

## 15. Dependencies

Modul ini memiliki dependensi dengan:

* Modul Auth & User Onboarding
* Modul Learning Content & Progress
* Modul Grammar Tree
* Modul Placement Test & Kompetensi
* Modul Quiz & Assessment
* Modul Gamification
* Modul Community Q&A

---

## 16. Notes for Developer

* Gunakan Filament untuk mempercepat pembuatan CMS.
* CMS tidak perlu dibuat dari nol.
* CMS tidak perlu mobile-first.
* Gunakan role sederhana pada MVP.
* Gunakan policy atau permission untuk membatasi akses resource.
* Gunakan soft delete untuk data penting yang memiliki relasi.
* Gunakan filter, search, dan sort pada resource utama.
* Hindari fitur terlalu kompleks pada MVP.
* Fokus utama CMS adalah membuat tim materi bisa menginput dan mengelola konten dengan cepat.
* Pastikan konten yang belum lengkap tidak menyebabkan error pada frontend user.
* Gunakan seed data untuk tier, level rule, dan role dasar.
