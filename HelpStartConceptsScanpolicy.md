# Kebijakan Pindai #

Scan kebijakan mendefinisikan apa yang [peraturan][] dijalankan sebagai bagian dari [active scan][].
Hal ini juga mendefinisikan bagaimana aturan ini dijalankan mempengaruhi berapa banyak permintaan yang dibuat dan seberapa besar kemungkinan masalah potensial yang akan ditandai.
Anda dapat menentukan banyak scan kebijakan seperti yang anda suka dan pilih salah satu yang paling tepat ketika anda mulai memindai melalui [Aktif Scan Dialok][].
Anda dapat menentukan default scan kebijakan yang akan digunakan untuk scan dan [modus Serangan][] melalui [Pilihan Aktif Memindai layar][].


Pemindaian aktif merupakan serangan terhadap sasaran-sasaran tersebut.
Anda TIDAK harus menggunakannya pada aplikasi web yang tidak anda punyai.

Perlu dicatat bahwa pemindaian aktif hanya dapat menemukan beberapa jenis kerentanan.
Logis kerentanan, seperti putusnya kontrol akses, tidak akan didapatkan oleh aktif atau otomatis pemindaian kerentanan.
Panduan pengujian penetrasi harus selalu dilakukan selain pemindaian aktif untuk menemukan semua jenis kerentanan.

Pemindaian aktif dikonfigurasi dengan menggunakan [Pilihan Aktif Memindai layar][].
Anda juga dapat menentukan banyak scan kebijakan seperti yang anda inginkan - ini mendefinisikan persis yang menjalankan aturan dan bagaimana mereka bekerja.

## Dikonfigurasi melalui ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsScanpolicymgr" rel="nofollow">Pindai Pengelola Kebijakan</a></td>
   <td>yang memungkinkan kamu mengelola kebijakan pindaian</td>
  </tr> 
 </tbody>
</table>

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Sekilas</a></td>
   <td>untuk Ikhtisar antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">Fitur</a></td>
   <td>disediakan oleh ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsPscan" rel="nofollow">Pemindai pasif</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartChecks" rel="nofollow">Aturan Pemindai</a></td>
   <td>urutkan sesuai standar</td>
  </tr> 
 </tbody>
</table>


[peraturan]: HelpStartChecks
[active scan]: HelpStartConceptsAscan
[Aktif Scan Dialok]: HelpUiDialogsAdvascan
[modus Serangan]: HelpStartConceptsModes
[Pilihan Aktif Memindai layar]: HelpUiDialogsOptionsAscan