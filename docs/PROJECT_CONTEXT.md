# SoundScape — Project Context

> Dokumen acuan bersama untuk tim hackathon **STACK 2026** dan untuk sesi AI setiap anggota.
> Baca dokumen ini di awal setiap sesi supaya keputusan yang sudah ada dipakai secara konsisten.

| Metadata | Nilai |
| --- | --- |
| Versi dokumen | 0.6 |
| Terakhir diperbarui | 28 November 2026 |
| Dokumen terkait | `SEMIFINAL_SUBMISSION.md` — ketentuan dan rencana semifinal · `STACK2026_SUBMISSION_SPEC.md` — ketentuan preliminary (belum ada di repo) · `assets/` — swimlane alur (lihat [§6.0](#60-diagram-alur)) · `../AGENTS.md` — aturan untuk agen AI |
| Pengelola dokumen | _[isi nama anggota]_ |
| Lokasi versi terbaru | `docs/PROJECT_CONTEXT.md` di repo tim (_[isi tautan repo]_) |

### Cara membaca dokumen ini

Setiap poin diberi label status agar jelas mana yang sudah mengikat dan mana yang belum.

| Label | Arti | Boleh dipakai sebagai spesifikasi? |
| --- | --- | --- |
| ✅ **Ditetapkan** | Sudah disepakati tim | Ya |
| ❓ **Terbuka** | Belum diputuskan, perlu jawaban tim | Tidak |
| 💡 **Usulan** | Ide, contoh, atau rekomendasi (termasuk dari AI) yang belum dikonfirmasi | Tidak, sampai dikonfirmasi |
| 🧪 **Hipotesis** | Dugaan masalah pengguna yang belum dibuktikan | Tidak boleh diklaim sebagai temuan |

Setiap keputusan dan pertanyaan punya **ID** (misalnya `ST-02`, `Q-JAM-01`) supaya mudah dirujuk dalam diskusi, commit, atau sesi AI.

---

## Daftar isi

1. [Ringkasan singkat](#1-ringkasan-singkat)
2. [Status proyek](#2-status-proyek)
3. [Latar belakang dan tujuan produk](#3-latar-belakang-dan-tujuan-produk)
4. [Glosarium](#4-glosarium)
5. [Peran pengguna](#5-peran-pengguna)
6. [Spesifikasi fitur](#6-spesifikasi-fitur)
7. [Hubungan antarlayanan dan pembayaran](#7-hubungan-antarlayanan-dan-pembayaran)
8. [Keputusan yang masih terbuka](#8-keputusan-yang-masih-terbuka)
9. [Rencana validasi](#9-rencana-validasi)
10. [Abstrak preliminary](#10-abstrak-preliminary)
11. [Tim dan rencana kerja](#11-tim-dan-rencana-kerja)
12. [Aturan untuk setiap sesi AI](#12-aturan-untuk-setiap-sesi-ai)
13. [Log keputusan dan riwayat perubahan](#13-log-keputusan-dan-riwayat-perubahan)

---

## 1. Ringkasan singkat

- **Apa:** aplikasi yang menggabungkan tiga layanan untuk musisi: **booking studio**, **mencari/membuka sesi jamming**, dan **sewa alat musik antar pengguna**.
- **Untuk siapa:** mahasiswa dan pengguna umum yang ingin latihan musik atau jamming.
- **Di mana:** Bandung sebagai kandidat wilayah awal (belum ditetapkan).
- **Kompetisi:** STACK 2026, Case 2 — *Stronger Communities and Everyday Services*.
- **Tahap sekarang:** semifinal — proposal PDF (maks. 10 halaman, bahasa Inggris) dan satu video tim (maks. 2 menit), tenggat **30 Nov 2026, 23:59 WIB**. Produk jadi belum wajib; prototipe dikembangkan 7–16 Des 2026. Rincian di `SEMIFINAL_SUBMISSION.md`.
- **Prinsip kerja:** ketiga fitur berdiri sendiri; menghubungkannya bersifat opsional. Cakupan yang diinginkan sampai pembayaran di aplikasi.

---

## 2. Status proyek

| Bagian | Status | Catatan |
| --- | --- | --- |
| Nama aplikasi | ✅ **SoundScape** | Ditetapkan 28 Nov 2026 (`Q-UMUM-04`) |
| Kompetisi | ✅ STACK 2026, Case 2 — Stronger Communities and Everyday Services | |
| Tim | ✅ Empat anggota | Pembagian peran belum ditetapkan (lihat [§11](#11-tim-dan-rencana-kerja)) |
| Tahap sekarang | ✅ Semifinal: proposal dan video, tenggat **30 Nov 2026, 23:59 WIB** | Lihat `SEMIFINAL_SUBMISSION.md` |
| Pengguna sasaran | ✅ Mahasiswa dan pengguna umum yang ingin latihan musik atau jamming | Prioritas segmen untuk demo masih terbuka (`Q-UMUM-01`) |
| Wilayah awal | ❓ Bandung sebagai kandidat | Akses ke komunitas, studio, dan pemilik alat **belum didapat** |
| Platform & teknologi | ❓ Terbuka | Lihat `Q-IMPL-01` |
| Prototipe | ➖ Belum diwajibkan untuk tahap preliminary | |

---

## 3. Latar belakang dan tujuan produk

### 3.1 Tujuan produk ✅

SoundScape membantu orang:

1. **menemukan studio musik** dengan slot yang tersedia,
2. **menemukan sesi jamming** yang bisa diikuti, dan
3. **menyewa alat musik** dari pemilik yang ingin meminjamkannya dengan imbalan.

### 3.2 Hipotesis masalah 🧪

Hipotesis di bawah **belum divalidasi**. Catat kendala yang muncul dalam kejadian nyata (wawancara, observasi, pengalaman yang bisa diceritakan ulang) sebelum menjadikannya klaim di abstrak.

| ID | Hipotesis | Bukti yang dibutuhkan | Status |
| --- | --- | --- | --- |
| H-01 | Pengguna mengalami kendala saat **mencari studio** dengan slot, harga, dan fasilitas yang sesuai. | Cerita nyata tentang cara mereka mencari studio sekarang dan di mana prosesnya macet | 🧪 Belum diuji |
| H-02 | Pengguna kesulitan **menemukan sesi jamming** yang kebutuhan pemainnya (genre, instrumen) cocok dengan mereka. | Cerita nyata tentang mencari teman jamming atau mengisi posisi yang kosong | 🧪 Belum diuji |
| H-03 | Pengguna kesulitan **mencari alat musik yang bisa disewa** pada waktu yang diinginkan, dan ada pemilik alat yang mau menyewakan alatnya saat tidak dipakai. | Cerita dari calon penyewa **dan** calon pemilik alat | 🧪 Belum diuji |

### 3.3 Di luar cakupan

❓ Belum ditetapkan. Isi bagian ini setelah tim menyepakati apa yang sengaja **tidak** dibangun untuk versi pertama.

---

## 4. Glosarium

Gunakan istilah berikut secara konsisten di dokumen, desain, dan kode.

| Istilah | Definisi | Status |
| --- | --- | --- |
| **Studio** | Tempat latihan musik yang bisa dipesan per slot waktu. | ✅ |
| **Slot** | Rentang tanggal dan jam ketika studio tersedia untuk dipesan. Cara slot diperbarui belum ditetapkan. | ✅ istilah / ❓ mekanisme |
| **Booking studio** | Pemesanan slot studio oleh pengguna melalui aplikasi. | ✅ |
| **Pengelola studio** | Pihak yang mengelola data dan ketersediaan studio. Perannya di aplikasi belum ditetapkan. | ❓ |
| **Sesi jamming** | Kegiatan bermusik bersama yang masih membuka posisi untuk pemain. | ✅ |
| **Roommaster** | Pengguna yang memegang sesi jamming dan **memutuskan siapa yang diterima**. Siapa yang boleh menjadi roommaster belum ditetapkan. | ✅ peran / ❓ syarat |
| **Kriteria bergabung** | Syarat sesi, misalnya **genre** (pop, rock) dan **peran/instrumen** (drummer, saksofon). | ✅ |
| **Pemain / pelamar** | Pengguna yang mengajukan diri ke sesi jamming. | ✅ |
| **Sewa alat musik** | Peminjaman alat musik antar pengguna yang **berbayar**. Istilah "sewa" dipakai untuk menegaskan bahwa ini bukan pinjam gratis. | ✅ |
| **Pemilik alat** | Pengguna yang menawarkan alat musiknya untuk disewa dan memperoleh fee sewa. | ✅ |
| **Penyewa** | Pengguna yang mencari dan menyewa alat musik. | ✅ |
| **Fee sewa** | Imbalan yang diterima pemilik alat. Skemanya belum ditetapkan. | ✅ ada / ❓ skema |
| **Tautan antarlayanan** | Hubungan opsional antarfitur, misalnya booking studio yang ditautkan ke sesi jamming. | ✅ opsional / ❓ bentuk |

---

## 5. Peran pengguna

| Peran | Kebutuhan utama | Fitur terkait | Hal yang masih terbuka |
| --- | --- | --- | --- |
| Pencari studio | Menemukan slot studio yang cocok dan memesannya | Studio | Konfirmasi langsung atau ditinjau (`Q-STD-01`) |
| Pengelola studio | Mengelola slot dan menerima booking | Studio | Apakah punya dasbor sendiri (`Q-STD-04`); apakah termasuk pengguna demo |
| Roommaster | Membuka sesi, menentukan kriteria, memilih pemain | Jamming | Siapa yang boleh menjadi roommaster (`Q-JAM-01`) |
| Pemain | Menemukan sesi yang cocok dan mengajukan diri | Jamming | Biaya bergabung (`Q-PAY-04`) |
| Pemilik alat | Menyewakan alat saat tidak digunakan dan memperoleh fee | Sewa alat | Persetujuan, serah terima, deposit (`Q-SWA-*`) |
| Penyewa | Menemukan alat yang tersedia pada waktu yang dibutuhkan | Sewa alat | Alur serah terima dan pengembalian (`Q-SWA-02`) |

❓ Apakah satu akun bisa memegang beberapa peran sekaligus (misalnya pemain yang juga pemilik alat) belum ditetapkan (`Q-UMUM-03`).

---

## 6. Spesifikasi fitur

### 6.0 Diagram alur

Swimlane berikut menggambarkan alur dalam §6 dan §7. Langkah bertanda `*` dan bergaris oranye putus-putus bergantung pada pertanyaan terbuka di §8. Langkah itu tetap 💡 **usulan** dan akan berubah mengikuti keputusannya. Garis abu-abu putus-putus menandai langkah opsional (HB-02).

| Diagram | Berkas | Bagian terkait |
| --- | --- | --- |
| Alur umum | [Swimlane Alur Umum SoundScape.png](<assets/Swimlane Alur Umum SoundScape.png>) | §5, §7 |
| Booking studio | [Swimlane Alur Booking Studio SoundScape.png](<assets/Swimlane Alur Booking Studio SoundScape.png>) | §6.1 |
| Sesi jamming | [Swimlane Alur Sesi Jamming SoundScape.png](<assets/Swimlane Alur Sesi Jamming SoundScape.png>) | §6.2 |
| Sewa alat musik | [Swimlane Alur Sewa Alat Musik SoundScape.png](<assets/Swimlane Alur Sewa Alat Musik SoundScape.png>) | §6.3 |

Bisa dipakai untuk proposal semifinal P-3 (*main user journey*) dan P-4 (*system flow*).

### 6.1 Pencarian dan booking studio

**Tujuan:** pengguna menemukan studio dengan slot yang tersedia lalu memesannya dari aplikasi.

#### Yang sudah ditetapkan ✅

| ID | Keputusan |
| --- | --- |
| ST-01 | Pengguna dapat mencari studio berdasarkan **lokasi, tanggal, jam, harga, kapasitas, dan fasilitas**. |
| ST-02 | Pengguna dapat **melihat slot yang tersedia**. |
| ST-03 | Pengguna dapat **mengajukan atau melakukan booking** dari aplikasi. |
| ST-04 | Booking studio dapat dilakukan **tanpa** membuka sesi jamming. |

#### Yang masih terbuka ❓

- Cara slot diperbarui dan siapa yang memperbaruinya → `Q-DATA-02`
- Pihak yang mengonfirmasi booking (otomatis atau pengelola) → `Q-STD-01`
- Penahanan slot dan permintaan ganda untuk slot yang sama → `Q-STD-02`, `Q-STD-03`
- Dasbor pengelola → `Q-STD-04`

#### Contoh alur 💡 (ilustrasi, bukan spesifikasi)

1. Pengguna memilih lokasi **Bandung**, tanggal, jam, dan fasilitas yang dibutuhkan.
2. Aplikasi menampilkan daftar studio dengan slot yang tersedia.
3. Pengguna membuka detail studio (harga, kapasitas, fasilitas, slot).
4. Pengguna memilih slot dan melanjutkan booking.
5. Pengguna membayar di aplikasi. *(Kapan pembayaran terjadi dan kapan booking dianggap terkonfirmasi masih terbuka.)*
6. Pengguna melihat status booking.

---

### 6.2 Sesi jamming

**Tujuan:** pengguna menemukan sesi jamming yang masih membuka posisi dan mengajukan diri; roommaster memilih pemain.

#### Yang sudah ditetapkan ✅

| ID | Keputusan |
| --- | --- |
| JM-01 | Pengguna dapat menemukan sesi jamming yang **masih terbuka** untuk pemain. |
| JM-02 | Sesi punya **kriteria bergabung**, misalnya **genre** (pop, rock) dan **peran/instrumen** (drummer, saksofon). |
| JM-03 | Pemain dapat **mengajukan diri** ke sesi yang sesuai dengan kriterianya. |
| JM-04 | **Roommaster memutuskan siapa yang diterima.** |
| JM-05 | Pengguna dapat mencari sesi **tanpa wajib** booking studio. |

#### Yang masih terbuka ❓

- Siapa yang bisa membuat sesi dan menjadi roommaster → `Q-JAM-01`
- Cara aplikasi menentukan kecocokan pemain dengan sesi → `Q-JAM-02`
- Posisi sudah terisi, pemain mundur → `Q-JAM-03`
- Biaya bergabung ke sesi → `Q-PAY-04`

#### Contoh alur 💡 (ilustrasi, bukan spesifikasi)

1. Seorang **drummer** mencari sesi dengan filter genre *pop rock*.
2. Aplikasi menampilkan sesi yang membutuhkan drummer.
3. Drummer membuka detail sesi (genre, posisi yang dibutuhkan, jadwal, lokasi).
4. Drummer mengajukan diri.
5. Roommaster meninjau pengajuan lalu menerima atau menolak.
6. Drummer melihat keputusan roommaster di aplikasi.

---

### 6.3 Sewa alat musik antar pengguna

**Tujuan:** pemilik alat menyewakan alatnya saat tidak digunakan; penyewa menemukan alat yang tersedia pada waktu yang dibutuhkan.

#### Yang sudah ditetapkan ✅

| ID | Keputusan |
| --- | --- |
| SW-01 | Pengguna yang memiliki alat dapat **menawarkan alatnya** untuk disewa. |
| SW-02 | Penyewa dapat **mencari alat yang tersedia**. |
| SW-03 | Peminjaman bersifat **berbayar**; pemilik alat memperoleh **fee sewa**. |
| SW-04 | Istilah resmi: **sewa alat musik**. |
| SW-05 | Sewa alat dapat dilakukan **tanpa** memakai fitur studio atau jamming. |

Contoh pengguna sasaran: orang yang ingin menyewakan alat musiknya ketika sedang tidak digunakan.

#### Yang masih terbuka ❓

- Siapa yang menyetujui sewa → `Q-SWA-01`
- Pengambilan, pengembalian, dan pencatatan kondisi alat → `Q-SWA-02`
- Deposit → `Q-SWA-03`
- Skema fee dan penerusan ke pemilik → `Q-PAY-03`

#### Contoh alur 💡 (ilustrasi, bukan spesifikasi)

1. Penyewa mencari **keyboard** untuk tanggal dan jam yang dibutuhkan.
2. Aplikasi menampilkan keyboard yang tersedia pada waktu tersebut.
3. Penyewa membuka detail alat dan mengajukan sewa.
4. Pengajuan disetujui *(oleh siapa masih terbuka)*.
5. Penyewa membayar di aplikasi.
6. Alat diserahterimakan, digunakan, lalu dikembalikan *(mekanisme masih terbuka)*.
7. Pemilik menerima fee sesuai skema yang nantinya disepakati.

---

## 7. Hubungan antarlayanan dan pembayaran

### 7.1 Hubungan antarlayanan

| ID | Keputusan | Status |
| --- | --- | --- |
| HB-01 | Ketiga fitur memiliki **alur yang berdiri sendiri**. | ✅ |
| HB-02 | Menghubungkan fitur bersifat **opsional**. Contoh: pengguna menautkan booking studio ke sesi jamming yang dibuatnya. | ✅ |
| HB-03 | Bentuk dan cakupan hubungan antarlayanan. | ❓ `Q-DEMO-03` |

Contoh kombinasi yang **diizinkan** oleh HB-01:

| Skenario | Studio | Jamming | Sewa alat |
| --- | :---: | :---: | :---: |
| Booking studio saja | ✔ | | |
| Cari/ikut sesi tanpa booking | | ✔ | |
| Sewa alat saja | | | ✔ |
| Buat sesi dan tautkan ke booking studio 💡 | ✔ | ✔ | |

### 7.2 Pembayaran

| ID | Keputusan | Status |
| --- | --- | --- |
| PY-01 | Cakupan yang diinginkan **sampai pembayaran di aplikasi**. | ✅ |
| PY-02 | Mekanisme pembayaran (penyedia, metode). | ❓ `Q-PAY-01`, `Q-PAY-02` |
| PY-03 | Kapan transaksi dianggap terkonfirmasi. | ❓ `Q-PAY-02` |
| PY-04 | Biaya untuk bergabung ke sesi jamming. | ❓ `Q-PAY-04` |

---

## 8. Keputusan yang masih terbuka

Gunakan bagian ini sebagai daftar pertanyaan. **Jawaban, contoh, atau rekomendasi AI baru menjadi spesifikasi setelah dikonfirmasi tim dan dicatat di [§13](#13-log-keputusan-dan-riwayat-perubahan).**

Kolom **Dibutuhkan untuk** membantu menentukan urutan: pertanyaan bertanda *Abstrak* sebaiknya dijawab lebih dulu karena memengaruhi isi abstrak preliminary. Pengelompokan ini sendiri adalah 💡 usulan.

Kolom **Opsi** berisi 💡 usulan pilihan untuk memudahkan diskusi, bukan keputusan.

### 8.1 Umum dan target

| ID | Pertanyaan | Opsi 💡 | Dibutuhkan untuk | Status |
| --- | --- | --- | --- | --- |
| Q-UMUM-01 | Siapa pengguna yang diprioritaskan untuk abstrak dan demo? | Mahasiswa · pengguna umum · keduanya dengan satu segmen utama | Abstrak | ❓ |
| Q-UMUM-02 | Apakah Bandung ditetapkan sebagai wilayah pilot? | Ya · kota lain · tidak dibatasi wilayah | Abstrak | ❓ |
| Q-UMUM-03 | Apakah satu akun bisa memegang beberapa peran? | Satu akun multi-peran · akun terpisah per peran | Demo | ❓ |
| Q-UMUM-04 | Nama aplikasi | — | Abstrak | ✅ **SoundScape** (28 Nov 2026) |

### 8.2 Mitra dan data

| ID | Pertanyaan | Opsi 💡 | Dibutuhkan untuk | Status |
| --- | --- | --- | --- | --- |
| Q-DATA-01 | Apakah demo memakai data simulasi, data nyata yang diizinkan, atau keduanya? | Simulasi · nyata berizin · campuran | Abstrak & demo | ❓ |
| Q-DATA-02 | Siapa yang memasukkan dan memperbarui data ketersediaan (slot studio, alat)? | Pengelola/pemilik sendiri · tim (manual) · sinkronisasi sistem lain | Demo | ❓ |

### 8.3 Booking studio

| ID | Pertanyaan | Opsi 💡 | Dibutuhkan untuk | Status |
| --- | --- | --- | --- | --- |
| Q-STD-01 | Konfirmasi booking langsung atau setelah ditinjau pengelola? | Instan · ditinjau pengelola · tergantung studio | Abstrak (alur inti) | ❓ |
| Q-STD-02 | Kapan slot ditahan? | Saat memilih · saat mengajukan · saat membayar | Demo | ❓ |
| Q-STD-03 | Bagaimana dua permintaan untuk slot yang sama ditangani? | Siapa cepat dia dapat · antrean · pengelola memilih | Demo | ❓ |
| Q-STD-04 | Apakah pengelola studio perlu dasbor sendiri? | Ya · tidak untuk versi pertama | Demo | ❓ |

### 8.4 Sesi jamming

| ID | Pertanyaan | Opsi 💡 | Dibutuhkan untuk | Status |
| --- | --- | --- | --- | --- |
| Q-JAM-01 | Siapa yang bisa membuat sesi dan menjadi roommaster? | Semua pengguna · pengguna terverifikasi · hanya yang punya booking studio | Abstrak (alur inti) | ❓ |
| Q-JAM-02 | Apakah kecocokan memakai filter wajib atau peninjauan manual? | Filter wajib (genre & instrumen harus cocok) · bebas mengajukan lalu ditinjau · kombinasi | Abstrak | ❓ |
| Q-JAM-03 | Apa yang terjadi jika posisi sudah terisi atau pemain mundur? | Sesi tertutup otomatis · posisi dibuka lagi · daftar cadangan | Demo | ❓ |

### 8.5 Sewa alat

| ID | Pertanyaan | Opsi 💡 | Dibutuhkan untuk | Status |
| --- | --- | --- | --- | --- |
| Q-SWA-01 | Siapa yang menyetujui sewa? | Pemilik alat · otomatis bila tersedia | Abstrak (alur inti) | ❓ |
| Q-SWA-02 | Bagaimana pengambilan, pengembalian, dan pencatatan kondisi alat berjalan? | Ketemu langsung + foto kondisi · titik serah terima · diantar | Demo | ❓ |
| Q-SWA-03 | Apakah perlu deposit? | Ya · tidak · tergantung nilai alat | Demo | ❓ |

### 8.6 Pembayaran

| ID | Pertanyaan | Opsi 💡 | Dibutuhkan untuk | Status |
| --- | --- | --- | --- | --- |
| Q-PAY-01 | Alur mana yang wajib menerima pembayaran dalam demo? Apakah transaksi nyata atau mode uji? | Semua alur · alur demo utama saja; nyata · mode uji | Abstrak & demo | ❓ |
| Q-PAY-02 | Kapan pengguna membayar dan kapan transaksi dianggap terkonfirmasi? | Di muka · setelah disetujui · saat layanan berlangsung | Demo | ❓ |
| Q-PAY-03 | Bagaimana fee diteruskan kepada pemilik alat? | Otomatis lewat aplikasi · manual · dipotong biaya platform | Abstrak (model) | ❓ |
| Q-PAY-04 | Apakah bergabung ke sesi jamming berbayar? | Gratis · patungan biaya studio · ditentukan roommaster | Abstrak | ❓ |

### 8.7 Pembatalan dan perubahan

| ID | Pertanyaan | Dibutuhkan untuk | Status |
| --- | --- | --- | --- |
| Q-BTL-01 | Bagaimana pembatalan, perubahan jadwal, ketidakhadiran, penolakan, dan pengembalian pembayaran ditangani? Atur **per layanan** jika kebutuhannya berbeda. | Demo | ❓ |

Matriks yang perlu diisi saat keputusan dibuat:

| Kejadian | Studio | Jamming | Sewa alat |
| --- | --- | --- | --- |
| Pembatalan oleh pengguna | ❓ | ❓ | ❓ |
| Pembatalan oleh penyedia (pengelola/roommaster/pemilik) | ❓ | ❓ | ❓ |
| Perubahan jadwal | ❓ | ❓ | ❓ |
| Tidak hadir | ❓ | ❓ | ❓ |
| Permintaan ditolak | ❓ | ❓ | ❓ |
| Pengembalian dana | ❓ | ❓ | ❓ |

### 8.8 Prioritas demo

| ID | Pertanyaan | Dibutuhkan untuk | Status |
| --- | --- | --- | --- |
| Q-DEMO-01 | Alur mana yang menjadi **demo utama**? | Abstrak (bagian 4) | ❓ |
| Q-DEMO-02 | Seberapa lengkap dua alur lainnya perlu diperlihatkan? | Demo | ❓ |
| Q-DEMO-03 | Apakah hubungan opsional antarlayanan masuk versi pertama? | Demo | ❓ |

### 8.9 Implementasi

| ID | Pertanyaan | Dibutuhkan untuk | Status |
| --- | --- | --- | --- |
| Q-IMPL-01 | Platform (web, mobile, keduanya) dan pilihan teknologi | Abstrak (bagian 6) | ❓ |
| Q-IMPL-02 | Apakah AI dipakai, dan untuk apa? (opsional menurut ketentuan) | Abstrak (bagian 6) | ❓ |
| Q-IMPL-03 | Pembagian kerja empat anggota | Rencana kerja | ❓ |
| Q-IMPL-04 | Jadwal pengembangan | Abstrak (bagian 7) | ❓ |

### 8.10 Validasi

| ID | Pertanyaan | Dibutuhkan untuk | Status |
| --- | --- | --- | --- |
| Q-VAL-01 | Siapa yang bisa diwawancarai (musisi, pengelola studio, pemilik alat)? | Abstrak (bagian 3) | ❓ |
| Q-VAL-02 | Kendala mana (H-01 s.d. H-03) yang perlu dibuktikan lebih dulu? | Abstrak (bagian 1 & 3) | ❓ |
| Q-VAL-03 | Ukuran keberhasilan apa yang akan dipakai? | Abstrak (bagian 7) | ❓ |

---

## 9. Rencana validasi

Seluruh bagian ini 💡 **usulan** untuk membantu tim mengumpulkan bukti. Sesuaikan setelah `Q-VAL-*` dijawab.

### 9.1 Siapa yang perlu ditanya

| Kelompok | Terkait hipotesis | Contoh pertanyaan pembuka |
| --- | --- | --- |
| Musisi / mahasiswa yang latihan | H-01, H-02 | "Ceritakan terakhir kali kamu cari studio. Apa yang kamu lakukan dari awal sampai dapat?" |
| Orang yang pernah mencari teman jamming | H-02 | "Kapan terakhir kamu butuh pemain tambahan? Bagaimana kamu mencarinya?" |
| Orang yang pernah butuh alat sementara | H-03 | "Pernah butuh alat yang tidak kamu punya? Apa yang kamu lakukan?" |
| Pemilik alat | H-03 | "Pernah meminjamkan alatmu ke orang lain? Apa yang membuatmu mau atau tidak mau?" |
| Pengelola studio | H-01, `Q-DATA-02`, `Q-STD-*` | "Bagaimana kamu mengatur jadwal dan menerima booking sekarang?" |

Tip: tanyakan **kejadian nyata yang sudah terjadi**, bukan pendapat tentang aplikasi yang belum ada.

### 9.2 Format catatan observasi

Simpan setiap temuan dengan format yang sama agar bisa dirujuk di abstrak.

| Tanggal | Narasumber (anonim) | Peran | Kejadian nyata | Kendala yang muncul | Hipotesis terkait | Kutipan singkat (dengan izin) |
| --- | --- | --- | --- | --- | --- | --- |
| | | | | | | |

### 9.3 Kandidat ukuran keberhasilan 💡

- Waktu yang dibutuhkan pengguna untuk menemukan dan memesan slot studio.
- Persentase sesi jamming yang posisinya terisi.
- Jumlah pemilik alat yang bersedia mendaftarkan alatnya dalam uji coba.
- Persentase pengajuan (booking/sesi/sewa) yang berakhir dengan transaksi selesai.

---

## 10. Abstrak preliminary

### 10.1 Ketentuan resmi ✅

Sesuai *Abstract Requirements* di handbook. Rincian lengkap ada di `STACK2026_SUBMISSION_SPEC.md` §3.

| # | Ketentuan resmi | Catatan |
| --- | --- | --- |
| A-1 | Mengikuti panduan dan contoh resmi | https://s.id/AbstractMaterialSTACK2026 dan template tim |
| A-2 | **300–500 kata** | Acknowledgment sumber **tidak dihitung** (lihat A-10) |
| A-3 | **PDF tanpa sampul terpisah** | Identitas langsung di halaman pertama |
| A-4 | Mencantumkan **team name, project title, selected case, dan member names** | Lihat blok identitas di bawah |
| A-5 | Ditulis dalam **bahasa Inggris** | |
| A-6 | Menjelaskan **problem, intended users, dan supporting observations or evidence** | Bagian 1–3 |
| A-7 | Menjelaskan **proposed solution dan core user flow** | Bagian 4 |
| A-8 | Menyebutkan **planned technologies** | Bagian 6 |
| A-9 | Menjelaskan **expected benefit dan development plan yang feasible** | Bagian 7 |
| A-10 | Acknowledgment sumber **boleh** diletakkan setelah abstrak dan tidak dihitung dalam jumlah kata | Opsional |

Prototipe **tidak wajib** pada tahap ini. Pengumpulan preliminary juga mencakup **satu PDF bukti twibbon** semua anggota (lihat `STACK2026_SUBMISSION_SPEC.md` §4).

#### Blok identitas (A-4)

| Field | Isi | Status |
| --- | --- | --- |
| Team name | _[nama tim]_ | ❓ |
| Project title | SoundScape | ✅ |
| Selected case | Case 2 — Stronger Communities and Everyday Services | ✅ |
| Member names | _[Anggota 1–4]_ | ❓ |

Rujukan tim: *Handbook STACK 2026.docx* dan *Copy of Abstract Template STACK 2026.docx*.

### 10.2 Isi per bagian

Struktur tujuh bagian mengikuti template tim. Alokasi kata adalah 💡 usulan agar total tetap 300–500 kata (acknowledgment sumber tidak dihitung).

| # | Bagian | Isi yang diharapkan | Ketentuan resmi | Bergantung pada | Alokasi kata 💡 |
| --- | --- | --- | --- | --- | --- |
| — | **Blok identitas** | Team name, project title, selected case, member names | A-4 | §10.1 | Tidak dihitung 💡 |
| 1 | **Problem** | Hambatan nyata yang ingin diselesaikan | A-6 | H-01–H-03, `Q-VAL-02` | 50–70 |
| 2 | **Intended Users** | Kelompok pengguna awal dan situasinya | A-6 | `Q-UMUM-01`, `Q-UMUM-02` | 30–50 |
| 3 | **Supporting Observations or Evidence** | Observasi, wawancara, atau sumber yang **benar-benar tersedia** | A-6 | `Q-VAL-01`, [§9](#9-rencana-validasi) | 50–70 |
| 4 | **Proposed Solution and Core User Flow** | Tiga layanan dan alur utama yang dipilih untuk demo | A-7 | §6, `Q-DEMO-01` | 80–110 |
| 5 | **How It Differs from Existing Alternatives** | Perbandingan dengan alternatif yang relevan. Pembeda masih perlu diuji | Template tim (tidak tercantum di daftar ketentuan resmi) | Riset alternatif | 40–60 |
| 6 | **Planned Technologies** | Teknologi setelah tim memutuskan. AI opsional | A-8 | `Q-IMPL-01`, `Q-IMPL-02` | 30–50 |
| 7 | **Expected Benefit and Development Plan** | Manfaat yang ingin diuji, cara mengukur, rencana pengembangan yang **feasible**, risiko utama | A-9 | `Q-VAL-03`, `Q-IMPL-04` | 50–80 |
| — | **Source acknowledgments** (opsional) | Sumber yang dirujuk | A-10 | §9.2 | Tidak dihitung |

❓ Apakah blok identitas ikut dihitung dalam 300–500 kata tidak disebutkan di ketentuan. Cek panduan resmi (A-1).

### 10.3 Aturan penulisan

| Lakukan | Hindari |
| --- | --- |
| Gunakan bahasa rencana untuk fitur yang belum dibangun (*"will allow"*, *"we plan to"*) | Menulis fitur seolah sudah jadi |
| Labeli contoh atau data simulasi secara jelas | Menyajikan data simulasi sebagai data nyata |
| Bedakan hipotesis dari temuan | Menyebut hipotesis sebagai hasil |
| Sebutkan hanya mitra yang benar-benar sudah setuju | Mengklaim mitra, hasil tes, atau fitur yang belum ada |

### 10.4 Checklist sebelum submit

- [ ] Jumlah kata 300–500, tanpa menghitung acknowledgment sumber
- [ ] Ditulis dalam bahasa Inggris
- [ ] Blok identitas memuat team name, project title, selected case, dan member names
- [ ] Tujuh bagian lengkap dan berurutan
- [ ] Mengikuti panduan dan contoh resmi (https://s.id/AbstractMaterialSTACK2026)
- [ ] Semua klaim di bagian 3 punya sumber atau catatan observasi
- [ ] Tidak ada klaim mitra, hasil tes, atau fitur yang belum ada
- [ ] Nama aplikasi **SoundScape** dipakai konsisten di seluruh abstrak
- [ ] Format PDF, tanpa sampul terpisah
- [ ] PDF bukti twibbon semua anggota sudah siap (lihat `STACK2026_SUBMISSION_SPEC.md` §4)
- [ ] Sudah dibaca ulang oleh minimal satu anggota lain

---

## 11. Tim dan rencana kerja

❓ Pembagian kerja dan jadwal belum ditetapkan (`Q-IMPL-03`, `Q-IMPL-04`). Isi tabel di bawah setelah disepakati.

### 11.1 Anggota dan tanggung jawab

| Anggota | Peran | Tanggung jawab | Kontak |
| --- | --- | --- | --- |
| _[Anggota 1]_ | | | |
| _[Anggota 2]_ | | | |
| _[Anggota 3]_ | | | |
| _[Anggota 4]_ | | | |

### 11.2 Jadwal dan tenggat

Timeline resmi STACK 2026. Semua tenggat pukul **23:59 WIB**; jadwal bisa berubah, pantau Instagram @gdgocitb.

| Tahap | Tenggat | Keluaran | Penanggung jawab | Status |
| --- | --- | --- | --- | --- |
| Free registration | 20 Okt – 7 Nov 2026 | Tim terdaftar | | ✔ Lewat |
| Preliminary submission | 10 Nov 2026 | Abstrak PDF + PDF bukti twibbon | | ✔ Lewat |
| Semifinal announcement | 18 Nov 2026 | — | | ✔ Lewat |
| **Semifinal submission** | **30 Nov 2026** | Proposal PDF + satu video tim (lihat `SEMIFINAL_SUBMISSION.md`) | | 🔄 Berjalan |
| Top 10 announcement | 7 Des 2026 | Konfirmasi ikut Final Day | | ☐ |
| Product improvement | 7–16 Des 2026 | Prototipe dikembangkan + rencana penyelesaian | | ☐ |
| Final Day | 19 Des 2026 | Prototipe selesai, produk dan deck dikumpulkan, presentasi | | ☐ |
| Validasi awal (internal) | | Catatan observasi (§9.2) | | ❓ |

---

## 12. Aturan untuk setiap sesi AI

1. **Baca dokumen ini** dan gunakan semua poin berlabel ✅ sebagai konteks awal.
2. **Tanyakan dulu kepada pengguna AI di sesi tersebut sebelum menetapkan keputusan baru atau mengubah keputusan yang ada.** Ini berlaku untuk cakupan, alur, aturan produk, desain, teknologi, dan pembagian kerja. Bila jawaban sudah tercatat di sini, gunakan keputusan itu.
3. Saat suatu keputusan belum ada, **jelaskan pilihan dan dampaknya**, lalu minta arahan. Rujuk ID pertanyaannya (misalnya `Q-STD-01`).
4. Perlakukan contoh dan rekomendasi (💡) sebagai **usulan** sampai pengguna mengonfirmasinya.
5. Jangan mengubah hipotesis (🧪) menjadi temuan tanpa bukti yang tercatat di §9.2.
6. Setelah keputusan dikonfirmasi, **perbarui dokumen ini** di tempat yang dibagikan tim:
   - ubah status pertanyaan terkait menjadi ✅ atau pindahkan ke tabel keputusan fitur,
   - tambahkan baris di [§13](#13-log-keputusan-dan-riwayat-perubahan),
   - naikkan nomor versi dan tanggal di bagian atas.
7. Pakai **versi terbaru** dokumen saat membuka sesi berikutnya.

### Pesan pembuka untuk setiap anggota

> Baca `PROJECT_CONTEXT.md` sebagai acuan proyek. Nama aplikasi adalah **SoundScape**. Gunakan keputusan yang berlabel ✅. Perlakukan 💡 sebagai usulan dan 🧪 sebagai hipotesis yang belum terbukti. Jika ada keputusan baru yang diperlukan atau keputusan lama perlu diubah, tanyakan dulu kepada saya sebelum menetapkannya, dan rujuk ID pertanyaannya.

---

## 13. Log keputusan dan riwayat perubahan

### 13.1 Log keputusan

Catat setiap keputusan baru di sini **sebelum** dianggap berlaku.

| Tanggal | ID | Keputusan | Diputuskan oleh | Menggantikan |
| --- | --- | --- | --- | --- |
| _sebelum v0.2_ | ST-01–ST-04, JM-01–JM-05, SW-01–SW-05, HB-01–HB-02, PY-01 | Keputusan awal (lihat §6 dan §7) | Tim | — |
| 28 Nov 2026 | Q-UMUM-04 | Nama aplikasi: **SoundScape** | Tim | Placeholder nama aplikasi |
| | | | | |

### 13.2 Riwayat dokumen

| Versi | Tanggal | Perubahan |
| --- | --- | --- |
| 0.1 | — | Versi awal |
| 0.2 | 10 Nov 2026 | Struktur ulang: label status, ID keputusan dan pertanyaan, glosarium, peran pengguna, contoh alur bertahap, opsi untuk keputusan terbuka, rencana validasi, checklist abstrak, template rencana kerja, dan log keputusan. **Tidak ada keputusan baru yang ditambahkan.** |
| 0.3 | 26 Nov 2026 | §10 abstrak diselaraskan dengan *Abstract Requirements* resmi (A-1–A-10): blok identitas, acknowledgment tidak dihitung, pemetaan bagian ke ketentuan, checklist twibbon. Tautan ke `STACK2026_SUBMISSION_SPEC.md`. |
| 0.4 | 27 Nov 2026 | Tahap sekarang diperbarui ke semifinal; timeline resmi STACK 2026 dimasukkan ke §11.2. |
| 0.5 | 28 Nov 2026 | Nama aplikasi ditetapkan: **SoundScape** (`Q-UMUM-04`); placeholder nama aplikasi diganti di seluruh dokumen. |
| 0.6 | 28 Nov 2026 | §1 tahap sekarang diperbarui ke semifinal; §6.0 rujukan empat swimlane di `assets/`; metadata dokumen terkait dan lokasi versi terbaru. **Tidak ada keputusan baru yang ditambahkan.** |
