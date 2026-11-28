# AGENTS.md — SoundScape

Panduan untuk agen AI (Claude Code, Codex, Cursor, dan sejenisnya) yang bekerja di repo ini.

## Tentang proyek

SoundScape adalah aplikasi untuk musisi yang menggabungkan tiga layanan:

1. **Booking studio**: mencari studio dengan slot tersedia lalu memesannya.
2. **Sesi jamming**: menemukan sesi yang masih membuka posisi dan mengajukan diri. Roommaster memutuskan siapa yang diterima.
3. **Sewa alat musik**: peminjaman berbayar antar pengguna. Pemilik alat memperoleh fee sewa.

Ketiga layanan punya alur yang **berdiri sendiri**. Menghubungkannya bersifat opsional (HB-01, HB-02). Cakupan yang diinginkan mencakup pembayaran di aplikasi (PY-01).

Konteks: hackathon **STACK 2026**, Case 2 (*Stronger Communities and Everyday Services*), tim empat orang.

## Sumber acuan

**`docs/PROJECT_CONTEXT.md` adalah acuan utama proyek.** Baca dokumen itu di awal setiap sesi. Kalau isinya bertentangan dengan file ini, ikuti `PROJECT_CONTEXT.md`.

Arti label status di dokumen itu:

| Label | Arti | Boleh dipakai sebagai spesifikasi? |
| --- | --- | --- |
| ✅ Ditetapkan | Sudah disepakati tim | Ya |
| ❓ Terbuka | Belum diputuskan | Tidak |
| 💡 Usulan | Ide atau rekomendasi yang belum dikonfirmasi | Tidak, sampai dikonfirmasi |
| 🧪 Hipotesis | Dugaan masalah pengguna yang belum dibuktikan | Tidak boleh diklaim sebagai temuan |

## Aturan keputusan (wajib)

1. Gunakan hanya poin berlabel ✅ sebagai spesifikasi.
2. **Tanyakan dulu kepada pengguna sebelum menetapkan keputusan baru atau mengubah keputusan yang ada.** Ini berlaku untuk cakupan, alur, aturan produk, desain, teknologi, dan pembagian kerja.
3. Kalau suatu keputusan belum ada, jelaskan pilihan beserta dampaknya, lalu minta arahan. Selalu rujuk ID-nya (misalnya `Q-STD-01`).
4. Jangan menjadikan 💡 sebagai keputusan, dan jangan menyebut 🧪 sebagai temuan tanpa bukti yang tercatat di §9.2.
5. Setelah keputusan dikonfirmasi, perbarui `docs/PROJECT_CONTEXT.md`:
   - ubah status pertanyaan terkait,
   - tambahkan baris di log keputusan §13.1,
   - naikkan nomor versi dan tanggal, lalu catat di §13.2.

### Keputusan terbuka yang paling sering tersentuh saat coding

| ID | Topik | Yang tidak boleh dilakukan sebelum diputuskan |
| --- | --- | --- |
| `Q-IMPL-01` | Platform dan stack | Membuat scaffold framework, memilih bahasa, atau menambah dependency |
| `Q-PAY-01` | Mekanisme pembayaran | Memakai transaksi nyata. Gunakan mode uji saja, dan jangan pernah memasukkan kredensial produksi |
| `Q-DATA-01` | Data demo | Menyajikan data simulasi seolah data nyata. Beri label yang jelas |
| `Q-UMUM-03` | Satu akun multi-peran | Mendesain model akun atau peran secara final |
| `Q-STD-01`, `Q-JAM-01`, `Q-SWA-01` | Siapa yang menyetujui di tiap alur | Mengunci alur persetujuan |

## Istilah

Gunakan istilah dari glosarium (§4) secara konsisten di dokumen, desain, dan kode: **studio, slot, booking studio, pengelola studio, sesi jamming, roommaster, kriteria bergabung, pemain/pelamar, sewa alat musik, pemilik alat, penyewa, fee sewa, tautan antarlayanan**.

Pakai "sewa", bukan "pinjam", karena layanan ini berbayar (SW-04). Padanan nama untuk kode (misalnya `booking` atau `pemesanan`) belum ditetapkan, jadi tanyakan dulu sebelum membuat model data.

## Status saat ini

- Repo belum berisi kode aplikasi.
- **Semifinal:** proposal PDF dan satu video tim, tenggat **30 Nov 2026, 23:59 WIB**.
- Prototipe dikembangkan pada 7–16 Des 2026. Final Day 19 Des 2026.
- Perintah build, test, dan lint belum ada. Bagian ini akan diisi setelah `Q-IMPL-01` diputuskan.

## Menulis dokumen kompetisi

- Dokumen untuk juri ditulis dalam **bahasa Inggris**. Diskusi dan dokumen internal boleh berbahasa Indonesia.
- Untuk fitur yang belum dibangun, pakai bahasa rencana (*"will allow"*, *"we plan to"*).
- Jangan mengklaim mitra, hasil tes, atau fitur yang belum ada.
- Pakai nama **SoundScape** secara konsisten.

## Konvensi repo

- Rujuk ID keputusan di commit atau PR bila relevan, misalnya `[ST-01]` atau `[Q-PAY-02]`.
- Jangan meng-commit `.env`, API key, atau token. Sediakan `.env.example` tanpa nilai rahasia.
- Jangan meng-commit data pribadi narasumber wawancara. Catatan observasi memakai narasumber anonim (§9.2).
