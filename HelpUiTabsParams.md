# Tab params #

Ini menunjukkan ringkasan dari bidang header parameter dan tanggapan yang digunakan oleh sebuah situs.

Situs dapat dipilih melalui alat bar atau [Tab situs][].

Untuk setiap parameter yang dapat anda lihat:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Jenis - Cookie, BENTUK, URL, atau header</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Nama parameter (atau tanggapan header)</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Berapa kali yang telah digunakan</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Jumlah nilai yang unik</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Perubahan persentase, di mana 0 berarti hanya satu nilai yang telah digunakan dan 100 berarti semua nilai yang unik</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Bendera - termasuk bendera cookie dan anti csrf dan sesi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td>Beberapa nilai - keseluruhan nilai mungkin tidak terlihat</td>
  </tr> 
 </tbody>
</table>

## Menu klik kanan ##

Mengklik kanan pada sebuah node akan memunculkan menu yang memungkinkan anda untuk:

### Telusuri ###

Ini akan menampilkan semua contoh parameter yang dipilih di [Tab Pencarian][].

### Tandai sebagai token anti CSRF ###

Ini akan menandai parameter sebagai [Token anti CSRF][].

### Tidak menandai token anti CSRF ###

Ini akan menghapus tanda token anti CSRF dari parameter.


### Tandai sebagai sesi token ###

Ini akan menandai parameter sebagai sesi token untuk situs saat ini dan akan memberitahukan [Sesi HTTP][] alat yang sesuai.


### Tidak menandai sesi token ###

Ini akan tidak menandai parameter sebagai sesi token untuk situs saat ini dan akan memberitahukan [Sesi HTTP][] alat yang sesuai.


## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk ikhtisar antarmuka pengguna</td>
  </tr> 
 </tbody>
</table>


[Tab situs]: HelpUiTabsSites
[Tab Pencarian]: HelpUiTabsSearch
[Token anti CSRF]: HelpStartConceptsAnticsrf
[Sesi HTTP]: HelpStartConceptsHttpsessions