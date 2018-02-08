# Rilis 2.4.1 #

Rilis ini mencakup perbaikan keamanan yang penting - pengguna didesak untuk mengupgrade secepat mungkin.

Salah satu perubahannya adalah kunci API dibuat secara default, artinya setiap aplikasi yang menggunakan API ZAP akan gagal kecuali jika diperbarui menggunakan kunci tersebut.
Kunci API dapat ditemukan di [Tampilan pengaturan API][]
Anda juga dapat mengaturnya melalui perintah menggunakan opsi seperti:

``````````
-config api.key=change-me-9203935709
``````````


Detail lebih lanjut lihat https://github.com/zaproxy/zaproxy/wiki/FAQapikey


Berikut perubahan yang dibuat dalam rilis ini:

## Peningkatan: ##

 *  Masalah 321 : Mendukung banyak database
 *  Masalah 1459 : Penambahan HTTP sender listener script
 *  Masalah 1500 : Pembaruan Bouncy Castle libs
 *  Masalah 1566 : Peningkatan laporan kemajuan pemindaian aktif
 *  Masalah 1573 : Penambahan opsi untuk menambahkan ID plugin di header untuk semua permintaan ascan
 *  Masalah 1607 : Tidak dapat menyimpan sesi tes melalui API
 *  Masalah 1621 : AScan API - Mengizinkan memindaian sebagai pengguna
 *  Masalah 1625 : Mendukung beberapa params struktural dan yang ada di node tingkat atas
 *  Issue 1653 : Mendukung menu konteks untuk pepohonan
 *  Edisi 1655 : Copy Session Token dari tab Http Sessions ke clipboard
 *  Edisi 1662 : Tambahkan parameter token anti-CSRF default Rails
 *  Isu 1664 : Tab klien gulir otomatis
 *  Edisi 1684 : Tidak dapat mengatur teknologi melalui API
 *  Edisi 1688 : Memperbarui gambar owasp/zap2docker dengan API Klien Python
 *  Edisi 1690 : Bump kunci pasangan ukuran untuk 2048 untuk semua certs dalam (proxy's) rantai kepercayaan
 *  Edisi 1695 : Mengubah algoritma tanda tangan SSL cert menjadi "SHA-256 dengan Enkripsi RSA"
 *  Isu 1699 : Mengizinkan Implementor Api untuk menambahkan header kustom
 *  Edisi 1715 : Tidak dapat melewati argumen saat meluncurkan ZAP dari baris perintah di Mac OS X
 *  Isu 1728 : Memperbarui JRE ke 1.7u79 (CPU) untuk MacOS

## Perbaikan bug: ##

 *  Isu 444 : Terjamin NPE pada AliasCertificate.getName() jika getCN()==batal
 *  Masalah 1442 : tombol panah Atas/Bawah dalam hasil berhenti bekerja jika "mencerminkan"
 *  Masalah 1473 : Spider tidak menangani URL yang diambil dari tag meta dengan benar
 *  Edisi 1497 : Laba-laba mengeluarkan dan melaporkan tautan dari komentar - kejadian saat diinstruksikan untuk tidak melakukannya
 *  Masalah 1598 : skrip startup tidak mendukung FreeBSD
 *  Edisi 1615 : Cari opsi "Semua" yang tidak berfungsi
 *  Masalah 1617 : ZAP 2.4.0 melempar Tanpa kepalaPengecualian ketika berjalan di setan cara atas tanpa mesin
 *  Isu 1618 : Teknologi Target Tidak Dihormati
 *  Edisi 1619 : Pencarian regex mungkin tidak divalidasi
 *  Masalah 1624 : Kesalahan ketika pemuatan ZAP 2.4.0
 *  Edisi 1626 : Parameter struktural tidak disimpan saat konteks diekspor dan tidak tersedia melalui API
 *  Masalah 1636 : Pengguna (untuk pengguna auth) & Pengguna Paksa tidak dimuat dari sesi
 *  Edisi 1647 : Referensi salah dalam Zest Result
 *  Edisi 1674 : Laba-laba Ajax tidak mempertimbangkan untuk mendapatkan parameter
 *  Masalah 1677 : Fuzzers tidak dapat diperluas pada OS X
 *  Masalah 1694 : "Kesalahan: berkas yang hilang. Rancangan akan keluar." bahkan jika berkas yang ada
 *  Masalah 1698 : Melarikan diri API pengecualian
 *  Masalah 1700 : Dipaksa Mencari Hilang dari Daftar Penurunan-Turun di 2.4.0
 *  Masalah 1706 : Tambahkan API opsi keamanan
 *  Masalah 1708 : Konteks ini teknologi pohon bisa keluar dari sinkronisasi
 *  Edisi 1709 : Aplikasi tidak (segera) ditampilkan setelah mulai
 *  Edisi 1714 : PNH seharusnya tidak mencerminkan kunci API kecuali jika pengguna menyediakannya
 *  Masalah 1716 : Membatasi penggunaan CORS depan di pnh
 *  Masalah 1720 : Tambahkan lebih banyak opsi keamanan untuk JSONP API
 *  Masalah 1724 : Memastikan API komponen nama-nama yang lolos dalam output HTML
 *  Masalah 1735 : Konteks ini teknologi tidak digunakan secara aktif memindai kecuali diganti

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpIntro" rel="nofollow">Lihat juga</a></td>
   <td>pengantar ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpReleasesReleases" rel="nofollow">Rilis</a></td>
   <td>set lengkap rilis</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpCredits" rel="nofollow">Kredit</a></td>
   <td>orang-orang dan kelompok-kelompok yang telah membuat rilis ini mungkin</td>
  </tr> 
 </tbody>
</table>


[Tampilan pengaturan API]: HelpUiDialogsOptionsApi