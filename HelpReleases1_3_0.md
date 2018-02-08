# Rilis 1.3.0 #

Berikut perubahan yang dilakukan dalam rilis ini:

## Perubahan yang signifikan: ##

### Fuzzing ###

String dalam tanggapan sekarang dapat fuzzed untuk mencoba menemukan kerentanan.
Token Anti CSRF dapat terdeteksi dan diregenerasikan secara otomatis ketika fuzzing.
Fungsi ini didasarkan pada kode dari OWASP proyek JBroFuzz.

### Dinamis sertifikat SSL ###

Dukungan untuk SSL ditingkatkan dan disederhanakan.
Pengguna sekarang dapat membuat sertifikat sumber mereka sendiri dan mendistribusikan ke klien HTTP.
Lihat [Opsi: Sertifikat SSL dinamis][Opsi_ Sertifikat SSL dinamis] untuk lebih jelasnya.

### Daemon mode dan API ###

Memulai ZAP dengan opsi baris perintah "-daemon" akan menyebabkan untuk berjalan di latar belakang 'tanpa' mode, yang berarti bahwa tidak ada UI yang ditampilkan.
API awal ini telah diterapkan dalam XML, JSON dan HTML.
Jika ZAP berjalan sebagai daemon maka API secara otomatis diaktifkan, jika tidak, API harus diaktifkan melalui Opsi API layar.
API dapat navigasikan dengan membuka http://zap/ di browser Anda ketika proxying melalui ZAP.

### Beanshell integrasi ###

The [BeanShell][] interaktif Java shell yang dapat digunakan untuk mengeksekusi skrip BeanShell.
Script ini adalah bentuk sederhana dari Java yang menggunakan banyak unsur dari Java sintaks, tetapi dalam format scripting yang lebih sederhana.
Semua kode Java adalah juga berlaku kode BeanShell.
Integrasi Beanshell di OWASP ZAP memungkinkan anda untuk menulis skrip menggunakan fungsi ZAP dan kumpulan data.
Ini bisa menjadi fitur yang sangat kuat untuk menganalisis aplikasi web.


### Internasionalisasi ###

Menampilkan semua string yang sekarang sepenuhnya diinternasionalkan.

### Lokalisasi ###

Dari dukungan untuk bahasa-bahasa berikut:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Bahasa Inggris</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Brazil portugiss</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>China</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Prancis</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Jerman</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Yunani</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Indonesia</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Jepang</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Polandia</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Spanyol</td>
  </tr> 
 </tbody>
</table>

## Perubahan kecil: ##

### Hex Tampilan ###

The [Permintaan][], [Respon][] tab sekarang menyediakan 'Hex' Melihat opsi yang akan menampilkan permintaan dan tanggapan pokol dalam format hex.

### Hasil pencarian ###

The [Tab Pencarian ][Tab Pencarian] sekarang menampilkan semua contoh dari string yang ditemukan daripada hanya contoh pertama di setiap permintaan atau tanggapan.

### Mengecualikan URL ###

URL dapat secara eksplisit dikecualikan dari scanner aktif, laba-laba dan dari proxy.

### Salinan dukungan ###

Sebagian besar panel sekarang menyediakan pilihan menu 'klik kanan' 'Salinan' termasuk pemindai Port dan panel kekerasan.

### Undo/mengulang dukungan ###

Semua bidang masukan sekarang mendukung Membuka/Mengulangi tindakan menggunakan sistem operasi default Membuka/Mengulangi akselerator:

 *  Windows/Linux: Ctrl + Z / Ctrl + Y
 *  Mac OS X: Cmd + Z / Cmd + Shift + Z

### Port scanner proxy dukungan dan timeout pilihan ###

Pemindai Port sekarang dapat menggunakan proxy keluar (jika dikonfigurasi) dan batas waktu dalam milidetik sekarang juga dapat diatur.

### Tombol istirahat permintaan dan respon ###

Sekarang ada 2 tombol 'Set Break' untuk memungkinkan istirahat harus ditetapkan pada semua permintaan dan semua tanggapan secara mandiri.

### Memperluas situs dan informasi tab tombol ###

Sekarang ada 2 tombol yang memungkinkan anda untuk beralih antara memiliki Situs dan tab informasi yang diperluas.

### Istirahat tab ikon perubahan warna ketika memukul titik istirahat ###

Sementara tab istirahat ini tidak digunakan ikon adalah salib abu-abu:   ![101grey.png][] .
Ketika [break point][] terkena tab ikon akan berubah ke Palang Merah;   ![101.png][] .


### Batas waktu disetel ###

The [Opsi: koneksi][Opsi_ koneksi] layar memungkinkan anda untuk mengatur batas waktu dalam hitungan detik untuk memudahkan untuk menguji aplikasi yang lambat.

### Update Perpustakaan ###

Sebagian besar perpustakaan yang digunakan oleh ZAP telah diperbarui ke versi yang terbaru.

### Ikon baru :) ###

Terima kasih kepada Simon Egli dan semua orang lain untuk mengirimkan saran keren ikon.

## Masalah yang diketahui: ##

### Mac OS X: dinamis SSL dan Google Chrome ###

Saat ini dinamis SSL tidak bekerja ketika menggunakan Google Chrome. Hal ini karena belum terselesaikan masalah dengan Google Chrome dan Mac OS X Keychain. Ketika mengimpor OWASP ZAP Root CA ke dalam keychain dan meminta SSL situs web, pesan galat "sertifikat tidak Valid" yang ditampilkan.

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Pengenalan</a></td>
   <td>pengantar ZAP</td>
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


[Opsi_ Sertifikat SSL dinamis]: HelpUiDialogsOptionsDynsslcert
[BeanShell]: http://www.beanshell.org/
[Permintaan]: HelpUiTabsRequest
[Respon]: HelpUiTabsResponse
[Tab Pencarian]: HelpUiTabsSearch
[101grey.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101grey.png
[break point]: HelpStartConceptsBreakpoints
[101.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101.png
[Opsi_ koneksi]: HelpUiDialogsOptionsConnection