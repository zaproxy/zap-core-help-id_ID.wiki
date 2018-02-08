# Manual meminta Editor dialog #

Dialog ini memungkinkan kamu membuat permintaan dari awal yang akan diserahkan ke target yang ditentukan.

## Permintaan tab ##

Ini menunjukkan permintaan header dan data, baik dalam satu atau dua panel tergantung pada opsi yang dipilih.

'Metode' tarik ke bawah memungkinkan Anda untuk beralih antara metode HTTP.
Perhatikan bahwa ketika metode berubah untuk posting maka parameter URL pindah ke dalam tubuh, dan ketika metode berubah dari posting kemudian parameter dalam tubuh pindah ke URL.

Pull down memungkinkan Anda untuk memilih berbeda [Pemandangan][] untuk header permintaan dan tubuh.

### ![view_split.png][]  Split layar untuk header dan tubuh ###

Hal ini akan mengubah tampilan sehingga panel terpisah digunakan untuk header dan tubuh.


### ![view_all.png][]  Tampilan gabungan untuk header dan tubuh ###

Hal ini akan mengubah tampilan sehingga header dan tubuh ditampilkan dalam satu pane.


### ![cookie.png][]  Gunakan sesi pelacakan saat ini ###

Lihat 'Aktifkan sesi pelacakan (Cookie)' item menu di [Sunting menu][].


### ![118.png][]  Ikuti pengalihan ###

Jika dipilih secara otomatis mengikuti pengalihan yang dikirim ke browser.


### ![layout_tabbed.png][]  Permintaan dan respon tab berdampingan ###

Ini mengubah tampilan sehingga tab permintaan dan respons berdampingan.
Hal ini meningkatkan informasi yang dapat ditampilkan namun berarti kamu tidak dapat melihat permintaan dan tanggapan pada saat bersamaan.

### ![layout_vertical_split.png][]  Permintaan ditampilkan diatas Tanggapan ###

Ini akan merubah tampilan sehingga panel permintaan ditampilkan diatas panel tanggapan.
Hal ini menurunkan informasi yang bisa ditampilkan namun berarti kamu dapat melihat permintaan dan tanggapan pada saat bersamaan.

### ![layout_horizontal_split.png][]  Panel permintaan dan tanggapan berdampingan ###

Ini merubah tampilan sehingga panel permintaan ditampilkan disebelah kiri panel tanggapan.
Hal ini menurunkan informasi yang dapat ditampilkan tetapi menunjukkan bahwa anda bisa melihat permintaan dan tanggapan pada waktu yang bersamaan.

## Tab Tanggapan ##

Ini menunjukkan data yang dikirim ke browser kamu sebagai tanggapan atas permintaan yang kamu kirimkan, baik dalam satu atau dua panel tergantung pada pilihan yang dipilih.

Pull downs memungkinkan anda untuk memilih sesuatu yang berbeda [Tampilan][Pemandangan] untuk Respon header dan body.

## Klik kanan menu ##

Mengklik kanan akan memunculkan menu yang akan mengizinkan anda untuk:

### Mencari... ###

Ini akan memunculkan [Mencari dialog][].

### Encode/Decode... ###

Ini akan memunculkan [Encode/Decode dialog][Encode_Decode dialog].
Jika anda menyoroti setiap teks maka ini akan secara otomatis disertakan dalam dialog.

## Diakses melalui ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuTools" rel="nofollow">Alat menu tingkat atas</a></td>
   <td>'Editor Permintaan Manual ...' item menu</td>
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
   <td>untuk rincian dari dialog atau popup </td>
  </tr> 
 </tbody>
</table>


[Pemandangan]: HelpUiViews
[view_split.png]: https://github.com/zaproxy/zap-core-help/wiki/images/view_split.png
[view_all.png]: https://github.com/zaproxy/zap-core-help/wiki/images/view_all.png
[cookie.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/cookie.png
[Sunting menu]: HelpUiTlmenuEdit
[118.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/118.png
[layout_tabbed.png]: https://github.com/zaproxy/zap-core-help/wiki/images/layout_tabbed.png
[layout_vertical_split.png]: https://github.com/zaproxy/zap-core-help/wiki/images/layout_vertical_split.png
[layout_horizontal_split.png]: https://github.com/zaproxy/zap-core-help/wiki/images/layout_horizontal_split.png
[Mencari dialog]: HelpUiDialogsFind
[Encode_Decode dialog]: HelpUiDialogsEnc_dec