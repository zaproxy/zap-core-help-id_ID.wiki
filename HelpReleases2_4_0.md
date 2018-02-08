# Rilis 1.3.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## Perubahan yang signifikan: ##

### Mode serangan ###

Baru 'SERANGAN' [Modus][] telah ditambahkan - node baru yang masuk [Cakupan][] adalah [pemindai pasif][] segera setelah mereka ditemukan.

### Lanjutan daftar ###

Dialog fuzzing yang benar-benar baru telah diperkenalkan yang memungkinkan banyak titik injeksi diserang pada waktu bersamaan.
Ini mendukung muatan serangan baru termasuk opsi untuk menggunakan skrip untuk menghasilkan muatan serta manipulasi dan analisis pra dan pasca serangan.

### Pindai dialog dengan opsi lanjutan ###

Baru [Scan Aktif][], [Laba-laba][] dan dialog AJAX Spider telah menggantikan meningkatnya jumlah klik kanan 'Attack' pilihan.
Ini memberikan akses mudah ke semua opsi yang paling umum dan secara opsional merupakan pilihan lanjutan yang beragam.

### Kebijakan memindai ###

Baru [Pindai Pengelola Kebijakan][] memungkinkan Anda untuk membuat sebanyak mungkin [Kebijakan Scan][] seperti yang Anda butuhkan
Kebijakan pemindaian menentukan aturan mana yang dijalankan sebagai bagian dari [Scan Aktif][pemindai pasif].
Mereka juga menentukan bagaimana peraturan ini berjalan mempengaruhi berapa banyak permintaan dibuat dan seberapa besar kemungkinan potensi masalah akan ditandai.


### Tab tidak digunakan yang tersembunyi ###

Secara default hanya tab esensial yang sekarang ditampilkan saat ZAP dinyalakan.
Sisa tab yang terungkap ketika mereka sedang digunakan (misalnya untuk laba-laba dan pemindai aktif) atau ketika anda memperlihatkannya melalui tab khusus pada bagian paling kanan dari masing-masing jendela dengan ikon '+' hijau. Tab khusus ini hilang jika tidak ada tab tersembunyi.
Tab dapat ditutup melalui ikon 'x' kecil yang ditunjukkan saat tab dipilih.
Tab bisa juga 'ditempelkan' menggunakan sebuah ikon 'pin' kecil yang juga ditunjukkan ketika tabnya telah dipilih - tab yang ditempelkan akan ditunjukkan ketika ZAP berikutnya dimulai.

### Enabler untuk urutan pemindai tambahan ###

Sebuah kualitas add-on opsional terbaru 'alfa' menambahkan kemampuan untuk pemindaian 'rangkaian' dari halaman web, dengan kata lain halaman yang harus dikunjungi pada sebuah urutan yang ketat pada pesanan untuk bekerja dengan benar.

### Enabler untuk pengujian pengaya kontrol akses ###

Tambahan kualitas 'alpha' opsional menambahkan kemampuan untuk mengotomatisasi banyak aspek pengujian kontrol akses.

### Catatan untuk Pengguna API ###

Perlu diketahui bahwa ID Plugin untuk pemindai External Redirect telah berubah dari 30000 menjadi 20019.

## Daftar lengkap perubahan: ##

 *  Isu 117 : Peningkatan: Membandingkan sesi gerakan perlahan untuk isu otentikasi
 *  Masalah 234 : Dukungan untuk menyamarkan beberapa bagian
 *  Masalah 329 : Peningkatan: Tambahkan dukungan sitemap.xml
 *  Masalah 389 : Aktifkan lingkup teknologi untuk pemindai
 *  Masalah 414 : API: Skrip dukungan
 *  Masalah 445 : SLContextManager.isProviderAvailable() mengembalikan betul sebagai default
 *  Masalah 557 : injeksi SQL negatif palsu
 *  Masalah 642 : Tab output membutuhkan timestamps
 *  Masalah 653 : Menangani pembaharuan lebih baik di Kali Linux
 *  Masalah 704 : ZAP Error: peringatan jabat tangan: unrecognized\_name
 *  Masalah 722 : UI ZAP tidak mengatasi beberapa pemindaian aktif dengan baik
 *  Masalah 883 : Mendukung beberapa pemindaian di API
 *  Masalah 949 : Spider (situs) tidak mengikuti hyperlink dalam dokumen JSON
 *  Masalah 959 : tambahan pembaharuan mungkin mengabaikan perubahan proxy keluar
 *  Masalah 984 : Meningkatkan API ascan untuk mengizinkan metode untuk ditentukan
 *  Masalah 990 : Izinkan untuk menghapus tanda melalui API
 *  Masalah 1151 : Pindai Aktif dalam Lingkup selesai sebelum memindai semua pesan dalam ruang linkup jika beberapa domain tersedia
 *  Masalah 1154 : Tool tip text "Tampilkan nama tab dan ikon tab" IdealFirstBug
 *  Masalah 1175 : Dukung kerangka Konteks
 *  Masalah 1176 : Spider lanjutan pindai dialog
 *  Masalah 1180 : Proxy URL rusak bila ada beberapa tanda tanya
 *  Masalah 1184 : Meningkatkan dukungan untuk IBM JDK
 *  Masalah 1207 : AScan API - Mengubah tampilan "pemindai" untuk memasukkan dependensi
 *  Masalah 1208 : Cari ruang/sumber daya dalam Pengaya dinyatakan sebagai dependensi
 *  Masalah 1209 : Nilai Keandalan Tambahan/opsi & Mengubah nama Keandalan Kepercayaan UI
 *  Masalah 1214 : Mengurutkan Usulan Pengamatan Kebijakan Dialog
 *  Masalah 1215 : Pemberitahuan Kerangka Langsiran / Penyortiran Masalah Usability
 *  Masalah 1216 : Typo di tab tulisan
 *  Masalah 1217 : Tabel format tidak menampilkan informasi saat charset ada di Content-Type header
 *  Masalah 1224 : Kualitas / Status Tampilan dalam Kegunaan Dialog Kebijakan Pindai
 *  Masalah 1226 : Pemindai aktif meniadakan regex parameter yang tidak divalidasi
 *  Masalah 1227 : Pemindai aktif mengirimkan permintaan GET dengan konten di lembaga permintaan
 *  Masalah 1238 : NullPointerException jika pemindai aktif menimbulkan peringatan dengan serangan nol
 *  Masalah 1239 : Mengizinkan memperluas Spider dari Ekstensi
 *  Masalah 1241 : Pemindai aktif mungkin tidak melaporkan keadaan selesai saat menggunakan pemindaian host
 *  Masalah 1242 : Pemindai aktif mungkin menggunakan pengaturan kebijakan yang sudah usang
 *  Masalah 1243 : NullPointerException jika jenis tulisan yang tidak memiliki inti dibundel template script
 *  Masalah 1244 : Naskah Pemindai Aktif harus kategori Misc bukan untuk kegunaan injeksi
 *  Masalah 1252 : Sambungan pengecualian selama pemadaman saat menjalankan pemindaian melalui API
 *  Masalah 1256 : Kunjungi kembali pilihan tingkat pemindai X-kerangka-yang hilang
 *  Masalah 1282 : Membuat aturan pasif yang mendeteksi pengalihan besar
 *  Masalah 1261 : NPE di "Konfigurasi Plug-n-Hack" pembaharuan dari tempat pemasaran
 *  Masalah 1262 : Alamat "Aturan Pasif - Risiko - Keandalan" \[Atribut unsur HTML yang bisa dikontrol pengguna (XSS potensial), dan Pengesahan Timestamp - Unix\]
 *  Masalah 1263 : Menghasilkan Laporan Arsip Clobbers yang Ada Tanpa Dorongan
 *  Masalah 1264 : Pembuktian manual - Ketidakcocokan Cookie karena penanganan domain dan jalur yang salah
 *  Masalah 1265 : Konteks impor dan ekspor
 *  Masalah 1272 : ZAP API: Inti.PesanHAR() gagal jika Permintaan HTTP berisi header Cookie yang tidak sesuai
 *  Masalah 1274 : Kesalahan ZAP \[javax.net.ssl.SSLException\]: Versi rekaman yang tidak didukung SSLv2Hello
 *  Masalah 1275 : SpiderODataAtomParser harus kembali betul dari "parseResource"
 *  Masalah 1278 : Item menu aman tidak tersedia dalam mode terlindungi dan aman
 *  Masalah 1279 : Pemindai aktif mengecualikan parameter yang tidak berfungsi ketika "Di mana" adalah "Apapun"
 *  Masalah 1280 : Pintasan API tidak dihapus ketika ApiImplementor dihapus
 *  Masalah 1281 : QuickStart - Memungkinkan untuk menghasilkan laporan saat tampilan diinisialisasi
 *  Masalah 1282 : Ekstensi\#Stop() tidak akan pernah digunakan sebelum pemusnahan()
 *  Masalah 1283 : SQLDataEksepsi: data eksepsi: baris data, pemotongan yang benar saat penulisan peringantan ke DB
 *  Masalah 1286 : Fuzzer kelihatannya menjadi lambat
 *  Masalah 1290 : menu item ''Port Scan host'' diaktifkan meski jika tempat scan sedang bekerja
 *  Masalah 1291 : Otentikasi Proxy 407 dibutuhkan saat penyekenan dijalankan
 *  Masalah 1292 : NullPointerException saat mencoba untuk menghilangkan ManualRequestEditorDialog yang tidak terdaftar
 *  Masalah 1294 : Trivial\_UI\_issue: Kata - 'akan' muncul dua kali di bawah perintah 'Session Properties'.
 *  Masalah 1295 : Permintaan Pembaharuan - Aturan Aktif Pemindaian Baru untuk Memeriksa Akses HTTP ke Konten HTTPS
 *  Masalah 1300 : Add-on menunjukkan bahasa yang salah saat bahasa Inggris dipilih di tempat bukan bahasa Inggris
 *  Masalah 1301 : AbstrakPanel lolos melalui TabbedPanel2
 *  Masalah 1302 : Konteks menu item tindakan mungkin tidak dapat dijalankan
 *  Masalah 1303 : HttpPanel\[SyntaxHighlight\]TextArea lolos melalui HighlighterManager
 *  Masalah 1304 : ZapMenuItem lolos melalui ExtensionKeyboard
 *  Masalah 1305 : Proxy keluar dinonaktifkan pada saat melakukan perbaruan dari versi yang lama
 *  Masalah 1307 : Ant OS X membuat zip mendapat ruang dalam nama file campur aduk
 *  Masalah 1308 : ZAP icns resolusinya terlalu rendah
 *  Masalah 1309 : NullPointerExceptions selama penghapusan instalasi add-on yang gagal
 *  Masalah 1310 : Mengizinkan untuk mengatur jenis riwayat sebagai sementara
 *  Masalah 1311 : Membedakan pesan internal sementara dari pesan pemindaian sementara
 *  Isu 1312 : Pesan kesalahan yang menyesatkan ketika tidak mampu mengikat proxy lokal untuk alamat tertentu
 *  Masalah 1319 : Menambahkan dukungan API untuk mengkonfigurasi sebuah konteks deteksi otorisasi
 *  Masalah 1322 : Hapus API asli yang usang
 *  Masalah 1324 : Masukkan tambahan api panggilan di apis yang dihasilkan
 *  Masalah 1325 : Pilihan untuk menghapus konteks
 *  Masalah 1326 : Pindahkan Ekstensi Ajax Spider dari Beta ke status rilis
 *  Masalah 1333 : ExtensionAntiCSRF ConcurrentModificationException
 *  Masalah 1334 : ZAP tidak menanggapi permintaan API untuk menggunakan kembali sambungan utama ke UnknownHostException: www.zap.com
 *  Masalah 1335 : NullPointerException ketika memilih sebuah simpul di tab "Peringatan" setelah mengecualikan situs-situs dari proxy
 *  Masalah 1339 : Perkenalkan acara sederhana bus
 *  Masalah 1343 : XContentTypeOptionsScanner Internasionalisasi kegunaan
 *  Masalah 1345 : Mendukung mode Serangan
 *  Masalah 1346 : Menghentikan respon gzip gagal di peramban
 *  Masalah 1348 : Tugas-tugas Java client api Ant tidak bisa ditunda
 *  Masalah 1353 : Pilihan istirahat sederhana
 *  Masalah 1355 : Laporan Html lanjutan melalui API
 *  Masalah 1356 : Memperbaiki kesalahan ketik CacheControlScanner
 *  Masalah 1357 : Sembunyikan tab yang tidak digunakan
 *  Masalah 1359 : Atur kembali layar splash
 *  Masalah 1360 : Tambahan yang baru - tips dan trik
 *  Isu 1361 : Data tidak muncul pada 'Laba-laba' dan panel 'Pemindai Aktif' saat muncul laba-laba atau pemindaian oleh API
 *  Masalah 1362 : Diijinkan untuk menambahkan salinan token Anti-CSRF hanya oleh API
 *  Masalah 1363 : API hilang untuk mendapatkan konteksId
 *  Masalah 1367 : Tidak dapat mendeteksi "Xpath Injection" di beberapa kondisi.
 *  Masalah 1377 : "Kode Sumber Pengungkapan - SVN" kehilangan regex yang lepas
 *  Masalah 1378 : Merubah panel pindai aktif
 *  Masalah 1379 : Tidak semua pendengar ekstensi terkait saat penginstalan tambahan
 *  Masalah 1381 : Kosongkan breakpoint add/edit dialog pada pembatalan
 *  Masalah 1383 : NullPointerException jika ada token anti CSRF tidak memiliki nilai
 *  Masalah 1384 : HttpSession API tidak menerima URIs dengan komponen path
 *  Masalah 1385 : laporan XML tidak dihasilkan melalui API jika ZAP tidak bekerja melalui default instalasi dir
 *  Masalah 1386 : PScan API - Membolehkan mengganti dan melihat batas peringatan
 *  Isu 1387 : Tidak mampu untuk mengubah port/alamat proxy jika port/alamat ditetapkan melalui garis perintahnya
 *  Isu 1388 : Bukan semua file diterjemahkan diperbarui ketika "zaplang" paket itu diimpor
 *  Masalah 1389 : NullPointerException saat memulai jika tabung inti bantuan tidak ditemukan
 *  Masalah 1390 : Memaksa https pada panggilan cfu
 *  Masalah 1391 : Scan aktif mengirim payload yang salah dari multipart/form-jenis data
 *  Masalah 1394 : Mengimport file vulnerability.xml ketika mengupdate sumber yang telah diterjemahkan
 *  Massalah 1395 : data yang rentan disimpan di memori meskipun tidak digunakan
 *  Masalah 1397 : Pindahkan file help kedalam add-ons
 *  Masalah 1399 : Meningkatkan help untuk membuka link-link 'eksternal' pada browser default pengguna
 *  Masalah 1404 : SpiderODataAtomParser harus kembali benar jika link terdeteksi
 *  Masalah 1406 : Pindahkan item menu online pada suatu add-on
 *  Masalah 1409 : Mempercepat startup ZAP
 *  Masalah 1415 : Menetapkan file upload> 128k
 *  Masalah 1412 : Mengatur aturan-aturan scan
 *  Masalah 1416 : Perbolehkan spider agar terbatasi dengan jumlah anak
 *  Masalah 1418 : Pilihan untuk ZAP untuk tetap berada diatas saat breakpoint masuk
 *  Masalah 1419 : Masukkan bukti peringatan dalam laporan HTML
 *  Masalah 1420 : Ubah spider URLCanonicalizer untuk melewatkan URIS tanpa otorisasi
 *  Masalah 1427 : Standarkan urutan tombol \[Cancel\] \[OK\]
 *  Masalah 1433 : Spider memilih target yang tidak terpilih secara otomatis
 *  Masalah 1439 : tombol untuk menunjuk/menyembunyikan hanya kontek/cakupan situs pada tab situs
 *  Masalah 1445 : Sesi Properti menunjukkan Konteks ID bukan Konteks Nama
 *  Masalah 1446 : Kegagalan pengunduhan addons tidak ditangani secara benar.
 *  Masalah 1447 : Update perpustakaan RSyntaxTextArea
 *  Masalah 1449 : Resend / Panduan Permintaan pertolongan kadaluarsa
 *  Masalh 1458 : Ubah jalur dir home/instalasi agar selalu absolut
 *  Masalah 1460 : tulisan Script tidak ditampilkan di pohon ''Script" ketika tulisan script ditambahkan saat penginstalan sebuah add-ons
 *  Masalah 1461 : Inti API - Dibolehkan untuk mendapatkan pesan dengan ID dalam arsip HTTP format
 *  Masalah 1462 : Mengizinkan untuk memindahkan tulisan-tulisan script
 *  Masalah 1463 : Mengizinkan skrip untuk mengakses kelas add-ons
 *  Masalah 1464 : Mengizinkan untuk mengirim header "Referer" di dalam permintaan spider
 *  Masalah 1465 : Berkas-berkas yang diterjemahkan tidak disalin ke direktori yang tepat jika ZAP tidak dijalankan dari direktori pemasangan bawaan
 *  Masalah 1466 : Konfigurasi pilihan untuk ukuran 'tampilan besar'
 *  Masalah 1467 : AuthenticationApiExample tidak bekerja
 *  Isu 1468 : Script template tidak tersedia ketika baru jenis script yang ditambahkan selama instalasi dari sebuah add-on
 *  Isu 1469 : Secara otomatis menambah pengguna jika otentikasi berdasarkan bentuk yang ditentukan berdasarkan pada sebuah permintaan
 *  Masalah 1472 : Memungkinkan ekstensi menentukan nama untuk komponen UI
 *  Masalah 1475 : Peringatan dengan nama yang berbeda dari pemindaian yang sama mungkin tidak ditampilkan dalam laporan
 *  Issue 1476 : Display contexts in the Sites tree
 *  Masalah 1483 : MissingResourceException setelah mencopot add-on dengan pemindaian pasif
 *  Masalah 1484 : NullPointerException selama pencopotan add-on dengan pemindaian aktif
 *  Masalah 1485 : Tidak memungkinkan untuk memilih kembali add-on jika pencopotan tidak berhasil
 *  Issue 1486 : Add-on components leak
 *  Masalah 1489 : Nomor versi pada judul jendela
 *  Masalah 1490 : Memperbarui perpustakaan HarLib
 *  Masalah 1491 : Menambahkan versi AbstractParam
 *  Masalah 1492 : Memperbarui perpustakaan commons-csv
 *  Masalah 1493 : Menghapus kelas otentikasi yang tidak berlaku lagi
 *  Masalah 1494 : Mendukung direktori skrip
 *  Isu 1502 : Mengizinkan untuk menghapus mesin pembungkus script
 *  Masalah 1503 : Tidak semua mesin ditampilkan saat pembuatan skrip dari tipe
 *  Masalah 1504 : Pengecualian saat mesin skrip tidak terpasang/ditemukan
 *  Isu 1505 : Tidak semua komponen-komponen "Dipaksakan Browse" yang belum dimuat selama belum diinstal
 *  Masalah 1507 : Tidak semua "Script Console" komponen-komponen yang dibongkar selama instalasi
 *  Masalah 1508 : Peringatan ditambahkan dalam tampilan pada mode daemon
 *  Masalah 1510 : Ekstensi Baru.postInit() metode yang akan dipanggil setelah semua ekstensi yang dimuat
 *  Masalah 1511 : Menambahkan pilihan untuk hanya mengizinkan koneksi yang aman ke API
 *  Masalah 1514 : CA Root cert tidak dihasilkan dalam mode daemon
 *  Masalah 1515 : Tidak semua "Semangat" komponen-komponen yang dibongkar selama instalasi
 *  Masalah 1520 : Tambahkan ikon kunci untuk situs https di Situs pohon
 *  Masalah 1521 : Throwable kesalahan seperti StackOverflowError tidak tertangkap oleh pasif scanner
 *  Masalah 1524 : Baru Bertahan Sesi dialog
 *  Masalah 1525 : Pengenalan lapisan antarmuka basis data memungkinkan untuk implementasi alternatif
 *  Masalah 1528 : Dukungan yang ditetapkan pengguna ukuran font
 *  Isu 1530 : Kekuatan serangan default dan peringatan ambang batas yang diatur dalam 'Kebijakan Pemindaian', tidak digunakan oleh pemindai
 *  Masalah 1534 : Perubahan "Ajax laba-Laba" add-on untuk bergantung pada "Selenium" add-on
 *  Masalah 1535 : Update Crawljax perpustakaan dan dependensi ("Ajax laba-Laba" add-on)
 *  Masalah 1536 : Perubahan "Semangat" add-on untuk bergantung pada "Selenium" add-on
 *  Masalah 1537 : ZAP seharusnya memungkinkan pengimporan sertifikat CA
 *  Masalah 1540 : Memungkinkan skrip proxy untuk tanggapan palsu
 *  Isu 1541 : Memungkinkan pemindaian skrip aktif untuk pemindaian hanya sebuah URL daripada setiap parameter
 *  Issue 1544 : Support persistent script variables
 *  Masalah 1551 : ZAP tidak mendeteksi Path Relatif Kebingungan (alias "Path Relatif Menimpa" / "Path Relatif Stylesheet Impor")
 *  Masalah 1552 : ZAP tidak mendeteksi Forward / Reverse Proxy
 *  Masalah 1553 : ZAP tidak mendeteksi daya simpan / Ynd respon
 *  Masalah 1557 : Kebuntuan pada pembuatan manual permintaan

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


[Modus]: HelpStartConceptsModes
[Cakupan]: HelpStartConceptsScope
[pemindai pasif]: HelpStartConceptsAscan
[Scan Aktif]: HelpUiDialogsAdvascan
[Laba-laba]: HelpUiDialogsSpider
[Pindai Pengelola Kebijakan]: HelpUiDialogsScanpolicymgr
[Kebijakan Scan]: HelpStartConceptsScanpolicy