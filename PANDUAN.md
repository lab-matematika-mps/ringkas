# Panduan Pemasangan "Panjangkan" (Pemendek Link di GitHub)

Isi folder ini:

| File / folder | Fungsi |
|---|---|
| `index.html` | Beranda: daftar semua link, ada tombol salin dan QR |
| `404.html` | Pembuka link pendek. Semua alamat seperti `/jejakpetualangan` diproses di sini |
| `admin.html` | Halaman admin untuk menambah, mengubah, dan menghapus link |
| `assets/` | Tampilan dan program (jangan diubah) |
| `data/links.json` | Daftar semua link. Isinya diubah otomatis lewat halaman admin |
| `.nojekyll` | File pendukung GitHub Pages (kalau tidak terlihat karena tersembunyi, tidak apa-apa) |

---

## Langkah 1: Buat repository

1. Masuk ke github.com, klik **+** di kanan atas lalu **New repository**.
2. **Repository name**: misalnya `panjangkan`.
   - Supaya alamatnya lebih pendek, beri nama persis `usernamekamu.github.io`. Linknya akan menjadi `usernamekamu.github.io/jejakpetualangan`, bukan `usernamekamu.github.io/panjangkan/jejakpetualangan`.
3. Pilih **Public**, lalu klik **Create repository**.

## Langkah 2: Upload file

1. Ekstrak file zip yang kamu terima.
2. Di halaman repository, klik **uploading an existing file**.
3. Buka folder hasil ekstrak, **pilih semua isinya** (index.html, 404.html, admin.html, PANDUAN.md, folder `assets`, folder `data`), lalu seret ke halaman GitHub.
   - Yang diupload adalah **isi** foldernya, bukan folder `panjangkan`-nya.
4. Klik **Commit changes**.
5. Periksa: harus ada folder `assets` dan `data` di halaman utama repository.

## Langkah 3: Aktifkan GitHub Pages

1. Di repository, buka **Settings**, lalu **Pages** di menu kiri.
2. Bagian **Build and deployment**: Source pilih **Deploy from a branch**, Branch pilih **main** dan **/(root)**, lalu klik **Save**.
3. Tunggu 1–2 menit, lalu muat ulang halaman. Alamat situsmu akan muncul, misalnya `https://usernamekamu.github.io/panjangkan/`.
4. Buka alamat itu. Kalau muncul "Contoh link pendek" dan "Bu Guru – IPAS Kelas 5", berarti situs sudah jalan.

## Langkah 4: Buat token untuk halaman admin

Token berfungsi seperti kunci supaya halaman admin bisa menyimpan perubahan ke repository.

1. Buka **github.com/settings/personal-access-tokens/new**
   (atau: foto profil, **Settings**, **Developer settings**, **Personal access tokens**, **Fine-grained tokens**, **Generate new token**).
2. **Token name**: `admin panjangkan`.
3. **Expiration**: pilih paling lama (misalnya 1 tahun). Setelah kedaluwarsa, buat token baru.
4. **Repository access**: pilih **Only select repositories**, lalu pilih repository `panjangkan`.
5. **Permissions**, bagian **Repository permissions**: cari **Contents** dan ubah menjadi **Read and write**.
6. Klik **Generate token**, lalu **salin** tokennya (diawali `github_pat_…`). Token hanya ditampilkan sekali, jadi simpan di tempat aman.

> ⚠️ Jangan bagikan token ke siapa pun. Siapa pun yang memegang token bisa mengubah isi situsmu.

## Langkah 5: Masuk ke admin

1. Buka `alamat-situsmu/admin.html`, misalnya `https://usernamekamu.github.io/panjangkan/admin.html`.
2. Username dan nama repository biasanya sudah terisi otomatis. Tempel token, lalu klik **Masuk**.
3. Di komputer pribadi, biarkan "Ingat di perangkat ini" tercentang. Di komputer umum atau milik sekolah, hilangkan centangnya.

---

## Cara pakai

### Membuat link pendek
**+ Link pendek**: tempel link asli (misalnya Google Form), isi judul, lalu tentukan **nama pendek** (misalnya `jejakpetualangan`), dan klik **Simpan**.
Link aktif dalam **±1–2 menit** (GitHub perlu waktu untuk memperbarui situs).

### Membuat halaman link (seperti microsite si.id atau Linktree)
**+ Halaman link**: unggah foto, isi nama, keterangan, dan pengumuman, pilih warna tema, lalu tambahkan tombol-tombol, misalnya:
- 📘 Materi Bab 1 (link Google Drive)
- 🎬 Video Pembelajaran (link YouTube)
- 📝 Kumpulkan Tugas di Sini (link Google Form). Centang **Tombol utama** supaya warnanya menonjol.

Bagikan satu link saja ke siswa, misalnya `…/ipas-5a`. Semua materi dan tempat mengumpulkan tugas ada di halaman itu.

### QR code
Tekan tombol **QR** di beranda, di admin, atau di halaman link, lalu **Unduh PNG**. Gambarnya sudah memuat judul dan alamat link, jadi siap ditempel di lembar soal atau LKPD.

### Jumlah klik
Admin menampilkan jumlah kunjungan setiap link. Saat mengedit halaman link, jumlah klik **per tombol** juga terlihat, sehingga kamu bisa tahu berapa siswa yang membuka materi atau tugas.
- Penghitungnya memakai layanan gratis **Abacus** (abacus.jasoncameron.dev). Kalau layanan itu sedang gangguan, link tetap bisa dibuka, hanya kliknya tidak tercatat.
- Mengganti **nama pendek** sebuah link akan membuat hitungannya mulai dari nol.

---

## Nanti, kalau sudah membeli domain (misalnya panjangkan.com)

1. Beli domain di registrar mana saja (Niagahoster/Hostinger, Rumahweb, Domainesia, Cloudflare, dan lain-lain).
2. Di GitHub: **Settings**, **Pages**, **Custom domain**, isi `panjangkan.com`, lalu **Save**.
3. Di pengaturan **DNS** domain (di registrar), tambahkan:

   | Type | Name / Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | usernamekamu.github.io |

4. Tunggu beberapa menit sampai paling lama 24 jam. Setelah itu centang **Enforce HTTPS** di Settings, Pages.
5. Buka admin, **Pengaturan**, isi **Domain sendiri**: `panjangkan.com`, lalu Simpan.
   Sejak itu link pendek dan QR memakai `panjangkan.com/…`. Link lama berformat github.io akan dialihkan otomatis oleh GitHub, dan jumlah klik tidak hilang.

---

## Catatan penting
- File `data/links.json` bisa dilihat publik. **Jangan** simpan link yang rahasia di sini.
- Nama pendek yang tidak boleh dipakai: `admin`, `index`, `404`, `assets`, `data`, `uploads`, `cname`, `readme`, `panduan`.
- Jika admin menampilkan "Token tidak valid", kemungkinan token sudah kedaluwarsa. Buat token baru (Langkah 4).
