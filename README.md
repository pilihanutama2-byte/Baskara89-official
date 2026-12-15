# BASKARA89 — Lucky Spin + Owner Dashboard

## Alur peserta
1. Peserta membuka halaman `spin.html` tanpa login Google.
2. Peserta menekan tombol WhatsApp. Pesan otomatis yang dibuka persis: **Saya ingin klaim tiket lucky spin**.
3. Owner menerima pesan secara manual di WhatsApp.
4. Owner login Google menggunakan akun Owner yang terdaftar, lalu memasukkan PIN 6 digit di `/admin/`.
5. Owner membuat kode unik dari dashboard dan mengirimkannya manual kepada peserta melalui WhatsApp.
6. Peserta memasukkan kode. Kode valid pertama yang berhasil dimasukkan dicatat sebagai penerima iPhone; semua kode valid berikutnya mendapat Coba Lagi.
7. Peserta menekan SPIN satu kali. Hasil ditentukan oleh database, bukan oleh animasi browser.

## Akses Owner
- Dashboard: `/admin/`.
- Hanya akun Google Owner yang boleh masuk, dilanjutkan PIN 6 digit.
- Peserta tidak diminta login Gmail.
- Dashboard mencatat kode dibuat, status kode, ID peserta anonim, hasil, dan waktu.

## Transparansi hadiah
Roda dan empat kartu visual menampilkan iPhone, Coba Lagi, Rp5.000.000, dan Rp1.000.000. Namun hadiah uang Rp5.000.000 dan Rp1.000.000 hanya ilustrasi, tidak tersedia dan tidak dapat dimenangkan. Kode valid pertama memperoleh iPhone; seluruh kode valid berikutnya memperoleh Coba Lagi. Jangan menampilkan persentase peluang hadiah uang.

## Supabase
- Pertahankan project Supabase yang sudah ada.
- `schema.sql` adalah skema awal lama; **jangan jalankan ulang** pada project yang sudah berjalan.
- Migrasi lama `migration_2026-12-14_owner_pin_and_fixed_result.sql` perlu sudah diterapkan untuk PIN Owner.
- Migrasi tambahan `migration_2026-12-14_anonymous_participant_flow.sql` mengubah alur peserta menjadi tanpa login Google. Terapkan hanya setelah memastikan migrasi PIN lama sudah berhasil dan backup database tersedia.
- Token peserta anonim disimpan di browser peserta. Penghapusan data browser dapat membuat identitas lokal baru; kode tiket tetap unik dan tidak dapat dipakai dua kali.

## WhatsApp
Nomor admin: `6283131973465`. Tombol membuka WhatsApp dengan pesan: `Saya ingin klaim tiket lucky spin`. WhatsApp tidak mengirim percakapan ke dashboard secara otomatis. Owner tetap memproses permintaan dan mengirim kode secara manual.

## Deployment dan pengujian
Upload isi folder `BASKARA89-EVENT` ke project Vercel yang sama. Uji `/spin.html` dan `/admin/` setelah migrasi diterapkan. Pastikan login Owner, PIN, pembuatan kode, penggunaan kode pertama, kode kedua, dan pemakaian ulang kode diuji pada database staging/akun uji terlebih dahulu.

**Belum dapat diverifikasi dari lingkungan ini:** koneksi live Supabase, penerapan migrasi, Google OAuth Owner, dan deployment Vercel. Pemeriksaan file lokal tidak membuktikan sistem produksi telah berjalan.

Ketentuan Keamanan dan Integritas Sistem

1. Semua validasi kode, penentuan hasil, dan pencatatan pemenang wajib dilakukan di sisi server/database, bukan JavaScript browser.
2. Proses klaim hadiah pertama harus atomik untuk mencegah dua klaim berhasil secara bersamaan.
3. Setiap kode hanya dapat digunakan satu kali.
4. Kode yang sudah digunakan, dibatalkan, atau tidak valid tidak dapat digunakan kembali.
5. PIN Owner wajib dilindungi pembatasan percobaan dan mekanisme jeda setelah kegagalan berulang.
6. Hak akses Owner harus diperiksa di sisi server, bukan hanya dengan menyembunyikan halaman dashboard.
7. Kunci rahasia Supabase tidak boleh disimpan dalam kode frontend.
8. Seluruh aktivitas penting Owner harus tercatat dalam audit log.
9. Peserta tidak boleh dapat membaca data peserta lain atau riwayat internal Owner.
10. Sistem wajib memiliki prosedur backup dan pemulihan database.
11. Sebelum produksi, lakukan pengujian menggunakan database staging dan akun uji.
12. Jangan mengubah atau menjalankan ulang migrasi database lama tanpa memeriksa kondisi database dan memastikan backup tersedia.

Ketentuan Transparansi Event

Hadiah Rp5.000.000 dan Rp1.000.000 hanya merupakan ilustrasi visual dan bukan hadiah yang tersedia. Ketentuan hasil iPhone untuk klaim valid pertama dan Coba Lagi untuk klaim berikutnya wajib ditampilkan dengan jelas kepada peserta sebelum mengikuti event.
