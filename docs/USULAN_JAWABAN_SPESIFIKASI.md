# SoundScape — Usulan jawaban untuk diskusi tim

Diperbarui 30 November 2026.

**Status dokumen — 💡 Usulan pribadi anggota tim.** Rangkuman ini berasal dari diskusi anggota tim dengan Codex setelah anggota tersebut meminta pembahasan dimulai kembali menggunakan konteks repositori. Tim dapat meninjau jawaban per ID sebelum menetapkannya dalam [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md) dan log keputusan bersama.

Nama SoundScape sudah tercatat sebagai keputusan tim pada Q-UMUM-04. Jawaban lainnya di bawah diajukan sebagai bahan diskusi tim.

## 1. Pengguna dan wilayah

| ID | Usulan jawaban | Penjelasan |
| --- | --- | --- |
| Q-UMUM-01 | Prioritaskan band yang belum memiliki studio latihan sendiri dan membutuhkan studio sewaan untuk abstrak dan demo. | Segmen ini mencakup band mahasiswa maupun masyarakat umum. Anggota yang mengatur latihan mewakili band saat mencari studio dan melakukan booking. |
| Q-UMUM-02 | Bandung menjadi wilayah uji coba awal. | Usulan wilayah ini perlu disertai pencarian calon pengguna dan studio yang dapat dihubungi untuk validasi. |
| Q-UMUM-03 | Satu akun bisa memegang beberapa peran. Pengguna dapat menawarkan alat miliknya setelah terverifikasi sebagai pemilik alat. | Pengguna yang memesan studio juga dapat menyewakan alat. Objek pemeriksaan, bukti, dan pihak yang melakukan verifikasi masih perlu dibahas. |
| Q-UMUM-04 | SoundScape. | Nama sudah ditetapkan tim. Pembahasan subjudul ditunda oleh pengusul. |

## 2. Data dan kalender studio

| ID | Usulan jawaban | Penjelasan |
| --- | --- | --- |
| Q-DATA-01 | Gunakan data simulasi untuk sementara pada demo. | Data contoh diberi keterangan agar sumbernya jelas saat diperlihatkan. |
| Q-DATA-02 | Pemilik studio memasukkan data studio dan pengaturan ketersediaan. Sistem memperbarui ketersediaan berdasarkan booking. Pemilik alat memasukkan dan memperbarui data ketersediaan alat. | Studio mitra memakai SoundScape untuk seluruh booking. Pesanan yang bermula dari WhatsApp atau pelanggan yang datang langsung juga harus tercatat melalui SoundScape. |

**Masih perlu dijawab.** Untuk pelanggan yang menghubungi studio di luar aplikasi, siapa yang menyelesaikan pengisian booking di SoundScape, pelanggan atau pengelola atas nama pelanggan? Pengusul juga perlu membahas apakah pemilik studio dapat memberikan akses kepada admin atau penjaga studio.

## 3. Booking studio

| ID | Usulan jawaban |
| --- | --- |
| Q-STD-01 | Pembayaran yang berhasil otomatis mengonfirmasi booking. |
| Q-STD-02 | Slot mulai ditahan saat pengguna menekan tombol **Bayar**. |
| Q-STD-03 | Penahanan berlangsung **15 menit**. Permintaan pertama yang berhasil menahan slot mendapatkan kesempatan membayar. Saat batas waktu habis sebelum pembayaran berhasil, pesanan kedaluwarsa dan slot kembali tersedia. |
| Q-STD-04 | Pengelola studio memerlukan dasbor untuk mengelola jadwal dan melihat booking. |

Alur yang diusulkan adalah pilih ruangan dan waktu → tekan **Bayar** → slot ditahan selama 15 menit → pembayaran berhasil → booking **Terkonfirmasi**. Saat waktu pembayaran habis, pengguna dapat mencari slot lagi.

Detail penanganan pembayaran yang terlambat dan percobaan ulang pembayaran masih perlu dibahas. Tanggal dan jam booking bersifat tetap setelah pembayaran berhasil. Pengguna yang ingin jadwal lain perlu membatalkan sesuai ketentuan pada bagian 7 lalu membuat booking baru. Usulan akhir pengusul menggunakan konfirmasi otomatis setelah pembayaran, menggantikan gagasan awal persetujuan pengelola dalam diskusi pribadi.

## 4. Sesi jamming

| ID | Usulan jawaban | Penjelasan |
| --- | --- | --- |
| Q-JAM-01 | Semua pengguna dapat membuat sesi dan menjadi roommaster. | Untuk studio mitra, sesi berasal dari booking milik pembuat yang sudah dibayar dan terkonfirmasi. Untuk tempat nonmitra, pembuat mengisi tempat spesifik, tanggal, dan jam. |
| Q-JAM-02 | Roommaster meninjau profil dan lamaran untuk menentukan kecocokan, lalu menerima atau menolak pemain. | Pengusul meminta adanya profil sebagai bahan peninjauan. |
| Q-JAM-03 | Posisi penuh ditutup. Jika pemain yang diterima mundur, tempatnya tersedia kembali. Pengganti tetap harus mendapat persetujuan roommaster. | Posisi instrumen lain yang masih memiliki kuota tetap terbuka. |

### Dua jalur pembuatan sesi

| Tempat | Alur | Keterangan untuk pemain |
| --- | --- | --- |
| Studio mitra | Pemesan membuka sesi dari booking SoundScape yang telah terkonfirmasi. Studio, ruangan, dan waktu mengikuti booking. | **Studio mitra · Booking terkonfirmasi** |
| Tempat nonmitra | Pengguna memasukkan nama tempat atau alamat yang dapat ditemukan, tanggal, dan jam. Host dapat menerbitkan sesi tanpa bukti pemesanan tempat. | **Lokasi dari host**, disertai keterangan bahwa SoundScape tidak memverifikasi pemesanan tempat tersebut. |

Lokasi sebatas kota atau area perlu dilengkapi dengan tempat spesifik sebelum sesi menerima lamaran. Membuka sesi merupakan pilihan pengguna yang sudah memesan studio.

**Usulan tambahan dari Codex yang perlu ditinjau.** Profil dapat memuat instrumen, genre, pengalaman, dan deskripsi singkat. Lamaran dapat disertai pesan. Rincian kolom ini masih perlu dipilih bersama tim.

## 5. Sewa alat musik

| ID | Usulan jawaban | Hal yang masih perlu dibahas |
| --- | --- | --- |
| Q-SWA-01 | Pemilik alat meninjau dan menyetujui permintaan sewa terlebih dahulu. | Informasi yang diperlukan pemilik untuk mengambil keputusan. |
| Q-SWA-02 | Pengusul menginginkan penitipan identitas kepada pemilik alat dan menyebut KTP sebagai dokumen yang bersedia ia titipkan. Pembayaran dilakukan saat serah terima. | Kesepakatan tim tentang penitipan dokumen asli, pihak yang bertanggung jawab, penyimpanan, pengembalian identitas, pengambilan dan pengembalian alat, serta pencatatan kondisi. |
| Q-SWA-03 | Sewa alat tanpa deposit uang. | Perlu diuji apakah pemilik bersedia menerima risiko kehilangan atau kerusakan dengan aturan yang dipilih. |

**Catatan risiko yang dibahas.** Penitipan identitas membantu mengenali penyewa, sementara risiko kehilangan alat tetap perlu ditangani. Pengalaman pengusul merupakan masukan awal bagi pengujian kesediaan pemilik dan penyewa. Mekanisme verifikasi calon penyewa masih perlu dipilih.

**Usulan tambahan dari Codex yang perlu ditinjau.** Pemeriksaan identitas saat pertemuan, foto kondisi dan kelengkapan ketika alat diserahkan serta dikembalikan, dan uji coba di komunitas terbatas dapat dipertimbangkan oleh tim.

## 6. Pembayaran

| ID | Usulan jawaban | Penjelasan |
| --- | --- | --- |
| Q-PAY-01 | Tampilkan pembayaran untuk **booking studio saja** dalam demo semifinal. | Mode simulasi/uji diusulkan Codex dalam diskusi. Mode teknisnya perlu dikonfirmasi sebelum implementasi. |
| Q-PAY-02 | Booking studio dibayar selama penahanan 15 menit dan terkonfirmasi setelah pembayaran berhasil. Sewa alat dibayar langsung kepada pemilik saat serah terima. | Waktu pembayaran peserta jamming kepada roommaster masih perlu ditentukan. |
| Q-PAY-03 | Pemilik alat menerima uang sewa langsung dari penyewa saat serah terima. | Metode pembayaran langsung dan pencatatan statusnya di SoundScape masih perlu dibahas. |
| Q-PAY-04 | Roommaster menentukan sesi gratis atau berbayar serta nominalnya. Pembayaran peserta dilakukan langsung kepada roommaster. | Codex mengusulkan nominal per orang ditampilkan sebelum pemain melamar. |

**Hubungan dengan PY-01.** Acuan tim saat ini mencatat cakupan sampai pembayaran di aplikasi. Usulan pembayaran langsung pada sewa alat dan jamming memerlukan peninjauan tim terhadap cakupan PY-01 dan kesesuaian diagram alur.

## 7. Pembatalan dan perubahan booking studio

**Q-BTL-01 — Usulan pengusul.** Booking terkonfirmasi setelah pembayaran berhasil. Tanggal dan jam pesanan bersifat tetap. Kesempatan membatalkan dihitung dari waktu pembayaran berhasil.

| Situasi | Ketentuan |
| --- | --- |
| Pengguna membatalkan maksimal dua jam setelah pembayaran berhasil dan masih sebelum hari latihan | Pembatalan diperbolehkan dengan **pengembalian dana penuh**. Kedua syarat harus terpenuhi. |
| Sudah lewat dua jam setelah pembayaran | Pembatalan oleh pengguna ditutup. |
| Sudah memasuki hari H | Pembatalan oleh pengguna ditutup, termasuk untuk booking yang dibayar kurang dari dua jam sebelumnya atau dipesan jauh hari. |
| Studio membatalkan karena ruangan tidak dapat digunakan | Pengguna mendapat **pengembalian dana penuh**, kapan pun pembatalan terjadi, termasuk pada hari H. |
| Pengguna ingin tanggal atau jam lain | Pengguna perlu membatalkan sesuai ketentuan di atas lalu membuat booking baru. Setelah kesempatan pembatalan berakhir, booking menjadi final. |

Contoh penerapan kebijakan yang dirumuskan Codex untuk memperjelas jawaban pengusul.

- Pembayaran Senin pukul 10.00 untuk latihan Rabu dapat dibatalkan sampai Senin pukul 12.00 dengan pengembalian penuh.
- Pembayaran Selasa pukul 23.00 untuk latihan Rabu hanya dapat dibatalkan sebelum memasuki hari Rabu.
- Booking yang dibuat pada hari latihan langsung berada di luar kesempatan pembatalan pengguna.
- Jika studio membatalkan pada hari latihan karena ruangan tidak dapat digunakan, pengguna memperoleh pengembalian penuh.

Mekanisme dan waktu pemrosesan pengembalian dana masih perlu ditentukan. Kebijakan pembatalan untuk sesi jamming dan sewa alat, ketidakhadiran, serta penolakan permintaan masih perlu dibahas.

## 8. Demo, integrasi, dan implementasi

### Jawaban dan arah dari pengusul

| ID | Jawaban atau arah yang disampaikan | Rincian yang masih terbuka |
| --- | --- | --- |
| Q-DEMO-01 | **Booking studio menjadi demo utama.** | Detail batas alur demo perlu dipilih setelah meninjau saran di bawah. |
| Q-DEMO-02 | Pengusul meminta saran tentang batas demo dan kelengkapan alur lain. | Cakupan final tiap layanan perlu disepakati. |
| Q-DEMO-03 | Booking studio dapat diintegrasikan dengan sesi jamming. | Saat membuat sesi, pemilik dapat menautkan booking terkonfirmasi miliknya sehingga tempat dan waktu mengikuti booking. |
| Q-IMPL-01 | Produk berbasis **app**. | Codex memahami arah ini sebagai aplikasi mobile. Target Android/iOS dan pilihan teknologi masih perlu dikonfirmasi. |
| Q-IMPL-02 | Pengusul menyebut **matchmaking** dan **chatbot sebagai fitur tambahan**, serta meminta saran. | Pemilihan fitur, kebutuhan AI, dan metode implementasinya masih terbuka. |
| Q-IMPL-03 | Pengusul meminta rekomendasi pembagian kerja yang efektif untuk empat orang. | Pembagian di bawah merupakan saran Codex yang perlu disesuaikan dengan kemampuan dan kesepakatan anggota. |
| Q-IMPL-04 | Pengusul menunda pembahasan jadwal pengembangan. | Jadwal akan dibahas kemudian. |

### Saran Codex tentang batas demo

Perlihatkan alur booking dari memilih tanggal, jam, dan durasi, menemukan ruangan yang tersedia, meninjau harga, menekan **Bayar**, menjalankan simulasi pembayaran, hingga memperoleh bukti booking **Terkonfirmasi**. Jadwal yang terisi dapat diperlihatkan pada dasbor pengelola. Prototipe dapat memuat contoh penahanan 15 menit yang berakhir sehingga slot tersedia kembali.

| Layanan pendukung | Batas yang disarankan untuk diperlihatkan |
| --- | --- |
| Sesi jamming | Dari bukti booking, buka formulir sesi dengan tempat dan jadwal terisi, lalu tampilkan sesi yang diterbitkan. |
| Sewa alat musik | Katalog, detail alat, dan pengajuan yang menunggu persetujuan pemilik. Jelaskan bahwa pembayaran dilakukan langsung saat serah terima. |

### Saran Codex tentang matchmaking dan chatbot

Rekomendasi sesi dapat mempertimbangkan instrumen, genre, waktu luang, dan area pemain. Hasilnya membantu pemain menemukan sesi, sementara roommaster tetap menilai lamaran. Untuk versi awal, tim dapat mempertimbangkan pencocokan berbasis aturan. Kebutuhan AI perlu dinilai dari manfaat yang ingin dicapai. Chatbot dapat menjadi pengembangan tambahan untuk membantu pencarian melalui percakapan.

### Saran Codex tentang pembagian kerja

| Anggota | Fokus tanggung jawab |
| --- | --- |
| 1 | Antarmuka mobile dan alur booking sampai bukti pesanan. |
| 2 | Data studio, ketersediaan, penahanan 15 menit, simulasi pembayaran, dan dasbor pengelola. |
| 3 | Sesi jamming, integrasi booking, profil, dan alur pengajuan sewa alat. |
| 4 | Integrasi aplikasi, pengujian, validasi pengguna, serta koordinasi proposal dan video. |

Setiap anggota menyusun bahan proposal untuk bagian yang dikerjakannya. Anggota 4 menyatukan bahan, sedangkan anggota 1 membantu visual dan rekaman. Penetapan nama, tanggung jawab, dan beban kerja dilakukan bersama tim.

## 9. Pertanyaan lanjutan

| ID atau topik | Bagian yang masih perlu dibahas |
| --- | --- |
| Q-BTL-01 | Kebijakan jamming dan sewa alat, ketidakhadiran, penolakan, serta pelaksanaan pengembalian dana. |
| Q-DEMO-02 | Persetujuan atas batas demo booking dan dua layanan pendukung. |
| Q-IMPL-01 | Konfirmasi platform mobile, sistem operasi sasaran, dan teknologi. |
| Q-IMPL-02 | Pilihan matchmaking/chatbot dan kebutuhan AI. |
| Q-IMPL-03 | Pembagian tugas aktual empat anggota. |
| Q-IMPL-04 | Jadwal pengembangan yang ditunda pengusul. |
| Q-VAL-01 | Calon narasumber yang dapat diwawancarai. |
| Q-VAL-02 | Kendala yang perlu dibuktikan lebih dulu. |
| Q-VAL-03 | Ukuran keberhasilan. |
| Rincian sebelumnya | Verifikasi pemilik/penyewa, pelaksana booking dari WhatsApp, penitipan identitas, pencatatan kondisi alat, mode pembayaran studio, dan waktu pembayaran jamming yang ditandai terbuka pada bagian 1–6. |

## 10. Sumber dan bantuan AI

Acuan ID pertanyaan dan status tim adalah [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md), versi 0.6, diperbarui 28 November 2026.

Codex membantu menjelaskan pertanyaan, mengkritisi risiko, merumuskan jawaban pengusul, dan menyusun rangkuman ini. Setelah peninjauan bersama, tim dapat memindahkan jawaban yang disepakati ke konteks proyek dan mencatatnya dalam log keputusan.

