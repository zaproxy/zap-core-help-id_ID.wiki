# Rilis 1.3.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## Perbaikan bug: ##

### Isu 97: Direktori yang Bekerja untuk Aplikasi ###

### Isu 98: Tidak memungkinkan untuk membatalkan periksa untuk pembaruan ###

### Masalah 100: Tab peringatan memiliki 2 'Kirim ulang...' klik kanan popup ###

### Isu 104: Dialog peringatan ditampilkan, ketika tidak ada sertifikat root CA yang ada ###

### Saat pertama kali memulai anda bisa memilih bahasa secara khusus ###

### Telah tersedia cara untuk menerapkan paket bahasa di mac os ###

### Javascript merupakan sesi perbandingan laporan kerusakan di firefox 3 ###

### Masalah 123: Tidak dapat memilih situs https dari penindaian jendela aktif jika ada yang setara dengan http ###

### Masalah 127: Fitur token CSRF tidak bekerja di fuzz - menambahkan bantuan penjelasan untuk memperbaiki parsial ###

### Masalah 140: Tampilan pilihan tidak perlu menyertakan opsi lanjutan atau jendela manajer ###

### SSL Bug yang mencegah koneksi SSL dari sedang didirikan di peramban ###

## Masalah yang diketahui: ##

### Mac OS X: dinamis SSL dan Google Chrome ###

Saat ini dinamis SSL tidak bekerja ketika menggunakan Google Chrome. Hal ini karena belum terselesaikan masalah dengan Google Chrome dan Mac OS X Keychain. Ketika mengimpor OWASP ZAP akar CA ke keychain dan meminta SSL website, pesan galat "Sertifikat tidak valid" ditampilkan.

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Pengenalan</a></td>
   <td>pengenalan ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Rilis</a></td>
   <td>set lengkap rilis</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Kredit</a></td>
   <td>orang-orang dan kelompok-kelompok yang telah membuat rilis ini mungkin</td>
  </tr> 
 </tbody>
</table>