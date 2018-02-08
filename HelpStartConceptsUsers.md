# Pengguna #

Pengguna adalah representasi ZAP dari pengguna situs web/webapps. Mereka membiarkan tindakan-tindakan tertentu yang harus dilakukan dari sudut pandang yang pengguna webapps. Untuk setiap **[Konteks][]**, satu set Pengguna dapat didefinisikan, yang kemudian dapat digunakan dalam tindakan terkait dengan konteks. Paling umum, selama berbagai pemindaian pesan permintaan dapat dikirim dari sudut pandang Pengguna.

Konsep Pengguna sangat terkait dengan konsep [Manajemen Sesi][] dan [Otentikasi][]. Ketika Pengguna pertama digunakan di suatu tempat di ZAP, otentikasi dilakukan (menurut Metode Otentikasi yang ditetapkan untuk Konteks) dan Sesi dibuat dan dikonfigurasi untuk pengguna ini (menurut Sesi Manajemen didefinisikan untuk Konteks). Setelah itu, permintaan yang dikirim dari sudut pandang Pengguna yang dimodifikasi (jika diperlukan) dan dikirim dalam seperti web server, mengidentifikasi mereka sebagai yang dikirim oleh dikonfirmasi webapp/web pengguna. Jika kapan pesan dikirim dari perspektif Pengguna dan respon yang diterima tampaknya yang tidak berkepentingan (seperti yang diidentifikasi menggunakan *Login* dan *Login Out* [Otentikasi indikator][Otentikasi]), baru otentikasi dilakukan dan Sesi diperbarui sesuai.

Dalam rangka untuk melakukan otentikasi pengguna pada website / dalam webapp, Metode Otentikasi yang mendefinisikan bagaimana otentikasi dilakukan (proses), sedangkan kredensial yang diperlukan (yang tepat pengidentifikasi) tergantung pada pengguna, jadi, di ZAP, mereka dikonfigurasi Pengguna.

## Dikonfigurasi via ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts#users" rel="nofollow">Sesi Konteks Dialog</a></td> 
   <td></td> 
  </tr> 
 </tbody>
</table>

## Lihat juga ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="https://youtu.be/cR4gw-cPZOA" rel="nofollow">Tutorial Youtube</a></td> 
   <td>otentikasi, Sesi Manajemen dan Pengguna fitur Manajemen ZAP [link eksternal ke https://youtu.be/cR4gw-cPZOA].</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsAuthentication" rel="nofollow">Otentikasi Gambaran</a></td> 
   <td>untuk gambaran Otentikasi di ZAP</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">UI Gambaran</a></td> 
   <td>untuk gambaran dari antarmuka pengguna</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Fitur</a></td> 
   <td>ditawarkan oleh ZAP</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Sesi</a></td> 
   <td>untuk gambaran dari Sesi Properti</td> 
  </tr> 
 </tbody>
</table>


[Konteks]: HelpStartConceptsContexts
[Manajemen Sesi]: HelpStartConceptsSessionManagement
[Otentikasi]: HelpStartConceptsAuthentication