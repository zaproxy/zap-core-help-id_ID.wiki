# Pilihan Ekstensi layar #

Layar ini memungkinkan anda untuk mengaktifkan/menonaktifkan ekstensi yang tersedia untuk ZAP, baik inti atau ditambahkan oleh [add-ons][].

### Mengaktifkan/Menonaktifkan Ekstensi ###

Ekstensi yang diaktifkan akan dimuat oleh ZAP, sehingga menambah fungsionalitas yang disediakan oleh ekstensi tersebut. Ekstensi yang dinonaktifkan tidak akan dimuat.

### Inti Ekstensi ###

Inti ekstensi adalah ekstensi bahwa jika dinonaktifkan akan mengganggu ZAP fungsi minimal. Ekstensi ditandai sebagai inti tidak dapat dinonaktifkan.

*Catatan: Ekstensi inti dapat dinonaktifkan melalui file konfigurasi, meskipun tidak disarankan.*

### Ekstensi' Dependensi ###

Ekstensi mungkin bergantung pada ekstensi lain untuk bekerja. Bila salah satunya ekstensi (dependensi) dinonaktifkan maka akan membuat ZAP otomatis nonaktifkan semua ekstensi yang bergantung padanya. Jadi mungkin itu terjadi ketika menonaktifkan satu ekstensi ekstensi lain (yang bergantung padanya) akan juga dinonaktifkan. Ekstensi yang dinonaktifkan secara otomatis tidak akan diizinkan untuk diaktifkan sampai semua dependensi diaktifkan.

*Catatan: Anda perlu memulai ulang ZAP agar perubahan diterapkan.*

## Lihat juga ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td> 
   <td>untuk Ikhtisar antarmuka pengguna</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsOptionsOptions" rel="nofollow">Pilihan dialog</a></td> 
   <td>untuk rincian layar dialog Opsi lainnya</td> 
  </tr> 
 </tbody>
</table>


[add-ons]: HelpStartConceptsAddons