# 🎁 Bingkisan Kita

Website katalog **parcel & hampers** dengan keranjang belanja, pemesanan lewat WhatsApp, dan halaman admin untuk mengelola produk dan pesanan. Dibuat *mobile-first* karena sebagian besar pembeli membuka lewat HP.

🔗 **Website:** https://bingkisan-kita.github.io/Bingkisan.Kita/

---

## Daftar isi

1. [Fitur](#fitur)
2. [Cara kerja](#cara-kerja)
3. [Teknologi](#teknologi)
4. [Struktur repo](#struktur-repo)
5. [Panduan pemasangan](#panduan-pemasangan)
6. [Cara memperbarui](#cara-memperbarui)
7. [Keamanan](#keamanan)
8. [Rencana pengembangan](#rencana-pengembangan)

---

## Fitur

### Untuk pembeli
- **Katalog produk** dengan pencarian, filter kategori, dan urutan harga (termurah/termahal)
- **Galeri foto** per produk (hingga 6 foto, bisa digeser)
- **Pilihan varian** ukuran/harga (misalnya Kecil, Sedang, Besar)
- **Label status**: Tersedia, Pre-order (dengan lama hari), dan Habis
- **Keranjang belanja** yang tersimpan walau halaman ditutup
- **Pesan langsung** satu produk tanpa lewat keranjang
- **Pemesanan via WhatsApp** dengan pesan yang sudah terisi rapi + **nomor pesanan** (contoh `BK-281126-007`)
- **Ambil di tempat**: pembeli memilih tanggal & jam ambil; kalender otomatis menyesuaikan lama pre-order, hari tutup toko, dan kuota harian
- **Banner promo** dan **FAQ** yang diatur dari admin

### Untuk admin
- **Login** dengan username + password (bisa lebih dari satu akun)
- **Pesanan**: status (Baru → Dikonfirmasi → Siap diambil → Selesai / Batal), status pembayaran (Belum bayar / DP / Lunas), catatan internal, rekap per tanggal ambil, ekspor ke Excel (CSV), hapus pesanan
- **Produk**: tambah/ubah/hapus, upload foto (otomatis dikompres), atur urutan foto, varian, status stok, label, sembunyikan produk
- **Kategori** dan **FAQ**
- **Pengaturan**: jadwal pengambilan (hari & tanggal tutup, batas pesanan per hari), info toko (nomor WA, alamat, jam buka, Google Maps), banner promo, resolusi & kualitas foto

---

## Cara kerja

```mermaid
flowchart LR
    P[Pembeli<br/>index.html] -- lihat katalog --> API
    P -- kirim pesanan --> API
    P -- pesan terisi otomatis --> WA[WhatsApp toko]
    A[Admin<br/>admin.html] -- login & kelola --> API
    API[Cloudflare Worker<br/>bingkisan-api] --> DB[(D1 Database<br/>produk, pesanan, pengaturan)]
    API --> KV[(Workers KV<br/>foto produk)]
```

1. Pembeli membuka website (GitHub Pages). Website mengambil katalog dari **API** di Cloudflare.
2. Saat memesan, pesanan **dicatat dulu** di database (mendapat nomor pesanan), lalu WhatsApp terbuka dengan pesan yang sudah terisi.
3. Admin membuka `admin.html`, login, lalu mengelola produk dan memproses pesanan.
4. Semua harga **dihitung ulang di server**, sehingga harga tidak bisa dimanipulasi dari browser.

---

## Teknologi

| Bagian | Teknologi |
|---|---|
| Website & admin | HTML, CSS, JavaScript murni (tanpa framework), satu file per halaman |
| Hosting website | GitHub Pages (gratis) |
| API | Cloudflare Workers |
| Database | Cloudflare D1 (SQLite) |
| Penyimpanan foto | Cloudflare Workers KV |
| Font | Fraunces & Plus Jakarta Sans (Google Fonts) |

Semua layanan memakai **paket gratis**.

---

## Struktur repo

```
Bingkisan.Kita/
├── index.html      # Website pembeli
├── admin.html      # Halaman admin
├── img/
│   └── logo.png    # Logo (juga dipakai sebagai favicon)
└── README.md
```

> Kode API (`worker.js`) dan struktur database (`schema.sql`) **tidak disimpan di repo publik ini**. Keduanya disimpan sebagai cadangan pribadi.

---

## Panduan pemasangan

Panduan ini untuk memasang ulang dari nol (misalnya untuk toko lain dengan sistem yang sama).

### 1. Siapkan akun
- Akun **GitHub** dan akun **Cloudflare** (gratis).
- Aktifkan **verifikasi 2 langkah (2FA)** di keduanya.

### 2. Buat API di Cloudflare
1. **Workers & Pages → Create → Start with Hello World**, beri nama `bingkisan-api`, lalu Deploy.
2. **Storage & Databases → D1 → Create**, beri nama `bingkisan-db` (lokasi: Asia-Pacific).
3. Buka database → **Console**, jalankan isi `schema.sql` (dari cadangan pribadi) untuk membuat tabel.
4. **Storage & Databases → Workers KV → Create**, beri nama `bingkisan-foto`.
5. Buka Worker `bingkisan-api` → **Settings → Bindings**:
   | Type | Variable name | Value |
   |---|---|---|
   | D1 database | `DB` | `bingkisan-db` |
   | KV namespace | `FOTO` | `bingkisan-foto` |
6. **Settings → Variables and Secrets**:
   | Type | Name | Isi |
   |---|---|---|
   | Secret | `ADMIN_ACCOUNTS` | `[{"user":"nama1","pass":"password1","situs":"*"},{"user":"nama2","pass":"password2","situs":"*"}]` |
   | Text | `ALLOWED_ORIGINS` | alamat website, contoh `https://bingkisan-kita.github.io` |

   Password minimal **10 karakter**, campur huruf dan angka, tanpa tanda kutip.
7. **Edit code** → tempel `worker.js` (dari cadangan pribadi) → **Deploy**.
8. Cek: buka `https://<nama-worker>.<subdomain>.workers.dev/api/catalog`. Harus muncul data dalam format JSON.

### 3. Pasang website di GitHub Pages
1. Buat repo baru, unggah `index.html`, `admin.html`, dan folder `img/`.
2. Di `index.html` dan `admin.html`, pastikan baris berikut mengarah ke API Anda:
   ```js
   const API = 'https://bingkisan-api.bingkisankita.workers.dev';
   ```
3. **Settings → Pages → Deploy from a branch → main / (root) → Save**.
4. Tunggu 1–2 menit. Website tampil di `https://<akun>.github.io/<repo>/`.

### 4. Isi data toko
Buka `admin.html`, login, lalu isi:
- **Pengaturan**: nomor WhatsApp, alamat, jam buka, link Google Maps, jadwal pengambilan
- **Kategori**, **Produk** (dengan foto & varian), dan **FAQ**

---

## Cara memperbarui

| Yang diubah | Caranya |
|---|---|
| Tampilan website / admin | Edit `index.html` atau `admin.html`, lalu `git add .` → `git commit -m "..."` → `git push` |
| Produk, harga, foto, pesanan, FAQ, pengaturan toko | Lewat halaman admin (tidak perlu mengubah kode) |
| Kode API | Cloudflare → `bingkisan-api` → Edit code → tempel kode baru → Deploy |
| Ganti / tambah akun admin | Cloudflare → `bingkisan-api` → Settings → Variables and Secrets → ubah `ADMIN_ACCOUNTS` → Deploy |

Mengubah kode website atau API **tidak menghapus** data produk dan pesanan, karena data tersimpan di database Cloudflare.

---

## Keamanan

- Password admin hanya tersimpan di **Secrets Cloudflare**, tidak pernah ada di kode atau di repo.
- Login dibatasi jumlah percobaan dan **keluar otomatis** setelah tidak aktif.
- Mengganti password di Cloudflare langsung memutus login akun itu di semua perangkat.
- Semua aksi admin wajib login; API hanya menerima permintaan dari alamat website yang terdaftar.
- Harga dihitung ulang di server; teks dari pengguna dibersihkan sebelum disimpan dan ditampilkan.
- Upload foto dibatasi jenis dan ukurannya; foto lama dihapus otomatis saat diganti.
- Jumlah pesanan dari satu pengirim dibatasi untuk mencegah spam.
- Data pesanan pembeli **terhapus otomatis setelah 90 hari**.

---

## Rencana pengembangan

- [ ] Domain sendiri (misalnya `bingkisankita.com`) + rate limiting di Cloudflare
- [ ] Pembayaran online
- [ ] Banner promo bergambar
- [ ] Testimoni pembeli & Google Business Profile

---

Dibuat oleh **Toha Rizal Ahmad**.
