# PRD Modul 6 - Gamification: XP, Level, Streak, dan Progress Summary

## 1. Informasi Modul

**Nama Modul:** Gamification - XP, Level, Streak, dan Progress Summary
**Produk:** Tarkeeb MVP v1.0
**Platform:** Website Mobile-First
**Stack:** Laravel + Blade + Tailwind CSS + Alpine.js + PostgreSQL
**Prioritas:** Medium-High
**Status:** Draft PRD Modul 6

---

## 2. Objective

Modul Gamification bertujuan untuk meningkatkan motivasi belajar user melalui sistem XP, level, streak, dan progress summary.

Gamification pada Tarkeeb tidak digunakan untuk menentukan kompetensi akademik user, melainkan untuk menunjukkan aktivitas dan konsistensi belajar user di dalam aplikasi.

Modul ini membantu user agar:

* Termotivasi menyelesaikan materi
* Terdorong mengerjakan quiz
* Memiliki rasa progres dalam belajar
* Menjaga konsistensi belajar harian
* Melihat perkembangan aktivitas belajar secara sederhana

---

## 3. Prinsip Utama Gamification

Tarkeeb membedakan beberapa konsep berikut:

| Konsep     | Fungsi                           | Sumber                      |
| ---------- | -------------------------------- | --------------------------- |
| Kompetensi | Menunjukkan kemampuan Nahwu user | Placement Test / Assessment |
| XP         | Menunjukkan aktivitas belajar    | Materi, quiz, assessment    |
| Level      | Menunjukkan akumulasi aktivitas  | Total XP                    |
| Streak     | Menunjukkan konsistensi harian   | Aktivitas belajar harian    |
| Badge      | Menunjukkan kontribusi community | Jawaban dan helpful vote    |

Catatan penting:

* XP bukan kompetensi.
* Level bukan kompetensi.
* Streak bukan kompetensi.
* Badge bukan kompetensi.
* Kompetensi tetap berasal dari Placement Test atau assessment kenaikan tier.

---

## 4. User Role

### Registered User

User yang sudah login dan sudah menyelesaikan Placement Test.

### Admin

User internal yang dapat mengatur konfigurasi XP dan level jika diperlukan.

---

## 5. User Story

### US-001 - Mendapat XP dari Materi

Sebagai registered user, saya ingin mendapatkan XP setelah menyelesaikan materi agar saya merasa progres belajar saya dihargai.

### US-002 - Mendapat XP dari Quiz

Sebagai registered user, saya ingin mendapatkan XP tambahan setelah lulus quiz agar saya lebih terdorong mengerjakan quiz.

### US-003 - Naik Level

Sebagai registered user, saya ingin naik level ketika XP saya mencapai jumlah tertentu agar saya merasa memiliki perkembangan aktivitas belajar.

### US-004 - Melihat Streak

Sebagai registered user, saya ingin melihat streak belajar saya agar saya termotivasi belajar secara konsisten setiap hari.

### US-005 - Melihat Progress Summary

Sebagai registered user, saya ingin melihat ringkasan progress belajar agar saya tahu sejauh mana saya sudah belajar.

---

## 6. UI/UX Direction

Modul Gamification harus dirancang dengan pendekatan mobile-first.

### Prinsip UI

* Informasi XP, level, dan streak harus mudah dilihat di dashboard.
* Tampilan tidak boleh terlalu ramai.
* Progress harus divisualisasikan secara sederhana.
* Gunakan card, progress bar, dan label status.
* Tidak perlu leaderboard pada MVP.
* Tidak perlu animasi kompleks pada MVP.

### Target Viewport

```text
360px - 430px width
```

### Komponen UI yang Disarankan

* Card XP
* Card Level
* Card Streak
* Progress bar level
* Progress bar bab
* Ringkasan materi selesai
* Ringkasan quiz selesai
* Empty state jika user belum mulai belajar

---

## 7. Sumber XP

User dapat memperoleh XP dari:

1. Menyelesaikan materi
2. Lulus quiz materi
3. Lulus assessment akhir bab

### 7.1 XP dari Materi

Materi memberikan XP ketika user pertama kali menyelesaikan materi.

Materi dianggap selesai jika user mencapai bagian akhir materi dan menekan tombol:

```text
Saya Sudah Selesai Membaca
```

XP materi hanya diberikan satu kali.

---

### 7.2 XP dari Quiz Materi

Quiz materi memberikan XP jika user lulus dengan nilai minimal 80%.

Quiz materi bersifat opsional.

XP quiz hanya diberikan satu kali, yaitu saat user pertama kali lulus quiz tersebut.

---

### 7.3 XP dari Assessment Akhir Bab

Assessment akhir bab memberikan XP jika user lulus dengan nilai minimal 80%.

Assessment akhir bab wajib untuk membuka bab berikutnya.

XP assessment hanya diberikan satu kali, yaitu saat user pertama kali lulus assessment tersebut.

---

## 8. Level

Level adalah indikator aktivitas belajar user berdasarkan total XP.

Level tidak menunjukkan kemampuan akademik user.

### Contoh Logika Level MVP

```text
Level 1 = 0 XP
Level 2 = 100 XP
Level 3 = 250 XP
Level 4 = 450 XP
Level 5 = 700 XP
```

Rumus final level dapat disesuaikan pada implementasi.

Untuk MVP, sistem level boleh dibuat sederhana.

---

## 9. Streak

Streak adalah indikator konsistensi belajar harian user.

### Aturan Streak

Streak bertambah jika dalam satu hari user melakukan minimal salah satu aktivitas berikut:

```text
Menyelesaikan minimal 1 materi
ATAU
Menyelesaikan minimal 1 quiz
```

### Aktivitas yang Tidak Menambah Streak

* Login saja
* Membuka aplikasi saja
* Membuka materi tanpa menyelesaikannya
* Membuka community
* Menjawab pertanyaan community

### Karakteristik Streak

* Streak bersifat personal.
* Streak ditampilkan di dashboard.
* Streak tidak ditampilkan di community.
* Streak tidak menentukan kompetensi.
* Streak tidak menentukan akses materi.

---

## 10. Progress Summary

Progress Summary adalah ringkasan perkembangan belajar user.

Progress Summary dapat ditampilkan di dashboard dan halaman belajar.

### Data yang Ditampilkan

Progress Summary minimal menampilkan:

* Kompetensi user
* Level user
* Total XP
* Streak saat ini
* Bab yang sedang dipelajari
* Progress bab aktif
* Jumlah materi selesai
* Jumlah quiz lulus

Contoh tampilan:

```text
Assalamu'alaikum, Ahmad

Kompetensi:
Intermediate

Level:
4

XP:
320

Streak:
7 hari

Lanjutkan Belajar:
Bab 1 - Materi 2: Jumlah

Progress Bab:
60%
```

---

## 11. Functional Requirements

### FR-001 - Sistem Memberikan XP Materi

Sistem harus memberikan XP ketika user pertama kali menyelesaikan materi.

XP tidak diberikan ulang jika materi sudah pernah selesai.

---

### FR-002 - Sistem Memberikan XP Quiz

Sistem harus memberikan XP ketika user pertama kali lulus quiz materi.

XP tidak diberikan ulang jika user mengulang quiz yang sudah pernah lulus.

---

### FR-003 - Sistem Memberikan XP Assessment

Sistem harus memberikan XP ketika user pertama kali lulus assessment akhir bab.

XP tidak diberikan ulang jika user mengulang assessment yang sudah pernah lulus.

---

### FR-004 - Sistem Mencatat XP Log

Setiap pemberian XP harus dicatat dalam XP log.

XP log minimal mencatat:

* User
* Sumber XP
* Jumlah XP
* Tipe aktivitas
* Waktu pemberian XP

---

### FR-005 - Sistem Menghitung Total XP

Sistem harus menghitung total XP user berdasarkan akumulasi XP yang telah didapatkan.

Total XP digunakan untuk menentukan level user.

---

### FR-006 - Sistem Menghitung Level

Sistem harus menentukan level user berdasarkan total XP.

Jika total XP user mencapai ambang level berikutnya, level user harus diperbarui.

---

### FR-007 - Sistem Menampilkan Level

Sistem harus menampilkan level user di:

* Dashboard
* Profil user
* Community identity

---

### FR-008 - Sistem Mencatat Aktivitas Harian

Sistem harus mencatat aktivitas harian user yang valid untuk streak.

Aktivitas valid:

* Menyelesaikan materi
* Lulus atau menyelesaikan quiz

---

### FR-009 - Sistem Menghitung Streak

Sistem harus menghitung streak berdasarkan aktivitas harian user.

Jika user melakukan aktivitas valid hari ini, streak bertambah atau dipertahankan.

Jika user melewatkan satu hari tanpa aktivitas valid, streak kembali ke 0 atau mulai ulang dari 1 saat aktivitas berikutnya dilakukan.

---

### FR-010 - Sistem Menampilkan Streak

Sistem harus menampilkan streak user di dashboard.

Streak tidak ditampilkan di community.

---

### FR-011 - Sistem Menampilkan Progress Summary

Sistem harus menampilkan progress summary pada dashboard user.

Progress summary minimal menampilkan:

* Kompetensi
* Level
* Total XP
* Streak
* Materi terakhir atau materi berikutnya
* Progress bab aktif

---

### FR-012 - Admin Dapat Mengatur XP Reward

Admin dapat mengatur XP reward untuk:

* Materi
* Quiz materi
* Assessment akhir bab

Untuk MVP, nilai XP juga boleh ditetapkan langsung pada data materi/quiz.

---

## 12. Business Rules

### BR-001 - XP Tidak Menentukan Kompetensi

XP tidak boleh digunakan untuk menentukan kompetensi user.

Kompetensi berasal dari Placement Test atau assessment kenaikan tier.

---

### BR-002 - Level Tidak Menentukan Akses Materi

Level tidak boleh digunakan untuk membuka atau mengunci materi.

Akses materi ditentukan oleh hasil Placement Test dan assessment.

---

### BR-003 - XP Hanya Diberikan Sekali per Aktivitas

XP hanya diberikan satu kali untuk aktivitas yang sama.

Contoh:

* Satu materi hanya memberi XP satu kali.
* Satu quiz hanya memberi XP satu kali saat pertama lulus.
* Satu assessment hanya memberi XP satu kali saat pertama lulus.

---

### BR-004 - Quiz Materi Harus Lulus untuk Mendapat XP

User hanya mendapat XP quiz materi jika nilai quiz minimal 80%.

---

### BR-005 - Assessment Harus Lulus untuk Mendapat XP

User hanya mendapat XP assessment jika nilai assessment minimal 80%.

---

### BR-006 - Streak Tidak Bertambah dari Login

Login tidak menambah streak.

---

### BR-007 - Streak Tidak Ditampilkan di Community

Streak bersifat personal dan hanya ditampilkan di area pribadi user.

---

### BR-008 - Community Tidak Memberikan XP Belajar

Aktivitas community tidak memberikan XP belajar.

Community memiliki sistem badge kontribusi sendiri.

---

## 13. Edge Cases

### EC-001 - User Menyelesaikan Materi Berulang Kali

Jika user membuka ulang materi yang sudah selesai, sistem tidak memberikan XP ulang.

---

### EC-002 - User Lulus Quiz Berulang Kali

Jika user mengulang quiz yang sudah pernah lulus, sistem tidak memberikan XP ulang.

---

### EC-003 - User Gagal Quiz

Jika user gagal quiz, XP tidak diberikan.

---

### EC-004 - User Melakukan Banyak Aktivitas dalam Satu Hari

Jika user menyelesaikan banyak materi atau quiz dalam satu hari, streak hanya dihitung sebagai satu hari aktif.

XP tetap diberikan sesuai aktivitas yang valid.

---

### EC-005 - User Melewatkan Satu Hari

Jika user tidak melakukan aktivitas valid dalam satu hari, streak terputus.

---

### EC-006 - XP Log Duplikat

Sistem harus mencegah XP log duplikat untuk aktivitas yang sama.

---

### EC-007 - Materi Dihapus Setelah XP Diberikan

Jika materi dinonaktifkan atau dihapus setelah user mendapat XP, XP historis user tetap aman.

---

## 14. Acceptance Criteria

### AC-001 - XP Materi Diberikan Saat Materi Selesai

Given user belum pernah menyelesaikan materi tertentu
When user menekan tombol selesai membaca
Then sistem memberikan XP materi
And mencatat XP log

---

### AC-002 - XP Materi Tidak Diberikan Ulang

Given user sudah pernah menyelesaikan materi tertentu
When user membuka ulang dan menekan selesai membaca
Then sistem tidak memberikan XP tambahan

---

### AC-003 - XP Quiz Diberikan Saat Pertama Kali Lulus

Given user belum pernah lulus quiz tertentu
When user lulus quiz dengan score ≥ 80%
Then sistem memberikan XP quiz
And mencatat XP log

---

### AC-004 - XP Quiz Tidak Diberikan Ulang

Given user sudah pernah lulus quiz tertentu
When user mengulang quiz dan lulus lagi
Then sistem tidak memberikan XP tambahan

---

### AC-005 - Level Naik Berdasarkan XP

Given total XP user mencapai threshold level berikutnya
When XP user diperbarui
Then sistem memperbarui level user

---

### AC-006 - Streak Bertambah dari Materi Selesai

Given user belum memiliki aktivitas valid hari ini
When user menyelesaikan satu materi
Then streak hari ini tercatat aktif

---

### AC-007 - Streak Bertambah dari Quiz

Given user belum memiliki aktivitas valid hari ini
When user menyelesaikan atau lulus quiz
Then streak hari ini tercatat aktif

---

### AC-008 - Login Tidak Menambah Streak

Given user login ke aplikasi
When user tidak menyelesaikan materi atau quiz
Then streak tidak bertambah

---

### AC-009 - Dashboard Menampilkan Gamification Summary

Given user login dan membuka dashboard
When dashboard ditampilkan
Then sistem menampilkan total XP, level, streak, dan progress belajar

---

### AC-010 - Community Tidak Menampilkan Streak

Given user membuat atau menjawab pertanyaan di community
When identitas user ditampilkan
Then sistem menampilkan kompetensi, level, dan badge jika ada
And tidak menampilkan streak

---

### AC-011 - Mobile-First Gamification

Given user membuka dashboard melalui perangkat mobile
When data XP, level, streak, dan progress ditampilkan
Then layout harus nyaman digunakan pada layar mobile

---

## 15. Out of Scope

Fitur berikut tidak masuk Modul Gamification MVP:

* Leaderboard
* Reward fisik
* Voucher
* Animasi level-up kompleks
* Daily mission khusus
* Daily challenge game
* Achievement kompleks
* Streak freeze
* Reminder push notification
* Badge berdasarkan XP
* Sistem ranking antar user
* XP dari community
* Sertifikat level

---

## 16. Data yang Dibutuhkan

### User

```text
id
total_xp
current_level
current_streak
longest_streak
last_streak_activity_date
created_at
updated_at
```

---

### XP Log

```text
id
user_id
source_type
source_id
activity_type
xp_amount
created_at
updated_at
```

Contoh `source_type`:

```text
lesson
quiz
assessment
```

Contoh `activity_type`:

```text
lesson_completed
quiz_passed
assessment_passed
```

---

### Level Rule

```text
id
level
required_xp
label
created_at
updated_at
```

Contoh:

```text
Level 1 - 0 XP
Level 2 - 100 XP
Level 3 - 250 XP
```

---

### Daily Activity

```text
id
user_id
activity_date
activity_type
source_type
source_id
created_at
updated_at
```

Contoh `activity_type`:

```text
lesson_completed
quiz_completed
```

---

## 17. Dependencies

Modul ini memiliki dependensi dengan:

* Modul Learning Content & Progress
* Modul Quiz & Assessment
* Modul Dashboard
* Modul Community Q&A
* Modul Admin Panel / CMS

---

## 18. Notes for Developer

* Gunakan XP log agar histori XP bisa diaudit.
* Hindari update XP tanpa log.
* Gunakan constraint atau logic untuk mencegah XP duplikat dari source yang sama.
* Level dapat dihitung ulang dari total XP atau disimpan di user untuk performa.
* Streak sebaiknya dihitung berdasarkan tanggal lokal user/server.
* Untuk MVP, gunakan timezone server Indonesia.
* Jangan jadikan XP sebagai penentu kompetensi.
* Jangan tampilkan streak di community.
* Gunakan layout mobile-first dengan container seperti `max-w-md mx-auto`.
