# TOMP Community (aplikasi web format smartphone)

Aplikasi komunitas berbentuk web app (PWA): Beranda (Newsfeed, Jadwal, Kelas, Prayer Request), tab Jadwal, WA (chat ke admin), dan tab Admin (dashboard grafik kehadiran mingguan 1 tahun, Absensi, Data Jemaat, Pelayan TOMP, Keuangan; perlu kata sandi). Tidak butuh server atau build, cukup berkas statis.

## Isi paket
- `index.html` : seluruh aplikasi (HTML + CSS + JavaScript)
- `manifest.webmanifest`, `sw.js`, `icons/` : agar bisa dipasang di layar utama HP dan jalan offline
- `.nojekyll` : agar GitHub Pages menyajikan berkas apa adanya

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub, misalnya `tomp-community`.
2. Ekstrak zip ini, lalu unggah SEMUA isinya (termasuk folder `icons` dan berkas `.nojekyll`) ke repository: **Add file > Upload files**, lalu **Commit changes**. Berkas `index.html` harus berada di akar repository.
3. Buka **Settings > Pages**. Pada **Build and deployment**, pilih **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, lalu **Save**.
4. Tunggu 1-2 menit. Alamat aplikasi: `https://<username>.github.io/tomp-community/`.
5. Di HP, buka alamat itu di Chrome (Android) atau Safari (iPhone), lalu pilih **Tambahkan ke layar utama** agar tampil seperti aplikasi.

## Pengaturan (ikon roda gigi di kanan atas)
- **Login Admin**: masuk dengan kata sandi admin (bawaan `123456`).
- **Nomor WA Admin**: isi nomor admin (mis. 0812xxxxxxxx); nomor ini dipakai tombol di menu WA beranda.
- **Ganti Kata Sandi Admin**: ubah kata sandi (min. 6 karakter). Kata sandi baru tersimpan di perangkat tersebut; kata sandi bawaan di `index.html` (`const ADMIN_PASS='123456';`) tetap berlaku di perangkat lain.
- **Log Out**: keluar dari mode admin.

## Mengisi sejarah (About TOMP Community)
Judul di header beranda adalah tombol "About TOMP Community". Isinya dibuat permanen di kode: buka `index.html`, cari `const ABOUT_TOMP=Object.freeze([`, lalu isi teks di dalam kurung siku, satu teks = satu paragraf, misalnya `'Paragraf pertama.','Paragraf kedua.'`. Tidak ada tombol ubah di aplikasi. Setelah mengganti `index.html`, naikkan nomor `CACHE` di `sw.js`.

## Catatan penting
- **Keamanan:** kata sandi tersimpan di kode yang bisa dibaca siapa pun yang membuka sumber halaman, dan GitHub Pages bersifat publik. Perlakukan ini sebagai pembatas tampilan biasa, bukan pengamanan sejati. Jangan menyimpan data pribadi atau keuangan sungguhan di versi ini.
- **Data:** semua data (berita, jemaat, absensi, pelayan, keuangan, gambar sampul, dll.) tersimpan di browser masing-masing perangkat, tidak dibagikan antar HP. Menghapus data browser akan menghapus data aplikasi.
- **Data contoh:** nama pengurus, jemaat, dan angka keuangan masih contoh. Ikon lonceng di header mengosongkan atau mengembalikan data (perlu masuk admin).
- **Pembaruan:** setelah mengganti `index.html`, naikkan nomor `CACHE` di `sw.js` (misalnya `tomp-community-v13`) agar HP yang sudah memasang aplikasi memuat versi terbaru.
