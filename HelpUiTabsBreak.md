# Tab pecahan #

Istirahat tab memungkinkan anda untuk mengubah permintaan atau tanggapan ketika telah tertangkap oleh ZAP melalui [break point][].
Hal ini memungkinkan anda untuk mengubah unsur-unsur yang anda biasanya tidak akan dapat mengubah melalui browser anda, termasuk:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Header</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Bidang tersembunyi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Bidang cacat</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Bidang-bidang yang menggunakan javascript untuk menyaring karakter ilegal</td>
  </tr> 
 </tbody>
</table>

Fungsi ini adalah kunci untuk secara efektif pena pengujian aplikasi anda.

2 panel hanya akan berisi apa saja jika ZAP telah menangkap permintaan atau tanggapan.
Anda dapat mengubah apa pun dalam 2 panel dan kemudian meneruskan permintaan atau tanggapan yang menggunakan tombol-tombol pada [Tingkat Atas Toolbar][].

Pull downs memungkinkan anda untuk memilih yang berbeda [Pandangan][] untuk permintaan atau tanggapan header dan body.

Selagi tab Istirahatnya ini tidak di gunakan ikonnya adalah sebuah palang abu-abu:   ![101grey.png][] .
Ketika sebuah [titik istirahat][break point] adalah menekan ikon tab berubah untuk sebuah palang merah:   ![101.png][] .


## Tekan pilihan kanan ##

Mengklik kanan node akan memunculkan menu yang akan memungkinkan anda untuk:

### Cari... ###

Ini akan memunculkan [Temukan percakapan][].

### Encode/Decode/Hash... ###

Ini akan memunculkan [Encode/Decode/Hash][Encode_Decode_Hash].
Jika anda mempunyai beberapa teks yang menyorot maka ini akan menjadi secara otomatis termasuk dalam dialog.

### Salin ###

Ini akan menyalin senar yang dipilih ke clipboard.

## Melihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Peninjauan UI</a></td>
   <td>untuk meninjau antar muka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsBreakpoints" rel="nofollow">Tab break points</a></td>
   <td>untuk rincian tentang bagaimana untuk mengubah atau menghapus break point</td>
  </tr> 
 </tbody>
</table>


[break point]: HelpStartConceptsBreakpoints
[Tingkat Atas Toolbar]: HelpUiTltoolbar
[Pandangan]: HelpUiViews
[101grey.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101grey.png
[101.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/101.png
[Temukan percakapan]: HelpUiDialogsFind
[Encode_Decode_Hash]: HelpUiDialogsEnc_dec