# Panduan Website Arisa Olivia Putri

Isi folder ini:

| File | Fungsi | Perlu diedit? |
|---|---|---|
| `index.html` | Tampilan website | Tidak |
| `content.json` | Semua isi: bio, publikasi, mata kuliah, dll. | Ya, lewat halaman admin |
| `images/photo.jpg` | Foto profil | Bisa diganti lewat admin |
| `.pages.yml` | Pengaturan formulir halaman admin (Pages CMS) | Tidak |

---

## Bagian A. Menayangkan website (sekali saja)

1. **Buat akun GitHub** di https://github.com/signup. Ingat *username* Anda, misalnya `arisaolivia`.
2. **Buat repository baru**: klik tombol **+** di kanan atas, lalu **New repository**.
   - Repository name: `USERNAME.github.io` (ganti USERNAME dengan username Anda, misalnya `arisaolivia.github.io`)
   - Pilih **Public**, lalu klik **Create repository**.
3. **Unggah file**: di halaman repository, klik **uploading an existing file** (atau **Add file → Upload files**).
   - Ekstrak file zip terlebih dahulu, lalu seret **semua isi folder** (termasuk folder `images` dan file `.pages.yml`) ke halaman tersebut.
   - File `.pages.yml` diawali titik sehingga bisa tersembunyi. Di Mac tekan **Cmd + Shift + .** di Finder agar terlihat. Di Windows centang **View → Hidden items**.
   - Klik **Commit changes**.
4. **Aktifkan GitHub Pages**: buka **Settings → Pages**. Pada *Source* pilih **Deploy from a branch**, branch **main**, folder **/(root)**, lalu klik **Save**.
5. Tunggu 1–2 menit, lalu buka `https://USERNAME.github.io`. Website sudah tayang dan penghitung pengunjung mulai aktif.

## Bagian B. Halaman admin (setiap kali ingin mengubah isi)

1. Buka https://pagescms.org, lalu klik tombol masuk dan **Sign in with GitHub** memakai akun GitHub Anda.
2. Saat pertama kali, izinkan Pages CMS mengakses repository `USERNAME.github.io`.
3. Pilih repository tersebut, lalu klik menu **Isi Website**.
4. Ubah isinya lewat formulir:
   - **Publikasi**: klik *Add* untuk menambah publikasi baru, lalu isi Tahun, Judul, Penulis, Jurnal, Link, dan Sitasi. Urutan tidak penting karena website mengurutkan otomatis berdasarkan tahun.
   - Judul akan **tebal otomatis** jika nama Anda (sesuai daftar *Variasi nama saya*) adalah penulis pertama.
   - **Foto profil**: unggah foto baru lewat kolom Foto profil.
5. Klik **Save**. Sekitar 1 menit kemudian website publik ter-update.

Pengunjung tidak pernah melihat halaman admin. Hanya akun GitHub Anda yang bisa mengubah isi.

## Bagian C. Opsional

- **Domain sendiri** (misalnya `arisaolivia.com`): beli domain, lalu isi di **Settings → Pages → Custom domain** dan ikuti petunjuk DNS dari GitHub.
- **Google Sites lama**: tambahkan tautan ke website baru, atau arahkan pengunjung ke alamat baru.
- **Statistik pengunjung**: klik lencana *Visitors* di bagian bawah website untuk melihat grafik kunjungan harian.
