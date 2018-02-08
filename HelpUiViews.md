# Views #

ZAP menyediakan satu set tampilan yang dapat dipindah-pindahkan yang memungkinkan anda menampilkan permintaan dan tanggapan dengan berbagai cara yang berbeda.
Berikut tampilan yang disertakan secara default:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Teks</td>
   <td>Dalam dalam format teks</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Hex</td>
   <td>Sebuah tabel yang menunjukkan representasi hex dari semua karakter di header dan body. <br />Untuk layar yang dapat disunting ini memungkinkan anda menambahkan karakter kontrol melalui kode hex mereka.<br /> Anda tidak bisa menambahkan atau menghapus karakter dalam tampilan ini - untuk melakukannya maka beralihlah ke salah satu tampilan lain dan kemudian kembali melanjutkan tampilan hex.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Gambar</td>
   <td>Gambar - hanya tersedia untuk tubuh yang berisi gambar</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tabel</td>
   <td>Sebuah tabel dengan satu baris per atribut dan nilai.<br /> Untuk layar yang bisa disunting semua nilai secara otomatis akan dikodekan URL ketika diserahkan. </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Table (adv)</td>
   <td>Tabel dengan satu baris per atribut serta nilai yang ditambahkan fungsi tambahan.<br /> Untuk nilai layar yang bisa disunting tidak akan secara otomatis dikodekan oleh URL saat dikirimkan, tetapi ini bisa dilakukan dengan 'manual' melalui fungsi 'URLEncode'. </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Besar Permintaan</td>
   <td>Placeholder view digunakan untuk mencegah UI mencoba untuk beban yang sangat besar permintaan tubuh.<br /> Anda akan perlu untuk beralih ke tampilan yang berbeda untuk menampilkan isi sebenarnya.<br /> ambang batas untuk tampilan dapat diubah melalui <a href="HelpUiDialogsOptionsView" rel="nofollow">Opsi Tampilan layar</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Besar Respon</td>
   <td>Placeholder view digunakan untuk mencegah UI mencoba untuk beban yang sangat besar respon tubuh.<br /> Anda akan perlu untuk beralih ke tampilan yang berbeda untuk menampilkan isi sebenarnya.<br /> ambang batas untuk tampilan dapat diubah melalui <a href="HelpUiDialogsOptionsView" rel="nofollow">Opsi Tampilan layar</a></td>
  </tr> 
 </tbody>
</table>

Perhatikan bahwa [add-ons][] bisa menambahkan tampilan tambahan.

## Digunakan pada ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsBreak" rel="nofollow">Break tab</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsRequest" rel="nofollow">Tab permintaan</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsResponse" rel="nofollow">Tab respon</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsMan_req" rel="nofollow">Manual Permintaan dialog</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsResend" rel="nofollow">Mengirim ulag dialog</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>

## See also ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk sebuah ikhtisar antarmuka pengguna</td>
  </tr> 
 </tbody>
</table>


[add-ons]: HelpStartConceptsAddons