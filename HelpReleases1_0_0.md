# mengeluarkan 1.0.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## Perubahan yang signifikan: ##

### Bantuan screens ###

Membantu layar telah ditambahkan untuk semua fungsi sekarang disediakan oleh ZAP.
Konteks sensitif bantuan juga telah diimplementasikan sehingga ketika anda menekan tombol F1 maka layar bantuan yang terkait dengan tab yang telah anda pilih akan ditampilkan.

### Poin-poin Break ###

Implementasi baru [Poin-poin Break][] telah diubah untuk menjadi lebih dekat dengan yang disediakan oleh perangkat lunak Lingkungan Pengembangan Terpadu.
Break point kontrol telah dipindahkan ke baru [Tingkat atas Toolbar][].
Istirahat poin sekarang juga dapat diatur dengan mengklik kanan node dalam [Situs][] dan [Tab Sejarah][].

### Laporan Ver ###

The [Laporan Ver][] telah signifikan berubah dan sekarang meliputi item menu berikut:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Susun Laporan Xml...</td>
   <td>Yang sekarang menghasilkan laporan pada permintaan</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Ekspor Pesan-pesan ke dalam Berkas...</td>
   <td>Pindah dari <a href="HelpUiTlmenuFile" rel="nofollow">File Menu</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Ekspor Response ke Berkas...</td>
   <td>Pindah dari <a href="HelpUiTlmenuFile" rel="nofollow">File Menu</a></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Ekspor Semua URL ke Berkas...</td>
   <td>Fungsi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Bandingkan dengan Sesi lainnya...</td>
   <td>Fungsi</td>
  </tr> 
 </tbody>
</table>

### Pencarian sejarah yang lebih baik ###

Yang baru [Tab Pencarian][] memungkinkan anda untuk mencari ekspresi reguler pada semua URL, permintaan dan tanggapan.
Selanjutnya dan tombol sebelumnya memungkinkan Anda melihat istilah pencarian yang ditemukan di [Permintaan][] dan [Diagram Tanggapan][].


### Riwayat untuk ###

[Riwayat Filter Toolbar][Tab Sejarah] sudah ditambahkan yang memungkinkan anda untuk membatasi permintaan yang ditampilkan.
Permintaan dapat difilter berdasarkan metode HTTP, kode hasil HTTP, dan apapun [tag][], [peringatan][], apa [catatan][] yang telah diterapkan.

### Catatan ###

Anda sekarang bisa mengasosiasikannya [catatan][] dengan permintaan apapun.

### Beberapa Tag ###

Sekarang Anda dapat mengaitkan beberapa [tag][] dengan permintaan apapun.

### Lebih banyak kontrol atas peringatan ###

Itu [Menambahkan dialog lampiran][] memungkinkan anda menambahkan atau mengubah peringatan secara manual.

### Encoder / decoder baru ###

Baru [Encode/Decode/Hash][Encode_Decode_Hash] sudah mengganti Encoder/Decoder sebelumnya.

### Pemindai pasif ###

[Pemindai pasif][] sudah ditambahkan.
Dalam rilis ini ZAP hanya akan menggunakan pemindaian pasif untuk menambahkan secara otomatis [tag][].
Di masa depan, rilis juga bisa meningkat [peringatan][] untuk masalah potensial.

## Perubahan kecil: ##

### Tingkat atas Toolbar ###

[Tingkat atas Toolbar][] telah ditambahkan yang mana menyediakan tombol set up untuk fungsionalitas yang umum digunakan.

### Ringkasan fotter peringatan ###

Hitungan Tinggi, Sedang, Rendah dan Informasional [peringatan][] sekarang ditampilkan di [footer][].

### Tampilan dan nuansa baru ###

Tampilan dan nuansa baru 'Nimbus' digunakan.

### Penanganan password proxy ###

[Layar Opsi Koneksi][] memiliki opsi baru untuk 'Prompt untuk kredensial proxy saat memulai'.
Jika opsi ini dipilih maka kata sandi proxy Anda tidak akan disimpan di hard disk.

### Kirim ulang dari tab Sites ###

Itu [Tab situs][Situs] memiliki item menu klik kanan baru yang memungkinkan Anda mengirim ulang permintaan tersebut setelah melakukan perubahan apa pun yang Anda inginkan.

### Direktori pengguna dipertahankan antara sesi ###

Direktori terakhir yang digunakan oleh pengguna sekarang disimpan dalam file konfigurasi sehingga benar dipertahankan antara sesi.

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Pengenalan</a></td>
   <td>pengantar ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Rilis</a></td>
   <td>set lengkap rilis</td>
  </tr> 
 </tbody>
</table>


[Poin-poin Break]: HelpStartConceptsBreakpoints
[Tingkat atas Toolbar]: HelpUiTltoolbar
[Situs]: HelpUiTabsSites
[Tab Sejarah]: HelpUiTabsHistory
[Laporan Ver]: HelpUiTlmenuReport
[Tab Pencarian]: HelpUiTabsSearch
[Permintaan]: HelpUiTabsRequest
[Diagram Tanggapan]: HelpUiTabsResponse
[tag]: HelpStartConceptsTags
[peringatan]: HelpStartConceptsAlerts
[catatan]: HelpStartConceptsNotes
[Menambahkan dialog lampiran]: HelpUiDialogsAddalert
[Encode_Decode_Hash]: HelpUiDialogsEnc_dec
[Pemindai pasif]: HelpStartConceptsPscan
[footer]: HelpUiFooter
[Layar Opsi Koneksi]: HelpUiDialogsOptionsConnection