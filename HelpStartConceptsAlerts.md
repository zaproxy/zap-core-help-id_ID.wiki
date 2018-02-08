# Peringatan #

Lansiran adalah potensi kerentanan dan dikaitkan dengan permintaan tertentu.
Permintaan dapat memiliki lebih dari satu lansiran.


Tanda ditunjukkan di UI dengan bendera yang menunjukkan risikonya:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/071.png" align="bottom" width="16" height="16" />&nbsp; Tinggi</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/076.png" align="bottom" width="16" height="16" />&nbsp; Sedang</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/074.png" align="bottom" width="16" height="16" />&nbsp; Lemah</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/073.png" align="bottom" width="16" height="16" />&nbsp; Informasi</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><img src="https://github.com/zaproxy/zap-core-help/wiki/images/16/072.png" align="bottom" width="16" height="16" />&nbsp; Salah Positif</td>
   <td></td>
  </tr> 
 </tbody>
</table>

Peringatan dapat diajukan oleh berbagai komponen ZAP, termasuk namun tidak terbatas pada: [ pemindaian aktif ][pemindaian aktif], [ pemindaian pasif ][pemindaian pasif], skrip, oleh addons (ekstensi), atau secara manual menggunakan dialog [ Add Alert ][Add Alert] (yang juga memungkinkan Anda memperbarui atau mengubah detail/informasi peringatan).

Peringatan telah ditandai di [tab Riwayat][] dengan sebuah bendera yang mengindikasikan peringatan resiko tertinggi.
Semua peringatan dicantumkan di [tab Peringatan][] dan hitungan jumlah total dari peringatan dengan resiko ditampilkan di [footer][].

## File pengunduhan waspada ##

Peringatan yang diajukan oleh ZAP mencakup informasi generik dan spesifik tentang peringatan yang diajukan. Informasi spesifik berkaitan langsung dengan masalah potensial yang ditemukan, seperti URL dan parameter yang terpengaruh. Informasi generik mencakup hal-hal seperti deskripsi dan tautan ke sumber online terkait.

Anda dapat mengganti atau menambah informasi generik menggunakan file konfigurasi 'alert override'. Ini memungkinkan anda menyertakan informasi yang spesifik untuk perusahaan anda seperti kebijakan yang dimandatkan, tautan internal atau saran untuk teknologi spesifik yang anda gunakan.

Tanda peringatan menimpa file konfigurasi adalah file properti UTF-8 yang hanya berisi informasi yang ingin Anda ubah. Baris yang dimulai dengan '\#' diperlakukan sebagai komentar dan diabaikan.

Formatnya adalah:

``````````
<alertid>.<property> = [ + | - ] <your information>
``````````

Properti berikut didukung:

 *  nama
 *  deskripsi
 *  solusi
 *  Info lain
 *  referensi

Sebagai contoh

``````````
# 40012 = Reflected XSS
40012.solution = Ikuti pedoman spesifik perusahaan kami di http://internet.example.com/xss.html
``````````

Jika nilainya dimulai dengan '+' maka itu ditambahkan ke informasi yang ada.
Jika dimulai dengan '-' maka itu adalah prepended terhadap informasi yang ada.
Jika tidak dimulai dengan '+' atau '-' maka akan menggantikan informasi yang ada.

File konfigurasi penyesalan waspada dapat ditentukan melalui [API][], [Layar pilihan selalu siap][] atau menggunakan [garis komando][] pilihan:

``````````
-config alert.overridesFilename=<filename>
``````````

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
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">Fitur</a></td>
   <td>disediakan oleh ZAP</td>
  </tr> 
 </tbody>
</table>


[pemindaian aktif]: HelpStartConceptsAscan
[pemindaian pasif]: HelpStartConceptsPscan
[Add Alert]: HelpUiDialogsAddalert
[tab Riwayat]: HelpUiTabsHistory
[tab Peringatan]: HelpUiTabsAlerts
[footer]: HelpUiFooter
[API]: HelpStartConceptsApi
[Layar pilihan selalu siap]: HelpUiDialogsOptionsAlert
[garis komando]: HelpCmdline