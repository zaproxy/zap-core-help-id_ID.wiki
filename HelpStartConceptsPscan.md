# Scan Pasif #

ZAP secara bawaan melakukan pemindaian secara pasif pada pesan HTTP (permintaan dan respon) dikirim ke aplikasi web yang dilakukan tes.
Pemindaian pasif tidak merubah permintaan atau respon dalam cara apapun dan karena itu aman untuk digunakan.
Peninjauan dilakukan di thread latar belakang untuk memastikan hal tersebut tidak memperlambat eksplorasi dari aplikasi.

Perilaku (utama) dari peninjauan pasif dapat dikonfigurasi menggunakan [Option Passive Scanner Screen][].

Peninjauan pasif dapat juga digunakan untuk menambahkan secara otomatis [tags][] dan pemeliharaan [alerts][] untuk masalah potensial.
Seperangkat aturan untuk memberikan label secara otomatis disediakan secara bawaan. Hal ini dapat diubah, dihapus atau ditambahkan melalui [Options Passive Scan Tags screen][].

Peringatan yang diajukan oleh pemindaian pasif dapat dikonfigurasi menggunakan [Option Passive Scan Rules screen][].


## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk Ikhtisar antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">Fitur</a></td>
   <td>disediakan oleh ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsAscan" rel="nofollow">Pemindaian aktif</a></td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartChecks" rel="nofollow">Aturan Pemindaian</a></td>
   <td>urutkan sesuai standar</td>
  </tr> 
 </tbody>
</table>


[Option Passive Scanner Screen]: HelpUiDialogsOptionsPscanner
[tags]: HelpStartConceptsTags
[alerts]: HelpStartConceptsAlerts
[Options Passive Scan Tags screen]: HelpUiDialogsOptionsPscan
[Option Passive Scan Rules screen]: HelpUiDialogsOptionsPscanrules