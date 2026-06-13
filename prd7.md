# PRD Modul 7 - Community Q&A & Badge Contribution

## 1. Informasi Modul

**Nama Modul:** Community Q&A & Badge Contribution
**Produk:** Tarkeeb MVP v1.0
**Platform:** Website Mobile-First
**Stack:** Laravel + Blade + Tailwind CSS + Alpine.js + PostgreSQL
**Prioritas:** High
**Status:** Draft PRD Modul 7

---

## 2. Objective

Modul Community Q&A bertujuan untuk menyediakan ruang diskusi berbasis tanya jawab agar user dapat saling bertanya, menjawab, dan membantu dalam memahami materi Nahwu-Shorof.

Community pada Tarkeeb menggunakan pendekatan Q&A forum seperti Stack Overflow, bukan feed sosial seperti Facebook.

Modul ini juga menjadi tempat ditampilkannya identitas belajar user, yaitu:

* Kompetensi
* Level
* Badge kontribusi

Community tidak digunakan untuk menentukan kompetensi user, tetapi dapat menjadi ruang validasi sosial melalui kontribusi dan jawaban yang dinilai membantu.

---

## 3. Prinsip Utama Community

Community Tarkeeb memiliki prinsip:

1. Fokus pada tanya jawab seputar Nahwu-Shorof.
2. User dapat bertanya jika mengalami kesulitan.
3. User lain dapat membantu menjawab.
4. Jawaban dapat ditandai membantu.
5. Badge diberikan berdasarkan kontribusi, bukan berdasarkan XP.
6. Streak tidak ditampilkan di community.
7. Community bukan realtime chat.
8. Community tidak mendukung gambar/file pada MVP.

---

## 4. User Role

### Registered User

User yang sudah login dan sudah menyelesaikan Placement Test.

Hak akses:

* Melihat daftar pertanyaan
* Membuat pertanyaan
* Menambahkan tag
* Menjawab pertanyaan
* Menandai jawaban sebagai membantu
* Melihat identitas user lain

---

### Admin

User internal yang dapat melakukan moderasi community.

Hak akses:

* Melihat semua pertanyaan
* Menghapus atau menyembunyikan pertanyaan
* Menghapus atau menyembunyikan jawaban
* Mengelola tag
* Mengelola badge
* Mengelola laporan jika fitur report dibuat

---

## 5. User Story

### US-001 - Membuat Pertanyaan

Sebagai registered user, saya ingin membuat pertanyaan agar saya bisa meminta bantuan ketika mengalami kesulitan memahami materi Nahwu-Shorof.

### US-002 - Menambahkan Tag

Sebagai registered user, saya ingin menambahkan tag pada pertanyaan agar pertanyaan saya lebih mudah ditemukan dan dipahami konteksnya.

### US-003 - Melihat Pertanyaan

Sebagai registered user, saya ingin melihat daftar pertanyaan user lain agar saya bisa belajar dari pertanyaan mereka.

### US-004 - Menjawab Pertanyaan

Sebagai registered user, saya ingin menjawab pertanyaan agar saya bisa membantu user lain.

### US-005 - Menandai Jawaban Membantu

Sebagai registered user, saya ingin menandai jawaban sebagai membantu agar jawaban yang berguna mendapatkan apresiasi.

### US-006 - Melihat Kredibilitas User

Sebagai registered user, saya ingin melihat kompetensi, level, dan badge user lain agar saya dapat memperkirakan kredibilitas dan kontribusi mereka.

### US-007 - Mendapat Badge Kontribusi

Sebagai registered user, saya ingin mendapatkan badge jika sering membantu user lain agar saya termotivasi untuk berkontribusi.

### US-008 - Admin Moderasi Community

Sebagai admin, saya ingin dapat menghapus atau menyembunyikan konten yang tidak sesuai agar community tetap aman dan relevan.

---

## 6. UI/UX Direction

Modul Community harus dirancang dengan pendekatan mobile-first.

### Prinsip UI

* Daftar pertanyaan menggunakan card.
* Form pertanyaan sederhana.
* Form jawaban sederhana.
* Tampilan detail pertanyaan mudah dibaca.
* Identitas user ditampilkan ringkas.
* Tombol jawab dan helpful mudah ditekan.
* Tidak menggunakan layout desktop kompleks.
* Tidak menggunakan tampilan seperti chat realtime.

### Target Viewport

```text id="l1x89j"
360px - 430px width
```

### Komponen UI yang Disarankan

* Card pertanyaan
* Tag chips
* Form textarea
* User identity row
* Answer card
* Helpful button
* Badge label
* Empty state
* Bottom navigation

---

## 7. Struktur Community

Community menggunakan struktur:

```text id="uo3a8v"
Question
├── Tags
└── Answers
    └── Helpful Votes
```

Tidak ada konsep best answer formal pada MVP.

Jawaban yang banyak ditandai membantu secara tidak langsung menjadi jawaban yang dianggap berguna.

---

## 8. Identitas User di Community

Setiap pertanyaan dan jawaban menampilkan identitas user.

Data yang ditampilkan:

```text id="qv2olc"
Nama User
Kompetensi
Level
Badge kontribusi jika ada
```

Contoh:

```text id="sql4x1"
Ahmad
Advanced · Level 4 · Kontributor Aktif
```

### Catatan

* Kompetensi menunjukkan kemampuan.
* Level menunjukkan aktivitas belajar.
* Badge menunjukkan kontribusi community.
* Streak tidak ditampilkan di community.

---

## 9. User Flow

### 9.1 Flow Melihat Community

```text id="cw5z8i"
User login
↓
Placement Test selesai
↓
Klik menu Community
↓
Sistem menampilkan daftar pertanyaan
↓
User memilih pertanyaan
↓
Sistem menampilkan detail pertanyaan dan jawaban
```

---

### 9.2 Flow Membuat Pertanyaan

```text id="cixs9r"
User membuka Community
↓
Klik Buat Pertanyaan
↓
Isi judul pertanyaan
↓
Isi detail pertanyaan
↓
Pilih atau input tag
↓
Submit
↓
Sistem menyimpan pertanyaan
↓
Pertanyaan muncul di daftar community
```

---

### 9.3 Flow Menjawab Pertanyaan

```text id="0jfrny"
User membuka detail pertanyaan
↓
User menulis jawaban
↓
Submit jawaban
↓
Sistem menyimpan jawaban
↓
Jawaban muncul di detail pertanyaan
```

---

### 9.4 Flow Menandai Jawaban Membantu

```text id="y3zvm6"
User melihat jawaban
↓
Klik tombol Membantu
↓
Sistem mencatat helpful vote
↓
Jumlah helpful pada jawaban bertambah
↓
Sistem mengecek syarat badge kontributor
```

---

### 9.5 Flow Badge Contribution

```text id="mb1c41"
User sering menjawab pertanyaan
↓
Jawaban user ditandai membantu
↓
Sistem menghitung kontribusi
↓
Jika memenuhi syarat badge:
    Sistem memberikan badge
↓
Badge tampil pada identitas user di community
```

---

## 10. Functional Requirements

### FR-001 - Menampilkan Daftar Pertanyaan

Sistem harus menampilkan daftar pertanyaan community.

Setiap card pertanyaan minimal menampilkan:

* Judul pertanyaan
* Ringkasan isi pertanyaan
* Nama penanya
* Kompetensi penanya
* Level penanya
* Badge penanya jika ada
* Tag
* Jumlah jawaban
* Waktu dibuat

---

### FR-002 - Membuat Pertanyaan

User harus dapat membuat pertanyaan berbasis teks.

Field minimal:

* Judul pertanyaan
* Isi pertanyaan
* Tag

Validasi:

* Judul wajib diisi
* Isi wajib diisi
* Minimal satu tag disarankan
* Attach gambar/file tidak tersedia pada MVP

---

### FR-003 - Menampilkan Detail Pertanyaan

Sistem harus menampilkan detail pertanyaan.

Detail minimal menampilkan:

* Judul pertanyaan
* Isi pertanyaan
* Tag
* Identitas penanya
* Waktu dibuat
* Daftar jawaban

---

### FR-004 - Menjawab Pertanyaan

User harus dapat menjawab pertanyaan.

Field minimal:

* Isi jawaban

Validasi:

* Jawaban wajib diisi
* Jawaban hanya berupa teks
* Attach gambar/file tidak tersedia pada MVP

---

### FR-005 - Menampilkan Jawaban

Sistem harus menampilkan jawaban pada detail pertanyaan.

Setiap jawaban minimal menampilkan:

* Isi jawaban
* Nama penjawab
* Kompetensi penjawab
* Level penjawab
* Badge penjawab jika ada
* Jumlah helpful
* Tombol Membantu
* Waktu dibuat

---

### FR-006 - Helpful Vote

User harus dapat menandai jawaban sebagai membantu.

Ketika user menekan tombol Membantu:

* Sistem mencatat vote
* Jumlah helpful bertambah
* Sistem mencegah vote duplikat dari user yang sama pada jawaban yang sama

---

### FR-007 - User Tidak Bisa Helpful Jawaban Sendiri

Untuk menjaga integritas kontribusi, user tidak boleh menandai jawaban sendiri sebagai membantu.

---

### FR-008 - Badge Contribution

Sistem harus dapat memberikan badge contribution kepada user berdasarkan kontribusi community.

Sumber kontribusi:

* Jumlah jawaban
* Jumlah jawaban yang ditandai membantu

Contoh badge:

```text id="0qskkz"
Penolong Pemula
Kontributor Aktif
Mentor Komunitas
```

---

### FR-009 - Menampilkan Badge

Jika user memiliki badge community, sistem harus menampilkan badge tersebut pada identitas user di community.

---

### FR-010 - Tag Community

Sistem harus mendukung tag pada pertanyaan.

Tag digunakan untuk mengelompokkan topik.

Contoh tag:

```text id="kk7hcx"
#nahwu
#shorof
#irob
#mubtada
#khabar
#fail
#maful-bih
#jumlah-ismiyah
#jumlah-filiyah
```

---

### FR-011 - Admin Mengelola Tag

Admin harus dapat mengelola tag melalui CMS.

Admin dapat:

* Membuat tag
* Mengedit tag
* Menghapus/nonaktifkan tag
* Menggabungkan tag jika diperlukan secara manual

---

### FR-012 - Admin Moderasi Pertanyaan

Admin harus dapat melakukan moderasi pertanyaan.

Admin dapat:

* Menyembunyikan pertanyaan
* Menghapus pertanyaan
* Mengembalikan pertanyaan jika diperlukan

Untuk MVP, soft delete lebih disarankan daripada hard delete.

---

### FR-013 - Admin Moderasi Jawaban

Admin harus dapat melakukan moderasi jawaban.

Admin dapat:

* Menyembunyikan jawaban
* Menghapus jawaban
* Mengembalikan jawaban jika diperlukan

---

### FR-014 - Admin Mengelola Badge

Admin harus dapat mengelola badge community.

Admin dapat:

* Membuat badge
* Mengedit badge
* Mengatur syarat badge
* Mengaktifkan/nonaktifkan badge

---

## 11. Business Rules

### BR-001 - Community Hanya untuk Registered User

Guest tidak dapat mengakses community.

---

### BR-002 - User Harus Sudah Placement Test

User harus sudah menyelesaikan Placement Test sebelum dapat mengakses community.

---

### BR-003 - Community Berbasis Q&A

Community bukan feed sosial dan bukan realtime chat.

---

### BR-004 - Pertanyaan dan Jawaban Text Only

Pada MVP, pertanyaan dan jawaban hanya mendukung teks.

Tidak ada attach gambar, audio, video, atau file.

---

### BR-005 - Tidak Ada Best Answer Formal

MVP tidak memiliki fitur memilih best answer formal.

Jawaban yang ditandai membantu oleh banyak user secara tidak langsung menjadi jawaban yang dianggap berguna.

---

### BR-006 - Helpful Vote Tidak Boleh Duplikat

Satu user hanya boleh memberi satu helpful vote pada satu jawaban.

---

### BR-007 - User Tidak Bisa Vote Jawaban Sendiri

User tidak boleh menandai jawaban sendiri sebagai membantu.

---

### BR-008 - Badge Tidak Berasal dari XP

Badge community tidak boleh berasal dari XP belajar.

Badge hanya berasal dari kontribusi community.

---

### BR-009 - Community Tidak Memberikan XP

Aktivitas community tidak memberikan XP belajar.

Community memiliki sistem badge sendiri.

---

### BR-010 - Streak Tidak Ditampilkan di Community

Streak bersifat personal dan tidak ditampilkan pada identitas user di community.

---

### BR-011 - Kompetensi Ditampilkan

Kompetensi user harus ditampilkan pada pertanyaan dan jawaban agar user lain dapat melihat level pemahaman akademik penulis.

---

## 12. Badge Rules MVP

Untuk MVP, badge dapat dibuat sederhana.

Contoh aturan badge:

### Penolong Pemula

Syarat:

```text id="xd5tzx"
Minimal 5 jawaban
DAN
Minimal 3 helpful vote
```

---

### Kontributor Aktif

Syarat:

```text id="fpnuw9"
Minimal 20 jawaban
DAN
Minimal 10 helpful vote
```

---

### Mentor Komunitas

Syarat:

```text id="j6q2ot"
Minimal 50 jawaban
DAN
Minimal 30 helpful vote
```

Catatan:

Angka final dapat disesuaikan setelah user testing.

---

## 13. Edge Cases

### EC-001 - User Membuat Pertanyaan Kosong

Jika judul atau isi pertanyaan kosong, sistem menolak submit dan menampilkan pesan error.

---

### EC-002 - User Membuat Jawaban Kosong

Jika isi jawaban kosong, sistem menolak submit dan menampilkan pesan error.

---

### EC-003 - User Helpful Vote Jawaban Sendiri

Jika user mencoba menandai jawaban sendiri sebagai membantu, sistem menolak aksi.

---

### EC-004 - User Helpful Vote Jawaban yang Sama Dua Kali

Jika user sudah menandai jawaban sebagai membantu, sistem tidak menambahkan vote kedua.

---

### EC-005 - Jawaban Dihapus Setelah Mendapat Helpful

Jika jawaban dihapus atau disembunyikan, helpful vote historis tetap aman di database.

---

### EC-006 - User yang Memiliki Badge Dihapus Jawabannya

Jika beberapa jawaban user dimoderasi, sistem dapat menghitung ulang kelayakan badge pada versi berikutnya.

Untuk MVP, badge yang sudah diberikan tidak perlu dicabut otomatis kecuali admin mencabut manual.

---

### EC-007 - Tag Dihapus

Jika tag dihapus/nonaktif, pertanyaan lama tetap aman dan tidak menyebabkan error.

---

### EC-008 - Community Kosong

Jika belum ada pertanyaan, sistem menampilkan empty state.

Contoh:

```text id="ua35q8"
Belum ada pertanyaan.

Jadilah yang pertama bertanya di Community Tarkeeb.
```

---

## 14. Acceptance Criteria

### AC-001 - User Dapat Melihat Daftar Pertanyaan

Given user sudah login dan menyelesaikan Placement Test
When user membuka Community
Then sistem menampilkan daftar pertanyaan

---

### AC-002 - User Dapat Membuat Pertanyaan

Given user berada di halaman Community
When user mengisi judul, isi pertanyaan, dan tag
Then sistem menyimpan pertanyaan
And pertanyaan muncul di daftar community

---

### AC-003 - Pertanyaan Kosong Ditolak

Given user membuat pertanyaan tanpa judul atau isi
When user submit
Then sistem menolak pertanyaan
And menampilkan pesan error

---

### AC-004 - User Dapat Melihat Detail Pertanyaan

Given ada pertanyaan di community
When user klik pertanyaan
Then sistem menampilkan detail pertanyaan dan daftar jawaban

---

### AC-005 - User Dapat Menjawab Pertanyaan

Given user membuka detail pertanyaan
When user mengisi jawaban dan submit
Then sistem menyimpan jawaban
And jawaban tampil pada detail pertanyaan

---

### AC-006 - Jawaban Kosong Ditolak

Given user mengirim jawaban kosong
When user submit
Then sistem menolak jawaban
And menampilkan pesan error

---

### AC-007 - User Dapat Menandai Jawaban Membantu

Given user melihat jawaban milik user lain
When user klik tombol Membantu
Then sistem mencatat helpful vote
And jumlah helpful bertambah

---

### AC-008 - Helpful Vote Tidak Bisa Duplikat

Given user sudah menandai jawaban sebagai membantu
When user klik tombol Membantu lagi
Then sistem tidak menambahkan vote kedua

---

### AC-009 - User Tidak Bisa Vote Jawaban Sendiri

Given user melihat jawaban miliknya sendiri
When user klik tombol Membantu
Then sistem menolak aksi atau tombol tidak ditampilkan

---

### AC-010 - Identitas User Ditampilkan

Given pertanyaan atau jawaban ditampilkan
When user melihat community
Then sistem menampilkan nama, kompetensi, level, dan badge jika ada

---

### AC-011 - Streak Tidak Ditampilkan

Given user melihat identitas user lain di community
When identitas ditampilkan
Then sistem tidak menampilkan streak

---

### AC-012 - Badge Diberikan Berdasarkan Kontribusi

Given user memenuhi syarat badge
When sistem mengevaluasi kontribusi user
Then sistem memberikan badge yang sesuai

---

### AC-013 - Admin Dapat Moderasi Pertanyaan

Given admin masuk CMS
When admin menyembunyikan atau menghapus pertanyaan
Then pertanyaan tidak tampil kepada user biasa

---

### AC-014 - Admin Dapat Moderasi Jawaban

Given admin masuk CMS
When admin menyembunyikan atau menghapus jawaban
Then jawaban tidak tampil kepada user biasa

---

### AC-015 - Mobile-First Community

Given user membuka Community melalui perangkat mobile
When halaman community ditampilkan
Then card pertanyaan, detail pertanyaan, form jawaban, dan tombol helpful nyaman digunakan pada layar mobile

---

## 15. Out of Scope

Fitur berikut tidak masuk Modul Community MVP:

* Realtime chat
* Direct message
* Attach gambar
* Attach file
* Voice note
* Video
* Mention user
* Notification system
* Report user otomatis
* Moderation bot
* Best answer formal
* Kategori forum
* Upvote/downvote kompleks
* Reputation point seperti Stack Overflow
* Search community global
* Bookmark pertanyaan
* Follow pertanyaan
* Anonymous posting

---

## 16. Data yang Dibutuhkan

### Community Question

```text id="gazv4l"
id
user_id
title
body
is_published
is_hidden
created_at
updated_at
deleted_at
```

---

### Community Answer

```text id="7o54ze"
id
question_id
user_id
body
is_published
is_hidden
helpful_count
created_at
updated_at
deleted_at
```

---

### Community Tag

```text id="sbjqcx"
id
name
slug
description
is_active
created_at
updated_at
```

---

### Community Question Tag

```text id="hnww9y"
id
question_id
tag_id
created_at
updated_at
```

---

### Helpful Vote

```text id="vs19mm"
id
answer_id
user_id
created_at
updated_at
```

Constraint yang disarankan:

```text id="b7eaz0"
unique(answer_id, user_id)
```

---

### Badge

```text id="de2kuh"
id
name
description
type
required_answers_count
required_helpful_count
is_active
created_at
updated_at
```

---

### User Badge

```text id="b7xw4s"
id
user_id
badge_id
awarded_at
created_at
updated_at
```

---

## 17. Dependencies

Modul ini memiliki dependensi dengan:

* Modul Auth & User Onboarding
* Modul Placement Test & Kompetensi
* Modul Gamification
* Modul Admin Panel / CMS
* Modul User Profile

---

## 18. Notes for Developer

* Gunakan soft delete untuk pertanyaan dan jawaban.
* Jangan tampilkan pertanyaan/jawaban yang hidden atau deleted kepada user biasa.
* Gunakan constraint unique untuk mencegah helpful vote duplikat.
* Helpful count boleh disimpan di answer untuk performa, tetapi tetap harus ada tabel vote untuk audit.
* Badge community tidak boleh mengambil data XP.
* Jangan tampilkan streak di community.
* Gunakan layout mobile-first dengan container seperti `max-w-md mx-auto`.
* Untuk MVP, tidak perlu realtime update.
* Reload halaman biasa sudah cukup untuk melihat jawaban baru.
