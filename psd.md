# PSD - Tarkeeb MVP v1.0

## 1. Informasi Dokumen

**Nama Produk:** Tarkeeb
**Jenis Produk:** Platform pembelajaran Nahwu-Shorof berbasis web mobile-first
**Versi Dokumen:** PSD MVP v1.0
**Status:** Final untuk tahap PRD
**Platform MVP:** Website mobile-first
**Target Pengembangan:** Prototype MVP untuk validasi awal dan demonstrasi kepada investor

---

## 2. Product Overview

Tarkeeb adalah platform pembelajaran Nahwu-Shorof yang dirancang untuk membantu pengguna memahami struktur bahasa Arab secara lebih visual, terarah, dan interaktif.

Fokus utama Tarkeeb bukan pada AI, OCR, atau pemindaian teks otomatis, melainkan pada pengalaman belajar berbasis:

* Materi Nahwu-Shorof terstruktur
* Contoh kalimat Arab
* Grammar Tree interaktif
* Quiz pembelajaran
* Progress belajar
* Community Q&A

Tujuan MVP adalah membuktikan bahwa pendekatan visual melalui Grammar Tree dapat membantu pengguna memahami i'rab, kedudukan kata, dan hubungan antar kata dalam kalimat Arab.

---

## 3. Product Positioning

Tarkeeb diposisikan sebagai platform pembelajaran Nahwu-Shorof yang lebih visual, interaktif, dan relevan untuk kalangan akademik dibanding aplikasi pembelajaran bahasa Arab umum.

Tarkeeb bukan sekadar aplikasi hafalan materi, tetapi media bantu untuk memahami logika struktur bahasa Arab.

### USP Utama

**Visualisasi i'rab dan struktur kalimat Arab melalui Grammar Tree interaktif.**

---

## 4. Target User

### Target Utama

* Mahasiswa Pendidikan Bahasa Arab
* Mahasiswa Bahasa dan Sastra Arab
* Santri tingkat lanjut
* Akademisi atau dosen bahasa Arab
* Pengajar bahasa Arab
* Pelajar bahasa Arab yang sudah memiliki dasar

### Bukan Target Utama MVP

* Pengguna yang benar-benar belum pernah belajar bahasa Arab sama sekali
* Pengguna yang hanya ingin belajar percakapan bahasa Arab sehari-hari
* Pengguna yang membutuhkan penerjemah otomatis bahasa Arab

Walaupun Tarkeeb menyediakan materi beginner, target utamanya tetap pengguna yang sudah memiliki ketertarikan atau dasar pembelajaran bahasa Arab.

---

## 5. Problem Statement

Pembelajaran Nahwu sering dianggap sulit karena:

* Materi terasa abstrak
* Pembelajaran sering berbasis hafalan
* User kesulitan menentukan kedudukan kata dalam kalimat
* User kesulitan memahami hubungan antar kata
* User tidak selalu memiliki pendamping saat belajar mandiri
* Media pembelajaran Nahwu digital yang interaktif masih terbatas

Tarkeeb hadir untuk menjawab masalah tersebut melalui pembelajaran visual, bertahap, dan interaktif.

---

## 6. MVP Goals

MVP Tarkeeb bertujuan untuk:

1. Menyediakan prototype pembelajaran Nahwu berbasis web mobile-first.
2. Menguji apakah Grammar Tree membantu user memahami i'rab.
3. Menguji apakah user tertarik belajar Nahwu melalui materi terstruktur dan visual.
4. Menyediakan minimal 5 bab awal pada tier Beginner.
5. Menyediakan fitur quiz, progress, XP, level, streak, dan community Q&A.
6. Menjadi dasar validasi sebelum pengembangan aplikasi mobile.

---

## 7. MVP Scope

### Fitur yang Masuk MVP

1. Landing Page
2. Register dan Login
3. Dashboard User
4. Placement Test
5. Materi 5 bab awal pada tier Beginner
6. Contoh kalimat pada setiap materi
7. Grammar Tree interaktif
8. Bottom sheet detail kata
9. Quiz materi
10. Assessment akhir bab
11. Progress belajar
12. XP dan Level
13. Streak
14. Community Q&A
15. Badge kontribusi community
16. Admin Panel / CMS

---

## 8. Out of Scope MVP

Fitur berikut tidak dikerjakan pada MVP v1:

1. AI Assistant
2. OCR / Smart Scan
3. Auto Grammar Tree
4. Input kalimat bebas oleh user
5. Aplikasi mobile native
6. Payment gateway
7. Materi terkait aktif
8. Realtime chat
9. Attach gambar atau file di community
10. Best answer formal
11. Kategori community
12. Leaderboard
13. Notifikasi push
14. Sistem subscription otomatis

Fitur tersebut dapat dibahas kembali setelah MVP v1 tervalidasi.

---

## 9. Tech Stack MVP

### Core Stack

| Komponen         | Teknologi                            |
| ---------------- | ------------------------------------ |
| Backend          | Laravel                              |
| Frontend         | Blade                                |
| Styling          | Tailwind CSS                         |
| Interaksi ringan | Alpine.js                            |
| Database         | PostgreSQL                           |
| Admin Panel      | Filament                             |
| Authentication   | Laravel Auth / Starter Kit           |
| Deployment awal  | Hosting Laravel murah atau VPS kecil |
| AI/OCR           | Ditunda                              |

### Prinsip Pemilihan Stack

Stack dipilih agar:

* Cepat dikembangkan
* Mudah dipahami oleh tim
* Cocok untuk MVP
* Tidak menambah kompleksitas frontend
* Mudah dibuat admin panel
* Hemat biaya
* Tetap scalable untuk pengembangan awal

## ## 9A. UI/UX Direction

Tarkeeb MVP memiliki dua arah desain UI/UX yang berbeda berdasarkan jenis pengguna dan kebutuhan penggunaannya.

### 9A.1 Frontend User - Mobile-First

Frontend user Tarkeeb dirancang dengan pendekatan mobile-first dan dioptimalkan untuk penggunaan melalui smartphone.

Bagian frontend user mencakup:

* Landing page
* Register dan login
* Dashboard user
* Placement Test
* Daftar bab dan materi
* Halaman materi
* Grammar Tree
* Quiz dan assessment
* Community Q&A
* Profil user

Prinsip desain frontend user:

* Optimal untuk layar smartphone.
* Menggunakan layout satu kolom.
* Menggunakan card-based layout.
* Menggunakan tombol yang nyaman ditekan dengan jari.
* Menggunakan bottom navigation jika diperlukan.
* Menggunakan bottom sheet untuk interaksi seperti detail Grammar Tree.
* Fokus pada pengalaman seperti aplikasi mobile.
* Tampilan desktop tidak menjadi prioritas MVP.

Jika frontend user dibuka melalui desktop, sistem boleh tetap menampilkan layout mobile dalam container kecil di tengah layar.

Contoh pendekatan layout:

```text id="rgjyel"
max-w-md mx-auto min-h-screen
```

---

### 9A.2 Admin Panel / CMS - Desktop-First

Admin Panel / CMS Tarkeeb dirancang dengan pendekatan desktop-first karena digunakan untuk input, pengelolaan, dan moderasi sumber daya aplikasi yang kompleks oleh admin dan tim materi.

Bagian Admin Panel / CMS mencakup:

* Pengelolaan user
* Pengelolaan tier
* Pengelolaan bab
* Pengelolaan materi
* Pengelolaan contoh kalimat
* Pengelolaan data Grammar Tree
* Pengelolaan quiz dan assessment
* Pengelolaan soal dan jawaban
* Pengelolaan community
* Pengelolaan tag
* Pengelolaan badge
* Moderasi pertanyaan dan jawaban

Prinsip desain Admin Panel / CMS:

* Optimal digunakan melalui laptop atau desktop.
* Tidak wajib optimal untuk mobile.
* Mendukung tampilan tabel, form panjang, filter, dan pencarian data.
* Memudahkan admin dan tim materi dalam input data dalam jumlah banyak.
* Mengutamakan efisiensi pengelolaan konten dibanding tampilan mobile.
* Menggunakan Filament sebagai admin panel Laravel.

Tampilan CMS tidak wajib optimal pada mobile, selama dapat digunakan dengan baik pada desktop/laptop.

---

### 9A.3 Kesimpulan Arah UI/UX MVP

```text id="j4yz6k"
Frontend user Tarkeeb:
Mobile-first

Admin Panel / CMS:
Desktop-first
```

Keputusan ini diambil karena user biasa dan admin memiliki kebutuhan penggunaan yang berbeda. User biasa fokus pada pengalaman belajar melalui smartphone, sedangkan admin dan tim materi fokus pada pengelolaan data yang lebih nyaman dilakukan melalui desktop/laptop.


---

## 10. User Role

### 1. Guest

Guest adalah pengguna yang belum login.

Hak akses:

* Melihat landing page
* Melihat preview fitur
* Melihat informasi umum produk

Batasan:

* Tidak bisa mengakses materi
* Tidak bisa mengakses Grammar Tree
* Tidak bisa mengakses quiz
* Tidak bisa mengakses community
* Tidak bisa mengikuti placement test

---

### 2. Registered User

Registered user adalah pengguna yang sudah membuat akun.

Hak akses:

* Mengikuti placement test
* Mengakses dashboard
* Mengakses materi sesuai hasil kompetensi
* Membaca materi
* Melihat contoh
* Menggunakan Grammar Tree
* Mengerjakan quiz
* Mengikuti assessment akhir bab
* Mendapatkan XP
* Meningkatkan level
* Memiliki streak
* Mengakses community
* Membuat pertanyaan
* Menjawab pertanyaan
* Menandai jawaban sebagai membantu

---

### 3. Admin

Admin adalah tim internal Tarkeeb.

Hak akses:

* Mengelola user
* Mengelola tier
* Mengelola bab
* Mengelola materi
* Mengelola contoh kalimat
* Mengelola Grammar Tree
* Mengelola quiz
* Mengelola soal
* Mengelola community
* Melakukan moderasi konten

---

### 4. Tim Materi

Tim materi adalah user internal yang bertugas mengelola konten pembelajaran.

Hak akses:

* Membuat dan mengedit bab
* Membuat dan mengedit materi
* Membuat dan mengedit contoh kalimat
* Membuat dan mengedit data Grammar Tree
* Membuat dan mengedit quiz
* Membuat dan mengedit soal

---

## 11. Learning Flow

### Alur User Baru

```text
Landing Page
↓
Register
↓
Dashboard
↓
Modal Wajib Placement Test
↓
Placement Test
↓
Hasil Kompetensi
↓
Akses materi sesuai kompetensi
↓
Belajar materi
↓
Melihat contoh
↓
Grammar Tree
↓
Quiz opsional materi
↓
Assessment akhir bab
↓
Bab berikutnya terbuka jika lulus
```

### Catatan

User masuk ke dashboard setelah register, tetapi sebelum mulai belajar akan muncul modal wajib placement test.

Isi modal:

```text
Selamat datang di Tarkeeb.

Sebelum mulai belajar, silakan ikuti Placement Test terlebih dahulu agar kami dapat menyesuaikan akses materi dengan kemampuan awal Anda.

[Mulai Test]
```

User belum bisa mulai belajar sebelum menyelesaikan placement test.

---

## 12. Struktur Pembelajaran

Struktur pembelajaran Tarkeeb menggunakan pola:

```text
Tier
└── Bab
    ├── Materi 1
    ├── Quiz Materi 1
    ├── Materi 2
    ├── Quiz Materi 2
    └── Assessment Akhir Bab
```

Contoh:

```text
Beginner
└── Bab 1: Pengenalan Struktur Bahasa Arab
    ├── Materi 1: Kalimah
    ├── Quiz Materi 1
    ├── Materi 2: Jumlah
    ├── Quiz Materi 2
    └── Assessment Akhir Bab
```

### MVP Content Scope

MVP hanya mencakup:

* 5 bab awal
* Semua bab berada pada tier Beginner
* Setiap bab memiliki beberapa materi/subbab
* Setiap materi memiliki contoh
* Setiap materi memiliki Grammar Tree atau analisis contoh
* Quiz materi bersifat opsional
* Assessment akhir bab bersifat wajib untuk membuka bab berikutnya

---

## 13. Materi

### Definisi Materi

Materi adalah unit pembelajaran utama di dalam sebuah bab.

Setiap materi minimal memiliki:

* Judul
* Isi penjelasan
* Contoh
* Grammar Tree atau analisis contoh
* Status progress user

### Status Progress Materi

Status materi terdiri dari:

1. Belum Dibuka
2. Sedang Dipelajari
3. Selesai

### Aturan Materi Selesai

Materi dianggap selesai ketika user membuka materi hingga bagian akhir.

User tidak harus mengerjakan quiz agar materi dianggap selesai.

---

## 14. Contoh dan Grammar Tree

### Definisi Contoh

Contoh adalah kata, frasa, atau kalimat Arab yang digunakan untuk menjelaskan materi.

Contoh dapat berupa:

* Kata tunggal
* Frasa
* Kalimat/jumlah

### Grammar Tree MVP

Grammar Tree hanya dibuat dari contoh yang disediakan oleh tim materi.

Grammar Tree tidak dibuat dari input bebas user.

Untuk MVP, tidak ada fitur auto grammar tree.

---

## 15. Detail Grammar Tree

Saat user melihat contoh kalimat, user dapat mengklik kata tertentu.

Setelah kata diklik, sistem menampilkan bottom sheet dari bawah ke atas.

### Isi Bottom Sheet

Bottom sheet menampilkan:

* Kata
* Arti
* Kedudukan
* I'rab
* Hubungan dengan kata lain
* Alasan i'rab
* Tombol Lihat Materi Terkait

Contoh:

```text
محمد

Arti:
Muhammad

Kedudukan:
Fa'il

I'rab:
Marfu'

Hubungan dengan:
ذهب

Alasan:
Karena menjadi pelaku pekerjaan.

[Lihat Materi Terkait]
```

### Materi Terkait

Untuk MVP, tombol **Lihat Materi Terkait** tetap ditampilkan, tetapi ketika diklik hanya memunculkan modal:

```text
Fitur Materi Terkait akan segera hadir.
```

Alasan fitur ini belum diaktifkan pada MVP adalah karena materi yang direferensikan bisa saja belum tersedia dalam 5 bab awal.

---

## 16. Placement Test

Placement test digunakan untuk menentukan kompetensi awal dan akses awal user terhadap materi.

### Format Placement Test MVP

* Bentuk soal: pilihan ganda
* Soal dibagi berdasarkan tier:

  * Beginner
  * Intermediate
  * Advanced
* Jumlah soal belum dikunci secara final
* Contoh proyeksi: 90 soal

  * 30 soal Beginner
  * 30 soal Intermediate
  * 30 soal Advanced

### Penilaian Placement Test

Penilaian dilakukan per tier.

Contoh:

```text
Beginner Score
Intermediate Score
Advanced Score
```

Setiap tier dihitung persentase jawaban benarnya.

---

## 17. Kompetensi User

Kompetensi adalah label kemampuan user berdasarkan hasil placement test atau assessment kenaikan tier.

### Label Kompetensi

1. Beginner
2. Intermediate
3. Advanced
4. Expert

### Fungsi Kompetensi

Kompetensi digunakan untuk:

* Menentukan akses awal materi
* Ditampilkan di community
* Memberikan sinyal kemampuan user kepada user lain

Kompetensi tidak digunakan untuk:

* Menentukan XP
* Menentukan level
* Menentukan progress belajar
* Menentukan badge community

---

## 18. Aturan Penentuan Kompetensi dan Akses Awal

### Beginner

User dianggap berada pada akses Beginner jika:

```text
Beginner Score < 80%
```

atau user belum memenuhi syarat untuk membuka tier di atasnya.

### Intermediate

User dapat membuka tier Intermediate jika:

```text
Beginner Score ≥ 80%
AND
Intermediate Score ≥ 80%
```

### Advanced

User dapat membuka tier Advanced jika:

```text
Beginner Score ≥ 80%
AND
Intermediate Score ≥ 80%
AND
Advanced Score ≥ 80%
```

### Expert

User mendapatkan title Expert jika:

```text
Beginner Score ≥ 95%
AND
Intermediate Score ≥ 95%
AND
Advanced Score ≥ 95%
```

Expert mendapatkan akses ke seluruh materi.

### Aturan Khusus

Jika user mendapatkan skor tinggi pada tier atas tetapi gagal memenuhi minimum score pada tier bawah, maka user tetap dianggap belum layak naik tier.

Contoh:

```text
Beginner Score = 70%
Intermediate Score = 90%
Advanced Score = 90%
```

Maka user tetap berada pada akses Beginner, karena belum memenuhi minimum score Beginner.

---

## 19. Unlock Materi dan Bab

### Prinsip Unlock

Nahwu diperlakukan sebagai pembelajaran berjenjang.

Oleh karena itu, user perlu membuka materi secara bertahap berdasarkan hasil placement test dan assessment.

### Aturan Unlock

* Placement test menentukan akses awal user.
* User dapat membuka seluruh bab dalam tier yang sudah terbuka.
* Untuk membuka bab berikutnya dalam alur belajar, user perlu menyelesaikan assessment akhir bab.
* Untuk membuka tier berikutnya, user perlu menyelesaikan seluruh materi pada tier aktif dan lulus assessment yang disediakan.

### Assessment Kenaikan Tier

Jika user sudah menyelesaikan seluruh materi dalam suatu tier, maka user dapat mengikuti assessment kenaikan tier.

Jika lulus dengan nilai minimal 80%, user dapat membuka tier berikutnya.

---

## 20. Quiz Materi

Quiz materi adalah quiz yang terkait dengan materi tertentu.

### Karakteristik Quiz Materi

* Bentuk soal: pilihan ganda
* Bersifat opsional
* Disarankan untuk dikerjakan
* Memberikan XP tambahan jika lulus
* Membantu validasi pemahaman user terhadap materi
* Boleh diulang berkali-kali

### Minimum Score

Quiz materi dianggap lulus jika:

```text
Score ≥ 80%
```

### Jumlah Soal

Jumlah soal minimal yang disarankan:

```text
5 soal
```

---

## 21. Assessment Akhir Bab

Assessment akhir bab adalah evaluasi yang menguji seluruh materi dalam satu bab.

### Karakteristik Assessment Akhir Bab

* Bentuk soal: pilihan ganda
* Wajib untuk membuka bab berikutnya
* Menguji seluruh materi dalam bab tersebut
* Boleh diulang berkali-kali
* Memberikan XP jika lulus

### Minimum Score

Assessment akhir bab dianggap lulus jika:

```text
Score ≥ 80%
```

---

## 22. XP

XP adalah poin aktivitas belajar user.

### Sumber XP

User mendapatkan XP dari:

1. Menyelesaikan materi
2. Lulus quiz materi
3. Lulus assessment akhir bab

### Prinsip XP

XP digunakan untuk menunjukkan aktivitas belajar.

XP tidak menunjukkan kompetensi akademik user.

XP tidak menentukan akses materi.

XP tidak menentukan badge community.

---

## 23. Level

Level dihitung berdasarkan total XP user.

### Fungsi Level

Level digunakan sebagai indikator aktivitas belajar user.

Level ditampilkan di:

* Dashboard user
* Profil user
* Community

### Catatan

Level tidak sama dengan kompetensi.

Contoh:

```text
User A:
Kompetensi: Advanced
Level: 2

User B:
Kompetensi: Beginner
Level: 15
```

Artinya User A lebih tinggi secara kompetensi, tetapi User B lebih aktif belajar di aplikasi.

---

## 24. Streak

Streak adalah indikator konsistensi belajar harian user.

### Aturan Streak

Streak bertambah jika dalam satu hari user melakukan minimal salah satu aktivitas berikut:

```text
Menyelesaikan minimal 1 materi
ATAU
Menyelesaikan minimal 1 quiz
```

### Catatan

* Login saja tidak menambah streak.
* Membuka aplikasi saja tidak menambah streak.
* Streak bersifat personal.
* Streak tidak ditampilkan di community.
* Streak ditampilkan di dashboard user.

---

## 25. Community Q&A

Community adalah forum tanya jawab antar user.

Model community mengacu pada konsep Q&A forum seperti Stack Overflow, bukan feed sosial seperti Facebook.

### Tujuan Community

Community dibuat agar user:

* Bisa bertanya ketika bingung
* Bisa membantu user lain
* Tidak merasa belajar sendiri
* Bisa berdiskusi seputar materi Nahwu-Shorof
* Bisa berbagi pemahaman

### Fitur Community MVP

User dapat:

* Membuat pertanyaan berbasis teks
* Menambahkan tag
* Melihat pertanyaan user lain
* Menjawab pertanyaan
* Menandai jawaban sebagai membantu
* Melihat level dan kompetensi user lain
* Melihat badge kontribusi user lain jika ada

### Tidak Ada di MVP

* Attach gambar
* Attach file
* Realtime chat
* Kategori forum
* Best answer formal
* Direct message antar user

---

## 26. Tag Community

Pada MVP, community belum memiliki kategori, tetapi sudah mendukung tag.

Contoh tag:

```text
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

Tag digunakan untuk membantu user menemukan pertanyaan yang relevan.

---

## 27. Helpful Answer

Jawaban di community dapat ditandai sebagai membantu.

Yang dapat menandai jawaban sebagai membantu:

* Penanya
* User lain

Helpful answer digunakan sebagai sinyal bahwa suatu jawaban bermanfaat.

Untuk MVP, tidak ada sistem best answer formal.

Jawaban yang banyak ditandai membantu secara tidak langsung dianggap sebagai jawaban yang lebih kredibel atau berguna.

---

## 28. Badge Community

Badge adalah indikator kontribusi user dalam community.

Badge tidak berasal dari XP.

Badge tidak berasal dari level.

Badge tidak berasal dari kompetensi.

### Sumber Badge

Badge didapatkan berdasarkan kontribusi user di community, terutama:

* Jumlah jawaban yang diberikan
* Jumlah jawaban yang ditandai membantu

### Contoh Badge

* Penolong Pemula
* Kontributor Aktif
* Mentor Komunitas

### Fungsi Badge

Badge digunakan untuk:

* Mendorong user saling membantu
* Memberikan apresiasi kepada user aktif
* Memberikan sinyal kontribusi di community

---

## 29. Tampilan Identitas User di Community

Pada community, setiap user yang bertanya atau menjawab akan menampilkan:

```text
Nama User
Kompetensi
Level
Badge kontribusi jika ada
```

Contoh:

```text
Ahmad
Advanced · Level 4 · Kontributor Aktif
```

Kompetensi menunjukkan kemampuan.

Level menunjukkan aktivitas belajar.

Badge menunjukkan kontribusi community.

---

## 30. Dashboard User

Dashboard adalah halaman utama setelah user login.

Dashboard menampilkan:

* Sapaan user
* Kompetensi user
* Level user
* Total XP
* Streak
* Progress belajar
* Materi yang sedang dipelajari
* Akses ke community
* Status placement test jika belum dikerjakan

Contoh konsep:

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
Bab 1 - Jumlah

Progress:
60%
```

---

## 31. Admin Panel / CMS

Admin panel digunakan untuk mengelola konten dan sistem.

Admin panel dibuat sederhana, fungsional, dan tidak perlu desain terlalu kompleks.

### Fitur CMS MVP

Admin atau tim materi dapat mengelola:

1. Tier
2. Bab
3. Materi
4. Contoh kalimat
5. Grammar Tree
6. Quiz
7. Soal
8. User
9. Community
10. Badge

### Prinsip CMS

CMS harus memudahkan tim materi untuk input konten tanpa bergantung penuh pada programmer.

Programmer tidak boleh menjadi bottleneck untuk input materi.

---

## 32. Struktur Data Konten Tingkat Tinggi

Struktur data pembelajaran secara konseptual:

```text
Tier
└── Chapter
    └── Lesson
        ├── Content
        ├── Example
        │   └── Example Word / Grammar Node
        └── Quiz
```

Struktur community secara konseptual:

```text
Community Question
├── Tags
└── Answers
    └── Helpful Votes
```

Struktur progress secara konseptual:

```text
User
├── Competency
├── XP
├── Level
├── Streak
└── Progress
```

Detail database akan dibahas pada dokumen Database Design.

---

## 33. Monetization

Payment gateway tidak masuk MVP v1.

Untuk MVP v1, fokus utama adalah:

* Validasi produk
* Validasi learning flow
* Validasi Grammar Tree
* Validasi community
* Demonstrasi kepada investor

Payment gateway akan dibahas pada versi berikutnya setelah MVP v1 berjalan.

---

## 34. Future Scope

Fitur yang dapat dikembangkan setelah MVP v1:

1. Payment gateway
2. Subscription Tarkeeb Prime
3. AI Assistant
4. OCR / Smart Scan
5. Auto Grammar Tree
6. Input kalimat bebas oleh user
7. Materi terkait aktif
8. Mobile app Android
9. Push notification
10. Leaderboard
11. Daily challenge
12. Attach gambar di community
13. Moderation bot
14. Re-test kompetensi
15. Sertifikat pembelajaran

---

## 35. MVP Success Criteria

MVP dianggap berhasil jika:

1. User dapat register dan login.
2. User dapat mengikuti placement test.
3. User mendapatkan kompetensi berdasarkan hasil placement test.
4. User dapat mengakses materi sesuai kompetensi.
5. User dapat membaca minimal 5 bab awal pada tier Beginner.
6. User dapat melihat contoh pada materi.
7. User dapat menggunakan Grammar Tree.
8. User dapat membuka detail kata melalui bottom sheet.
9. User dapat mengerjakan quiz materi.
10. User dapat mengerjakan assessment akhir bab.
11. Sistem dapat mencatat progress belajar.
12. Sistem dapat memberikan XP.
13. Sistem dapat menaikkan level berdasarkan XP.
14. Sistem dapat mencatat streak.
15. User dapat membuat pertanyaan di community.
16. User dapat menjawab pertanyaan di community.
17. User dapat menandai jawaban sebagai membantu.
18. Admin dapat mengelola konten melalui CMS.
19. Prototype dapat digunakan untuk demo investor.
20. Prototype dapat digunakan untuk uji coba user awal.

---

## 36. Risiko Produk

### 1. Produksi Konten Lambat

Risiko terbesar Tarkeeb bukan teknologi, tetapi produksi dan standarisasi konten.

Mitigasi:

* Fokus pada 5 bab awal
* Gunakan CMS sederhana
* Prioritaskan kualitas konten daripada jumlah bab
* Grammar Tree hanya dibuat untuk contoh yang sudah siap

---

### 2. Grammar Tree Terlalu Kompleks

Jika Grammar Tree dibuat terlalu detail sejak awal, tim materi dan programmer bisa kewalahan.

Mitigasi:

* MVP hanya menampilkan arti, kedudukan, i'rab, hubungan, dan alasan
* Detail shorof lanjutan ditunda
* Materi terkait aktif ditunda

---

### 3. Community Sepi

Community kosong dapat terlihat buruk.

Mitigasi:

* Tim internal dapat menyiapkan beberapa pertanyaan awal
* Community tetap dibuat sederhana
* Fokus pada Q&A, bukan feed sosial

---

### 4. Scope Melebar

Fitur seperti AI, OCR, auto grammar tree, dan mobile app dapat mengganggu fokus MVP.

Mitigasi:

* Semua fitur tersebut dinyatakan out of scope MVP
* Fokus MVP tetap pada 5 bab, Grammar Tree, Quiz, dan Community

---

## 37. Final MVP Definition

MVP Tarkeeb v1 adalah web mobile-first berbasis Laravel yang menyediakan pembelajaran Nahwu-Shorof pada 5 bab awal tier Beginner, dilengkapi dengan Grammar Tree interaktif, quiz, progress belajar, XP, level, streak, placement test, community Q&A, badge kontribusi, dan CMS internal.

MVP tidak mencakup AI, OCR, auto grammar tree, payment gateway, maupun aplikasi mobile native.

Fokus utama MVP adalah membuktikan bahwa visualisasi Grammar Tree dapat membantu user memahami i'rab dan struktur kalimat Arab secara lebih jelas dibanding pembelajaran tekstual biasa.

---

