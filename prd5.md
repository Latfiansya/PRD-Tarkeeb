# PRD Modul 5 - Quiz & Assessment

## 1. Informasi Modul

**Nama Modul:** Quiz & Assessment
**Produk:** Tarkeeb MVP v1.0
**Platform:** Website Mobile-First
**Stack:** Laravel + Blade + Tailwind CSS + Alpine.js + PostgreSQL
**Prioritas:** High
**Status:** Draft PRD Modul 5

---

## 2. Objective

Modul Quiz & Assessment bertujuan untuk menyediakan mekanisme evaluasi pemahaman user terhadap materi yang dipelajari.

Dalam Tarkeeb, evaluasi dibagi menjadi dua jenis:

1. **Quiz Materi**

   * Terkait dengan satu materi tertentu.
   * Bersifat opsional.
   * Memberikan XP tambahan jika lulus.
   * Berfungsi sebagai validasi pemahaman terhadap materi tertentu.

2. **Assessment Akhir Bab**

   * Terkait dengan satu bab.
   * Bersifat wajib untuk membuka bab berikutnya.
   * Menguji seluruh materi dalam bab tersebut.
   * Menjadi gate utama untuk progres antar bab.

Modul ini penting karena Tarkeeb tidak hanya menyajikan materi, tetapi juga memberikan kesempatan bagi user untuk menguji pemahamannya secara bertahap.

---

## 3. User Role

### Registered User

User yang sudah login, sudah menyelesaikan Placement Test, dan memiliki akses ke materi/bab terkait.

### Admin

User internal yang dapat mengelola quiz, assessment, soal, dan jawaban.

### Tim Materi

User internal yang bertugas membuat soal, menentukan jawaban benar, dan memastikan validitas evaluasi.

---

## 4. User Story

### US-001 - Mengerjakan Quiz Materi

Sebagai registered user, saya ingin mengerjakan quiz materi agar saya dapat menguji pemahaman saya terhadap materi yang baru saya pelajari.

### US-002 - Mendapat XP dari Quiz Materi

Sebagai registered user, saya ingin mendapatkan XP tambahan jika lulus quiz materi agar saya lebih termotivasi untuk mengerjakan quiz.

### US-003 - Mengulang Quiz Materi

Sebagai registered user, saya ingin mengulang quiz materi jika gagal agar saya dapat memperbaiki pemahaman saya.

### US-004 - Mengerjakan Assessment Akhir Bab

Sebagai registered user, saya ingin mengerjakan assessment akhir bab agar saya dapat membuka bab berikutnya.

### US-005 - Membuka Bab Berikutnya

Sebagai registered user, saya ingin bab berikutnya terbuka setelah lulus assessment akhir bab agar saya dapat melanjutkan pembelajaran.

### US-006 - Melihat Hasil Quiz

Sebagai registered user, saya ingin melihat skor setelah mengerjakan quiz agar saya mengetahui hasil evaluasi saya.

### US-007 - Admin Mengelola Soal

Sebagai admin atau tim materi, saya ingin membuat dan mengelola soal quiz/assessment agar evaluasi sesuai dengan materi yang diajarkan.

---

## 5. UI/UX Direction

Modul Quiz & Assessment harus dirancang dengan pendekatan mobile-first.

### Prinsip UI

* Tampilan soal harus nyaman dikerjakan pada layar mobile.
* Satu layar sebaiknya fokus pada satu soal atau satu card soal.
* Pilihan jawaban harus mudah ditekan dengan jari.
* Progress pengerjaan quiz harus terlihat jelas.
* Hasil quiz harus mudah dipahami.
* Tidak perlu layout desktop khusus.

### Target Viewport

```text
360px - 430px width
```

### Komponen UI yang Disarankan

* Card soal
* Pilihan jawaban berbentuk button/card
* Progress bar
* Tombol Next
* Tombol Previous jika diperlukan
* Tombol Submit
* Halaman hasil quiz
* Badge lulus/gagal
* CTA ulangi quiz
* CTA kembali ke materi
* CTA lanjut ke materi/bab berikutnya

---

## 6. Jenis Evaluasi

### 6.1 Quiz Materi

Quiz materi adalah evaluasi yang melekat pada satu materi tertentu.

Karakteristik:

* Bentuk soal pilihan ganda.
* Bersifat opsional.
* Tidak wajib untuk menyelesaikan materi.
* Memberikan XP tambahan jika lulus.
* Boleh diulang berkali-kali.
* Minimum score lulus adalah 80%.

---

### 6.2 Assessment Akhir Bab

Assessment akhir bab adalah evaluasi yang menguji seluruh materi dalam satu bab.

Karakteristik:

* Bentuk soal pilihan ganda.
* Bersifat wajib untuk membuka bab berikutnya.
* Menguji seluruh materi dalam bab tersebut.
* Memberikan XP jika lulus.
* Boleh diulang berkali-kali.
* Minimum score lulus adalah 80%.

---

## 7. User Flow

### 7.1 Flow Quiz Materi

```text
User membuka Bab
↓
User melihat daftar Materi dan Quiz
↓
User memilih Quiz Materi
↓
Sistem menampilkan halaman instruksi singkat
↓
User mengerjakan soal
↓
User submit jawaban
↓
Sistem menghitung skor
↓
Jika skor ≥ 80%:
    Quiz dinyatakan lulus
    XP tambahan diberikan jika belum pernah diberikan
Jika skor < 80%:
    Quiz dinyatakan belum lulus
    XP tidak diberikan
↓
Sistem menampilkan halaman hasil
```

---

### 7.2 Flow Assessment Akhir Bab

```text
User membuka Bab
↓
User menyelesaikan materi dalam bab
↓
User membuka Assessment Akhir Bab
↓
Sistem menampilkan instruksi assessment
↓
User mengerjakan soal
↓
User submit jawaban
↓
Sistem menghitung skor
↓
Jika skor ≥ 80%:
    Assessment lulus
    XP assessment diberikan jika belum pernah diberikan
    Bab berikutnya terbuka
Jika skor < 80%:
    Assessment belum lulus
    Bab berikutnya tetap terkunci
↓
Sistem menampilkan halaman hasil
```

---

### 7.3 Flow Retry

```text
User gagal quiz/assessment
↓
Sistem menampilkan hasil
↓
User klik Ulangi
↓
Sistem menampilkan ulang quiz/assessment
↓
User mengerjakan ulang
```

---

## 8. Functional Requirements

### FR-001 - Menampilkan Quiz Materi

Sistem harus menampilkan quiz materi pada daftar isi bab.

Contoh struktur:

```text
Bab 1
├── Materi 1: Kalimah
├── Quiz Materi 1
├── Materi 2: Jumlah
├── Quiz Materi 2
└── Assessment Akhir Bab
```

---

### FR-002 - Quiz Materi Bersifat Opsional

User dapat memilih untuk mengerjakan atau melewati quiz materi.

Quiz materi tidak memblokir user untuk membuka materi berikutnya dalam bab yang sama.

---

### FR-003 - Menampilkan Assessment Akhir Bab

Sistem harus menampilkan assessment akhir bab pada bagian akhir daftar isi bab.

Assessment akhir bab digunakan sebagai syarat membuka bab berikutnya.

---

### FR-004 - Menampilkan Soal Pilihan Ganda

Sistem harus menampilkan soal berbentuk pilihan ganda.

Setiap soal minimal memiliki:

* Pertanyaan
* Pilihan jawaban
* Satu jawaban benar
* Penanda quiz/assessment induk
* Status aktif/nonaktif

---

### FR-005 - Menjawab Soal

User harus dapat memilih satu jawaban untuk setiap soal.

Sistem harus menyimpan jawaban user selama attempt berlangsung.

---

### FR-006 - Submit Quiz/Assessment

User harus dapat submit quiz/assessment setelah semua soal dijawab.

Jika masih ada soal yang belum dijawab, sistem menolak submit dan menampilkan pesan:

```text
Harap jawab semua soal terlebih dahulu.
```

---

### FR-007 - Menghitung Skor

Sistem harus menghitung skor berdasarkan jumlah jawaban benar.

Rumus:

```text
Jumlah jawaban benar / jumlah soal × 100
```

---

### FR-008 - Menentukan Status Lulus

Sistem harus menentukan status lulus berdasarkan minimum score.

Minimum score:

```text
80%
```

Jika score ≥ 80%, user dinyatakan lulus.

Jika score < 80%, user dinyatakan belum lulus.

---

### FR-009 - Menampilkan Halaman Hasil

Setelah submit, sistem harus menampilkan halaman hasil.

Halaman hasil minimal menampilkan:

* Skor
* Jumlah jawaban benar
* Jumlah soal
* Status lulus/gagal
* XP yang diperoleh jika ada
* CTA ulangi quiz jika gagal
* CTA kembali ke bab
* CTA lanjut jika lulus

Contoh:

```text
Hasil Quiz

Skor Anda:
80%

Jawaban benar:
4 dari 5

Status:
Lulus

XP diperoleh:
+10 XP

[Kembali ke Bab]
[Lanjutkan Belajar]
```

---

### FR-010 - Memberikan XP Quiz Materi

Jika user lulus quiz materi, sistem memberikan XP tambahan.

XP hanya diberikan satu kali untuk setiap quiz materi.

Jika user mengulang quiz yang sudah pernah lulus, XP tidak diberikan ulang.

---

### FR-011 - Memberikan XP Assessment Akhir Bab

Jika user lulus assessment akhir bab, sistem memberikan XP assessment.

XP hanya diberikan satu kali untuk setiap assessment.

Jika user mengulang assessment yang sudah pernah lulus, XP tidak diberikan ulang.

---

### FR-012 - Membuka Bab Berikutnya

Jika user lulus assessment akhir bab dengan score minimal 80%, sistem membuka bab berikutnya.

Jika user gagal, bab berikutnya tetap terkunci.

---

### FR-013 - Retry Unlimited

User boleh mengulang quiz materi dan assessment akhir bab berkali-kali.

Sistem harus menyimpan setiap attempt.

---

### FR-014 - Menyimpan Attempt

Sistem harus menyimpan riwayat attempt quiz/assessment.

Data attempt minimal mencatat:

* User
* Quiz/assessment
* Skor
* Status lulus/gagal
* Waktu mulai
* Waktu submit

---

### FR-015 - Menyimpan Jawaban User

Sistem harus menyimpan jawaban user pada setiap attempt.

Data jawaban minimal mencatat:

* Attempt
* Soal
* Jawaban yang dipilih
* Apakah benar/salah

---

### FR-016 - Admin Mengelola Quiz

Admin atau tim materi harus dapat mengelola quiz melalui CMS.

Admin dapat:

* Membuat quiz
* Mengedit quiz
* Menghapus/nonaktifkan quiz
* Menentukan tipe quiz: quiz materi atau assessment akhir bab
* Menghubungkan quiz ke materi atau bab
* Mengatur minimum score
* Mengatur XP reward
* Mengatur status publish

---

### FR-017 - Admin Mengelola Soal

Admin atau tim materi harus dapat mengelola soal melalui CMS.

Admin dapat:

* Membuat soal
* Mengedit soal
* Menghapus/nonaktifkan soal
* Menentukan pilihan jawaban
* Menentukan jawaban benar
* Menghubungkan soal ke quiz/assessment
* Mengatur urutan soal
* Mengatur status aktif

---

## 9. Business Rules

### BR-001 - Quiz Materi Tidak Wajib

Quiz materi bersifat opsional.

User boleh lanjut membaca materi berikutnya meskipun belum mengerjakan quiz materi.

---

### BR-002 - Quiz Materi Memberikan XP Tambahan

Quiz materi memberikan XP tambahan jika user lulus dengan minimum score 80%.

---

### BR-003 - Assessment Akhir Bab Wajib untuk Unlock Bab Berikutnya

User wajib lulus assessment akhir bab untuk membuka bab berikutnya.

---

### BR-004 - Passing Score

Passing score untuk quiz materi dan assessment akhir bab adalah:

```text
80%
```

---

### BR-005 - Retry Unlimited

User boleh mengulang quiz materi dan assessment akhir bab tanpa batas.

---

### BR-006 - XP Hanya Sekali

XP dari quiz atau assessment hanya diberikan satu kali, yaitu saat user pertama kali lulus.

---

### BR-007 - Attempt Tetap Disimpan

Setiap pengerjaan quiz atau assessment harus disimpan sebagai attempt.

---

### BR-008 - Quiz Tidak Memberikan Kompetensi

Quiz materi tidak menentukan kompetensi user.

Kompetensi awal ditentukan oleh Placement Test.

Kenaikan akses/tier ditentukan oleh assessment sesuai aturan pembelajaran.

---

### BR-009 - Assessment Bisa Membuka Akses

Assessment akhir bab dapat membuka bab berikutnya.

Assessment kenaikan tier akan membuka tier berikutnya jika seluruh syarat terpenuhi.

---

### BR-010 - Quiz/Assessment Harus Memiliki Soal Aktif

Quiz atau assessment tidak boleh dipublish jika tidak memiliki soal aktif.

---

## 10. Edge Cases

### EC-001 - User Submit Sebelum Semua Soal Dijawab

Jika user belum menjawab semua soal, sistem menolak submit.

---

### EC-002 - User Menutup Browser Saat Quiz

Jika user menutup browser sebelum submit, attempt dapat dianggap belum selesai.

Untuk MVP, opsi sederhana:

```text
Attempt hanya dihitung jika user submit.
Jika belum submit, user dapat mengulang dari awal.
```

---

### EC-003 - User Mengulang Quiz yang Sudah Lulus

Jika user mengulang quiz yang sudah lulus, sistem tetap menyimpan attempt baru, tetapi tidak memberikan XP tambahan.

---

### EC-004 - User Mengulang Assessment yang Sudah Lulus

Jika user mengulang assessment yang sudah lulus, sistem tetap menyimpan attempt baru, tetapi tidak memberikan XP tambahan dan tidak membuka ulang bab yang sudah terbuka.

---

### EC-005 - Quiz Tidak Memiliki Soal

Jika quiz tidak memiliki soal aktif, quiz tidak boleh ditampilkan kepada user.

---

### EC-006 - Soal Dinonaktifkan Setelah User Pernah Attempt

Jika soal dinonaktifkan setelah user pernah attempt, riwayat attempt lama tetap harus aman dan tidak menyebabkan error.

---

### EC-007 - Bab Berikutnya Tidak Ada

Jika user lulus assessment akhir bab terakhir dalam MVP, sistem menampilkan pesan:

```text
Selamat, Anda telah menyelesaikan seluruh bab yang tersedia pada MVP.
```

---

### EC-008 - User Mengakses Quiz dari URL Langsung

Jika user membuka URL quiz yang belum dapat diakses, sistem menolak akses dan menampilkan pesan bahwa quiz belum tersedia atau terkunci.

---

## 11. Acceptance Criteria

### AC-001 - User Dapat Membuka Quiz Materi

Given user memiliki akses ke bab terkait
When user klik Quiz Materi
Then sistem menampilkan soal quiz materi

---

### AC-002 - Quiz Materi Tidak Memblokir Materi Berikutnya

Given user belum mengerjakan Quiz Materi
When user membuka materi berikutnya dalam bab yang sama
Then sistem tetap mengizinkan akses jika bab terbuka

---

### AC-003 - User Dapat Submit Quiz Setelah Semua Soal Dijawab

Given user sudah menjawab semua soal quiz
When user klik Submit
Then sistem menghitung skor dan menampilkan hasil

---

### AC-004 - User Tidak Bisa Submit Jika Soal Belum Lengkap

Given user belum menjawab semua soal
When user klik Submit
Then sistem menolak submit
And menampilkan pesan agar semua soal dijawab

---

### AC-005 - Sistem Menentukan Lulus Quiz

Given user mendapatkan score ≥ 80%
When quiz diproses
Then sistem menetapkan status lulus

---

### AC-006 - Sistem Menentukan Gagal Quiz

Given user mendapatkan score < 80%
When quiz diproses
Then sistem menetapkan status belum lulus

---

### AC-007 - XP Quiz Diberikan Saat Pertama Kali Lulus

Given user belum pernah lulus quiz tersebut
When user lulus quiz
Then sistem memberikan XP quiz kepada user

---

### AC-008 - XP Quiz Tidak Diberikan Ulang

Given user sudah pernah lulus quiz tersebut
When user mengulang dan lulus lagi
Then sistem tidak memberikan XP tambahan

---

### AC-009 - User Dapat Membuka Assessment Akhir Bab

Given user memiliki akses ke bab terkait
When user klik Assessment Akhir Bab
Then sistem menampilkan soal assessment

---

### AC-010 - Assessment Membuka Bab Berikutnya

Given user lulus Assessment Akhir Bab dengan score ≥ 80%
When hasil diproses
Then sistem membuka bab berikutnya jika tersedia

---

### AC-011 - Assessment Gagal Tidak Membuka Bab Berikutnya

Given user gagal Assessment Akhir Bab dengan score < 80%
When hasil diproses
Then bab berikutnya tetap terkunci

---

### AC-012 - User Bisa Retry Unlimited

Given user telah menyelesaikan quiz/assessment
When user klik Ulangi
Then sistem mengizinkan user mengerjakan ulang

---

### AC-013 - Attempt Tersimpan

Given user submit quiz/assessment
When hasil diproses
Then sistem menyimpan attempt beserta skor dan status lulus/gagal

---

### AC-014 - Jawaban User Tersimpan

Given user submit quiz/assessment
When hasil diproses
Then sistem menyimpan jawaban user untuk setiap soal

---

### AC-015 - Mobile-First Quiz

Given user membuka quiz melalui perangkat mobile
When quiz ditampilkan
Then soal, pilihan jawaban, tombol navigasi, dan halaman hasil nyaman digunakan pada layar mobile

---

## 12. Out of Scope

Fitur berikut tidak masuk Modul Quiz & Assessment MVP:

* Soal essay
* Soal drag and drop
* Soal mencocokkan kata
* Soal audio
* Soal gambar
* Timer quiz
* Anti-cheating kompleks
* Randomisasi soal kompleks
* Pembahasan detail per soal
* Leaderboard quiz
* Sertifikat kelulusan
* Analisis kemampuan per topik
* AI feedback
* Adaptive quiz berbasis machine learning

---

## 13. Data yang Dibutuhkan

### Quiz

```text
id
lesson_id
chapter_id
type
title
description
passing_score
xp_reward
order_index
is_published
created_at
updated_at
```

Keterangan:

* `lesson_id`: digunakan jika quiz adalah quiz materi.
* `chapter_id`: digunakan jika quiz adalah assessment akhir bab.
* `type`: `lesson_quiz` atau `chapter_assessment`.

---

### Question

```text
id
quiz_id
question_text
option_a
option_b
option_c
option_d
correct_option
explanation
order_index
is_active
created_at
updated_at
```

Catatan:

`explanation` opsional untuk MVP. Jika belum digunakan, dapat dikosongkan.

---

### Quiz Attempt

```text
id
user_id
quiz_id
score
correct_count
total_questions
is_passed
xp_awarded
started_at
submitted_at
created_at
updated_at
```

---

### Quiz Attempt Answer

```text
id
attempt_id
question_id
selected_option
is_correct
created_at
updated_at
```

---

### User Chapter Progress

```text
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

```text
locked
unlocked
completed
```

---

## 14. Dependencies

Modul ini memiliki dependensi dengan:

* Modul Auth & User Onboarding
* Modul Placement Test & Kompetensi
* Modul Learning Content & Progress
* Modul XP, Level, dan Streak
* Modul Admin Panel / CMS

---

## 15. Notes for Developer

* Quiz materi dan assessment akhir bab dapat menggunakan struktur tabel yang sama.
* Bedakan jenis quiz menggunakan field `type`.
* Gunakan `lesson_id` untuk quiz materi.
* Gunakan `chapter_id` untuk assessment akhir bab.
* XP hanya diberikan pada attempt pertama yang lulus.
* Setiap attempt harus tetap disimpan walaupun gagal.
* Passing score default adalah 80%.
* Jangan gunakan total skor quiz untuk mengubah kompetensi user.
* Unlock bab berikutnya hanya terjadi setelah assessment akhir bab lulus.
* Gunakan layout mobile-first dengan container seperti `max-w-md mx-auto`.
* Untuk MVP, tidak perlu timer dan tidak perlu randomisasi soal kompleks.
