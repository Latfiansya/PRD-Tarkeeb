# PRD Modul 2 - Placement Test & Kompetensi

## 1. Informasi Modul

**Nama Modul:** Placement Test & Kompetensi
**Produk:** Tarkeeb MVP v1.0
**Platform:** Website Mobile-First
**Stack:** Laravel + Blade + Tailwind CSS + Alpine.js + PostgreSQL
**Prioritas:** High
**Status:** Draft PRD Modul 2

---

## 2. Objective

Modul Placement Test & Kompetensi bertujuan untuk menentukan kemampuan awal user setelah registrasi, lalu memberikan akses materi sesuai kemampuan tersebut.

Placement Test digunakan agar Tarkeeb tidak memperlakukan semua user sama, karena target user Tarkeeb mencakup user pemula, mahasiswa bahasa Arab, santri tingkat lanjut, akademisi, hingga pengajar.

Hasil Placement Test akan menentukan:

* Kompetensi awal user
* Tier materi yang terbuka
* Status akses awal user terhadap pembelajaran

Placement Test tidak menentukan:

* XP
* Level
* Progress belajar
* Badge community

---

## 3. User Role

### Registered User

User yang sudah login dan belum atau sudah mengikuti Placement Test.

### Admin / Tim Materi

User internal yang mengelola soal Placement Test melalui admin panel.

---

## 4. User Story

### US-001 - Mengikuti Placement Test

Sebagai registered user, saya ingin mengikuti Placement Test agar sistem dapat menentukan kemampuan awal saya.

### US-002 - Mendapatkan Hasil Kompetensi

Sebagai registered user, saya ingin mendapatkan hasil kompetensi setelah Placement Test agar saya tahu posisi kemampuan saya.

### US-003 - Mendapatkan Akses Materi Sesuai Kompetensi

Sebagai registered user, saya ingin materi yang terbuka disesuaikan dengan hasil Placement Test agar saya tidak harus mengulang materi yang sudah saya kuasai.

### US-004 - User Beginner Tetap Bisa Mulai Belajar

Sebagai user dengan hasil Beginner, saya ingin tetap dapat mengakses materi dasar agar saya bisa mulai belajar dari awal.

### US-005 - User Expert Mendapat Title Expert

Sebagai user dengan kemampuan sangat tinggi, saya ingin mendapatkan title Expert agar kredibilitas saya terlihat ketika berkontribusi di community.

### US-006 - Admin Mengelola Soal Placement Test

Sebagai admin atau tim materi, saya ingin mengelola soal Placement Test agar isi test dapat disesuaikan dengan kurikulum Tarkeeb.

---

## 5. UI/UX Direction

Modul Placement Test harus dirancang dengan pendekatan mobile-first.

### Prinsip UI

* Tampilan soal harus nyaman dikerjakan pada layar mobile.
* Satu layar sebaiknya fokus pada satu soal atau satu blok kecil soal.
* Tombol jawaban harus cukup besar untuk ditekan dengan jari.
* Navigasi test harus sederhana.
* User harus mengetahui progres pengerjaan test.
* Hindari layout desktop, tabel lebar, atau tampilan multi-column.

### Target Viewport

```text id="4vqfql"
360px - 430px width
```

### Komponen UI yang Disarankan

* Progress bar test
* Card soal
* Pilihan jawaban berbentuk button/card
* Tombol Next
* Tombol Previous jika diperlukan
* Halaman hasil test
* Ringkasan skor per tier

---

## 6. User Flow

### 6.1 Flow Placement Test User Baru

```text id="0ovvg5"
Register / Login
↓
Dashboard
↓
Modal Wajib Placement Test
↓
Klik Mulai Test
↓
Halaman Instruksi Placement Test
↓
Mulai Placement Test
↓
Menjawab Soal
↓
Submit Test
↓
Sistem Menghitung Skor per Tier
↓
Sistem Menentukan Kompetensi
↓
Sistem Membuka Akses Materi Sesuai Kompetensi
↓
Halaman Hasil Placement Test
↓
Masuk Dashboard
```

---

### 6.2 Flow User Belum Placement Test Mengakses Menu Belajar

```text id="qh3pyw"
User Login
↓
Belum Placement Test
↓
Klik Menu Belajar
↓
Sistem Menampilkan Modal Placement Test
↓
User Klik Mulai Test
↓
Masuk Placement Test
```

---

### 6.3 Flow User Setelah Placement Test

```text id="db4hgr"
User Login
↓
Sudah Placement Test
↓
Dashboard Normal
↓
Materi Sesuai Akses Terbuka
↓
User Bisa Mulai Belajar
```

---

## 7. Struktur Placement Test

Placement Test MVP menggunakan soal pilihan ganda.

Soal dibagi berdasarkan tier:

```text id="au8084"
Beginner
Intermediate
Advanced
```

Jumlah soal belum dikunci secara final.

Proyeksi awal:

```text id="zj5s0y"
90 soal total
30 soal Beginner
30 soal Intermediate
30 soal Advanced
```

Namun untuk implementasi MVP, jumlah soal dapat disesuaikan berdasarkan kesiapan tim materi.

---

## 8. Functional Requirements

### FR-001 - Halaman Instruksi Placement Test

Sistem harus menampilkan halaman instruksi sebelum user mulai Placement Test.

Halaman instruksi minimal menjelaskan:

* Tujuan Placement Test
* Test digunakan untuk menentukan akses awal materi
* Hasil test tidak mempengaruhi XP
* Hasil test tidak mempengaruhi Level
* User disarankan mengerjakan secara jujur
* Tombol Mulai Test

---

### FR-002 - Menampilkan Soal Placement Test

Sistem harus menampilkan soal Placement Test berbentuk pilihan ganda.

Setiap soal minimal memiliki:

* Teks pertanyaan
* Pilihan jawaban
* Satu jawaban benar
* Tier soal: Beginner, Intermediate, atau Advanced

---

### FR-003 - Menjawab Soal

User harus dapat memilih salah satu jawaban pada setiap soal.

Sistem harus menyimpan jawaban user selama sesi test berlangsung.

---

### FR-004 - Progress Pengerjaan Test

Sistem harus menampilkan progres pengerjaan test.

Contoh:

```text id="umvav3"
Soal 5 dari 30
```

atau:

```text id="hv68yr"
Progress: 40%
```

---

### FR-005 - Submit Placement Test

User harus dapat submit Placement Test setelah menyelesaikan soal yang diwajibkan.

Saat submit:

* Sistem menghitung skor jawaban benar
* Sistem menghitung skor per tier
* Sistem menentukan kompetensi user
* Sistem menentukan tier yang terbuka
* Sistem menyimpan hasil test

---

### FR-006 - Skoring per Tier

Sistem harus menghitung skor Placement Test secara terpisah berdasarkan tier.

Contoh:

```text id="yh864u"
Beginner Score = 85%
Intermediate Score = 70%
Advanced Score = 40%
```

Skor dihitung dengan rumus:

```text id="nffnfd"
Jumlah jawaban benar pada tier / jumlah soal pada tier × 100
```

---

### FR-007 - Penentuan Kompetensi

Sistem harus menentukan kompetensi user berdasarkan skor per tier.

Label kompetensi:

```text id="5ep5w2"
Beginner
Intermediate
Advanced
Expert
```

---

### FR-008 - Unlock Akses Materi

Sistem harus membuka akses materi berdasarkan hasil Placement Test.

Akses awal user ditentukan dari tier yang berhasil dilampaui sesuai aturan skor.

---

### FR-009 - Menyimpan Status Placement Test

Setelah test selesai, sistem harus mengubah status user:

```text id="7be8zo"
placement_test_completed = true
```

Sistem juga harus menyimpan:

* Skor Beginner
* Skor Intermediate
* Skor Advanced
* Kompetensi user
* Tier tertinggi yang terbuka
* Waktu pengerjaan test

---

### FR-010 - Halaman Hasil Placement Test

Setelah test selesai, sistem harus menampilkan halaman hasil.

Halaman hasil minimal menampilkan:

* Kompetensi user
* Ringkasan skor per tier
* Tier materi yang terbuka
* CTA menuju Dashboard
* CTA mulai belajar

Contoh:

```text id="0tmy26"
Hasil Placement Test

Kompetensi Anda:
Intermediate

Skor:
Beginner: 86%
Intermediate: 82%
Advanced: 45%

Materi Terbuka:
Beginner dan Intermediate

[Mulai Belajar]
```

---

### FR-011 - Admin Mengelola Soal Placement Test

Admin atau tim materi harus dapat mengelola soal Placement Test melalui CMS.

Admin dapat:

* Membuat soal
* Mengedit soal
* Menghapus soal
* Menentukan tier soal
* Menentukan pilihan jawaban
* Menentukan jawaban benar
* Mengaktifkan atau menonaktifkan soal

---

## 9. Business Rules

### BR-001 - Placement Test Wajib untuk User Baru

User baru wajib menyelesaikan Placement Test sebelum dapat mengakses fitur pembelajaran.

---

### BR-002 - Placement Test Menentukan Akses Awal

Hasil Placement Test menentukan tier materi yang terbuka untuk user.

---

### BR-003 - Placement Test Tidak Memberikan XP

Placement Test tidak memberikan XP.

Alasan:

Placement Test mengukur kemampuan awal, bukan aktivitas belajar di aplikasi.

---

### BR-004 - Placement Test Tidak Menaikkan Level

Placement Test tidak mempengaruhi level user.

Level hanya berasal dari akumulasi XP aktivitas belajar.

---

### BR-005 - Placement Test Tidak Menambah Progress Belajar

Walaupun user mendapatkan akses tier tertentu, progress belajar tetap dimulai dari nol.

Contoh:

User mendapatkan akses Beginner dan Intermediate.

Maka:

```text id="e10g5m"
Akses Beginner = terbuka
Akses Intermediate = terbuka
Progress Beginner = 0%
Progress Intermediate = 0%
XP = 0
Level = 1
```

---

### BR-006 - Skor Tier Bawah Menjadi Syarat Tier Atas

User tidak bisa dianggap menguasai tier atas jika belum lolos tier bawah.

Contoh:

```text id="rv6sx8"
Beginner Score = 70%
Intermediate Score = 90%
Advanced Score = 90%
```

Maka user tetap berada pada akses Beginner.

---

### BR-007 - Minimum Score Tier

Minimum score untuk lolos sebuah tier adalah:

```text id="1w8kh6"
80%
```

---

### BR-008 - Expert Score

User mendapatkan title Expert jika seluruh skor tier memenuhi:

```text id="rq65k3"
Beginner ≥ 95%
Intermediate ≥ 95%
Advanced ≥ 95%
```

---

### BR-009 - Expert Mendapat Akses Seluruh Materi

User dengan title Expert mendapatkan akses seluruh materi yang tersedia.

---

### BR-010 - User Tidak Bisa Mengulang Placement Test pada MVP

Pada MVP, Placement Test hanya dilakukan satu kali saat onboarding.

Re-test kompetensi tidak masuk scope MVP.

Jika diperlukan perubahan hasil test, admin dapat memperbaiki data secara manual melalui backend/admin panel.

---

## 10. Aturan Penentuan Kompetensi

### 10.1 Beginner

User mendapatkan kompetensi Beginner jika:

```text id="c7ccut"
Beginner Score < 80%
```

atau belum memenuhi syarat untuk tier di atasnya.

Akses:

```text id="ab0nuq"
Tier Beginner terbuka sesuai alur awal
```

---

### 10.2 Intermediate

User mendapatkan kompetensi Intermediate jika:

```text id="o0aalf"
Beginner Score ≥ 80%
AND
Intermediate Score ≥ 80%
AND
Advanced Score < 80%
```

Akses:

```text id="hlpk74"
Tier Beginner terbuka
Tier Intermediate terbuka
Tier Advanced terkunci
```

---

### 10.3 Advanced

User mendapatkan kompetensi Advanced jika:

```text id="itvzjg"
Beginner Score ≥ 80%
AND
Intermediate Score ≥ 80%
AND
Advanced Score ≥ 80%
```

Akses:

```text id="c7dyou"
Tier Beginner terbuka
Tier Intermediate terbuka
Tier Advanced terbuka
```

---

### 10.4 Expert

User mendapatkan title Expert jika:

```text id="773f4o"
Beginner Score ≥ 95%
AND
Intermediate Score ≥ 95%
AND
Advanced Score ≥ 95%
```

Akses:

```text id="n41l8g"
Seluruh tier terbuka
```

Catatan:

Expert adalah title khusus dengan standar lebih tinggi daripada Advanced.

---

## 11. Edge Cases

### EC-001 - User Menutup Browser Saat Test

Jika user menutup browser saat Placement Test berlangsung, sistem dapat:

* Mengulang test dari awal saat user kembali
* Atau menyimpan sementara jawaban jika implementasi memungkinkan

Untuk MVP, opsi paling sederhana:

```text id="q7dam0"
Jika test belum disubmit, hasil tidak disimpan.
User perlu mengulang test.
```

---

### EC-002 - User Tidak Menjawab Semua Soal

Jika user belum menjawab semua soal wajib, sistem tidak mengizinkan submit.

Sistem menampilkan pesan:

```text id="r7ldun"
Harap jawab semua soal terlebih dahulu.
```

---

### EC-003 - User Mendapat Skor Tinggi di Tier Atas tetapi Gagal Tier Bawah

Contoh:

```text id="1gfgbs"
Beginner = 70%
Intermediate = 90%
Advanced = 90%
```

Sistem tetap menetapkan user sebagai Beginner.

---

### EC-004 - User Expert

Jika user mendapat skor minimal 95% di semua tier, sistem menetapkan user sebagai Expert.

---

### EC-005 - User Sudah Placement Test Membuka URL Placement Test

Jika user sudah menyelesaikan Placement Test lalu membuka URL Placement Test, sistem tidak mengizinkan test ulang.

Sistem dapat mengarahkan user ke halaman hasil test atau dashboard.

---

### EC-006 - Tidak Ada Soal Aktif

Jika tidak ada soal aktif pada Placement Test, sistem tidak boleh menjalankan test.

Admin harus mendapatkan peringatan di CMS.

---

## 12. Acceptance Criteria

### AC-001 - User Dapat Membuka Placement Test

Given user sudah login dan belum menyelesaikan Placement Test
When user klik tombol Mulai Test
Then sistem menampilkan halaman instruksi Placement Test

---

### AC-002 - User Dapat Mengerjakan Soal

Given user berada di halaman Placement Test
When user memilih jawaban pada soal
Then sistem menyimpan pilihan jawaban pada sesi test

---

### AC-003 - User Tidak Bisa Submit Jika Soal Belum Lengkap

Given user belum menjawab semua soal wajib
When user klik Submit
Then sistem menolak submit
And menampilkan pesan agar user menjawab semua soal

---

### AC-004 - Sistem Menghitung Skor per Tier

Given user menyelesaikan Placement Test
When user submit test
Then sistem menghitung skor Beginner, Intermediate, dan Advanced secara terpisah

---

### AC-005 - Sistem Menentukan Kompetensi Beginner

Given Beginner Score < 80%
When hasil test diproses
Then sistem menetapkan kompetensi user sebagai Beginner

---

### AC-006 - Sistem Menentukan Kompetensi Intermediate

Given Beginner Score ≥ 80%
And Intermediate Score ≥ 80%
And Advanced Score < 80%
When hasil test diproses
Then sistem menetapkan kompetensi user sebagai Intermediate

---

### AC-007 - Sistem Menentukan Kompetensi Advanced

Given Beginner Score ≥ 80%
And Intermediate Score ≥ 80%
And Advanced Score ≥ 80%
And salah satu skor kurang dari 95%
When hasil test diproses
Then sistem menetapkan kompetensi user sebagai Advanced

---

### AC-008 - Sistem Menentukan Title Expert

Given Beginner Score ≥ 95%
And Intermediate Score ≥ 95%
And Advanced Score ≥ 95%
When hasil test diproses
Then sistem menetapkan kompetensi user sebagai Expert

---

### AC-009 - Sistem Membuka Akses Materi Sesuai Kompetensi

Given user selesai Placement Test
When kompetensi ditentukan
Then sistem membuka akses materi sesuai hasil test

---

### AC-010 - Placement Test Tidak Memberikan XP

Given user selesai Placement Test
When hasil test diproses
Then total XP user tetap 0 jika sebelumnya 0

---

### AC-011 - Placement Test Tidak Menambah Progress

Given user mendapatkan akses tier tertentu
When hasil test diproses
Then progress belajar user tetap 0%

---

### AC-012 - User Tidak Bisa Mengulang Placement Test

Given user sudah menyelesaikan Placement Test
When user membuka URL Placement Test
Then sistem tidak menampilkan test ulang
And user diarahkan ke dashboard atau halaman hasil test

---

### AC-013 - Mobile-First Placement Test

Given user membuka Placement Test melalui perangkat mobile
When halaman test ditampilkan
Then soal, pilihan jawaban, tombol navigasi, dan progress test harus nyaman digunakan pada layar mobile

---

## 13. Out of Scope

Fitur berikut tidak masuk Modul Placement Test MVP:

* Essay question
* Drag and drop question
* Audio question
* Timer test
* Randomized adaptive test
* Retest mandiri oleh user
* Pembahasan detail setiap soal setelah test
* Sertifikat kompetensi
* AI scoring
* Anti-cheating system kompleks
* Analisis statistik mendalam per user
* Export hasil test

---

## 14. Data yang Dibutuhkan

Minimal data Placement Test:

### User

```text id="cs2jry"
id
placement_test_completed
competency_level
highest_unlocked_tier
```

### Placement Test Question

```text id="rc3exz"
id
tier
question_text
option_a
option_b
option_c
option_d
correct_option
is_active
created_at
updated_at
```

### Placement Test Attempt

```text id="886yq4"
id
user_id
beginner_score
intermediate_score
advanced_score
competency_result
started_at
submitted_at
created_at
updated_at
```

### Placement Test Answer

```text id="e4u2zx"
id
attempt_id
question_id
selected_option
is_correct
created_at
updated_at
```

Catatan:

Detail final struktur database akan dibahas pada dokumen Database Design.

---

## 15. Dependencies

Modul ini memiliki dependensi dengan:

* Modul Auth & User Onboarding
* Modul Dashboard
* Modul Learning Content
* Modul Progress & Unlock System
* Modul Admin Panel / CMS

---

## 16. Notes for Developer

* Gunakan middleware untuk mengecek apakah user sudah Placement Test.
* Placement Test sebaiknya memiliki attempt record agar hasil dapat diaudit.
* Skor dihitung per tier, bukan total keseluruhan.
* Kompetensi tidak boleh ditentukan dari total skor gabungan.
* Pastikan rule tier bawah menjadi syarat tier atas.
* Pada MVP, Placement Test tidak perlu timer.
* Pada MVP, Placement Test tidak perlu randomisasi kompleks.
* Jika menggunakan Google Login, user baru tetap wajib Placement Test.
* Gunakan layout mobile-first dengan container sempit seperti `max-w-md mx-auto`.
