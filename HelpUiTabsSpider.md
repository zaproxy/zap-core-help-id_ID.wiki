# Label Laba-laba #

Spider tab menunjukkan set yang unik URL ditemukan oleh [Spider][] selama pemindaian.

'Baru Scan' meluncurkan tombol [laba-Laba dialog][] yang memungkinkan anda untuk menentukan dengan tepat apa yang harus dipindai.
laba-Laba dapat dijalankan pada beberapa Situs secara paralel dan hasil untuk setiap scan yang ditampilkan dengan memilih scan melalui 'Kemajuan' pull-down.

Toolbar menampilkan informasi tentang pemindaian dan memungkinkan untuk melakukan pengontrolan. Ini menyediakan satu set tombol yang memungkinkan untuk:

 *  ![tombol jeda][] Istirahat (and ![tombol lanjutkan][] resume) pindai Laba-laba yang dipilih;
 *  ![tombol berhenti][] Berhenti pindai Laba-laba yang dipilih;
 *  ![bersih scan tombol][] Bersih selesai scan;
 *  ![tampilkan tombol pesan][] Tampilkan/Sembunyikan Pesan - menampilkan/menyembunyikan tab (disebut pesan) yang menampilkan semua HTTP pesan yang dikirim oleh pemindaian laba-laba yang dipilih;
 *  ![laba-laba tombol pilihan][] Buka [laba-Laba Pilihan layar][].

Progress bar menunjukkan seberapa jauh pemindaian laba-laba yang dipilih telah berkembang. Hal ini juga menunjukkan jumlah pemindaian laba-laba yang aktif dan jumlah URL yang ditemukan untuk pemindaian yang dipilih.

Untuk setiap URI yang ditemukan anda bisa melihat:

 *  Diproses - Apakah URI diproses oleh laba-Laba atau dilewati dari mengambil karena aturan (misalnya itu keluar dari ruang lingkup)
 *  Metode - metode HTTP, misalnya GET atau POST, di mana sumber daya harus dapat diakses
 *  URI - sumber daya yang ditemukan
 *  Bendera - setiap informasi tentang URI (misalnya jika itu adalah sebuah benih atau mengapa itu tidak diproses)

Untuk setiap laba-laba pesan, yang ditunjukkan di bawah tab Pesan, anda dapat melihat rincian dari permintaan yang dikirim dan respon yang diterima, selain itu hal ini ditunjukkan dalam kolom `Diproses`apakah pesan itu diproses atau tidak (maksudnya, respon sudah berhasil diterima dan diurai).

## Melihat juga ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">UI Melebihi</a></td> 
   <td>untuk gambaran dari antarmuka pengguna</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsSpider" rel="nofollow">Laba-laba</a></td> 
   <td>untuk ikhtisar laba-Laba</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsSpider" rel="nofollow">Layar pilihan laba-laba</a></td> 
   <td>untuk ikhtisar laba-Laba Pilihan</td> 
  </tr> 
 </tbody>
</table>


[Spider]: HelpStartConceptsSpider
[laba-Laba dialog]: HelpUiDialogsSpider
[tombol jeda]: https://github.com/zaproxy/zap-core-help/wiki/images/16/141.png
[tombol lanjutkan]: https://github.com/zaproxy/zap-core-help/wiki/images/16/131.png
[tombol berhenti]: https://github.com/zaproxy/zap-core-help/wiki/images/16/142.png
[bersih scan tombol]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/broom.png
[tampilkan tombol pesan]: https://github.com/zaproxy/zap-core-help/wiki/images/16/178.png
[laba-laba tombol pilihan]: https://github.com/zaproxy/zap-core-help/wiki/images/16/041.png
[laba-Laba Pilihan layar]: HelpUiDialogsOptionsSpider