Baca dalam: [English](01-brief-and-rules.md) | **Bahasa Indonesia**

# 01 — Project Brief & Aturan Bisnis: Travel Galaxy

- **Status:** v1.2 — Diperbarui dari Jawaban Klien (tersisa 2 konfirmasi teknis)
- **Terakhir Diperbarui:** 2026-12-30
- **Stack Utama:** Next.js (TypeScript), Laravel REST API, PostgreSQL
- **Target Bahasa:** Indonesia (`id`, default) & Inggris (`en`)
- **Dokumen Terkait:** `02-flows.md` · `03-schema.dbml` · `04-openapi.yaml` · `adr/`

---

## 1. Ringkasan Proyek & Tujuan Bisnis

Banyak calon pelanggan paket **Tirtayatra** dan **hotel** di Bali lebih nyaman memastikan ketersediaan dan detail pesanan lewat WhatsApp daripada membuat akun terlebih dahulu. Namun, alur chat yang murni manual membuat data calon pesanan mudah tercecer, harga rawan tidak konsisten, pencatatan pembayaran berantakan, dan laporan sulit dipantau.

**Travel Galaxy** menjembatani hal tersebut dengan model ***approval-first* (web → WhatsApp → bayar di web)**:
- Menjaga konversi tetap tinggi melalui ***guest checkout* tanpa login** (tanpa registrasi paksa).
- Mencatat setiap pesanan ke PostgreSQL lengkap dengan **kode pesanan unik** dan ***snapshot* harga** sebelum mengarahkan tamu ke WhatsApp.
- Membuka **halaman pembayaran web bertoken (`/pay/{payment_token}`)** untuk **QRIS** dan **Bank Transfer** hanya *setelah* admin menyetujui ketersediaan.
- Menjaga keutuhan histori transaksi serta memisahkan pencatatan pembayaran agar sistem mudah dikembangkan.

---

## 2. Ruang Lingkup MVP

### Masuk MVP (In-Scope)
- Katalog paket **Tirtayatra** dan **hotel** dengan filter kategori, filter harga, dan pencarian kata kunci.
- Dukungan dwibahasa (`id` dan `en`) lengkap dengan URL/*slug* terlokalisasi serta ***fallback* otomatis ke Bahasa Indonesia (`id`)** jika terjemahan Inggris belum tersedia atau tidak dapat diterjemahkan.
- Form ***guest checkout*** tanpa login yang menyimpan *inquiry* dengan status `pending_wa` dan membuat *deep link* WhatsApp berisi ringkasan pesanan.
- Panel admin untuk mengelola kategori, paket, terjemahan konten, persetujuan ketersediaan (disertai tombol kirim link `/pay/{payment_token}` ke WA dalam 1 klik), pembaruan status, dan rekap laporan.
- **Halaman pembayaran web bertoken (`/pay/{payment_token}`)** yang mendukung **QRIS** dan **Bank Transfer** (pembayaran lunas 100%, dicatat pada tabel terpisah `payments`).
- Riwayat transaksi dan ringkasan laporan berdasarkan status dan periode.

### Di Luar MVP (Out-of-Scope)
- Registrasi, login, dan dasbor riwayat pesanan khusus akun pelanggan.
- Pengiriman pesan WhatsApp otomatis dari server (*WhatsApp Business API*).
- Sinkronisasi ketersediaan kamar *real-time* dengan sistem hotel pihak ketiga (OTA / *channel manager*).
- Keranjang belanja multi-paket (MVP dikunci **1 *inquiry* = 1 paket**).
- Skema uang muka (DP) / cicilan (MVP hanya **lunas 100%**).
- *Catatan: Pilihan antara payment gateway otomatis atau upload bukti bayar semi-manual masih menunggu konfirmasi akhir klien (lihat Bagian 7).*

---

## 3. Aktor & Hak Akses

| Aktor | Autentikasi | Hak Akses Utama |
|---|---|---|
| **Tamu (Guest)** | Tanpa login (*Checkout*) / Token (*Payment*) | Melihat katalog terpublikasi (`id`/`en`), mengirim form *guest checkout*, melanjutkan diskusi di WhatsApp, dan—hanya setelah disetujui admin—membuka `/pay/{payment_token}` untuk bayar via QRIS atau Bank Transfer. |
| **Admin / Owner** | Wajib login | Mengelola paket & terjemahan, meninjau *inquiry*, menyetujui ketersediaan (`pending_wa` → `waiting_payment`) serta mengirim link bayar ke WA, memverifikasi pembayaran manual (jika Opsi B), memperbarui status akhir, dan melihat laporan. |
| **Payment Gateway** *(kondisional — khusus Opsi A)* | *Webhook Signature* | Membuat tagihan QRIS dinamis / Virtual Account serta mengirim *callback* status pembayaran bertanda tangan (`paid` / `expired` / `failed`). |

---

## 4. Aturan Bisnis Utama (Business Rules)

- **BR-01 — Guest Checkout Tanpa Akun:** Pemesanan tidak mewajibkan akun pelanggan (`user_id` bersifat *nullable*). Input wajib mencakup nama lengkap, nomor WhatsApp aktif, tanggal keberangkatan atau *check-in*, jumlah peserta/unit (`pax >= 1`), dan paket yang dipilih (`1 inquiry = 1 paket`). Catatan khusus bersifat opsional.
- **BR-02 — Simpan Dulu, Baru Redirect ke WhatsApp:** Saat form dikirim, frontend wajib memanggil API terlebih dahulu sebelum membuka WhatsApp. Backend hanya mengembalikan tautan `wa.me` setelah data tersimpan dengan status awal `pending_wa` dan kode pesanan pendek yang mudah dibaca (contoh format: `TG-YYYYMMDD-XXXX` dengan akhiran acak). Pengajuan *inquiry* belum memotong kuota dan belum membuat tagihan pembayaran.
- **BR-03 — Transisi Status Ketat (Lunas Penuh & Approval-First):** Perubahan status hanya diizinkan melalui jalur yang sah (tanpa status DP/cicilan dan tanpa label `pending` ganda yang ambigu):
  - `pending_wa` → `waiting_payment` (admin menyetujui ketersediaan), `expired`, atau `cancelled`
  - `waiting_payment` → `confirmed` (pembayaran lunas 100% terverifikasi), `expired`, atau `cancelled`
  - Status `confirmed`, `expired`, dan `cancelled` bersifat terminal pada MVP dan tidak dapat dikembalikan ke status sebelumnya lewat form ubah status biasa.
- **BR-04 — Snapshot Harga & Nama Paket:** Harga dasar paket bersifat *flat* dan dikendalikan admin sesuai syarat & ketentuan travel (tanpa matriks harga usia maupun musim pada MVP). Harga satuan, estimasi total, mata uang, dan nama paket wajib disalin (*snapshot*) saat *submit* (`unit_price_snapshot`, `total_amount_snapshot`, `package_name_snapshot`). Perubahan harga katalog di kemudian hari dilarang mengubah nilai riwayat pesanan lama.
- **BR-05 — Validasi Harga di Server:** Frontend boleh menampilkan estimasi total untuk kenyamanan pengguna, tetapi API wajib selalu mengambil harga resmi langsung dari database saat *submit* (mengabaikan field harga dari payload klien).
- **BR-06 — Aturan Multi-Bahasa, Fallback & Slug Unik:** Setiap paket wajib memiliki terjemahan default Indonesia (`id`) sebelum dapat dipublikasikan. Kombinasi `(language_code, slug)` wajib unik. Di halaman Inggris (`en`), jika paket belum memiliki terjemahan `en` (atau memakai nama khas Indonesia yang tidak bisa diterjemahkan), API melakukan ***fallback* ke teks Bahasa Indonesia (`id`)** alih-alih menyembunyikan paket tersebut, serta menyertakan `resolved_locale` (`"id"` atau `"en"`) untuk kebutuhan UI dan tag *canonical* SEO.
- **BR-07 — Penghapusan Data Aman:** Paket atau kategori yang sudah direferensikan oleh pesanan tidak boleh dihapus permanen (*hard delete*). Database menerapkan `ON DELETE RESTRICT`, sementara penonaktifan dilakukan melalui *soft delete* (`deleted_at`) atau penanda `is_active = false`.
- **BR-08 — Batas Waktu Kedaluwarsa (Asumsi MVP):** *Inquiry* `pending_wa` tanpa tindak lanjut lebih dari 24 jam dapat ditandai `expired`. Pesanan `waiting_payment` yang melewati `payment_expires_at` (default: 24 jam setelah persetujuan admin) dapat ditandai `expired`. Pada MVP dilakukan manual oleh admin dan dirancang siap untuk otomatisasi *scheduler* di fase berikutnya.
- **BR-09 — Konfigurasi Sensitif Terpusat:** Nomor WhatsApp admin (`WHATSAPP_ADMIN_NUMBER`), *API key/webhook secret* *payment gateway*, serta detail rekening bank aktif wajib disimpan di variabel environment server atau konfigurasi aman—tidak boleh ditulis permanen di kode frontend maupun di-*commit* ke repositori Git publik.
- **BR-10 — Link Pembayaran Bertoken Berbasis Persetujuan:** Tamu dilarang mengakses instruksi pembayaran saat pesanan masih berstatus `pending_wa`. Ketika admin menyetujui ketersediaan (`waiting_payment`), backend membuat `payment_token` acak kriptografis (32+ karakter, disimpan ter-*hash* sebagai `payment_token_hash`), menetapkan `payment_expires_at`, mencatat `approved_at`/`approved_by`, dan membentuk tautan `/pay/{payment_token}` untuk dikirim admin lewat WhatsApp. `booking_code` pendek hanya untuk referensi chat manusia dan tidak pernah menjadi kunci akses tunggal `/pay/*`. Begitu status berubah ke `confirmed`, `expired`, atau `cancelled`, token langsung tidak berlaku.
- **BR-11 — Pembuatan Tagihan Tertunda & Tabel Pembayaran Terpisah:** Detail pembayaran atau tagihan QRIS / Bank Transfer baru dibuat ketika tamu membuka `/pay/{payment_token}` dan memilih metode bayar—bukan saat *inquiry* awal `pending_wa`. Data pembayaran disimpan di tabel terpisah `payments` yang berelasi ke `bookings` (`payment_method_type`: `qris` / `bank_transfer`, `amount`, `status`, serta referensi *gateway* atau lokasi file bukti bayar privat), sehingga perpindahan dari verifikasi manual ke *payment gateway* otomatis tidak perlu membongkar tabel `bookings`.

---

## 5. Edge Cases & Perilaku Sistem

| Skenario | Risiko | Perilaku yang Diharapkan |
|---|---|---|
| Tamu klik pesan lalu menutup WhatsApp tanpa mengirim chat | *Abandoned lead* menumpuk | Data tetap tersimpan sebagai `pending_wa` tanpa menahan kuota atau membuat tagihan *gateway*; masuk daftar tindak lanjut atau kedaluwarsa (`expired`) setelah melewati batas waktu. |
| Tamu menutup tab browser awal saat sedang chat di WhatsApp | Alur *redirect* terputus | Jalur utama mengandalkan admin mengirim link `/pay/{payment_token}` langsung melalui chat WhatsApp lewat tombol 1-klik setelah pesanan disetujui. |
| Klik ganda atau *spam* bot pada form *checkout* publik | Data duplikat & beban database naik | Frontend menonaktifkan tombol kirim saat proses berjalan; API menerapkan *rate limiting* per IP (`429`) dan menolak pengajuan identik dalam jeda waktu singkat. |
| Paket dinonaktifkan atau harga berubah saat tamu mengisi form | Tamu memesan harga lama / paket tidak aktif | API menolak paket nonaktif (`409`/`422`); jika harga berubah, API menyimpan harga terbaru dari database dan menampilkan nominal terbaru. |
| Format nomor WhatsApp tidak seragam (`0812...`, `+62 812...`, `62812...`) | Tautan `wa.me` rusak & data sulit dicari | Backend menormalisasi nomor ke digit internasional tanpa simbol (`628...`) sebelum validasi dan penyimpanan. |
| Karakter khusus atau emoji pada nama/catatan tamu | Tautan WhatsApp terpotong / error | Server menerapkan *URL encoding* yang aman saat membentuk pesan *deep link* otomatis. |
| Upaya menebak pesanan/link bayar orang lain lewat ID berurutan atau `booking_code` pendek | Kebocoran data pribadi tamu | Endpoint publik tidak pernah membuka data lewat integer `id`. Akses `/pay/{payment_token}` wajib memakai token acak panjang (disimpan ter-*hash*) disertai *rate limiting*. |
| Tamu membuka `/pay/{payment_token}` sebelum disetujui, setelah kedaluwarsa, atau setelah lunas | Percobaan bayar tidak sah atau ganda | API menolak dengan kode `403`/`410`/`409` beserta pesan status aman tanpa membocorkan data pribadi atau membuat tagihan baru. |
| Klik bayar ganda atau *callback webhook* duplikat *(Opsi A)* | Tagihan ganda atau transisi status terulang | Inisiasi pembayaran mengecek tagihan aktif yang belum lunas; *handler webhook* menerapkan verifikasi *signature* dan *idempotency* sehingga pesanan hanya diubah ke `confirmed` satu kali. |
| File bukti transfer tidak valid, terlalu besar, atau buram *(Opsi B)* | Celah unggahan berbahaya, boros penyimpanan, atau verifikasi terhambat | Batasi tipe MIME dan ukuran file, simpan di *storage* privat (bukan URL publik), dan sediakan penolakan beralasan dari admin agar tamu bisa unggah ulang selama masih `waiting_payment`. |
| Paket belum punya terjemahan `en` (atau nama Indonesia tak bisa diterjemahkan) | Link error (`404`) atau katalog `/en` bolong | API mengembalikan terjemahan `id` dengan `resolved_locale: "id"`. Frontend menampilkan teks *fallback* dengan rapi dan mengarahkan *canonical* SEO ke URL utama `id` saat isi halaman identik. |
| Permintaan rombongan besar atau jadwal kustom | Di luar aturan harga paket standar | Dicatat lewat kolom `customer_notes`; disesuaikan manual oleh admin selama diskusi WhatsApp sebelum menyetujui pembayaran. |

---

## 6. Batasan Non-Fungsional Ringkas

- **Keamanan:** Validasi input ketat di server, autentikasi admin berbasis token/sesi terproteksi, CORS terbatas pada domain frontend, *rate limiting* pada seluruh endpoint publik `POST` dan `/pay/{token}`, penyimpanan `payment_token_hash` ter-*hash*, serta validasi *signature webhook* *(Opsi A)* atau *storage* privat bukti bayar *(Opsi B)*.
- **Audit Minimal:** Catat timestamp dan referensi aktor pada transisi penting (`approved_at`, `approved_by`, `paid_at`, `confirmed_at`, `cancelled_at`).
- **Performa & SEO:** Halaman katalog publik menggunakan *rendering* ramah SEO (SSR/ISR) di Next.js dengan rute berawalan bahasa (`/id/...`, `/en/...`), *canonical* untuk *fallback* `id`, serta header/meta `noindex` khusus rute `/pay/*` agar halaman pembayaran tidak pernah terindeks mesin pencari.

---

## 7. Keputusan Klien yang Terkonfirmasi & Pertanyaan Tersisa

### Keputusan Klien yang Terkonfirmasi

| # | Topik | Keputusan Final | Tanggal | Dampak ke Desain |
|---|---|---|---|---|
| 1 | Keranjang multi-paket | 1 paket per *inquiry* saja | 2026-12-29 | MVP lebih ringkas; `bookings` merujuk `package_id` langsung tanpa tabel `booking_items`. |
| 2 | Skema harga | Harga *flat* dikendalikan admin sesuai T&C travel | 2026-12-29 | Tidak perlu tabel matriks musim/usia; memperkuat kewajiban `unit_price_snapshot`. |
| 3 | Uang muka (DP) | Hanya lunas 100% (`confirmed`) | 2026-12-29 | Tanpa status DP/cicilan di `BR-03` maupun `02-flows.md`. |
| 4 | Terjemahan `en` kosong | *Fallback* ke teks Bahasa Indonesia (`id`) | 2026-12-29 | `BR-06` mengembalikan *fallback* `id` dengan `resolved_locale`, bukan menyembunyikan paket. |
| 5 | Alur bayar di web | Tamu bayar di web lewat **QRIS** atau **Bank Transfer** setelah persetujuan WA | 2026-12-29 | Menambah `BR-10` & `BR-11` (`/pay/{payment_token}` berbasis persetujuan + tabel terpisah `payments`). |

### Pertanyaan Tersisa (Konfirmasi Sebelum Finalisasi `03-schema.dbml` & `04-openapi.yaml`)

1. **Mode verifikasi pembayaran:** Apakah pembayaran web memakai **Opsi A — *Payment Gateway* Otomatis** (QRIS dinamis / Virtual Account dengan konfirmasi *webhook*), atau **Opsi B — Semi-Manual** (QRIS statis / rekening bank + unggah bukti bayar yang diverifikasi admin)?
2. **Batas perubahan harga oleh admin:** Apakah penyesuaian harga hanya berlaku pada **harga katalog paket** (untuk pesanan berikutnya), atau admin juga boleh **mengubah nominal tagihan akhir pada satu pesanan `pending_wa` tertentu** setelah negosiasi WA (sebelum klik Setujui)?
