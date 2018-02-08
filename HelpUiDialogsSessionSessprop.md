# Sesi dialog Properti #

Ini memungkinkan kamu mengatur properti sesi dan terdiri dari layar berikut:

### Umum ###

Ini memungkinkan kamu untuk mengatur nama sesi dan deskripsi.

### Mengecualikan dari Proxy ###

Ini memungkinkan kamu mengelola URL yang akan diabaikan oleh proxy lokal.

### Mengecualikan dari Scanner ###

Ini memungkinkan kamu mengelola URL yang akan diabaikan oleh pemindai.

### Mengecualikan dari laba-Laba ###

Hal ini memungkinkan anda untuk mengelola URL yang akan diabaikan oleh laba-laba (standar dan AJAX).

### Konteks ###

Satu set layar untuk mengelola [konteks][]

## URL regexs ##

In the *Tidak termasuk \** dialog, anda dapat memasukkan ekspresi reguler untuk mendefinisikan Url dikecualikan. Sementara anda dapat membuka satu meta-karakter dengan garis miring, anda juga dapat menggunakan **\\Q...\\E** escape sequence. Semua karakter antara **\\Q** dan **\\E** ditafsirkan sebagai karakter yang persis. Contoh: \\Q\*\\d+\*\\E persis dengan teks \*\\d+\*. Urutan keluar ini digunakan di dalam ZAP saat mengecualikan URL melalui beberapa konteks menu.
**Catatan:** Jika URL anda berisi "\\E", maka anda harus melakukan langkah-langkah berikut saat menggunakan **\\Q...\\E** urutan keluar:

 *  Buka escape sequence
 *  Tutup urutan keluar sebelum "karakter" \\E
 *  Melarikan diri backslash
 *  Buka setelah urutan keluar lainnya "\\E";
 *  Menutup escape sequence seperti biasanya.


Contoh: subdomain.example.com/path?a=**\\E**&moredata=2 seharusnya muncul sebagai *\\Qsubdomain.example.com/path?a=\\E***\\\\E***\\Q&moredata=2\\E*

## Diakses melalui ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuFile" rel="nofollow">Tingkat atas menu File</a></td>
   <td>'Properties...' menu item</td>
  </tr> 
 </tbody>
</table>

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk gambaran dari antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Dialog</a></td>
   <td>untuk rincian dari dialog popup </td>
  </tr> 
 </tbody>
</table>


[konteks]: HelpStartConceptsContexts