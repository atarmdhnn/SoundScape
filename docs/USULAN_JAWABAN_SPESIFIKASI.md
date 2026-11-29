# SoundScape — Usulan jawaban untuk diskusi tim

Diperbarui 29 November 2026.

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

Detail penanganan pembayaran yang terlambat, percobaan ulang pembayaran, dan perubahan jadwal masih perlu dibahas. Usulan akhir pengusul menggunakan konfirmasi otomatis setelah pembayaran, menggantikan gagasan awal persetujuan pengelola dalam diskusi pribadi.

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

## 7. Pertanyaan lanjutan

Pembahasan berhenti ketika pertanyaan pembatalan booking studio pada Q-BTL-01 diajukan. Kelompok berikut masih memerlukan jawaban pengusul dan pembahasan tim.

| ID | Topik |
| --- | --- |
| Q-BTL-01 | Pembatalan, perubahan jadwal, ketidakhadiran, penolakan, serta pengembalian dana per layanan. |
| Q-DEMO-01 | Alur demo utama. Pengusul merasa paling dekat dengan kebutuhan mencari studio dan alat sementara. Pilihan demo utama masih terbuka. |
| Q-DEMO-02 | Kelengkapan dua alur lain dalam demo. |
| Q-DEMO-03 | Cakupan hubungan opsional antarlayanan pada versi pertama. Usulan menghubungkan booking studio dan pembuatan sesi perlu dipertimbangkan saat menetapkan batas versi pertama. |
| Q-IMPL-01 | Platform dan teknologi. |
| Q-IMPL-02 | Penggunaan AI dalam produk. |
| Q-IMPL-03 | Pembagian kerja empat anggota. |
| Q-IMPL-04 | Jadwal pengembangan. |
| Q-VAL-01 | Calon narasumber yang dapat diwawancarai. |
| Q-VAL-02 | Kendala yang perlu dibuktikan lebih dulu. |
| Q-VAL-03 | Ukuran keberhasilan. |

## 8. Sumber dan bantuan AI

Acuan ID pertanyaan dan status tim adalah [PROJECT_CONTEXT.md](PROJECT_CONTEXT.md), versi 0.6, diperbarui 28 November 2026.

Codex membantu menjelaskan pertanyaan, mengkritisi risiko, merumuskan jawaban pengusul, dan menyusun rangkuman ini. Setelah peninjauan bersama, tim dapat memindahkan jawaban yang disepakati ke konteks proyek dan mencatatnya dalam log keputusan.

