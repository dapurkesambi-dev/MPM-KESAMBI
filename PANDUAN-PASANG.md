# Panduan Pasang — Aplikasi Data PM Mingguan (login akun Google)

File di folder ini **tidak berisi data siswa sama sekali**, jadi aman diunggah ke GitHub.
Data rinci (nama, NIK, tanggal lahir) hanya disimpan di Google Sheet milik Bapak
dan hanya dikirim ke akun Google yang terdaftar sebagai admin.

Isi folder:
- `index.html` — aplikasinya
- `fonts/` — huruf Carlito
- `Code.gs` — backend untuk Google Apps Script
- `.gitignore` — mencegah file data (json, xlsx, csv, zip) ikut terunggah

> File `data-rinci-awal.json` **BUKAN** bagian dari folder ini. File itu berisi data siswa.
> Simpan hanya di komputer Bapak, pakai sekali untuk impor (langkah 4), lalu hapus.

---

## 1. Siapkan Google Sheet database
1. Buat Google Sheet baru, misalnya **"DB Data PM – RAHASIA"**. Jangan dibagikan ke siapa pun.
2. Buka **Ekstensi › Apps Script**, hapus isi bawaan, lalu tempel seluruh isi `Code.gs`.
3. Di bagian PENGATURAN, isi `ADMIN_EMAILS` dengan Gmail admin (Bapak dan admin yang ditunjuk).
   `CLIENT_ID` diisi nanti di langkah 3.

## 2. Pasang sebagai Web App
1. Klik **Terapkan › Deployment baru › Jenis: Aplikasi web**.
2. Jalankan sebagai: **Saya**. Yang memiliki akses: **Siapa saja**.
   (Aman: tanpa login Google admin, server hanya memberi angka rekap, tidak memberi data rinci.)
3. Izinkan akses saat diminta, lalu salin **URL Web App** (berakhiran `/exec`).

## 3. Buat OAuth Client ID (untuk tombol "Masuk dengan Google")
1. Buka https://console.cloud.google.com → buat project baru (misal "Aplikasi PM SPPG").
2. **APIs & Services › OAuth consent screen** → External → isi nama aplikasi dan email → simpan.
3. **APIs & Services › Credentials › Create credentials › OAuth client ID**
   - Application type: **Web application**
   - Authorized JavaScript origins: alamat situs Bapak, misalnya
     `https://nama-aplikasi.netlify.app` atau `https://username.github.io`
4. Salin **Client ID** (berakhiran `.apps.googleusercontent.com`).
5. Tempel Client ID itu ke `CLIENT_ID` di Apps Script, lalu **Terapkan › Kelola deployment › Edit › Versi baru** supaya perubahannya aktif.

## 4. Impor data rinci yang sudah ada (sekali saja)
1. Unggah `data-rinci-awal.json` ke Google Drive Bapak.
2. Di editor Apps Script, pilih fungsi **importDataAwal** lalu klik **Jalankan**.
3. Setelah sukses, file json otomatis dipindah ke Sampah. **Kosongkan Sampah Drive**,
   dan hapus juga salinan json di komputer Bapak.

## 5. Isi pengaturan di index.html
Buka `index.html`, cari baris berikut di dekat bagian atas, lalu isi:
```
window.PM_API_URL="https://script.google.com/macros/s/..../exec";
window.PM_GOOGLE_CLIENT_ID="xxxx.apps.googleusercontent.com";
```
URL dan Client ID ini **boleh** tampil di GitHub, karena keduanya bukan kunci rahasia.
Yang menjaga keamanan adalah daftar email admin di server.

## 6. Unggah ke GitHub / Netlify
- Unggah isi folder ini saja. Sebelum commit, cek: **tidak ada file .json, .xlsx, .csv atau .zip.**
- Kalau dulu pernah meng-commit file yang berisi data siswa, repo itu harus dihapus lalu dibuat ulang,
  karena riwayat git tetap menyimpannya.

## Cara kerja keamanannya
| Siapa | Yang bisa dilihat |
|---|---|
| Pengunjung biasa (punya link) | Data PM mingguan: angka per sekolah, tanpa nama/NIK |
| Akun Google di luar daftar admin | Ditolak; percobaannya tercatat di sheet LOG |
| Admin (Gmail terdaftar) | Data rinci, edit, unggah surat |

- Sesi admin berakhir sendiri setelah beberapa jam, atau saat klik **Keluar admin**.
- Setiap masuk, buka data rinci, simpan, unggah atau hapus surat tercatat di sheet **LOG**.
- Lebih dari 10 percobaan masuk gagal → login dikunci 15 menit.
- Surat libur disimpan di folder Drive **"PM - Surat Libur (RAHASIA)"**. Jangan dibagikan.
- Ganti admin: hapus Gmail lama dari `ADMIN_EMAILS`, lalu terapkan versi baru.
- Aktifkan **Verifikasi 2 Langkah** di semua akun Gmail admin.
