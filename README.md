# GameGuardian (UI demo)

Halaman ini adalah demo statis dari antarmuka GameGuardian.

Cara mencoba:

1. Buka file `index.html` di browser (klik dua kali atau buka dengan Live Server).
2. Klik tombol "Masuk" di pojok kanan atas. Halaman `login.html` akan terbuka.
3. Isi email dan kata sandi (form memiliki validasi klien: email harus valid, kata sandi minimal 6 karakter).

4. Untuk membuat laporan: klik tombol "Laporkan Sekarang" di halaman utama. Halaman `report.html` akan terbuka.
	- Isi form laporan dan klik "Kirim Laporan".
	- Laporan disimpan ke `localStorage` (simulasi). Anda dapat melihat daftar laporan yang dikirim di bagian bawah halaman `report.html`.

Catatan:
- Ini demo statis; autentikasi nyata memerlukan backend. Saat login sukses, pengguna akan dialihkan kembali ke `index.html` dengan query string `?status=loggedin`.
- Untuk pengembangan lokal cepat, gunakan ekstensi Live Server atau buka file langsung di browser.

Developer notes:
- "Hapus Semua Laporan (dev)" menghapus data laporan dari `localStorage`.
- Untuk integrasi backend, ubah bagian pengiriman form pada `report.html` untuk mengirim data ke API (fetch/XHR).
