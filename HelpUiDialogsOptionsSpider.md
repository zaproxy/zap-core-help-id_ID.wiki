# Pilihan layar Spider #

Layar ini mengizinkan anda untuk mengubah pilihan [sipder][].

Perlu dicatat bahwa mengubah sebagian besar opsi ini akan mempengaruhi Spider yang sedang berjalan.

### Kedalaman maksimum untuk dicrawl ###

Parameter menentukan kedalaman maksimum dalam proses crawling dimana laman harus ditemukan agar bisa diproses. Sumber daya yang ditemukan melebihi level ini tidak diambil dan di urai oleh spider.

Kedalaman dihitung mulai dari sumber, demikian jika pemindaian spider dimulai dengan hanya satu URL (misalnya. URL Spider), kedalaman nya dihitung mulai dari yang satu ini. Namun, jika pemindaian dimulai dengan beberapa sumber (misalnya. Spider site), sumber daya nya diproses jika kedalaman nya relatif terhadap *setiap* sumber kurang dari yang ditentukan.

### Jumlah lembar yang digunakan ###

Spider adalah multi-threaded dan ini adalah angka yang menentukan maksimum jumlah urutan pekerja yang digunakan dalam proses crawling. Mengubah parameter ini tidak berpengaruh pada setiap crawling yang sedang berlangsung.

### Durasi maksimum ###

Panjang maksimum waktu yang harus dijalankan oleh spider, diukur dalam hitungan menit. Nol (default) berarti Spider akan berjalan sampai menemukan semua tautan yang bisa digunakan.

### Anak - anak yang maksimum dijelajahi ###

Parameter ini membatasi jumlah anak yang akan dijelajahi disetiap simpul keturunan.
Hal ini berguna untuk aplikasi berbasis data yang memiliki sejumlah besar 'laman' yang dalam fakta sebenarnya adalah kode yang sama tapi berisi data yang berbeda, misalnya dari database.
Secara default ini disetel ke nol yang berarti tidak ada batasan yang digunakan pada jumlah nodus anak yang dijelajahi.

### Ukuran penguraian maksimum ###

Menetapkan ukuran maksimum, dalam satuan bytes, sehingga respon mungkin harus di uraikan. Hal ini memperbolehkan spider untuk melewati tanggapan/file besar.

### Selalu dalam Lingkup Domain ###

Memungkinkan untuk mengelola domain, rangkaian literal atau kalimat biasa, yang berada dalam lingkup Spider. Aturan normal Spider adalah hanya mengikuti tautan dari sumber daya yang ditemukan didomain yang sama seperti halaman dimana ia memulai pemindaian. Namun, pilihan ini mengizinkan anda untuk menentukan domain tambahan yang dianggap "dalam lingkup" selama proses penjelajahan. Halaman pada domain ini diproses selama pemindaian.

### Penanganan parameter Query ###

Pada saat menjelajahi, Spider memiliki mekanisme internal yang dapat menandai halaman yang telah ia dikunjungi, sehingga mereka tidak lagi diproses. Saat pemeriksaan dilakukan, cara menangani parameter URL diatur dengan opsi ini. Ada tiga opsi yang tersedia:

 *  **abaikan semua parameter** \- jika www.example.org/?bar=456 dikunjungi, maka www.example.org/?foo=123 tidak bisa dikunjungi
 *  **hanya meninjau nama parameter** (abaikan nilai parameter) - jika mengunjungi www.example.org/?foo=123, maka www.example.org/foo=456 tidak boleh dikunjungi, tetapi www.example.org/?bar=789 atau www.example.org/?foo=456&bar=789 boleh dikunjungi
 *  **pertimbangkan dengan baik nama parameter dan nilai** \- jika mengunjungi www.example.org/? 123, setiap uri lain yang berbeda (termasuk, misalnya, www.example.org/?foo=456 atau www.example.org/?bar=abc) akan dapat dikunjungi

### Kirim header "Referer" ###

Jika permintaan spider harus di kirim dengan header "Referer".

### Terima Cookie ###

Jika pemindai spider harus menerima cookie saat spidering. Jika diaktifkan Spider akan menangani berbagai cookie yang diterima dari server dan akan mengirim kembali yang demikian. Jika opsi dinonaktifkan, Spider tidak akan mengirim cookie kedalam permintaan nya. Sebagai contoh, ini bisa mengontrol apakah spider menggunakan sesi yang sama disepanjang pemindaian spidering atau tidak.
Pada saat menerima cookie, cookie tidak dibagi diantara pemindai spider, setiap pemindai memiliki cookie jar sendiri.
Pilihan ini memiliki prioritas yang rendah, Spider akan mematuhi opsi (global) lainnya yang berkaitan dengan status HTTP. Opsi ini akan diabaikan jika, misalkan pilihannya [Aktifkan Sesi Pelacakan (Cookie)][Aktifkan Sesi Pelacakan _Cookie] diaktifkan, ketika spidering sebagai [Pengguna][] atau saat [Sesi HTTP][] aktif.

### Bentuk-bentuk proses ###

Selama proses penjelajahan, tindakan spider saat menemukan bentuk-bentuk HTML ditentukan oleh opsi ini. Jika di nonaktifkan, bentuk HTML tidak akan diproses semuanya. Jika diaktifkan, bentuk dari HTML dengan metode yang diartikan sebagai HTTP GET akan diserahkan dengan beberapa nilai yang dihasilkan. Tindakan ketika menghadapi bentuk dengan metode yang diartikan sebagai HTTP POST dikonfigurasi oleh opsi berikutnya.

### Bentuk-bentuk POST ###

Seperti yang telah dijelaskan dalam paragraf sebelumnya (Bentuk-bentuk prose), opsi ini mengkonfigurasikan tindakan spider saat *Process Form* diaktifkan dan saat menghadapi bentuk HTML yang dipotong.

### Uraian Komentar HTML ###

Opsi ini mengartikan bahwa apakah spider juga harus spider comments yang melakukan pencarian ke sumber. Hanya sumber yang ditemukan berkomentar dengan tag HTML yang sesuai yang akan diproses.

### Uraian file 'robots.txt' ###

Opsi ini mengartikan bahwa apakah spider juga harus menemukan file robots.txt yang ada di website, yang mencari tautan kesumber daya. Opsi ini tidak menentukan apakah spider harus mengikuti aturan-aturan diberlakukan oleh file robots.txt.

### Menangani parameter OData-spesific ###

Opsi ini menentukan apakah spider harus mencoba untuk mendeteksi parameter OData-specific (yaitu resources identifiers) untuk memproses nya dengan benar sesuai dengan jalur yang ditetapkan oleh aturan "Query parameters handling".

## Lihat juga ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Tinjauan UI</a></td> 
   <td>untuk tinjauan antar muka pengguna</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsSpider" rel="nofollow">Spider</a></td> 
   <td>untuk tinjauan spider</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiTabsSpider" rel="nofollow">Label Spider</a></td> 
   <td>untuk ikhtisar tab Spider</td> 
  </tr> 
 </tbody>
</table>


[sipder]: HelpStartConceptsSpider
[Aktifkan Sesi Pelacakan _Cookie]: HelpUiTlmenuEdit
[Pengguna]: HelpStartConceptsUsers
[Sesi HTTP]: HelpStartConceptsHttpsessions