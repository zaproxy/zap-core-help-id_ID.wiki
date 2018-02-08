# Pilihan periksa layar pembaruan #

Layar ini memungkinkan anda untuk mengkonfigurasiapaqkah ZAP melihat untuk memeriksa untuk meleihat apakah anda sedang menjalankan versi baru saat dimulai, dan jika demikian apa yang anda lakukan.

### Periksa pembaruan saat distartup ###

Jika dipilih maka ZAP secara otomatis memeriksa pembaruan keseluruhan aplikasi dan semua yang ditambahkan saat dijalankan.
Sangat disarankan anda mencentang kontak ini.
Jika karena alasan apapun anda memilih untuk tidak maka anda harus sering memeriksa pembaruan secara manual.
ZAP hanya akan membuat satu permintaan, dan satu satunya informasi yang disertakanakan menjadi versi terbaru yangakan anda gunakan.

### Unduh rilis ZAP secara otomatis ###

Jika dipilih maka ZAP secara otomatis mengunduhrilis ZAP baru saat tersedia dan meminta anda untuk menginstalnya.

### Intasl pembaruan secara otomatis untuk anda telah menginstal pegaya ###

Jika dipilih kemudian ZAP akan secara otomatis mengunduh dan menginstal pembaruan untuk pegaya anda yang telah terinstal.

### Secara otomatis mengistal pembaruan kopian aturan aturan yang telan anda instal ###

Jika dipilih kemudian ZAp akan secara otomatis mengunduh dan menginstal pembaruan untuk pegaya anda yang telah terinstal.
Ini adalah subset dari sel lengkap menginstal pegaya.

### Laporkan pegaya kualitas rilis baru ###

Jika dipilih kemudian ZAP akan memberi tahu anda jika dan ketik semua pegaya dipomosikan untuk 'rilis' kualitas.
Pegaya ini akan sudah benar benar diuji dan ditinjau, dan anda dapat yakin mereka adalah kualitas tertinggi.

### Laporan baru beta kuliats pegaya ###

Jika dipilih kemudian ZAP akan memberi tahu anda jika dan ketik semua pegaya dipromosikan untuk 'rilis' kualitas.
Pegaya ini akan telah di uji dan ditinjau, dan dianggap menjadi kualitas yang wajar dan kebanyakan cocok untuk tujuan.
Namun mereka mungkin tidak lengkap atau membutuhlan lebih lanjut pengujian.
Beberpa pegaya yang disertakan dengan ZAP secara deafult adalah masih pada beta tingkat.

### Laporan baru alpha kualitas pegaya ###

Jika dipilih kemudian ZAP akan memberitahu anda jika dan ketik semua pegaya dipromosikan untuk 'rilis' kualitas.
Pegaya ini akan ditinjau dan biasanyapada tahap awal pengembangan.
Mereka mungkin tidak lengkap, mengandung masalah signifikan atau menyebabkan masalah stabilitas.

### Tambahkan direktori ###

ZAP akan memulai semua add-on dari [deafult`plugin`direktori][deafult_plugin_direktori].
Anda juga dapat menambahkan direktori add-on tambahkan sebanyak yang anda butuhkan dengan menambahkan mereka di sini.
Hal ini dapat sangat berguna ketika menjalankan beberpa contoh ZAP pada satu mesin, misalnya dilingkungan CI.
Anda dapat kemudian hanya mengunduh pegaya baru atau diuperbarui sekali dan segera berbagi antara beberapa contoh.
Pegaya yang diunduh kedalam direktori bersama hanya akan ditambahkan kekasus ZAP baru, tidak untuk orqang orang yang sudah berjalan, dengan pengecualian contoh yang benar benar diunduh.

### Unduh direktori ###

Ini adalah direktori ZAP yang akan mengunduh add-on atau yang diperbarui.
Secara deafult, itu akan menjadi direktori lokal, tetapi anda juga dapat memilioh salah satu direktori bersama sebagai contoh ZAP ini dapat menulis untk itu.
ZAP ini hanya kaan bergerqak pegaya ke direktori bersama setelah mereka sepenuhnya diunduh, sehingga kasus ZAP lain tidak mencoba untuk memuat add-on tidak lengkap.

## Melihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk ikhtisar antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Dioalog pilihan</a></td>
   <td>untuk rincian lauyar dialog opsi lainnya</td>
  </tr> 
 </tbody>
</table>


[deafult_plugin_direktori]: HelpStartConceptsAddons