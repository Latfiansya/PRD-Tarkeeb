# PRD Modul 4 - Grammar Tree

## 1. Informasi Modul

**Nama Modul:** Grammar Tree
**Produk:** Tarkeeb MVP v1.0
**Platform:** Website Mobile-First
**Stack:** Laravel + Blade + Tailwind CSS + Alpine.js + PostgreSQL
**Prioritas:** High
**Status:** Draft PRD Modul 4

---

## 2. Objective

Modul Grammar Tree bertujuan untuk membantu user memahami struktur kalimat Arab melalui visualisasi kedudukan kata, i'rab, hubungan antar kata, serta alasan gramatikalnya.

Grammar Tree adalah fitur utama Tarkeeb dan menjadi pembeda utama dari aplikasi pembelajaran Nahwu-Shorof lain yang cenderung hanya menyajikan materi dalam bentuk teks.

Untuk MVP, Grammar Tree hanya dibuat berdasarkan contoh yang sudah disiapkan dan divalidasi oleh tim materi.

---

## 3. User Role

### Registered User

User yang sudah login, sudah menyelesaikan Placement Test, dan memiliki akses ke materi.

### Admin

User internal yang dapat mengelola seluruh data Grammar Tree.

### Tim Materi

User internal yang bertugas menginput dan memvalidasi contoh, kata, kedudukan, i'rab, hubungan, dan alasan i'rab.

---

## 4. User Story

### US-001 - Melihat Contoh Kalimat

Sebagai registered user, saya ingin melihat contoh kalimat Arab dalam materi agar saya dapat memahami penerapan kaidah yang sedang dipelajari.

### US-002 - Melihat Grammar Tree

Sebagai registered user, saya ingin melihat visualisasi Grammar Tree agar saya dapat memahami hubungan antar kata dalam kalimat.

### US-003 - Klik Kata

Sebagai registered user, saya ingin mengklik kata dalam contoh agar saya bisa melihat detail i'rab kata tersebut.

### US-004 - Melihat Detail Kata

Sebagai registered user, saya ingin melihat arti, kedudukan, i'rab, hubungan, dan alasan i'rab dari kata yang saya klik agar saya memahami mengapa kata tersebut memiliki posisi tertentu.

### US-005 - Melihat Materi Terkait

Sebagai registered user, saya ingin melihat tombol materi terkait agar nantinya saya dapat mendalami topik yang berhubungan dengan kata tersebut.

### US-006 - Admin Mengelola Grammar Tree

Sebagai admin atau tim materi, saya ingin mengelola data Grammar Tree agar contoh kalimat dapat divisualisasikan secara benar.

---

## 5. UI/UX Direction

Modul Grammar Tree harus dirancang dengan pendekatan mobile-first.

### Prinsip UI

* Grammar Tree harus nyaman dilihat pada layar mobile.
* Tampilan tidak boleh melebar keluar layar.
* Kata dalam contoh harus mudah diklik.
* Bottom sheet harus mudah dibuka dan ditutup.
* Informasi detail kata harus ringkas, jelas, dan tidak membebani user.
* Desain desktop tidak menjadi prioritas MVP.

### Target Viewport

```text id="lqv6yw"
360px - 430px width
```

### Komponen UI yang Disarankan

* Card contoh
* Area visual Grammar Tree
* Node kata
* Label kedudukan
* Garis/relasi sederhana antar node
* Bottom sheet detail kata
* Tombol “Lihat Materi Terkait”
* Modal “Coming Soon”

---

## 6. Scope Grammar Tree MVP

### Masuk MVP

Grammar Tree MVP mencakup:

1. Menampilkan contoh Arab dari materi.
2. Menampilkan kata-kata dalam contoh.
3. Menampilkan visualisasi sederhana hubungan antar kata.
4. User dapat klik kata.
5. Sistem menampilkan bottom sheet detail kata.
6. Bottom sheet menampilkan:

   * Kata
   * Arti
   * Kedudukan
   * I'rab
   * Hubungan dengan kata lain
   * Alasan i'rab
   * Tombol Lihat Materi Terkait
7. Tombol Lihat Materi Terkait menampilkan modal Coming Soon.

### Tidak Masuk MVP

Fitur berikut tidak masuk MVP:

1. Auto Grammar Tree.
2. Input kalimat bebas oleh user.
3. Analisis i'rab otomatis.
4. OCR.
5. AI explanation.
6. Visualisasi tree kompleks seperti NLP dependency parser penuh.
7. Materi terkait aktif.
8. Detail shorof lanjutan seperti wazan, tashrif, mauzun, huruf illat.
9. Animasi kompleks.

---

## 7. Definisi Entitas Grammar Tree

### 7.1 Example

Example adalah contoh kata, frasa, atau kalimat Arab yang muncul dalam sebuah materi.

Contoh:

```text id="7ijh5v"
ذهب محمد إلى المدرسة
```

Example berada di dalam Lesson/Materi.

Satu materi dapat memiliki lebih dari satu example.

---

### 7.2 Example Word

Example Word adalah kata yang menjadi bagian dari example.

Contoh:

```text id="8lejxk"
ذهب
محمد
إلى
المدرسة
```

Setiap Example Word dapat memiliki data gramatikal.

---

### 7.3 Grammar Node

Grammar Node adalah representasi kata dalam Grammar Tree.

Dalam MVP, Grammar Node dapat disamakan dengan Example Word yang memiliki metadata gramatikal.

Setiap node minimal memiliki:

* Kata
* Arti
* Kedudukan
* I'rab
* Hubungan dengan kata lain
* Alasan i'rab

---

### 7.4 Grammar Relation

Grammar Relation adalah hubungan antara satu kata dengan kata lain.

Contoh:

```text id="suqypi"
محمد berhubungan dengan ذهب
```

Relasi ini membantu user memahami mengapa suatu kata memiliki kedudukan tertentu.

---

## 8. User Flow

### 8.1 Flow Melihat Grammar Tree

```text id="b5mulh"
User membuka materi
↓
User melihat contoh kalimat
↓
Sistem menampilkan Grammar Tree
↓
User membaca visualisasi struktur kalimat
```

---

### 8.2 Flow Klik Kata

```text id="qb84lr"
User melihat Grammar Tree
↓
User klik salah satu kata
↓
Sistem membuka bottom sheet
↓
Sistem menampilkan detail kata
```

---

### 8.3 Flow Lihat Materi Terkait

```text id="3muedm"
User membuka bottom sheet detail kata
↓
User klik Lihat Materi Terkait
↓
Sistem menampilkan modal Coming Soon
```

---

## 9. Functional Requirements

### FR-001 - Menampilkan Example pada Materi

Sistem harus dapat menampilkan example pada halaman materi.

Example minimal menampilkan:

* Teks Arab
* Terjemahan jika tersedia
* Area Grammar Tree jika data tersedia

---

### FR-002 - Menampilkan Grammar Tree

Sistem harus menampilkan Grammar Tree untuk example yang memiliki data Grammar Tree.

Grammar Tree minimal menampilkan:

* Kata Arab
* Label kedudukan dasar
* Relasi visual sederhana antar kata jika tersedia

Contoh visual sederhana:

```text id="6mkzhc"
ذهب
Fi'il
   ↓
محمد
Fa'il
```

---

### FR-003 - Menampilkan Fallback Jika Grammar Tree Belum Ada

Jika example belum memiliki data Grammar Tree, sistem harus menampilkan fallback.

Contoh teks fallback:

```text id="p31z8r"
Grammar Tree untuk contoh ini belum tersedia.
```

---

### FR-004 - Klik Kata dalam Grammar Tree

User harus dapat mengklik kata/node dalam Grammar Tree.

Ketika kata diklik, sistem menampilkan bottom sheet detail kata.

---

### FR-005 - Bottom Sheet Detail Kata

Bottom sheet harus muncul dari bawah ke atas.

Bottom sheet minimal menampilkan:

* Kata
* Arti
* Kedudukan
* I'rab
* Hubungan dengan kata lain
* Alasan i'rab
* Tombol Lihat Materi Terkait

Contoh:

```text id="zohhtw"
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

---

### FR-006 - Menutup Bottom Sheet

User harus dapat menutup bottom sheet dengan:

* Tombol close
* Klik area luar bottom sheet
* Gesture/aksi close sederhana jika memungkinkan

Untuk MVP, tombol close sudah cukup.

---

### FR-007 - Tombol Lihat Materi Terkait

Bottom sheet harus menampilkan tombol:

```text id="72uzm1"
Lihat Materi Terkait
```

Untuk MVP, jika tombol diklik, sistem menampilkan modal:

```text id="n80yir"
Fitur Materi Terkait akan segera hadir.
```

---

### FR-008 - Admin Mengelola Example

Admin atau tim materi harus dapat mengelola example melalui CMS.

Admin dapat:

* Membuat example
* Mengedit example
* Menghapus/nonaktifkan example
* Menentukan lesson/materi induk
* Menentukan urutan example
* Mengisi teks Arab
* Mengisi terjemahan jika tersedia
* Mengatur status publish

---

### FR-009 - Admin Mengelola Example Word

Admin atau tim materi harus dapat mengelola kata dalam example.

Admin dapat:

* Menambahkan kata
* Mengedit kata
* Menghapus kata
* Mengatur urutan kata
* Mengisi arti
* Mengisi kedudukan
* Mengisi i'rab
* Mengisi hubungan dengan kata lain
* Mengisi alasan i'rab

---

### FR-010 - Admin Mengatur Relasi Kata

Admin atau tim materi harus dapat menentukan hubungan antar kata.

Contoh:

```text id="xol6ff"
Kata: محمد
Hubungan dengan: ذهب
Jenis hubungan: Fa'il dari Fi'il
```

Untuk MVP, relasi boleh disimpan secara sederhana sebagai teks hubungan.

---

### FR-011 - Grammar Tree Manual

Seluruh data Grammar Tree pada MVP dibuat secara manual oleh tim materi.

Sistem tidak menghasilkan Grammar Tree secara otomatis.

---

## 10. Business Rules

### BR-001 - Grammar Tree Hanya untuk Example dari Tim Materi

Grammar Tree hanya tersedia pada contoh yang dibuat dan diinput oleh tim materi.

---

### BR-002 - Tidak Ada Input Bebas User

User tidak dapat memasukkan kalimat sendiri untuk dianalisis pada MVP.

---

### BR-003 - Grammar Tree Harus Berdasarkan Konten Terverifikasi

Data Grammar Tree harus berasal dari input tim materi dan sebaiknya sudah divalidasi sebelum dipublish.

---

### BR-004 - Detail Kata Wajib Minimal

Setiap kata yang dapat diklik minimal harus memiliki:

```text id="en4v8g"
Kata
Arti
Kedudukan
I'rab
```

Jika hubungan dan alasan belum tersedia, kata masih boleh ditampilkan, tetapi bottom sheet harus menangani data kosong dengan baik.

---

### BR-005 - Materi Terkait Belum Aktif

Tombol Lihat Materi Terkait hanya menampilkan Coming Soon pada MVP.

---

### BR-006 - Grammar Tree Tidak Wajib Kompleks

Visualisasi Grammar Tree MVP tidak harus menyerupai parser linguistik kompleks.

Tujuan utama MVP adalah membantu user memahami kedudukan kata secara visual dan praktis.

---

### BR-007 - Example Kata Tunggal Tidak Wajib Grammar Tree

Jika example hanya berupa kata tunggal, sistem dapat menampilkan analisis kata, bukan tree relasi.

Contoh:

```text id="rde1s6"
كتاب

Arti:
Buku

Jenis:
Isim
```

---

## 11. Edge Cases

### EC-001 - Example Tidak Memiliki Grammar Tree

Jika example tidak memiliki data Grammar Tree, sistem menampilkan fallback dan tidak error.

---

### EC-002 - Kata Tidak Memiliki Data Lengkap

Jika sebuah kata belum memiliki data lengkap, bottom sheet tetap terbuka tetapi field kosong ditampilkan sebagai:

```text id="zvt0pe"
Belum tersedia
```

---

### EC-003 - User Klik Area Kosong

Jika user klik area kosong di luar node/kata, tidak ada aksi yang terjadi.

---

### EC-004 - Example Terlalu Panjang

Jika example terlalu panjang untuk layar mobile, sistem harus tetap menjaga layout agar tidak melebar keluar layar.

Solusi MVP:

* Gunakan horizontal scroll pada area Grammar Tree jika diperlukan.
* Atau pecah tampilan menjadi beberapa baris.

---

### EC-005 - Data Relasi Mengarah ke Kata yang Dihapus

Jika kata yang menjadi target relasi dihapus/nonaktif, sistem tidak boleh error.

Untuk MVP, sebaiknya kata tidak dihapus permanen jika sudah memiliki relasi.

---

### EC-006 - Grammar Tree Belum Dipublish

Jika Grammar Tree masih draft atau belum lengkap, user tidak boleh melihat data tersebut.

---

## 12. Acceptance Criteria

### AC-001 - User Dapat Melihat Example

Given user membuka materi yang memiliki example
When halaman materi ditampilkan
Then sistem menampilkan example Arab pada materi tersebut

---

### AC-002 - User Dapat Melihat Grammar Tree

Given example memiliki data Grammar Tree
When user membuka materi
Then sistem menampilkan visualisasi Grammar Tree

---

### AC-003 - Fallback Grammar Tree Muncul

Given example tidak memiliki data Grammar Tree
When user membuka materi
Then sistem menampilkan pesan bahwa Grammar Tree belum tersedia

---

### AC-004 - User Dapat Klik Kata

Given Grammar Tree ditampilkan
When user klik salah satu kata/node
Then sistem membuka bottom sheet detail kata

---

### AC-005 - Bottom Sheet Menampilkan Detail Kata

Given user klik kata dalam Grammar Tree
When bottom sheet terbuka
Then sistem menampilkan kata, arti, kedudukan, i'rab, hubungan, dan alasan i'rab

---

### AC-006 - Bottom Sheet Dapat Ditutup

Given bottom sheet sedang terbuka
When user klik tombol close
Then bottom sheet tertutup

---

### AC-007 - Tombol Materi Terkait Menampilkan Coming Soon

Given bottom sheet detail kata terbuka
When user klik Lihat Materi Terkait
Then sistem menampilkan modal Coming Soon

---

### AC-008 - Admin Dapat Membuat Example

Given admin masuk ke CMS
When admin membuat example dengan data valid
Then example berhasil tersimpan dan dapat muncul pada materi terkait

---

### AC-009 - Admin Dapat Mengelola Kata dalam Example

Given admin masuk ke CMS
When admin menambahkan kata dan data gramatikalnya
Then kata tersebut dapat muncul dalam Grammar Tree

---

### AC-010 - Data Kosong Tidak Menyebabkan Error

Given sebuah kata memiliki field hubungan atau alasan yang kosong
When user membuka bottom sheet kata tersebut
Then sistem tetap menampilkan bottom sheet
And field kosong ditampilkan sebagai “Belum tersedia”

---

### AC-011 - Mobile-First Grammar Tree

Given user membuka Grammar Tree melalui perangkat mobile
When Grammar Tree ditampilkan
Then layout harus tetap nyaman digunakan pada layar mobile
And kata/node mudah diklik
And konten tidak melebar keluar layar secara tidak terkontrol

---

## 13. Out of Scope

Fitur berikut tidak masuk Modul Grammar Tree MVP:

* Auto Grammar Tree
* NLP parser
* AI i'rab analyzer
* OCR input
* Input kalimat bebas
* Drag and drop tree
* Editing Grammar Tree dari sisi user
* Animasi tree kompleks
* Detail shorof lanjutan
* Materi terkait aktif
* Export Grammar Tree
* Sharing Grammar Tree
* Multiple analysis version untuk satu kalimat

---

## 14. Data yang Dibutuhkan

### Example

```text id="hav8sw"
id
lesson_id
arabic_text
translation
order_index
is_published
created_at
updated_at
```

---

### Example Word / Grammar Node

```text id="ap4a5j"
id
example_id
word_text
meaning
position_index
grammar_role
irob
related_word_id
relationship_label
irob_reason
is_clickable
created_at
updated_at
```

Keterangan:

* `word_text`: kata Arab
* `meaning`: arti kata
* `position_index`: urutan kata dalam contoh
* `grammar_role`: kedudukan kata, misalnya Fa'il, Mubtada', Khabar
* `irob`: status i'rab, misalnya Marfu', Manshub, Majrur
* `related_word_id`: relasi ke kata lain dalam example yang sama
* `relationship_label`: label hubungan, misalnya Fa'il dari Fi'il
* `irob_reason`: alasan gramatikal
* `is_clickable`: apakah kata dapat diklik oleh user

---

### Optional Visual Data

Jika dibutuhkan, sistem dapat menambahkan field:

```text id="r3qiee"
display_group
display_level
display_order
```

Fungsinya untuk membantu frontend mengatur posisi visual tree.

Namun untuk MVP, visualisasi dapat dibuat sederhana berdasarkan urutan kata dan relasi.

---

## 15. Dependencies

Modul ini memiliki dependensi dengan:

* Modul Learning Content & Progress
* Modul Admin Panel / CMS
* Modul UI Mobile-First
* Modul Future Scope Materi Terkait

---

## 16. Notes for Developer

* Grammar Tree MVP harus sederhana dan stabil.
* Jangan membangun parser otomatis.
* Data Grammar Tree harus diinput manual melalui CMS.
* Gunakan Alpine.js untuk membuka/tutup bottom sheet.
* Gunakan layout mobile-first dengan container seperti `max-w-md mx-auto`.
* Pastikan teks Arab ditampilkan dengan ukuran yang nyaman dibaca.
* Pastikan arah teks Arab ditangani dengan baik.
* Jika memungkinkan, gunakan properti `dir="rtl"` untuk teks Arab.
* Jangan memberi XP hanya karena user membuka Grammar Tree.
* Grammar Tree adalah bagian dari materi, bukan aktivitas XP terpisah.
* Gunakan fallback jika data Grammar Tree belum tersedia agar halaman tidak error.
