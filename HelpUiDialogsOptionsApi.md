# Pilihan layar API #

Layar ini memungkinkan anda untuk mengkonfigurasi [API][] pilihan:

### Aktifkan ###

Jika itu diaktifkan maka API tersedia untuk semua mesin yang dapat menggunakan ZAP sebagai proxy.


### UI diaktifkan ###

Jika diaktifkan maka UI Web API tersedia untuk semua mesin yang mampu menggunakan ZAP sebagai proxy. Untuk mengakses UI Web API arahkan browser anda ke host dan port yang sedang didengarkan ZAP.


### Hanya aman ###

Jika diaktifkan maka API hanya tersedia melalui HTTPS. Jika tidak maka akan tersedia melalui keduanya HTTP dan HTTPS.


### Kunci API ###

Kunci yang harus ditentukan pada semua 'tindakan' API dan juga beberapa operasi 'lainnya'.
Kunci API digunakan untuk mencegah situs berbahaya yang mengakses API ZAP.
Sangat disarankan agar anda menetapkan kunci kecuali jika anda menggunakan ZAP di lingkungan yang benar-benar terisolasi.


### Alamat diizinkan menggunakan API ###

Secara default hanya mesin ZAP yang sedang berjalan yang mampu mengakses API ZAP.
Anda dapat mengizinkan mesin lain untuk mengakses API dengan menambahkan pola regex yang sesuai.
Anda hanya perlu menambahkan alamat ip yang anda percaya.
Perhatikan bahwa API ZAP juga sekarang memeriksa header host, jadi itu juga harus menjadi salah satu alamat yang diizinkan.

### Nonaktifkan Kunci API ###

Memilih opsi ini menonaktifkan tombol API.
Ini tidak direkomendasikan kecuali jika anda menggunakan ZAP di lingkungan yang benar-benar terisolasi, karena dapat memungkinkan situs berbahaya mengakses API ZAP.

### Jangan memerlukan kunci API untuk pengoperasian yang aman ###

Jika diaktifkan maka kunci API itu tidak diperlukan untuk tampilan atau operasi lain yang dianggap 'aman', dengan kata lain operasi yang tidak membuat perubahan pada ZAP. Namun operasi seperti itu memberi akses ke data ZAP seperti jalur peringatan, pesan, dan berkas jalur sistem. Mereka juga dapat digunakan pada aplikasi web untuk mendeteksi keberadaan ZAP.

### Laporkan kesalahan izin melalui API ###

Jika diaktifkan maka ZAP akan melaporkan kesalahan izin melalui API, yang dapat digunakan oleh aplikasi web untuk mendeteksi keberadaan ZAP. Ini bukanlah masalah serius di lingkungan yang aman namun jika anda menggunakan ZAP ini terhadap situs yang berpotensi kejahatan maka anda tidak boleh mengaktifkannya.

### Laporkan detail kesalahan melalui API ###

Jika pilihan ini dipilih maka akan lebih banyak rincian kesalahan yang dikembalikan melalui API.
Ini tidak dapat direkomendasikan kecuali untuk tujuan debugging karena pesan kesalahan ini bisa membocorkan informasi ke situs yang berbahaya.
Perhatikan bahwa rincian kesalahan penuh ini selalu ditulis pada berkas ZAP log.

### Kunci API Isi Otomatis di UI API ###

Jika pilihan ini dipilih maka kunci API itu secara otomatis disertakan dalam UI API.
Ini tidak direkomendasikan kecuali jika anda menggunakan ZAP di lingkungan yang benar-benar terisolasi, karena memungkinkan situs yang berbahaya untuk mengakses Kunci API ZAP.


### Aktifkan JSONP ###

Memilih pilihan ini memungkinkan format JSONP.
Ini dapat berguna untuk beberapa aplikasi, tapi secara umum tidak disarankan karena akan meningkatkan daerah permukaan serangan ZAP, yaitu fitur yang dapat disalahgunakan oleh situs yang jahat.
Jika JSONP itu diaktifkan maka semua operasi API yang menggunakan JSONP (termasuk tampilan) akan membutuhkan kunci API untuk mencegah situs berbahaya yang mengakses informasi sensitif yang dikelola oleh ZAP, seperti kunci sesi.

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
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Dialog pilihan</a></td>
   <td>untuk rincian layar dialog pilih opsi lainnya</td>
  </tr> 
 </tbody>
</table>


[API]: HelpStartConceptsApi