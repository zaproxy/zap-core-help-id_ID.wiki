# Scan aktif situs #

Tab aktif scan memungkinkan kamu untuk melakukan [aktif scan][].

'Memindai tombol kebijakan manager' ![equalizer.png][] menunjukkan [Pindai pengelola kebijakan][] dialog yang memungkinkan untuk konfigurasi [kebijakan pemindaian][].

Meluncurkan tombol pemindaian baru [Dialog pemindaian aktif][] yang memungkinkan anda untuk menentukan dengan tepat apa yang harus dipindai.

Toolbar menyediakan sebuah set tombol-tombol yang memungkinkan anda untuk memulai, menghentikan, menjeda dan melanjutkan pemindaian yang dipilih.
Sebuah progress bar menunjukkan seberapa jauh scan dari situs yang dipilih telah berkembang.
Nilai 'Pemindai saat ini' menunjukkan berapa banyak pemindaian yang aktif saat ini - mengambang di atas nilai ini akan menampilkan daftar situs yang dipindai didalam popup.
'Scan menunjukkan kemajuan rincian' tombol ![system-monitor.png][] meluncurkan [Pemindaian kemajuan dialog][] yang memungkinkan anda untuk melihat rincian tentang peraturan yang berjalan, melewati aturan individu dan melihat grafik tanggapan.

## Tekan pilihan kanan ##

Mengklik kanan pada sebuah node akan memunculkan menu yang memungkinkan anda untuk:

### Keluarkan dari ###

Menu ini memiliki beberapa submenu berikut:

#### Proxy ####

Ini akan mengecualikan node yang dipilih dari proxy. Mereka masih akan di proksi melalui ZAP tapi tidak akan ditampilkan di setiap tab.
Hal ini dapat digunakan untuk mengabaikan URL yang anda tahu adalah tidak relevan untuk sistem anda saat pengujian.
Simpul bisa dimasukkan lagi melalui [Properti sesi][] dialog

#### Pemindai ####

Ini akan mencegah agar simpul yang dipilih tidak aktif dipindai.
Simpul bisa dimasukkan lagi melalui [Properti sesi][] dialog

#### Laba-laba ####

Ini akan mencegah simpul yang dipilih agar tidak dijelajahi.
Simpul bisa dimasukkan lagi melalui [Properti sesi][] dialog

### Kirim ulang... ###

Ini akan memunculkan [Kirim ulang dialog][] yang memungkinkan anda untuk mengirim ulang permintaan tersebut setelah melakukan setiap perubahan yang anda inginkan.

### Peringatan Baru... ###

Ini akan memunculkan [Menambahkan dialog lampiran][] yang memungkinkan anda untuk merekam yang baru secara manual [waspada][] melawan permintaan ini.

### Tampilkan di tab situs ###

Ini akan menampilkan pesan yang dipilih di [Tab situs][].

### Tampilan dalam Browser ###

Ini akan membuka URL simpul yang dipilih di browser bawaan anda.

## Melihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Peninjauan UI</a></td>
   <td>untuk peninjauan antara pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsAscan" rel="nofollow">Pilihan aktif scan layar</a></td>
   <td>untuk rincian konfigurasi pemindaian aktif</td>
  </tr> 
 </tbody>
</table>


[aktif scan]: HelpStartConceptsAscan
[equalizer.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/equalizer.png
[Pindai pengelola kebijakan]: HelpUiDialogsScanpolicymgr
[kebijakan pemindaian]: HelpStartConceptsScanpolicy
[Dialog pemindaian aktif]: HelpUiDialogsAdvascan
[system-monitor.png]: https://github.com/zaproxy/zap-core-help/wiki/images/fugue/system-monitor.png
[Pemindaian kemajuan dialog]: HelpUiDialogsScanprogress
[Properti sesi]: HelpUiDialogsSessionSessprop
[Kirim ulang dialog]: HelpUiDialogsResend
[Menambahkan dialog lampiran]: HelpUiDialogsAddalert
[waspada]: HelpStartConceptsAlerts
[Tab situs]: HelpUiTabsSites