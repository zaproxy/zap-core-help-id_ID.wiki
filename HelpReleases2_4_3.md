# Rilis 1.3.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## Perangkat tambahan: ##

 *  Edisi 1576 : Menetapkan jalur elemen URL sebagai 'non struktural'
 *  Fitur request: pilihan untuk menentukan jumlah token yang akan dihasilkan.
 *  Edisi 1768 : Perbarui untuk menggunakan agen-user terbaru
 *  Edisi 1894 : ZAP hanya memindai "User-Agent", "Referer", dan "Host" request header
 *  Edisi 1911 : Cari pesan AJAX spider
 *  Edisi tahun 1913: Lulus semua params di seluruh zap.sh - paket debian
 *  Edisi 1914 : Beberapa daftar add-on
 *  Edisi 1920 : Laporan dari host:gerbang ZAP sedang dalam mode daemon, atau keluar jika tidak bisa
 *  Edisi tahun 1927: Peningkatan: istirahat hanya dalam lingkup URL.
 *  Edisi 1944: Bagan tanggapan per detik dalam kemajuan ascan
 *  Edisi 1953 : Memperolehkan konteks spider melalui ZAP API
 *  Edisi 1962: Menginstal dan memperbarui Pengaya dari baris perintah
 *  Edisi tahun 1975: RC4-SHA SSL cipher suite tidak didukung
 *  Edisi tahun 1980: Menambahkan ZAP CLI ke Docker gambar
 *  Terbitan tahun 1985: Memunculkan dialog Ubah jika pengguna ganda pada baris di AbstractMultipleOptionsBaseTablePanel
 *  Edisi 2009 : Tambahkan Link Online Kehalaman FAQ dan Lembaran
 *  Edisi 2084: Memperingatkan pengguna jika mereka mungkin menggunakan versi usang
 *  Edisi 2086: Permintaan laporan menghitung setiap plugin
 *  Edisi 2088: Dukungan 'update semua' tombol untuk memasang pengaya semua Diperbarui
 *  Edisi 2094: Mendukung '-addoninstallall' opsi baris perintah
 *  Edisi 2102: Memungkinkan laba-laba ajax pilihan harus ditetapkan melalui API

## Perbaikan bug: ##

 *  Edisi 1070: Melanggar adat URL dengan parameter kueri tidak bekerja.
 *  Edisi 1555: SAXParseException sementara menghasilkan laporan
 *  Edisi 1617: ZAP 2.4.0 melempar HeadlessExceptions saat menjalankan dalam modus daemon pada mesin tanpa kepala
 *  Edisi tahun 1877: memperbaiki jalan untuk. ZAP\_JVM.Properties di zap.sh
 *  Edisi tahun 1893: Regresi: tidak dapat menonaktifkan dan mengaktifkan spesifik scanner melalui API
 *  Edisi tahun 1910: API tidak kembali konten dalam diharapkan encoding, pada kesalahan
 *  Edisi tahun 1917: Permintaan dan respon tab tidak skala teks
 *  Edisi tahun 1939: Script - menyimpan masalah pemberdayaan tombol
 *  Edisi tahun 1949: Script dengan tipe hilang mencegah skrip dan template dari dimuat
 *  Edisi tahun 1950: Sambungan tertutup tanpa tanggapan, dengan script otentikasi dengan kesalahan
 *  Edisi tahun 1951: Pengecualian ketika mencoba untuk menambahkan pengguna sebelum loading script otentikasi
 *  Edisi tahun 1960: Dialog aktif Scan mungkin menggunakan scan usang kebijakan
 *  Edisi tahun 1969: Masalah dengan instalasi scanner
 *  Edisi 1970 : Instal tambahan tidak mungkin digantungkan pada saat menginstalnya
 *  Edisi 1973 : Daftar HAR/ yang dikembalikan tidak berisi pesan pengaluhan yang benar
 *  Edisi 1981 : Laba laba tidak mungkin melaporkan jumlah URI yang benar
 *  2005 isu: Aktif pemindaian salah dilakukan pada node saudara kandung
 *  Edisi 2044: Masalah dalam implementasi algoritma Hirschberg's
 *  Edisi 2045: Jangan menyalin konfigurasi lama jika pilihan - dir digunakan
 *  Edisi 2052: Otentikasi perubahan dilakukan melalui API tidak disimpan ke sesi

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpIntro" rel="nofollow">Pengenalan</a></td>
   <td>pengantar ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpReleasesReleases" rel="nofollow">Rilis</a></td>
   <td>set lengkap rilis</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpCredits" rel="nofollow">Kredit</a></td>
   <td>orang-orang dan kelompok-kelompok yang telah membuat rilis ini mungkin</td>
  </tr> 
 </tbody>
</table>