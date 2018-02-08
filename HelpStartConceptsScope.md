# Cakupan #

Ruang Lingkup adalah himpunan Url anda menguji, dan didefinisikan dengan [Konteks][] anda telah ditentukan.

Secara default tidak ada dalam ruang lingkup.

Ruang lingkup berpotensi perubahan:

 *  Apa yang bisa anda lakukan, ketika anda berada di dalam [mode][] Perlindungan
 *  Apa yang ditampilkan di dalam [Sejarah tab][]
 *  Dilindungi - user hanya dapat melakukan (berpotensi) tindakan-tindakan berbahaya pada Url di Ruang Lingkup
 *  Standar - seperti dalam rilis sebelumnya, pengguna dapat melakukan apasaja
 *  SERANGAN - node baru yang berada dalam lingkup yang [aktif scan][] segera setelah mereka ditemukan

Dianjurkan bahwa Anda mendefinisikan baru [Konteks][] untuk setiap aplikasi web yang membentuk sistem yang anda uji, dan mengatur mereka dalam cakupan ketika anda menguji masing-masing.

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
 </tbody>
</table>


[Konteks]: HelpStartConceptsContexts
[mode]: HelpStartConceptsModes
[Sejarah tab]: HelpUiTabsHistory
[aktif scan]: HelpStartConceptsAscan