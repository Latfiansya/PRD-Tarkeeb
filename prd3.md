# PRD Modul 3 - Learning Content & Progress

## 1. Informasi Modul

**Nama Modul:** Learning Content & Progress
**Produk:** Tarkeeb MVP v1.0
**Platform:** Website Mobile-First
**Stack:** Laravel + Blade + Tailwind CSS + Alpine.js + PostgreSQL
**Prioritas:** High
**Status:** Draft PRD Modul 3

---

## 2. Objective

Modul Learning Content & Progress bertujuan untuk menyediakan struktur pembelajaran utama Tarkeeb, mulai dari tier, bab, materi, contoh, hingga pencatatan progress user.

Modul ini menjadi inti pengalaman belajar Tarkeeb karena user akan menggunakan fitur ini untuk:

* Melihat daftar bab
* Membuka materi
* Membaca materi
* Melihat contoh
* Melanjutkan progres belajar
* Mengetahui status materi
* Membuka bab berikutnya berdasarkan assessment

Untuk MVP v1, konten pembelajaran hanya mencakup **5 bab awal pada tier Beginner**.

---

## 3. User Role

### Registered User

User yang sudah login dan sudah menyelesaikan Placement Test.

### Admin

User internal yang dapat mengelola seluruh struktur konten.

### Tim Materi

User internal yang bertanggung jawab menginput, mengedit, dan menyiapkan materi pembelajaran.

---

## 4. User Story

### US-001 - Melihat Daftar Bab

Sebagai registered user, saya ingin melihat daftar bab agar saya tahu urutan materi yang dapat saya pelajari.

### US-002 - Melihat Status Bab

Sebagai registered user, saya ingin melihat status bab yang terbuka atau terkunci agar saya tahu materi mana yang bisa saya akses.

### US-003 - Membuka Materi

Sebagai registered user, saya ingin membuka materi dalam sebuah bab agar saya dapat mempelajari topik tertentu.

### US-004 - Melihat Status Materi

Sebagai registered user, saya ingin mengetahui apakah materi belum dibuka, sedang dipelajari, atau selesai agar saya bisa melanjutkan belajar dari posisi terakhir.

### US-005 - Menyelesaikan Materi

Sebagai registered user, saya ingin materi dianggap selesai setelah saya membaca sampai akhir agar progress belajar saya tercatat.

### US-006 - Melanjutkan Belajar

Sebagai registered user, saya ingin dashboard menampilkan materi terakhir yang sedang saya pelajari agar saya dapat melanjutkan belajar dengan mudah.

### US-007 - Admin Mengelola Konten

Sebagai admin atau tim materi, saya ingin mengelola tier, bab, dan materi melalui CMS agar konten dapat diperbarui tanpa bergantung penuh pada programmer.

---

## 5. UI/UX Direction

Modul Learning Content harus dirancang dengan pendekatan mobile-first.

### Prinsip UI

* Tampilan harus menyerupai pengalaman aplikasi mobile.
* Layout menggunakan satu kolom.
* Bab dan materi ditampilkan dalam bentuk card.
* Tombol harus nyaman ditekan dengan jari.
* Navigasi antar halaman harus sederhana.
* Progress user harus mudah dipahami secara visual.
* Tidak perlu membuat layout desktop khusus.

### Target Viewport

```text id="p2rgr9"
360px - 430px width
```

### Komponen UI yang Disarankan

* Card bab
* Card materi
* Progress bar
* Badge status
* Bottom navigation
* Tombol lanjutkan belajar
* Empty state
* Locked state

### Perilaku Desktop

Jika website dibuka dari desktop:

* Sistem boleh tetap menampilkan layout mobile.
* Layout dapat dibatasi dengan container seperti `max-w-md mx-auto`.
* Tidak wajib menyediakan responsive desktop layout.

---

## 6. Struktur Pembelajaran

Struktur pembelajaran Tarkeeb:

```text id="u77rfs"
Tier
└── Bab
    ├── Materi 1
    ├── Quiz Materi 1
    ├── Materi 2
    ├── Quiz Materi 2
    └── Assessment Akhir Bab
```

Untuk MVP v1:

```text id="fgjou2"
Tier Beginner
├── Bab 1
├── Bab 2
├── Bab 3
├── Bab 4
└── Bab 5
```

Semua bab MVP berada di tier Beginner.

---

## 7. Definisi Entitas Pembelajaran

### 7.1 Tier

Tier adalah tingkat besar pembelajaran.

Contoh:

```text id="pwgtso"
Beginner
Intermediate
Advanced
```

Pada MVP v1, hanya tier Beginner yang memiliki konten aktif.

---

### 7.2 Bab

Bab adalah kelompok materi dalam satu topik besar.

Contoh:

```text id="xj27nm"
Bab 1 - Pengenalan Struktur Bahasa Arab
```

Bab dapat memiliki status:

```text id="l6dfh6"
Terkunci
Terbuka
Selesai
```

---

### 7.3 Materi

Materi adalah unit pembelajaran utama di dalam bab.

Contoh:

```text id="i0jr74"
Materi 1 - Kalimah
Materi 2 - Jumlah
```

Setiap materi minimal memiliki:

* Judul materi
* Isi penjelasan
* Contoh
* Status progress user
* Urutan materi dalam bab

---

### 7.4 Contoh

Contoh adalah kata, frasa, atau kalimat Arab yang digunakan untuk menjelaskan materi.

Contoh dapat berupa:

* Kata tunggal
* Frasa
* Kalimat/jumlah

Detail Grammar Tree akan dibahas pada PRD Modul 4.

---

## 8. User Flow

### 8.1 Flow Membuka Daftar Bab

```text id="igrahd"
User Login
↓
Placement Test Selesai
↓
Dashboard
↓
Klik Menu Belajar
↓
Sistem Menampilkan Daftar Bab
↓
User Melihat Bab Terbuka dan Terkunci
```

---

### 8.2 Flow Membuka Bab

```text id="92gzw1"
Daftar Bab
↓
User Klik Bab Terbuka
↓
Sistem Menampilkan Daftar Materi dan Quiz dalam Bab
↓
User Memilih Materi
```

---

### 8.3 Flow Membaca Materi

```text id="x9pn1e"
Daftar Materi
↓
User Klik Materi
↓
Sistem Membuka Halaman Materi
↓
User Membaca Materi
↓
User Scroll Sampai Bagian Akhir
↓
Sistem Menandai Materi Selesai
↓
Sistem Memberikan XP Materi
↓
Progress Materi Diperbarui
```

---

### 8.4 Flow Materi Belum Selesai

```text id="8ee1nu"
User Membuka Materi
↓
User Keluar Sebelum Sampai Akhir
↓
Sistem Menandai Materi sebagai Sedang Dipelajari
↓
Materi Belum Mendapat Status Selesai
↓
XP Materi Belum Diberikan
```

---

### 8.5 Flow Bab Terkunci

```text id="d5cah1"
User Melihat Daftar Bab
↓
User Klik Bab Terkunci
↓
Sistem Menampilkan Modal Bab Terkunci
↓
Sistem Menjelaskan Syarat Membuka Bab
```

---

## 9. Functional Requirements

### FR-001 - Menampilkan Daftar Tier

Sistem harus dapat menyimpan dan menampilkan tier pembelajaran.

Untuk MVP, tier yang perlu dikenali sistem:

* Beginner
* Intermediate
* Advanced

Namun konten aktif MVP hanya berada pada tier Beginner.

---

### FR-002 - Menampilkan Daftar Bab

Sistem harus menampilkan daftar bab sesuai akses user.

Setiap card bab minimal menampilkan:

* Nomor bab
* Judul bab
* Status bab
* Progress bab
* Indikator locked/unlocked

Contoh card:

```text id="kwtb7b"
Bab 1
Pengenalan Struktur Bahasa Arab
Progress: 60%
Status: Terbuka
```

---

### FR-003 - Menampilkan Status Bab

Sistem harus menampilkan status bab:

```text id="vng8wd"
Terkunci
Terbuka
Selesai
```

Definisi:

* **Terkunci:** user belum memiliki akses ke bab tersebut.
* **Terbuka:** user dapat membuka dan mempelajari bab tersebut.
* **Selesai:** user telah menyelesaikan seluruh materi wajib dan lulus assessment akhir bab.

---

### FR-004 - Menampilkan Daftar Materi dalam Bab

Saat user membuka bab, sistem harus menampilkan daftar materi dan quiz dalam bab.

Struktur tampilan:

```text id="on7zfx"
Bab 1
├── Materi 1
├── Quiz Materi 1
├── Materi 2
├── Quiz Materi 2
└── Assessment Akhir Bab
```

Setiap item ditampilkan dalam bentuk card.

---

### FR-005 - Menampilkan Status Materi

Setiap materi harus memiliki status:

```text id="5q97zp"
Belum Dibuka
Sedang Dipelajari
Selesai
```

Definisi:

* **Belum Dibuka:** user belum pernah membuka materi.
* **Sedang Dipelajari:** user sudah membuka materi, tetapi belum mencapai bagian akhir.
* **Selesai:** user sudah mencapai bagian akhir materi.

---

### FR-006 - Membuka Halaman Materi

Sistem harus menyediakan halaman detail materi.

Halaman materi minimal menampilkan:

* Judul materi
* Isi materi
* Contoh
* Area Grammar Tree atau analisis contoh
* Tombol/indikator akhir materi
* Tombol kembali ke daftar materi

---

### FR-007 - Menandai Materi Sedang Dipelajari

Ketika user membuka materi untuk pertama kali, sistem harus menandai status materi sebagai:

```text id="11l1ip"
Sedang Dipelajari
```

kecuali materi tersebut sudah berstatus selesai.

---

### FR-008 - Menandai Materi Selesai

Materi dianggap selesai jika user mencapai bagian akhir materi.

Implementasi dapat dilakukan dengan salah satu pendekatan:

```text id="qox1wm"
User menekan tombol "Selesai Membaca"
```

atau:

```text id="sqjv9k"
Sistem mendeteksi user sudah sampai bagian akhir halaman
```

Untuk MVP, pendekatan yang disarankan adalah tombol eksplisit:

```text id="ei5ctx"
[Saya Sudah Selesai Membaca]
```

Alasan:

* Lebih mudah diimplementasikan.
* Lebih jelas untuk user.
* Lebih aman daripada deteksi scroll yang bisa tidak akurat.

---

### FR-009 - Memberikan XP Materi

Saat materi pertama kali ditandai selesai, sistem memberikan XP materi kepada user.

XP hanya diberikan satu kali untuk setiap materi.

Jika user membuka ulang materi yang sudah selesai, XP tidak diberikan ulang.

---

### FR-010 - Menghitung Progress Bab

Sistem harus menghitung progress bab berdasarkan status materi dan quiz.

Untuk MVP, progress bab dapat dihitung dari:

* Materi selesai
* Quiz materi yang lulus
* Assessment akhir bab yang lulus

Namun materi menjadi komponen utama progress.

Rumus detail dapat disempurnakan pada modul Gamification & Progress.

---

### FR-011 - Lanjutkan Belajar

Dashboard harus dapat menampilkan materi terakhir yang sedang dipelajari atau materi berikutnya yang disarankan.

Contoh:

```text id="u41s65"
Lanjutkan Belajar:
Bab 1 - Materi 2: Jumlah
```

Jika user belum mulai belajar:

```text id="kdsw2c"
Mulai dari:
Bab 1 - Materi 1
```

---

### FR-012 - Locked State

Jika user belum memiliki akses ke sebuah bab atau tier, sistem harus menampilkan status terkunci.

Jika user menekan bab terkunci, sistem menampilkan modal:

```text id="eiyl78"
Bab ini masih terkunci.

Selesaikan assessment sebelumnya dengan nilai minimal 80% untuk membuka bab ini.
```

---

### FR-013 - Admin Mengelola Tier

Admin harus dapat mengelola tier melalui CMS.

Admin dapat:

* Membuat tier
* Mengedit tier
* Mengatur urutan tier
* Mengaktifkan/nonaktifkan tier

---

### FR-014 - Admin Mengelola Bab

Admin atau tim materi harus dapat mengelola bab melalui CMS.

Admin dapat:

* Membuat bab
* Mengedit bab
* Menghapus bab
* Mengatur urutan bab
* Menentukan tier bab
* Mengatur status publish bab

---

### FR-015 - Admin Mengelola Materi

Admin atau tim materi harus dapat mengelola materi melalui CMS.

Admin dapat:

* Membuat materi
* Mengedit materi
* Menghapus materi
* Mengatur urutan materi
* Menentukan bab induk
* Mengisi konten materi
* Mengatur status publish materi

---

## 10. Business Rules

### BR-001 - Guest Tidak Bisa Mengakses Materi

Guest tidak dapat mengakses halaman belajar, bab, atau materi.

---

### BR-002 - User Belum Placement Test Tidak Bisa Mengakses Materi

User yang belum menyelesaikan Placement Test tidak dapat mengakses materi.

Jika mencoba mengakses materi, sistem menampilkan modal Placement Test atau mengarahkan ke Placement Test.

---

### BR-003 - Akses Awal Berdasarkan Placement Test

Akses awal user terhadap tier dan bab ditentukan oleh hasil Placement Test.

---

### BR-004 - MVP Hanya 5 Bab Beginner

MVP v1 hanya wajib menyediakan 5 bab awal pada tier Beginner.

Tier Intermediate dan Advanced boleh dikenali oleh sistem, tetapi kontennya tidak wajib aktif pada MVP.

---

### BR-005 - Materi Selesai Setelah User Mencapai Akhir

Materi tidak dianggap selesai hanya karena dibuka.

Materi dianggap selesai jika user mencapai bagian akhir dan/atau menekan tombol selesai membaca.

---

### BR-006 - XP Materi Hanya Sekali

XP dari materi hanya diberikan satu kali saat materi pertama kali selesai.

---

### BR-007 - Quiz Materi Tidak Wajib untuk Menyelesaikan Materi

User tidak wajib mengerjakan quiz materi agar materi dianggap selesai.

Quiz materi bersifat opsional dan memberikan XP tambahan jika lulus.

---

### BR-008 - Assessment Akhir Bab Wajib untuk Membuka Bab Berikutnya

User wajib lulus assessment akhir bab untuk membuka bab berikutnya dalam alur pembelajaran.

---

### BR-009 - Materi Harus Berurutan dalam Satu Bab

Untuk MVP, materi dalam satu bab ditampilkan berurutan.

Namun user dapat membuka materi dalam bab yang sudah terbuka sesuai rancangan akses.

Jika tim ingin pembelajaran benar-benar sequential per materi, aturan ini dapat diperketat pada PRD berikutnya.

---

### BR-010 - Konten Tidak Aktif Tidak Ditampilkan

Bab atau materi dengan status tidak aktif/draft tidak ditampilkan kepada user biasa.

---

## 11. Edge Cases

### EC-001 - User Membuka URL Materi yang Terkunci

Jika user mencoba membuka URL materi yang belum dapat diakses, sistem menolak akses dan menampilkan pesan bahwa materi terkunci.

---

### EC-002 - Materi Dihapus Setelah User Punya Progress

Jika materi dihapus atau dinonaktifkan setelah user memiliki progress, data progress historis tidak boleh menyebabkan error.

Untuk MVP, materi sebaiknya tidak dihapus permanen, tetapi dinonaktifkan.

---

### EC-003 - User Klik Selesai Membaca Berulang Kali

Jika user menekan tombol selesai membaca lebih dari sekali, sistem tidak memberikan XP tambahan.

---

### EC-004 - User Belum Mulai Belajar

Jika user belum pernah membuka materi, dashboard menampilkan rekomendasi materi pertama yang tersedia.

---

### EC-005 - Bab Tidak Memiliki Materi

Jika sebuah bab tidak memiliki materi aktif, bab tersebut tidak seharusnya dipublish.

---

### EC-006 - Materi Tidak Memiliki Konten

Jika materi tidak memiliki isi konten, materi tidak seharusnya dipublish.

---

### EC-007 - User Advanced Membuka Materi Beginner

User dengan akses lebih tinggi tetap boleh membuka materi tier lebih rendah.

Progress tetap dimulai dari nol.

---

## 12. Acceptance Criteria

### AC-001 - User Dapat Melihat Daftar Bab

Given user sudah login dan menyelesaikan Placement Test
When user membuka menu belajar
Then sistem menampilkan daftar bab sesuai akses user

---

### AC-002 - Bab Menampilkan Status

Given user membuka daftar bab
When bab ditampilkan
Then setiap bab memiliki status Terkunci, Terbuka, atau Selesai

---

### AC-003 - User Dapat Membuka Bab Terbuka

Given user memiliki akses ke sebuah bab
When user klik bab tersebut
Then sistem menampilkan daftar materi dan quiz dalam bab

---

### AC-004 - User Tidak Dapat Membuka Bab Terkunci

Given user tidak memiliki akses ke sebuah bab
When user klik bab tersebut
Then sistem tidak membuka bab
And sistem menampilkan modal bab terkunci

---

### AC-005 - User Dapat Membuka Materi

Given user memiliki akses ke materi
When user klik materi
Then sistem menampilkan halaman detail materi

---

### AC-006 - Materi Berubah Menjadi Sedang Dipelajari

Given user membuka materi yang belum pernah dibuka
When halaman materi dimuat
Then status materi user berubah menjadi Sedang Dipelajari

---

### AC-007 - Materi Berubah Menjadi Selesai

Given user berada di halaman materi
When user mencapai bagian akhir dan menekan tombol selesai membaca
Then sistem menandai materi sebagai Selesai

---

### AC-008 - XP Materi Diberikan Sekali

Given user menyelesaikan materi untuk pertama kali
When status materi berubah menjadi Selesai
Then sistem memberikan XP materi kepada user

---

### AC-009 - XP Tidak Diberikan Ulang

Given user sudah pernah menyelesaikan materi
When user membuka ulang materi dan menekan tombol selesai membaca
Then sistem tidak memberikan XP tambahan

---

### AC-010 - Dashboard Menampilkan Lanjutkan Belajar

Given user memiliki materi yang sedang dipelajari
When user membuka dashboard
Then sistem menampilkan materi tersebut pada bagian Lanjutkan Belajar

---

### AC-011 - User Belum Placement Test Tidak Bisa Membuka Materi

Given user belum menyelesaikan Placement Test
When user membuka menu belajar atau URL materi
Then sistem menolak akses
And sistem menampilkan modal Placement Test atau mengarahkan ke Placement Test

---

### AC-012 - Admin Dapat Membuat Bab

Given admin masuk ke CMS
When admin membuat bab baru dengan data valid
Then bab berhasil tersimpan

---

### AC-013 - Admin Dapat Membuat Materi

Given admin masuk ke CMS
When admin membuat materi baru dengan data valid
Then materi berhasil tersimpan dan dapat dipublish

---

### AC-014 - Mobile-First Learning Content

Given user membuka daftar bab, daftar materi, atau halaman materi melalui perangkat mobile
When halaman ditampilkan
Then layout harus nyaman digunakan pada layar mobile
And konten tidak melebar melebihi layar
And tombol mudah ditekan

---

## 13. Out of Scope

Fitur berikut tidak masuk dalam Modul Learning Content MVP:

* Rich text editor kompleks
* Video pembelajaran
* Audio pembelajaran
* Download materi PDF
* Bookmark materi
* Catatan pribadi user
* Highlight teks pribadi
* Search materi global
* Materi terkait aktif
* Rekomendasi materi otomatis
* AI explanation
* Adaptive learning berbasis machine learning
* Sertifikat selesai bab
* Leaderboard progress

---

## 14. Data yang Dibutuhkan

### Tier

```text id="jcr3ee"
id
name
slug
description
order_index
is_active
created_at
updated_at
```

### Chapter / Bab

```text id="w73gkp"
id
tier_id
title
slug
description
order_index
is_published
created_at
updated_at
```

### Lesson / Materi

```text id="3jb797"
id
chapter_id
title
slug
content
order_index
xp_reward
is_published
created_at
updated_at
```

### User Lesson Progress

```text id="oo2wdg"
id
user_id
lesson_id
status
started_at
completed_at
xp_awarded
created_at
updated_at
```

Status:

```text id="2zsu88"
not_started
in_progress
completed
```

### User Chapter Progress

```text id="ashiod"
id
user_id
chapter_id
status
progress_percentage
unlocked_at
completed_at
created_at
updated_at
```

Status:

```text id="twmagt"
locked
unlocked
completed
```

Catatan:

Detail final struktur database akan dibahas pada dokumen Database Design.

---

## 15. Dependencies

Modul ini memiliki dependensi dengan:

* Modul Auth & User Onboarding
* Modul Placement Test & Kompetensi
* Modul Grammar Tree
* Modul Quiz & Assessment
* Modul XP, Level, dan Streak
* Modul Admin Panel / CMS

---

## 16. Notes for Developer

* Gunakan middleware untuk melindungi route learning content.
* User harus sudah login dan menyelesaikan Placement Test sebelum membuka materi.
* Jangan memberikan XP materi lebih dari satu kali.
* Gunakan status progress yang eksplisit: not_started, in_progress, completed.
* Untuk MVP, tombol “Selesai Membaca” lebih aman daripada deteksi scroll otomatis.
* Bab dan materi sebaiknya menggunakan `order_index` agar urutan mudah diatur dari CMS.
* Data konten sebaiknya tidak dihapus permanen jika sudah memiliki relasi progress user.
* Gunakan layout mobile-first dengan container seperti `max-w-md mx-auto`.
