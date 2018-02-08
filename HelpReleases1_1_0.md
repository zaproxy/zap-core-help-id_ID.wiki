# Rilis 1.3.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## Perubahan yang signifikan: ##

### Rebranding OWASP ###

ZAP sudah diterima sebagai proyek OWASP.
Its homepage is now: https://www.owasp.org/index.php/OWASP\_Zed\_Attack\_Proxy\_Project

### Kasar ###

Kemampuan untuk mengacak file dan direktori berdasarkan kode dari proyek DirBuster OWASP.
Tab Kasar yang baru menunjukkan file dan direktori yang ditemukan.

### Port Scan ###

Kemampuan untuk memindai port situs.
Tab Port Scan baru menunjukkan port yang ditemukan.

### Scan Aktif situs ###

Yang baru [Scan Aktif situs][] menunjukkan permintaan dan respon sebagai hasil dari memindai situs aktif.

### Url laba-laba ###

Itu [Url laba-laba][] sekarang memungkinkan anda untuk melanjutkan menggunakan ZAP saat menjelajah situs.
Anda juga bisa berhenti sebentar dan lanjut menjelajah.

### Dukungan kartu pintar ###

Dukungan kartu pintar telah ditambahkan bersama proyek Andiparos.
Perangkat kartu pintar berikut sudah diuji pada Windows:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Menjaga</td>
   <td>Aladdin eToken</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>Aladdin eToken Pro</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Omnikey</td>
   <td>Omnikey 3121</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>CardMan 6121</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Gemalto</td>
   <td>Reflex 20 V2</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td></td>
   <td>Swiss Stick</td>
  </tr> 
 </tbody>
</table>

Perangkat smartcad berikut ini dilaporkan bekerja:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Omnikey</td>
   <td>CardMan 4040</td>
  </tr> 
 </tbody>
</table>

### Menu tempuhan ###

Yang baru [Tab situs][] klik kanan 'Attack' menu memungkinkan anda untuk mulai bergai scan.

### Internasionalisasi ###

Semua tab utama dan sekarang memiliki item menu yang sudah diinternasionalkan.

### Lokalisasi ###

Dukungan untuk bahasan berikut yang dibangun ke dalam versi ini:

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Inggris</td>
   <td>Mengatur ulang bahasa</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Brazil portugiss</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Jerman</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Polandia</td>
   <td></td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Spanyol</td>
   <td></td>
  </tr> 
 </tbody>
</table>

### Arah Tulisan Bahasa ###

Pada awal memulai anda akan diminta untuk memilih bahasa untuk digunakan.
Bahasa baru secara otomatis terdeteksi oleh kehadiran file dengan nama bentuk Pesan\_<locale>.properties dalam direktori ZAP.

## Perubahan kecil: ##

### Menonaktifkan plugin 'file default' ###

Plugin yang mendeteksi file default secara efektif dibuat berlebihan oleh pemindai kasar yang baru.
Ini karena itu sudah dinonaktifkan.

### Ringkasan pemindaian ###

Hitungan jumlah dan jenis pemindaian saat ini ditampilkan sekarang [footer][].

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


[Scan Aktif situs]: HelpUiTabsAscan
[Url laba-laba]: HelpUiTabsSpider
[Tab situs]: HelpUiTabsSites
[footer]: HelpUiFooter