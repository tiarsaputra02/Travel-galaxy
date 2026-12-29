# 01 — Project Brief & Business Rules: Travel Galaxy

- **Status Dokumen:** Draft v1.0
- **Stack Utama:** Next.js (TypeScript), Laravel REST API, PostgreSQL
- **Target Bahasa:** Indonesia (`id`, default) & Inggris (`en`)
- **Dokumen Terkait:** `02-flows.md` · `03-schema.dbml` · `04-openapi.yaml` · `adr/`

---

## 1. Ringkasan Proyek & Tujuan Bisnis

Banyak calon pelanggan paket **Tirtayatra** dan **hotel** di Bali lebih nyaman berkonsultasi langsung lewat WhatsApp dibanding harus membuat akun di website. Namun, alur chat yang murni manual membuat data calon pesanan mudah tercecer, harga rawan tidak konsisten, dan pemilik usaha kesulitan memantau laporan penjualan.

**Travel Galaxy** menyelesaikan masalah ini dengan model **hybrid web-to-WhatsApp**:
- Mempertahankan alur pesan tanpa registrasi (*guest checkout*) agar konversi tidak turun.
- Mencatat setiap pesanan sebagai *draft inquiry* di PostgreSQL (lengkap dengan kode unik dan *snapshot* harga) sebelum mengarahkan tamu ke WhatsApp.
- Memberi panel admin terkontrol untuk memverifikasi ketersediaan, mencatat status pembayaran, dan menjaga histori transaksi tetap utuh.

---

## 2. Ruang Lingkup MVP

### Masuk MVP (In-Scope)
- Katalog paket **Tirtayatra** dan **hotel** dengan filter kategori, harga, dan pencarian.
- Dukungan dwibahasa (`id` dan `en`) termasuk URL/*slug* terlokalisasi.
- Form *guest checkout* tanpa login yang menyimpan *inquiry* ke database lalu membuat *deep link* WhatsApp berisi ringkasan pesanan.
- Panel admin untuk CRUD kategori, paket, terjemahan konten, serta manajemen status pesanan.
- Pencatatan riwayat transaksi dan rekap jumlah pesanan per status/periode.
- Adanya fitur payment method 

### Di Luar MVP (Out-of-Scope)
- Registrasi, login, dan riwayat pesanan khusus akun pelanggan.
- *Payment gateway* otomatis dan verifikasi *webhook* pembayaran.
- Pengiriman pesan WhatsApp otomatis dari server (*WhatsApp Business API*).
- Sinkronisasi ketersediaan kamar *real-time* dengan sistem hotel pihak ketiga (OTA / *channel manager*).
- Multi-item *shopping cart* (diasumsikan 1 *inquiry* = 1 paket pada MVP).

---

## 3. Aktor & Hak Akses

| Aktor | Autentikasi | Hak Akses Utama |
|---|---|---|
| **Tamu (Guest)** | Tanpa login | Melihat katalog terpublikasi (`id`/`en`), mengirim form *guest checkout*, diarahkan ke WhatsApp dengan kode pesanan. |
| **Admin / Owner** | Wajib login | Mengelola paket & terjemahan, melihat seluruh *inquiry*, memperbarui status pesanan sesuai aturan transisi, melihat rekap laporan. |

---

## 4. Aturan Bisnis Utama (Business Rules)

- **BR-01 — Guest Checkout Tanpa Akun:** Pemesanan tidak mewajibkan akun (`user_id` bersifat *nullable*). Input wajib mencakup nama lengkap, nomor WhatsApp aktif, tanggal keberangkatan atau *check-in*, jumlah peserta/unit (`pax >= 1`), serta paket yang dipilih. Catatan khusus bersifat opsional.
- **BR-02 — Simpan Dulu, Baru Redirect WhatsApp:** Saat tombol pesan diklik, frontend wajib mengirim data ke API terlebih dahulu. Sistem hanya mengembalikan tautan `wa.me` setelah data berhasil disimpan dengan status awal `pending_wa` dan kode pesanan unik (contoh format: `TG-YYYYMMDD-XXXX` dengan segmen acak). Pengiriman *inquiry* belum memotong kuota secara permanen.
- **BR-03 — Transisi Status Ketat:** Perubahan status hanya diizinkan melalui jalur yang sah:
  - `pending_wa` → `waiting_payment`, `expired`, atau `cancelled`
  - `waiting_payment` → `confirmed`, `expired`, atau `cancelled`
  - Status `confirmed`, `expired`, dan `cancelled` bersifat terminal pada MVP dan tidak dapat dikembalikan ke status sebelumnya melalui form ubah status biasa.
- **BR-04 — Snapshot Harga & Nama Paket:** Nilai harga satuan, total estimasi, mata uang, dan nama paket wajib disalin (*snapshot*) ke record transaksi (`unit_price_snapshot`, `package_name_snapshot`). Perubahan harga katalog di kemudian hari dilarang mengubah nilai riwayat pesanan lama.
- **BR-05 — Validasi Harga di Server:** Frontend boleh menampilkan estimasi total untuk UX, tetapi API wajib selalu mengambil harga aktif langsung dari database saat *submit* (mengabaikan angka harga dari payload klien).
- **BR-06 — Aturan Multi-Bahasa & Slug:** Setiap paket wajib memiliki terjemahan bahasa default Indonesia (`id`) sebelum bisa berstatus *published*. Kombinasi `(language_code, slug)` wajib unik. Pada halaman bahasa Inggris (`en`), paket yang belum memiliki terjemahan `en` tidak ditampilkan di daftar `en` agar halaman tidak campur bahasa.
- **BR-07 — Penghapusan Data Aman:** Paket atau kategori yang sudah direferensikan oleh data transaksi tidak boleh dihapus permanen (*hard delete*). Database menerapkan `ON DELETE RESTRICT`, sementara penonaktifan dilakukan melalui *soft delete* (`deleted_at`) atau status `is_active = false`.
- **BR-08 — Batas Waktu Kedaluwarsa (Asumsi MVP):** *Inquiry* `pending_wa` yang tidak ditindaklanjuti lebih dari 24 jam dapat ditandai `expired`. Pesanan `waiting_payment` yang melewati batas 24 jam sejak detail transfer dikirim juga dapat ditandai `expired`. Pada MVP boleh diubah manual oleh admin dan disiapkan untuk otomatisasi *scheduler* di fase berikutnya.
- **BR-09 — Konfigurasi Nomor WhatsApp Terpusat:** Nomor tujuan WhatsApp admin diambil dari variabel environment server (`WHATSAPP_ADMIN_NUMBER`), tidak ditulis permanen di kode frontend.

---

## 5. Edge Cases & Perilaku Sistem

| Skenario | Risiko | Perilaku yang Diharapkan |
|---|---|---|
| Tamu klik pesan lalu menutup WhatsApp tanpa mengirim chat | *Abandoned lead* menumpuk | Record tetap tersimpan sebagai `pending_wa` tanpa menahan kuota; masuk daftar tindak lanjut atau kedaluwarsa (`expired`) setelah lewat batas waktu. |
| Klik ganda atau *spam* bot pada form publik | Data pesanan duplikat & beban database naik | Frontend menonaktifkan tombol saat proses kirim; API menerapkan *rate limiting* per IP dan menolak pengajuan identik dalam jeda waktu singkat. |
| Paket dinonaktifkan atau harga berubah saat tamu sedang mengisi form | Tamu memesan dengan harga lama / paket invalid | API menolak paket nonaktif dengan kode `409`/`422` dan pesan yang jelas; jika harga berubah, API menggunakan harga terbaru dan menampilkan nominal yang benar. |
| Format nomor WhatsApp tidak seragam (`0812...`, `+62 812...`, `62812...`) | Tautan `wa.me` rusak & data sulit dicari | Backend menormalisasi nomor ke format digit internasional tanpa simbol (`628...`) sebelum validasi dan penyimpanan. |
| Nama/catatan tamu berisi karakter khusus atau emoji | Tautan WhatsApp terpotong / error | Pesan *deep link* wajib dibentuk dengan URL encoding yang aman sebelum dikirim ke klien. |
| Upaya menebak pesanan orang lain lewat ID berurutan | Kebocoran data pribadi tamu | Endpoint publik tidak mengekspos detail pesanan berdasarkan `id` integer; jika ada halaman cek status, wajib memakai kode acak non-berurutan disertai verifikasi nomor WA atau token. |
| Permintaan rombongan besar atau jadwal kustom | Tidak cocok dengan aturan standar paket | Tetap dicatat lewat kolom `customer_notes`; admin melakukan penyesuaian akhir saat konfirmasi di WhatsApp. |

---

## 6. Batasan Non-Fungsional Ringkas

- **Keamanan:** Validasi input ketat di sisi server, autentikasi admin berbasis token/sesi terproteksi, konfigurasi CORS terbatas pada domain frontend, dan *rate limiting* di seluruh endpoint publik `POST`.
- **Audit Minimal:** Simpan timestamp pembuatan, pembaruan, waktu perubahan status penting (`confirmed_at`, `cancelled_at`), dan referensi admin yang melakukan perubahan status.
- **Performa & SEO:** Halaman katalog publik memanfaatkan *rendering* ramah SEO (SSR/ISR) di Next.js dengan URL terpisah per bahasa (`/id/...`, `/en/...`) dan aset gambar terkompresi.

---

## 7. Pertanyaan Terbuka (Untuk Validasi Klien)

1. Apakah satu transaksi bisa menggabungkan **lebih dari 1 paket sekaligus** (misal paket Tirtayatra + tambahan kamar hotel), atau cukup 1 paket per *inquiry*?
2. Apakah skema harga bersifat **flat per peserta/malam**, atau dibedakan berdasarkan kategori usia (dewasa/anak), *weekday/weekend*, maupun *high season*?
3. Apakah perlu status tambahan untuk skema **DP / cicilan**, atau cukup status lunas (`confirmed`) setelah transfer penuh?
4. Apakah tampilan halaman paket **en** boleh menyembunyikan paket yang belum diterjemahkan, atau wajib menampilkan teks cadangan bahasa Indonesia?
