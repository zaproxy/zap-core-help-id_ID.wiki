# Dialog penyaring #

**CATATAN: Penyaring pada dasarnya telah digantikan oleh add-on replacer dan skrip yang lebih kuat dan fleksibel.
Filter akan dihapus dalam versi kedepannya oleh ZAP.**

Ini mengizinkan anda untuk mengatur [penyaring][] yang telah diterapkan untuk permintaan dan respon respon.

Saringan berikut didukung secara default.

## Mengubah agen pengguna ke peramban lain ##

## Mendeteksi konten yang tak aman atau berpotensi membahayakan dalam reaksi HTTP ##

## Mendeteksi dan memberi peringatan 'set-cookie' pada tanggapan HTTP untuk dimodifikasi ##

## Hindari browser cache (strip off if modified since) ##

## Log cookie dikirim oleh browser ##

## Log unik mendapatkan pertanyaan ke berkas ##

## Log unik POST pertanyaan ke berkas ##

## Log permintaan dan respon ke berkas ##

## Mengganti HTTP permintaan tubuh menggunakan pola didefinisikan ##

## Mengganti HTTP header permintaan yang menggunakan pola didefinisikan ##

## Mengganti HTTP respon tubuh menggunakan pola didefinisikan ##

## Mengganti HTTP respon header menggunakan pola didefinisikan ##

## Kirim ZAP session request ID ##

Penyaring ini akan menambahkan tag header khusus ke setiap permintaan yang dikirim ke server. Jadi, anda dapat melacak permintaan ZAP saat menyelidiki aplikasi web anda sendiri. Ini berguna untuk memiliki id yang berbeda terhadap beberapa permintaan, saat melakukan penguraian misalnya file log server HTTP.

Permintaan header telah dimodifikasi seperti ini (contoh):

``````````
X-ZAP-permintaan ID: <sessionName>– <number>
``````````

 *  `sessionName` yaitu URL dikodekan dengan nama sesi
 *  `nomor` diawali dengan satu; meningkat pada setiap permintaan; berlaku hanya setiap sesi

## Diakses melalui ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuTools" rel="nofollow">Tingkat atas Alat menu</a></td>
   <td>'Filter...' item menu</td>
  </tr> 
 </tbody>
</table>

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk ikhtisar antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Dialog</a></td>
   <td>untuk rincian dari dialog popup </td>
  </tr> 
 </tbody>
</table>


[penyaring]: HelpStartConceptsFilters