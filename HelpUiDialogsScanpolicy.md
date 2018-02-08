# Memindai dialog kebijakan #

Hal ini memungkinkan anda untuk mengaktifkan dan menonaktifkan aturan yang dijalankan ketika melakukan [aktif scan][].
Layar pertama memungkinkan anda untuk menentukan tingkat default serta tingkat untuk semua aturan dalam kategori tertentu.

Kategori layar yang memungkinkan anda untuk menentukan tingkat bagi setiap individu aturan.


Perhatikan bahwa [pasif scan][] aturan tidak lagi dikelola melalui dialog ini, tapi malah dikelola melalui [Pilihan Pasif Scan Aturan][].

### Ambang ###

Mengendalikan berapa besar kemungkinan ZAP untuk melaporkan potensi.


 *  Jika kamu memilih off maka pemindai tidak berjalan.
 *  Jika anda memilih Rendah maka potensi masalah yang akan timbul yang dapat meningkatkan jumlah positif palsu.
 *  Jika anda memilih Tinggi, maka lebih sedikit potensi permasalahan yang akan diangkat yang mungkin berarti bahwa beberapa isu-isu nyata yang tidak terjawab (negatif palsu).

### Kekuatan ###

Ini mengontrol jumlah yang akan ditampilkan oleh ZAP.
Jika anda memilih Rendah maka lebih sedikit serangan yang akan digunakan akan lebih cepat tetapi mungkin kehilangan beberapa masalah.
Jika anda memilih Tinggi, maka lebih banyak serangan yang akan digunakan dapat menemukan lebih banyak masalah tapi akan memakan waktu lebih lama.
Tingkat harus biasanya hanya digunakan untuk bagian-bagian kecil dari sebuah aplikasi seperti ini dapat mengakibatkan jumlah yang sangat besar serangan yang digunakan, yang dapat mengambil waktu yang cukup panjang.

## Diakses via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsScanpolicymgr" rel="nofollow">Pindai Pengelola Kebijakan</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>

## Juga melihat ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Peninjauan UI</a></td>
   <td>untuk ikhtisar antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Dialog</a></td>
   <td>untuk rincian dialog atau popups </td>
  </tr> 
 </tbody>
</table>


[aktif scan]: HelpStartConceptsAscan
[pasif scan]: HelpStartConceptsPscan
[Pilihan Pasif Scan Aturan]: HelpUiDialogsOptionsPscanrules