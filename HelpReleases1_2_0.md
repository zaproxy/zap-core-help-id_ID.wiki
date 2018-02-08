# Rilis 1.3.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## Perubahan yang signifikan: ##

### Bocoran memori ###

Kebocoran pada memori telah di perbaiki [Pembersih aktif][] dan [laba-laba][].

### Mengelola aplikasi ###

Eksternal aplikasi sekarang bisa diminta dari Situs dan Riwayat tab.

### Pemindai pasif ###

The [pemindai pasif][] sekarang melihat untuk kerentanan, seperti:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Perlengkapan formulir otomatis dengan Bidang kata Sandi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Kue tanpa bendera ‘Http saja’</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Cookies SSL tanda tanda 'aman'</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Otentikasi proxy</td>
  </tr> 
 </tbody>
</table>

## Perubahan kecil: ##

### Laporan XML ###

dari hasil laporan XML , menu item yang baru sekarang termasuk dalam tingkat atas [Laporan][] menu.

### Meminta editan manual dan mengirim kembali dialog ###

Permintaan yang dikirimkan oleh [Penyunting Editor Manual][] Dan [Kirim ulang][] sekarang di tampilkan di dialog [Situs][] dan [Riwayat][] tab.
Sebuah 'Metode' baru tarik turun ke bawah mengizinkan anda untuk mengganti antara metode HTTP, parameter ini secara otomatis memindahkan antara URL dan badan ketika sebuah metode POST yang dipilih atau tidak dipilih.

### Penjelasan UI ###

The [Situs][] tab sekarang menunjukkan peringatan apapun sebagai tanda disebelah kanan nama simpul apapun.
Jumlah peringatan dalam [footer][] sekarang menunjukkan jumlah berbagai jenis peringatan daripada jumlah total contoh.

### Aktif scanner penundaan pilihan ###

Keterlambatan dalam milidetik antara masing-masing [pemindai pasif][Pembersih aktif] permintaan dapat sekarang diatur melalui [Pilihan aktif Scan layar][]. Hal ini akan meningkatkan waktu pemindaian yang aktif tetapi akan mengurangi beban pada target.

### Perubahan UI ###

The [Situs][] tab sekarang mengambil semua dari sisi kiri - hal ini dapat diubah kembali melalui [Pilihan tampilan layar][Pilihan aktif Scan layar] jika diperlukan.

Pada 'toolbar' [Permintaan][], [Respon][] dan [Istirahat][] dan tab [Penyunting Editor Manual][] dan [Kirim ulang][] dialog sekarang berada di atas bukan di bagian bawah.

Pembersihan penting dalam [footer][] Saat ini di tampilkan di sebelah kanan.



## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpIntro" rel="nofollow">Lihat juga</a></td>
   <td>pengantar ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpReleasesReleases" rel="nofollow">Rilis</a></td>
   <td>set lengkap rilis</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpCredits" rel="nofollow">Kredit</a></td>
   <td>orang-orang dan kelompok-kelompok yang telah membuat rilis ini mungkin</td>
  </tr> 
 </tbody>
</table>


[Pembersih aktif]: HelpStartConceptsAscan
[laba-laba]: HelpStartConceptsSpider
[pemindai pasif]: HelpStartConceptsPscan
[Laporan]: HelpUiTlmenuReport
[Penyunting Editor Manual]: HelpUiDialogsMan_req
[Kirim ulang]: HelpUiDialogsResend
[Situs]: HelpUiTabsSites
[Riwayat]: HelpUiTabsHistory
[footer]: HelpUiFooter
[Pilihan aktif Scan layar]: HelpUiDialogsOptionsAscan
[Permintaan]: HelpUiTabsRequest
[Respon]: HelpUiTabsResponse
[Istirahat]: HelpUiTabsBreak