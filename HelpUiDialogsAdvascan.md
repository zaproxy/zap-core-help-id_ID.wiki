# Dialog Pemindaian Aktif #

Dialog ini meluncurkan [pemindai aktif][].


### Cakupan ###

Tab pertama memungkinkan Anda untuk memilih atau mengubah titik awal.
Jika Anda punya lebih dari satu [kebijakan pemindaian][] maka Anda akan dapat memilih mana yang akan digunakan.
Jika titik awal adalah satu atau lebih [Konteks][] maka Anda akan dapat memilih salah satunya.
Jika konteks tersebut memiliki [Pengguna][] yang ditetapkan maka Anda akan dapat memilih salah satunya.
Jika Anda memilih salah satu pengguna maka pindai aktif akan dijalankan sebagai pengguna tersebut, dengan ZAP (re)otentikasi sebagai pengguna tersebut kapanpun diperlukan.

Jika Anda memilih 'rekursi' maka semua node di bawah yang sudah dipilih akan dipindai juga.
Vektor masukan tersuai hanya didukung jika opsi ini tidak dipilih.

Jika Anda memilih 'Tampilkan pilihan lanjutan' maka tab berikutnya akan ditampilkan yang mana akan memberikan kontrol yang sangat tepat terhadap proses pemindaian aktif.

Mengeklik tombol 'Reset' akan mengatur ulang semua opsi ke nilai bawaannya.

### Vektor Masukan ###

Tab Vektor Masukan memungkinkan Anda untuk membatalkan vektor masukan bawaan yang ditetapkan dalam [Layar Pilihan Pindai Aktif Vektor Masukan][].
Mengeklik tombol 'Reset' akan mengatur ulang vektor masukan ke opsi bawaannya.

### Vektor Suai ###

Tab Vektor Suai memungkinkan Anda menentukan lokasi tertentu dalam permintaan untuk menyerang.
Vektor Suai hanya tersedia jika opsi 'rekursi' pada tab pertama tidak dipilih.
Untuk menambahkan vektor masukan sorot karakter yang ingin Anda serang dalam permintaan dan klik tombol 'Tambah'.
Anda dapat menambahkan vektor masukan suai sebanyak yang Anda inginkan.
Untuk menghapus vektor masukan suai sorot karakter mana saja yang dipilih dan klik tombol 'Hapus'.
Memeriksa kotak 'Menonaktifkan vektor input non suai' akan menonaktifkan semua vektor masukan kecuali yang Anda tentukan secara manual pada tab ini.

### Teknologi ###

Tab Teknologi memungkinkan Anda untuk menentukan jenis teknologi untuk dipindai.
Membatalkan pilihan teknologi yang Anda tahu tidak ada dalam aplikasi tujuan dapat mempercepat pemindaian karena aturan-aturan yang menargetkan teknologi tersebut dapat melewatkan tes-tes itu.

### Kebijakan ###

Tab Kebijakan memungkinkan Anda untuk membatalkan pengaturan apapun yang ditetapkan dalam [kebijakan pemindaian][].



## Diakses melalui ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsAscan" rel="nofollow">Tab Pindai Aktif</a></td>
   <td>Tombol 'Pemindaian Baru'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTlmenuTools" rel="nofollow">Menu Perkakas tingkat Atas</a></td>
   <td>'Pindai aktif...' menu</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Tab situs</a></td>
   <td>'Serangan/Pindai Aktif... menu klik kanan</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Tab Riwayat</a></td>
   <td>'Serangan/Pindai Aktif...' menu klik kanan</td>
  </tr> 
 </tbody>
</table>

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk ikhtisar dari antar muka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Dialog</a></td>
   <td>untuk rincian dialog atau sembulan </td>
  </tr> 
 </tbody>
</table>


[pemindai aktif]: HelpStartConceptsAscan
[kebijakan pemindaian]: HelpStartConceptsScanpolicy
[Konteks]: HelpStartConceptsContexts
[Pengguna]: HelpStartConceptsUsers
[Layar Pilihan Pindai Aktif Vektor Masukan]: HelpUiDialogsOptionsAscaninput