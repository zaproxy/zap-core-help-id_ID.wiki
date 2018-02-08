# Tambahkan Alert dialog #

Dialog ini memungkinkan anda untuk menambahkan secara manual atau mengubah [Alert][] terkait dengan permintaan tertentu.


## Bidang ##

Dialog memiliki bidang-bidang berikut:

### Tipe ###

Jenis lansiran adalah penurunan bidang yang memungkinkan kamu memilih salah satu dari jenis isu yang terpilah.
Kamu juga dapat memasukkan teks kamu sendiri atau mengubah teks dari salah satu item yang kamu pilih.
Jika anda memilih salah satu dari tipe yang ada lalu Deskripsinya, Solusi dan Info bidang Lainnya akan ditempatkan dengan teks yang berhubungan dengan item yang anda pilih.

### Resiko ###

Tarik ke bawah bidang yang memungkinkan Anda untuk menentukan seberapa serius Anda berpikir risiko adalah:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Informasi</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Lemah</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Sedang</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tinggi</td>
   <td></td>
  </tr> 
 </tbody>
</table>

### Kepercayaan ###

Tarik ke bawah bidang yang memungkinkan Anda untuk menentukan seberapa yakin Anda berada di validitas menemukan:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Positif palsu</td>
   <td>untuk isu-isu potensial yang Anda kemudian menemukan tidak exploitasi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Lemah</td>
   <td>untuk masalah yang belum dikonfirmasi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Sedang</td>
   <td>untuk masalah Anda agak yakin</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Tinggi</td>
   <td>untuk temuan sangat percaya diri dalam</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Konfirmasi</td>
   <td>untuk masalah yang dikonfirmasi</td>
  </tr> 
 </tbody>
</table>

### Parameter ###

Tarik ke bawah bidang yang memungkinkan Anda untuk menentukan parameter yang masalah terkait dengan.
Bidang diisi dengan parameter URL dan formulir mana pun, namun kamu juga dapat memasukkan nama parameter kamu sendiri.
Parameter Array (pada komponen kueri URL dan `x-www-form-urlencoded` permintaan badan) yang diidentifikasi dengan indeknya. Sebagai contoh, untuk permintaan yang mengandung `choices[]=ChoiceA&choices[]=ChoiceB` parameter pertamanya itu akan diidentifikasi sebagai `choices[0]` and the second as `choices[1]`.

### Deskripsi ###

A general description of the type of issue found.
Ini adalah padat bila Anda memilih salah satu jenis standar, tetapi Anda juga dapat mengubah seperti yang diperlukan.
Catat bahwa setiap perubahan yang anda buat akan hilang jika anda memilih tipe yang lainnya.

### Info Lainnya ###

Information specific to the particular issue you have found.
This is not prepopulated.

### Solusi ###

Rekomendasi mengenai bagaimana untuk memperbaiki suatu masalah.
Ini akan ditempatkan ketika anda memilih salah satu dari tipe yang telah ditetapkan sebelumnya, tetapi anda juga bisa mengubahnya seperti yang dibutuhkan.
Perhatikan bahwa perubahan apapun yang anda lakukan akan bisa hilang jika anda memilih tipe yang lain.

### Referensi ###

Satu atau beberapa URL yang mengarah kepada informasi lebih lanjut pada internet tentang tipe peringatan yang terpilih.
This is populated when you select one of the predefined types, but you can also change it as required.
Note that any changes you make will be lost if you select another type.

## Diakses melalui ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsHistory" rel="nofollow">Tab riwayat</a></td>
   <td>'Peringatan baru...' Klik kanan menu item</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTabsAlerts" rel="nofollow">Lansiran tab</a></td>
   <td>mengklik ganda pada peringatan yang ada</td>
  </tr> 
 </tbody>
</table>

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk peninjauan antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Dialog</a></td>
   <td>untuk rincian dari dialog atau popup </td>
  </tr> 
 </tbody>
</table>


[Alert]: HelpStartConceptsAlerts