# Pilihan Tampilan Layar #

Tampilan layar memungkinkan anda untuk menyusun:

### Gambar ###

Jika ZAP memproses gambar.

### Tampilan permintaan MENGHUBUNGKAN (lokal) ###

Jika permintaan MENGHUBUNGKAN HTTP diterima oleh [Proxy lokal][] harus bertahan dalam arus [sidang][] dan ditampilkan dalam [Tab riwayat][]. Kesalahan-nya adalah tidak menunjukkan permintaan tersebut, mereka biasanya terjadi (dalam persiapan untuk TLS/SSL, WebSocket... sambungan) dan, kecuali memeriksa perilaku aplikasi lanngganan, tidak banyak menarik (biasanya).

### Tampilan ###

Tata letak 3 panel utama.
Pilihan berikut tersedia:

 *  Maksimalkan tab kiri (situs) - panel 'pohon' yang berisi tab situs meluas untuk sepanjang sisi kiri. Ini akan mengurangi jumlah ruang yang tersedia untuk panel 'informasi'.
 *  Maksimalkan tab bawah (Riwayat dll)- panel 'informasi' meluas untuk panjang penuh dari bawah. Ini akan mengurangi jumlah ruang yang tersedia untuk panel 'pohon.
 *  Tata letak penuh - tab yang dipilih memakan layar penuh. ini berguna ketika menggunakan ZAP pada layar kecil.

### Posisi panel tanggapan ###

Memungkinkan untuk mengkonfigurasi posisi tab tanggapan sehubungan dengan tab permintaan.
Pilihan tersebut tersedia:

 *  Tab bedampingan - tab permintaan dan tanggapan yang berdampingan. Hal ini meningkatkan informasi yang dapat ditampilkan tetapi berarti anda tidak dapat melihat tentang keduanya permintaan dan tanggapan pada waktu yang sama.
 *  Panel Bersebelahan - Permintaan panel ditampilkan di sebelah kiri panel tanggapan. Hal ini meningkatkan informasi yang dapat ditampilkan tetapi berarti anda bisa melihat keduanya permintaan dan tanggapan pada waktu yang sama.
 *  Permintaan yang ditunjukkan di atas tanggapan - panel permintaan ditampilkan di atas panel tanggapan. Hal ini mengurangi informasi yang dapat ditampilkan tapi berarti anda dapat melihat kedua permintaan dan tanggapan pada waktu yang sama.

Pilihan posisi panel tanggapan tidak berlaku bila pilihan tampilan diatur ke tata letak penuh.

### Tampilkan tombol istirahat ###

Lokasi tombol istirahat.

### Permintaan besar melihat ukuran min ###

Ukuran minimum dari permintaan badan dalam byte di mana sebuah titik 'besar permintaan badan' pesan akan ditampilkan bukan dari badan yang sebenarnya.
Hal ini untuk mencegah tubuh yang sangat besar agar tidak memperlambat UI.
Menetapkan nilai untuk -1 ini akan menghasilkan permintaan yang selalu ditampilkan tidak peduli seberapa besar itu.

### Tanggapan besar melihat ukuran min ###

Ukuran minimum tubuh tanggapan dalam satuan byte di mana pesan 'respon tubuh besar' akan ditampilkan daripada tubuh yang sebenarnya.
Hal ini untuk mencegah tubuh yang sangat besar agar tidak memperlambat UI.
Menetapkan nilai untuk -1 ini akan menghasilkan tanggapan yang selalu ditampilkan tidak peduli seberapa besar itu.

### Pilihan tab hasil cap waktu ###

Setelah anda telah diaktifkan cap waktu pada tab output anda dapat mengkonfigurasi format yang anda ingin agar cap waktu tersebut itu muncul. Pilih format yang telah ditentukan sebelumnya dari daftar drop-down atau masukkan salah satu pilihan Anda sendiri. Format berbasis java FormatTanggalSederhana. Setelah memilih atau memasukkan format cap waktu jika Anda menekan enter contoh di sebelah kanan akan diperbarui untuk mencerminkan pilihan Anda. Jika ZAP tidak dapat menggunakan format yang telah Anda masukkan maka contoh ditampilkan berdasarkan pada format Default.

<table> 
 <tbody>
  <tr> 
   <td> Panjang &amp; Default </td> 
   <td> tttt-BB-hh JJ:mm:dd </td> 
  </tr> 
  <tr> 
   <td> ISO8601 </td> 
   <td> tttt-BB-hh'T'JJ:mm:ddZ </td> 
  </tr> 
  <tr> 
   <td> Hanya waktu </td> 
   <td> JJ:mm:dd </td> 
  </tr> 
 </tbody>
</table>

### Ukuran huruf ###

Ukuran teks default yang digunakan untuk tampilan ZAP. Jika Anda mengaturnya ke -1 maka ukuran default sistem akan digunakan.
Bidang 'Contoh Font' akan menunjukkan seberapa besar teks default akan muncul.
Pengaturan ini hanya akan berlaku saat ZAP di-restart.

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk ikhtisar antarmuka pengguna.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsOptions" rel="nofollow">Dialog pilihan</a></td>
   <td>untuk rincian layar dialog pilihan lainnya.</td>
  </tr> 
 </tbody>
</table>

## Tautan luar ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="https://docs.oracle.com/javase/8/docs/api/java/text/SimpleDateFormat.html" rel="nofollow">Rincian Java FormatTanggalSederhana</a></td>
  </tr> 
 </tbody>
</table>


[Proxy lokal]: HelpUiDialogsOptionsLocalproxy
[sidang]: HelpUiTlmenuFile
[Tab riwayat]: HelpUiTabsHistory