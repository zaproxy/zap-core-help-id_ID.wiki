# Dialog laba laba #

Dialog ini meluncurkan [laba laba][].


## Cakupan ##

Tab pertama memungkinkan anda untuk memilih atau mengubah titik awal.
Jika titik awal adalah satu atau lebih [Konteks][] maka Anda akan dapat memilih salah satunya.
Jika konteks itu ada [Pengguna][] yang ditetapkan maka Anda akan dapat memilih salah satunya.
Jika anda memilih salah satu dari pengguna maka spider akan dilakukan sebagai pengguna, dengan ZAP (re)otentikasi sebagai user tersebut bila diperlukan.

Jika anda memilih 'recurse' maka semua node di bawahnya yang dipilih juga akan digunakan untuk benih laba-laba.

Jika anda memilih 'Spider Subtree Only' laba-laba hanya akan mengakses sumberdaya yang berada dibawah titik awal (URL). Ketika mengevaluasi jika sumber daya ini ditemukan dalam waktu yang telah ditentukan sub, laba-laba hanya mempertimbangkan skema, host, port, dan path komponen dari URI.

Jika anda memilih 'Show advanced options' lalu tab berikut akan ditampilkan yang memberikan butiran halus kontrol atas spider proses.

Mengklik tombol 'reset' akan mengatur ulang semua opsi ke nilai defaultnya.

## Maju ##

Parameter pada tab ini sesuai dengan parameter yang sama di [Pilihan layar spider][].

## Diakses via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSpider" rel="nofollow">Url laba-laba</a></td>
   <td>Tombol pemindaian baru</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Tab situs</a></td>
   <td>'serangan / laba-laba klik kanan item menu...'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Riwayat tab</a></td>
   <td>'serangan / laba-laba klik kanan item menu...'</td>
  </tr> 
 </tbody>
</table>

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk meninjau antar muka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Dialog</a></td>
   <td>untuk rincian detail dialog atau popups </td>
  </tr> 
 </tbody>
</table>


[laba laba]: HelpStartConceptsSpider
[Konteks]: HelpStartConceptsContexts
[Pengguna]: HelpStartConceptsUsers
[Pilihan layar spider]: HelpUiDialogsOptionsSpider