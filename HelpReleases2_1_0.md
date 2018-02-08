# Rilis 1.3.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## Perubahan kecil: ##

### Edisi 355: Memungkinkan posisi Fuzzing ###

### Edisi 475: Sesi Http cookie kustom nilai ###

### Isu 484: Periksa versi jawa di zap.sh ###

### Isu 496: Memungkinkan untuk melihat permintaan dan tanggapan pada waktu yang sama dijendela utama ###

### Isu 505: Http sesi API implementasi ###

### Isu 515: Mengubah pegaya untuk memamfaat beban secara otomatis ###

### Isu 516: Perubahan pegaya pada kunci pesan untuk memiliki awalan yang unik ###

### Isu 518: Menambahkan dukungan OData ###

### Isu 537: Pilihan untuk menguatkan mencari berkas/sumber dengan ekstensi ditetapkan pengguna ###

### Isu 538: Membiarkan baris tidak berurutan untuk dipilih dalam riwayat log ###

### Isu 542: jelajahi api - jendela prompt untuk mengaktifkan ###

### Isu 551: Tambahkan csrfmidlewaretoken kedaftar daeufult anti csrf token ###

### Membuat ZapPortNumberSpinner sebuah subkelas dari ZapNumberSpinner ###

### Isu 553: Menambahkan pilihan untuk filter menurut cakupan ###

### Isu 561: Copy URL klik kanan pilihan ###

### Isu 566: Kelas abstrak untuk membuat popup generik ###

### Isu 568: Mengizinkan ekstensi untuk dijalankan dibaris perintah ###

### Isu 569: Membiarkan laba-laba scan dimulai tanpa kunjungan sebelumnya ###

### Isu 587: Meningkatkan ke JBroFuzz 2.5 ###

### Isu 592: Jangan menampilkan menu utama pop up jika tidak muncul item menu pop up ###

### Isu 597: Menunjukkan "penulis' pada halaman add-on yang tersedia (''Makrketplace''tab) ###

### Isu 602: Mengizinkan untuk (secara eksplisit) memilih jenis file saat mengekspor URL ke file ###

### Isu 605: Kekuatan penyadap melalui header ###

### Isu 621: Menangani permintaan ke proxy URL (dan menghasilkan berkas PAC) ###

### Isu 638: Sesi persit dan snapshot sebagai ganti daripada menyimpannya ###

## Perbaikan Bug: ##

### Isu 150: Jawa.io.IOException di org.owasp.jbrofuzz.system.logger.chekOrCreateDirs ###

### Isu 205: Pilihan yang sebelumnya disimpan (Toolbar) tidak diatur pada awal ketika ''Meminta kredensial proxy pada star up'' dicentang. ###

### Isu 317: Bergerak (atau melindungi) tombol 'Bin' ###

### Edisi 452: API - Matikan secara asinkron ###

### Isu 488: Fuzz kategori yang tersedia untuk kategori default tidak diperbaharui setelah menginstal/mencopot instalasi add-on (dengan file fuzz) ###

### Isu 490: Mengembalikan otentikasi ulang hanay akan bekerja pada pemindai aktif ###

### Isu 499: NullPointerException sementara mencopot pemasangan add-on dengan editor permintaan manual ###

### Isu 500: NullPointerException sementara mencopot pemasangan secara manual instal add-on ###

### Isu 501: Extensionfactory membuat referensi untuk docopot (dengan ekstensi) ###

### Isu 502: Add-on yang diinstal secara manual tidak akan tetap diinstal ###

### Isu 504: tabel add-on terpasang tidak dapat diperbarui setelah secara manual menginstal add-on ###

### Isu 507: Quick start tab tidak memiliki panel gulir ###

### Isu 508: Beberapa add-on tidak membuka semua komponennya saat dicopot pemasangannya ###

### Isu 509: Menghapus add-on ResourceBundle ketika add-on dicopot pemasangannya ###

### Isu 510: Menghapus add-on HelpSet ketika add-on dicopopt pemasangannya ###

### Isu 511: Mengizinkan add-on untuk menghapus label status footer ###

### Isu 512: Memungkinkan untuk menghapus footer status label yang ditamhkan oleh ScanPanel ###

### Isu 513: Label status footer tidak akan segera ditampilkan saat add-on dipasang ###

### Isu 514: Paksa pencarian label footer masih menggunakan ikon kunci pas ###

### Isu 517: Add-on ditambahkan untuk ''utama'' kelas loader diintasl ###

### Isu 520: MissingResourceException ketika menghasilkan laporan ''Tanda'' ###

### Otentikasi host digunakan meskipun dinonaktifkan ###

### Isu 525: Laporan / ekspor semua URL ke file...''gagal ###

### Isu 528: Dialog progres scan dapat menunjukkan kamajuan negatif sekali ###

### Isu 533: Port Default 80 dan 433 ditambahkan ke situs di pohon situs ###

### Isu 540: Tab kerja maksimal disembunyikan saat posisi tab respon berubah ###

### Isu 548: Diff pesan ditambahkan ke dialog ''Diff'' ###

### Isu 549: Diff item menu diaktifkan ketika simpul akar pohon ''situs'' dan sebuah node anak dipilih ###

### Isu 550: Fuzzer - Buffer Overflow berhenti karena java.sql.SQLException: pengecualian data: tali data, tepat pemotongan ###

### Isu 558: Auto penandaan rusak ###

### Isu 564: Pemindai aktif bisa digunakan jika dependensi digunakan ###

### Isu 565: Marketplace: unduhan tidak akanmenggunakan proxy upstream yang dikonfigurasi ###

### Isu 567: Ejaan kesalahan ###

### Isu 574: Spider gagal ketika diipanggil melalui API ###

### Isu 579: Beberapa target(membangun) salah bergqantung pada platrform standar pengkodean ###

### Isu 582: NullPointerException saat membuka sesi dalam mode daemon ###

### Isu 583: NullPointerException sementara mengelola sesi dalam mode daemon ''WebSockets'' add-on dipasang ###

### Isu 588: ExtensionHistory.historyldToref harus dibersihkan ketika mengubah sesi ###

### Isu 593: Quick start mungkin memulai pemindaian aktif sebelum menungga spider selesai ###

### Isu 614: sensionFixation label salah ###

### Isu 616: Spider menangani masalah bentuk tindakan yang mengandung pecahan (\#) ###

### NullPointerException saat menjelajah sebuah konten ###

### Isu 622: Proxy lokal mempu dengan benar mendeteksi permintaan untuk dirinya endri ###

### Isu 626: Scrool bar bidang teks peringatan adalah selalu bagian bawah ###

### Isu 627: Mengizinkan add-on untuk menghapus alat utama bar tobol/pemisah ###

### Isu 628: Mengizinkan add-on untuk menghapus API terdaftar ###

### Isu 632: Meminta editor dialog manual (HTTP) mengkonfigurasi bahwa tidak disimpopan dengan benar ###

### Isu 633: Pemindai tag otomatis ditampilkan dilabel scan pasif ###

### Isu 634: Pemindai pasif kosong yang ditampilkan ditabel pasif ###

## Melihat juga ##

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