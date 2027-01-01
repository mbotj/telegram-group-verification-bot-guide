# Telegram Bot verifikasi grup · Panduan penggunaan

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · **Bahasa Indonesia** · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · [Türkçe](tr.md) · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Kelola izin grup, kata kunci, pesan sambutan, prasetel bersama, serta pembukaan dan penutupan sesi di Telegram dan dasbor web. Akses tergantung pada pemilik dan izin administrator.

[Halaman produk](https://krgbot.com/intl/id/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=groupguard_id) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Semua bot](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/id.md)

## Fitur

- Tetapkan kata kunci yang cocok secara akurat atau sebagian, beberapa jawaban, peran yang layak dan status aktivasi.
- Konfigurasikan hingga lima pesan selamat datang dengan isi terpisah, media, tombol dan penundaan penghapusan.
- Simpan kata kunci dan preset selamat datang dan grup tautan untuk pembaruan langsung.
- Atur teks dan gambar untuk membuka dan menutup sesi secara terpisah. Simpan, pratinjau dan jalankan aksi kelompok secara manual.
- Periksa rincian kelompok dan izin bot, pin pesan, buat atau perbarui tautan undangan dan isi ulang informasi.
- Pemilik mengelola ID administrator dan pesan awal global. Administrator hanya mengelola kelompok yang telah ditentukan.

## Panduan penggunaan

### 1. Operasi harian

Masuk bot induk melalui pintu pembuatan pemeriksa grup, klon sesuai petunjuk dan masuk dengan kunci bot itu. Tambahkan bot Anda ke grup dengan izin admin yang diperlukan. Kepemilikan diverifikasi dari pemilik Telegram yang sebenarnya. Pemilik memberi atau mencabut admin berdasarkan Telegram UID dan mengelola kaitan akun web dengan UID asli. Admin hanya mengelola grup berizin, tidak menambah admin atau mengubah awal global. Pilih grup dan periksa izin; pemeriksaan hanya memperbarui verifikasi, penghapusan melepaskan konfigurasi grup instans ini.

### 2. Pesan dan pengaturan

Kata kunci tepat mencocokkan seluruh pesan; samar mencocokkan kandungan kata. Pilih identitas pemicu untuk balasan admin. Uji satu grup sebelum menyimpan preset banyak grup. Setiap kata memiliki balasan terpisah: tepat/samar, semua/admin, aktif, teks, tombol dan media. Hingga lima sambutan punya detik pembersihan masing-masing; 0 menyimpan. Tautan langsung preset membuat suntingan berlaku untuk semua grup terkait. Penghapusan menyimpan nama kaitan namun menonaktifkan kata dan sambutan; dibuat ulang dengan nama sama akan aktif lagi. Periksa lingkup dan konfirmasikan pembersihan atau aksi tepat massal. Atur awal/akhir kelas dengan teks, gambar dan tombol terpisah. Simpan, pratinjau dan konfirmasi sebelum menjalankan manual; pembisuan mandiri lama tetap. Gambar 10 MiB; animasi, video, dokumen, audio atau suara 50 MiB; total instans 100 MiB. Pratinjau setelah unggah, ID bot terkait otomatis; boleh gunakan media tersimpan instans ini. Tombol http, https, tg atau callback asli disusun per baris; mode lanjutan mempertahankan JSON dua dimensi. Aturan asli menyimpan konfigurasi namun tidak merender tombol JSON pada awal atau kelas. Emoji biasa didukung, Emoji kustom premium tidak.

### 3. Pemeriksaan dan izin

Periksa instans, grup dan izin. Sematan, undangan dan perubahan hak memerlukan izin Telegram masing-masing; penyimpanan atau tautan sukses bukan bukti izin saat ini. Grup hilang: periksa keanggotaan bot dan pemilik sebenarnya lalu periksa ulang. Sematan perlu ID pesan asli di grup; buat undangan sementara, perbarui undangan atau reload. Antrean masih menunggu hasil pengiriman Telegram. Reset hanya menghapus pengaturan pemeriksa grup instans sekarang dengan teks konfirmasi khusus, tidak memengaruhi instans lain atau akun platform. Kegagalan menyimpan draf; konflik versi harus dibaca ulang dan diperiksa sebelum simpan.

## Pertanyaan umum

### Siapa yang bisa mengelola kelompok?

Pemilik mengelola pesan awal global, akses administrator dan tautan antara akun web dan ID pengguna Telegram nyata. Administrator hanya mengelola kelompok yang telah ditentukan.

### Bisakah kata kunci dan salam mencakup media?

Unggah atau gunakan ulang media dari instansi ini. Simpan dan lihat. Dukungan tombol bervariasi. Pesan mulai dan pesan membuka dan menutup sesi tidak menampilkan tombol JSON.

### Kelompok mana yang terpengaruh oleh perubahan pada preset?

Periksa semua kelompok terhubung sebelum mengedit karena perubahan diterapkan dengan segera. Menghapus preset akan meninggalkan nama yang terhubung. Membuatnya kembali dengan nama yang sama mengaktifkannya lagi.

### Mengapa penandaan atau penciptaan tautan undangan gagal?

Periksa bahwa bot masih berada dalam kelompok dan memiliki izin administrator yang diperlukan. ID pesan harus termasuk dalam kelompok target. Menyimpan pengaturan tidak dapat memberikan izin Telegram.
