# Layar Konteks Sesi #

Layar ini memungkinkan anda mengatur [contexts][].

Ada satu set layar untuk setiap kontek yang Anda tetapkan.

### Layar atas ###

Hal ini memungkinkan Anda untuk menetapkan konteks nama dan deskripsi.

### Termasuk dalam konteks ###

Ini memungkinkan Anda mengelola URL yang akan disertakan dalam konteks.
URL yang tidak sesuai dengan salah satu regexs tidak akan disertakan dalam konteks.

### Mengecualikan dari konteks ###

Hal ini memungkinkan Anda untuk mengelola URL yang akan dikeluarkan dari konteks.
Anda hanya perlu menentukan regex untuk URL yang tidak ingin Anda sertakan tapi yang cocok dengan satu atau lebih regex 'include'.

### Struktur ###

Lihat [Sesi struktur konteks layar][].

### Teknologi ###

Hal ini memungkinkan Anda untuk menentukan teknologi yang digunakan dalam konteks, jika diketahui.
Secara default semua teknologi disertakan.
Jika Anda mengecualikan teknologi yang Anda tahu tidak digunakan kemudian ini dapat mempercepat [pemindaian aktif][] karena aturan khusus untuk teknologi yang dikecualikan dapat dilewati.

### Otentikasi ###

Lihat [Layar Otentikasi Sesi Konteks][].

### Manajemen sesi ###

Hal ini memungkinkan Anda untuk mengelola cara di mana Session Management sedang dilakukan untuk konteks. Setelah memilih jenis metode manajemen sesi, pilihan yang perlu dikonfigurasi bergantung pada metode manajemen sesi.

#### Manajemen Sesi Berbasis Cookie ####

Tidak ada konfigurasi yang diperlukan untuk metode manajemen sesi ini. Baca [more][]...

#### Manajemen Sesi Otentikasi HTTP ####

Tidak diperlukan konfigurasi untuk metode manajemen sesi ini. Baca [more][more 1]...

### Pengguna ###

Hal ini memungkinkan Anda untuk mengkonfigurasi satu set pengguna yang dapat digunakan untuk berbagai tindakan lain seluruh aplikasi.

Bagian kredensial pengguna tergantung pada metode otentikasi yang dikonfigurasi untuk konteks.

## Regex URL ##

Dalam *Sertakan dalam\**, *Kecualikan dari\** panel dan *Log in / out indikator* dari *Otentikasi* panel, Anda dapat memasukkan ekspresi reguler untuk menentukan URL yang dikecualikan. Sementara Anda bisa melepaskan satu karakter meta dengan garis miring terbalik, Anda juga bisa menggunakan **\\Q...\\E** urutan pelarian. Semua karakter antara **\\Q** dan **\\E** dinterpretasikan sebagai karakter literal. Contohnya \\Q\*\\d+\*\\E sesuai dengan teks literal \*\\d+\*. Urutan pelarian ini digunakan pada ZAP ketika anda mengecualikan URL melalui beberapa menu konteks.
**catatan:** Jika URL anda berisi "\\E", maka anda harus melakukan langkah-langkah berikut saat menggunakan **\\Q...\\E** urutan pelarian:

 *  Buka urutan pelarian
 *  Tutup urutan pelarian sebelum "karakter"\\E
 *  Melarikan diri dari garis miring terbalik
 *  Buka setelah urutan keluar lainnya "\\E";
 *  Melarikan diri dari garis miring terbalik.


Contoh: subdomain.example.com/path?a=**\\E**& amp; moredata = 2 seharusnya muncul sebagai *\\Qsubdomain.example.com/path?a=\\E***\\\\E***\\Q&moredata=2\\E*

## Diakses via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiTlmenuFile" rel="nofollow">Menu File tingkat atas</a></td>
   <td>'Properties...' menu item</td>
  </tr> 
 </tbody>
</table>

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk ikhtisar antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsDialogs" rel="nofollow">Dialog</a></td>
   <td>untuk rincian dariuntuk rincian dialog atau popup dialog atau popup </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsAuthentication" rel="nofollow">Otentikasi</a></td>
   <td>untuk Ikhtisar otentikasi </td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsSessionManagement" rel="nofollow">Sesi manajemen</a></td>
   <td>untuk ikhtisar sesi manajemen </td>
  </tr> 
 </tbody>
</table>


[contexts]: HelpStartConceptsContexts
[Sesi struktur konteks layar]: HelpUiDialogsSessionContext-struct
[pemindaian aktif]: HelpStartConceptsAscan
[Layar Otentikasi Sesi Konteks]: HelpUiDialogsSessionContext-auth
[more]: HelpStartConceptsSessionManagement#cbsm
[more 1]: HelpStartConceptsSessionManagement#hasm