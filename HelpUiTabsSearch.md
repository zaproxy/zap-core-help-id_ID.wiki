# Tab pencarian #

Tab Pencarian memungkinkan Anda untuk mencari ekspresi reguler di semua URL, permintaan, tanggapan, header dan fungsi lainnya yang disediakan oleh add-on.

Masukkan ekspresi reguler yang ingin Anda cari di kotak pencarian dan tekan kembali atau klik pada tombol pencarian: ![049.png][]

Tarik ke bawah memungkinkan Anda memilih apakah akan mencari di seluruh URL, permintaan, tanggapan atau semuanya.

Semua URL, permintaan atau tanggapan yang berisi pola pencarian akan ditampilkan di tab.
anda mungkin merasa berguna untuk menambahkan. \* Ke istilah pencarian anda - ini akan memberi anda lebih banyak konteks misalnya kata sandi.\*

Anda bisa menggunakan <0 /> Berikutnya dan <1 /> Sebelumnya tombol untuk melihat istilah penelusuran yang ditemukan di [ Permintaan dan ][Permintaan dan][ tab Respon .
][tab Respon .]

[Anda juga bisa langsung menuju contoh tertentu dengan mengklik baris yang relevan di daftar hasil.][tab Respon .]

[Menu klik kanan

Mengklik kanan pada sebuah node akan memunculkan menu yang memungkinkan Anda untuk:

Serang

Menu Attack memiliki beberapa submenu berikut:

Scan Aktif...

Ini akan meluncurkan ][tab Respon .][Dialog pemindaian aktif][] yang memungkinkan Anda untuk memulai sebuah [aktif scan][] dengan titik awal sesuai dengan permintaan yang Anda pilih.


#### Laba-laba... ####

Ini akan meluncurkan [Dialog laba-laba][] yang memungkinkan Anda untuk memulai [laba-laba][] dengan titik awal sesuai dengan permintaan yang Anda pilih.


### Sertakan dalam Konteks ###

Dengan menu ini Anda dapat memasukkan node yang dipilih dan semua bawahannya di tempat yang ditentukan [konteks][].
Anda juga memiliki pilihan untuk membuat konteks baru.
Itu [Konteks Sesi][] dialog akan ditampilkan untuk memungkinkan Anda melakukan perubahan tambahan.

### Kecualikan dari Konteks ###

Dengan menu ini Anda dapat mengecualikan simpul yang dipilih dan semua bawahannya dari yang ditentukan [konteks][].
Itu [Konteks Sesi][] dialog akan ditampilkan untuk memungkinkan Anda melakukan perubahan tambahan.

### Tandai sebagai konteks ###

Menu ini memiliki beberapa submenu untuk masing-masing [konteks][] Anda telah mendefinisikan:

#### *Nama konteks* Permintaan Login Auth Form berbasis ####

Ini mengidentifikasi simpul yang ditentukan sebagai permintaan masuk untuk konteks yang ditentukan.
Anda mungkin hanya memiliki satu simpul yang diidentifikasi seperti itu dalam satu konteks.
Itu [Otentikasi Konteks Sesi][] layar akan ditampilkan untuk memungkinkan Anda melakukan perubahan tambahan.

#### *Nama konteks* Data digerakkan node ####

Ini mengidentifikasi node yang ditentukan sebagai [Konten yang digerakkan data][] untuk konteks yang ditentukan.
Itu [Konteks sesi struktur][] layar akan ditampilkan untuk memungkinkan anda untuk melakukan perubahan tambahan.

### Keluarkan dari ###

Menu ini memiliki beberapa submenu berikut:

#### Proxy ####

Ini akan mengecualikan node yang dipilih dari proxy. Mereka masih akan di proxy via ZAP tapi tidak akan ditampilkan di tab mana pun.
Ini bisa digunakan untuk mengabaikan URL yang Anda tahu tidak relevan dengan sistem yang sedang Anda uji.
Simpul bisa dimasukkan lagi melalui [Properti sesi][] dialog

#### Pemindai ####

Ini akan mencegah agar simpul yang dipilih tidak aktif dipindai.
Simpul bisa dimasukkan lagi melalui [Properti sesi][] dialog

#### Laba-laba ####

Ini akan mencegah simpul yang dipilih agar tidak dijelajahi.
Simpul bisa dimasukkan lagi melalui [Properti Sesi][Properti sesi] dialog

### Kirim ulang... ###

Ini akan memunculkan [Kirim ulang dialog][] yang memungkinkan Anda untuk kirimkan kembali permintaan tersebut setelah melakukan perubahan apa pun yang Anda inginkan.

### Peringatan Baru... ###

Ini akan memunculkan [Menambahkan dialog lampiran][] yang memungkinkan Anda untuk merekam yang baru secara manual [waspada][] melawan permintaan ini.

### Tampilkan di tab riwayat ###

Ini akan menunjukkan simpul yang dipilih di [Riwayat tab][].

### Tampilkan di tab situs ###

Ini akan menampilkan pesan yang dipilih di [Tab situs][].

### Tampilan dalam Browser ###

Ini akan membuka URL simpul yang dipilih di browser default anda.

## Melihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Tinjauan UI</a></td>
   <td>untuk peninjauan antara pengguna</td>
  </tr> 
 </tbody>
</table>


[049.png]: https://github.com/zaproxy/zap-core-help/wiki/images/16/049.png
[Permintaan dan]: HelpUiTabsRequest
[tab Respon .]: HelpUiTabsResponse
[Dialog pemindaian aktif]: HelpUiDialogsAdvascan
[aktif scan]: HelpStartConceptsAscan
[Dialog laba-laba]: HelpUiDialogsSpider
[laba-laba]: HelpStartConceptsSpider
[konteks]: HelpStartConceptsContexts
[Konteks Sesi]: HelpUiDialogsSessionContexts
[Otentikasi Konteks Sesi]: HelpUiDialogsSessionContext-auth
[Konten yang digerakkan data]: HelpStartConceptsDdc
[Konteks sesi struktur]: HelpUiDialogsSessionContext-struct
[Properti sesi]: HelpUiDialogsSessionSessprop
[Kirim ulang dialog]: HelpUiDialogsResend
[Menambahkan dialog lampiran]: HelpUiDialogsAddalert
[waspada]: HelpStartConceptsAlerts
[Riwayat tab]: HelpUiTabsHistory
[Tab situs]: HelpUiTabsSites