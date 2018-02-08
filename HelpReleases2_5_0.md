# Rilis 2.5.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## ZAP perubahan API: ##

### Lihat otorisasi / getAuthorizationDetectionMethod ###

Sekarang kembali data yang dilibatkan dalam sebuah objek disebut otorisasi Metode Deteksi Misalnya:

``````````
{"authorizationDetectionMethod": {"statusCode": "-1"..."headerRegex": ""}}
``````````

melainkan:

``````````
{"statusCode": "-1"..."headerRegex": ""}
``````````

### Lihat konteks / konteks + technologyList ###

Kedua sekarang kembali data dibungkus dalam sebuah objek yang disebut "konteks" misalnya:

``````````
{"konteks": {"id": "1",..., "inScope": "benar", "loggedOutPattern": ""}}
``````````

melainkan:

``````````
{"konteks": {"id": "1",..., "inScope": "benar", "loggedOutPattern": ""}}
``````````

### Laba-laba aksi / scan + scanAsUser ###

Sekarang dukungan opsional baru 'subtreeOnly' parameter yang membatasi laba-laba yang telah ditentukan sub. 'url' parameter ini juga sekarang opsional, asalkan valid 'konteks' parameter yang disediakan

### Komponen baru 'Statistik' ###

Komponen 'Statistik' API baru menyediakan akses ke [statistik][] sekarang dikelola oleh ZAP.

Perhatikan bahwa beberapa komponen yang ada juga akan memiliki operasi baru, lihat [API Web UI][] untuk lebih jelasnya.

## Tambahan: ##

 *  Masalah 266 : Tambahkan auto tagging untuk pengaturan cookie, json
 *  Masalah 646 : Password keluar proxy di teks pada layar
 *  Masalah 1171 : Situs pohon untuk menaikkan 'baru situs / node baru' peristiwa
 *  Masalah 1229 : Memperbarui Ekstensi/Plugin untuk Mengambil Keuntungan dari Kepercayaan Baru Skala
 *  Masalah 1341 : Memperbarui alert skema XML untuk menghapus elemen-tingkat tabrakan nama
 *  Masalah 1590 : Mode untuk menerapkan ketika berjalan sebagai daemon
 *  Masalah 1713 : Kode Sumber Pengungkapan SVN Melempar Positif Palsu
 *  Masalah 1864 : Salinan scan kemajuan sebagai teks ke clipboard
 *  Masalah 1958 : Memungkinkan untuk menonaktifkan database (HSQLDB) log
 *  Masalah 1959 : Memungkinkan untuk aktif memindai header dari semua permintaan
 *  Masalah 1980 : Tambahkan ZAP CLI untuk Docker gambar
 *  Masalah 2068 : LoggedIn dan LoggedOut indikator dalam script otentikasi
 *  Masalah 2070 : Itu harus mungkin untuk script otentikasi untuk mengkonfigurasi bagaimana pesan dikirim
 *  Masalah 2121 : Menonaktifkan Req/Resp tab pilihan posisi ketika di "Memperluas" tata letak
 *  Masalah 2127 : Memperingatkan jika laporan generasi gagal
 *  Edisi 2162 : Sorting tambahan marketplace
 *  Edisi 2171: Pengaya dikelola melalui api, cli
 *  Masalah 2174 : ExpressionLanguageInjectionPlugin - Kebutuhan penebangan memperbaiki
 *  Masalah 2177 : SourceCodeDisclosureSVN - tidak Dapat menulis ke temp DB
 *  Masalah 2183 : API: Termasuk kualitas dalam ascan/kemajuan respon
 *  Masalah 2237 : Memungkinkan java max mem untuk diganti pada cmdline
 *  Masalah 2238 : laba-laba: fallback untuk mengurai komentar HTML sebagai teks biasa jika tidak ada URL ditemukan
 *  Masalah 2272 : SQLInjectionHypersonic (Beta) - Pengecualian
 *  Masalah 2273 : situs Dukungan tingkat statistik
 *  Edisi 2274: Memungkinkan untuk laba-laba hanya situs subpepohon
 *  Edisi 2275: laba-laba: tidak memerlukan sebuah URL, melalui API, jika konteks memiliki benih
 *  Edisi 2277: laba-laba: melestarikan parameter kueri dengan sama nama ketika canonicalising URL
 *  Edisi 2289: Catatan situs berdasarkan statistik waktu respon
 *  Edisi 2324: Scanner kualitas meliputi API scanner views
 *  Edisi 2330: Tambahkan otentikasi Statistik
 *  Edisi 2335: Tambahkan puncak Password Proxy Outbound
 *  Edisi 2342: Kemampuan untuk mengelola situs dalam ZAP melalui API
 *  Edisi 2347: Memungkinkan untuk menghapus konteks pabrik dari pemandangan, Model
 *  Masalah 2361 : Mengubah tool bar opsi Memperluas Penuh untuk tata Letak Penuh
 *  Edisi 2362 : Izinkan untuk melanjutkan semua hasil Laba laba
 *  Masalah 2367 : Mengubah tombol istirahat lokasi tanpa restart ZAP
 *  Edisi 2368: Tidak memerlukan restart untuk menampilkan/menyembunyikan bilah alat utama
 *  Edisi 2381 : Mulai tidak mengizinkan untuk menyimpan/hanya file bacaan untuk ditulis
 *  Masalah 2400 : Menunjukkan lebih informatif pesan di baca timeout melalui proxy
 *  Edisi 2410: HTTP Tampilkan pesan di tab laba-laba
 *  Edisi 2413 : Tidak mengizinkan "Tampil Tab di Riwayat" jika pesan tidak benar
 *  Issue 2418 : Spider: mendukung durasi maksimal dalam pilihan menit
 *  Edisi 2420: Memungkinkan aktif scanner untuk memberitahukan bahwa pesan terkirim
 *  Masalah 2422 : Dukungan Statsd dan pindah statistik baru ext
 *  Masalah 2465 : Memungkinkan untuk menunggu ZAP untuk memulai dengan ClientApi
 *  Masalah 2466 : Memungkinkan untuk mengakses sebuah URL melalui ZAP API
 *  Masalah 2479 : Lihat Panduan Pengguna bahkan jika pencarian pandangan memiliki kesalahan
 *  Masalah 2481 : Kumpulan benar nama aplikasi di Linux
 *  Masalah 2482: Menormalkan tabel dialog sesi "Kecualikan dari"
 *  Masalah 2484 : Melingkar Pengalihan
 *  Masalah 2486 : Jelas ScriptVars pada sesi mengubah
 *  Masalah 2494 : ZAP Proxy tidak menunjukkan HTTP MENGHUBUNGKAN Permintaan dalam tab sejarah.
 *  Masalah 2504 : secara Eksplisit menambahkan manual permintaan HTTP ke Situs pohon
 *  Masalah 2506 : Jangan membuang sesi untuk berkas berbasis database
 *  Masalah 2512 : Memperbarui HSQLDB perpustakaan ke versi 2.3.4
 *  Masalah 2519 : Mengaktifkan menu/tombol ketika bantuan tambahan terpasang

## Perbaikan bug: ##

 *  Masalah 1529 : TestExternalRedirect Hilang Use Case plus Kinerja dan Perbaikan FP
 *  Masalah 1597 : Jawa 8 - Mac OS/X paket
 *  Masalah 1639 : XSS Negatif Palsu pada naskah suntikan ke dalam Rujukan depan HTTP
 *  Masalah 1786 : Script Activescan Diam Kegagalan
 *  Masalah 1801 : URL StandardParameterParser tidak bekerja dengan benar dengan QueryString
 *  Masalah 1848 : VariantURLQuery melemparkan pengecualian pada active scan
 *  Masalah 1874 : Dua baris Cookie dalam header ketika menambahkan cookie dengan httpsender script dan melakukan pemindaian aktif
 *  Masalah 1875 : Scanner temp sejarah tidak dibersihkan dekat
 *  Masalah 2090 : Konteks: Mengubah nama Pengguna, tidak dapat memilih di Paksa Pengguna Panel
 *  Masalah 2110 : SQL SUntikan akan dilewati
 *  Masalah 2112 : kebijakan yang Salah pada aktif Pengamatan
 *  Masalah 2115 : Python API konteks.konteks("MyContext") rusak
 *  Masalah 2119 : Konteks deskripsi tidak diimpor
 *  Masalah 2122 : Perubahan Laba-labaAPI untuk mengabaikan kosong konteks nama ketika menangani pengamatan aksi
 *  Masalah 2125 : Mencatat pengecualian ketika sesi pembukaan berkas dan menginternasionalisasikan pesan
 *  Masalah 2126 : Memperbaiki NullPointerException pada hilang konteks otentikasi script
 *  Masalah 2132 : Zap Laporan Menghitung Masalah
 *  Masalah 2142 : telah mengirimkan hasil pengeditan melempar pengecualian
 *  Masalah 2144 : Jawa.lang.NullPointerException "AWT-EventQueue-0"
 *  Masalah 2151 : AJAX laba-Laba tidak klik semua unsur-unsur yang ditetapkan dalam pilihan
 *  Masalah 2153 : 2.4.3 gagal mem-POSTING Data muatan mengurung(\[\])
 *  Masalah 2193 : Menginisialisasi Teknologi biaya dengan memilih konteks secara Aktif Memindai percakapan
 *  Masalah 2197 : Menginstal versi baru dari add-ons setelah men-download-addonupdate
 *  Masalah 2199 : Larang laba-Laba pengamatan ketika ZAP adalah dalam Aman (atau Dilindungi) cara
 *  Masalah 2203 : Memperbaiki findbugs peringatan
 *  Masalah 2208 : Mencegah aktif scanner dari pelaporan kemajuan yang lebih tinggi dari 100%
 *  Masalah 2226 : ZAP harus menangani HttpSessionsSite cookie kesalahan lebih anggun
 *  Masalah 2246 : Kesalahan di sesi tampilan dengan token
 *  Masalah 2259 : Memperbaiki NullPointerException di VariantCookie pelaksanaan
 *  Masalah 2281 : menyaring params untuk situs tertentu
 *  Masalah 2282 : spider keseluruhan konteks sekaligus
 *  Masalah 2292 : Meningkatkan alertFingerPrint
 *  Masalah 2297 : AWT blocker aktivasi terganggu - jawa.lang.InterruptedException
 *  Masalah 2307 : Tambahkan hilang parameter opsional "scanPolicyName" untuk ascan API tindakan
 *  Isu 2312 : Memberikan fokus kepada dialog "Ubah Pintasan Tombol Papan"
 *  Isu 2313 : Mengkonversi secara benar tidak termasuk domain proxy (lama)
 *  Isu 2314 : Tidak bisa menambah beberapa payload untuk fuzzer (EksepsiPetunjukBatal)
 *  Issue 2323 : Fix (secure) ZAP API request loop
 *  Isu 2328 : Perbaiki masalah selama penginstalan ulang dari nama ekstensi
 *  Isu 2329 : Menyaring benih secara langsung sebelum menjalankan laba-laba
 *  Isu 2331 : Panel Konteks Khusus tidak muncul dalam konteks yang ada setelah pemasangan dari add-on
 *  Masalah 2336 : BadLocationException dilemparkan ketika menggunakan telah mengirimkan hasil pengeditan
 *  Masalah 2357 : Inkonsistensi saat mengganti antara panel layouts
 *  Masalah 2363 : Terus tombol istirahat di sync ketika mengubah mode
 *  Masalah 2366 : Inkonsistensi dalam istirahat tombol ditampilkan
 *  Masalah 2373 : Lihat Tab tidak bekerja dengan benar di tata Letak Penuh untuk non-informasi tab
 *  Masalah 2374 : tidak Dapat mengubah respon posisi tab tanpa alat utama bar
 *  Masalah 2390 : HeadlessException harus ditangani lebih anggun & README kebutuhan Tanpa kepala detail
 *  Masalah 2394 : Perubahan API otorisasi melihat untuk membungkus objek
 *  Masalah 2399 : Batas waktu permintaan tidak ditampilkan di ZAP
 *  Masalah 2421 : Aktif scanner jumlah permintaan ketidakcocokan
 *  Masalah 2428 : kebocoran Memori pada sesi pembuatan/memuat
 *  Masalah 2429 : InterruptedExceptions sementara menghentikan laba-laba dengan otentikasi pengguna
 *  Masalah 2435 : bersih-Bersih laba-laba tugas sumber daya, ketika tidak dikonsumsi
 *  Masalah 2436 : Mampu untuk secara dinamis mencabut WebSockets add-on
 *  Masalah 2440 : Pengecualian saat membuka Active Scan dialog
 *  Masalah 2451 : Hanya satu yang Didorong Data Node dapat disimpan dalam konteks
 *  Masalah 2463 : Websocket tidak proksi ketika keluar proxy set
 *  Masalah 2469 : Selalu kembali 100% jika laba-laba berhenti
 *  Masalah 2472 : Gunakan nama file kasus ketika memuat kebijakan dari file
 *  Masalah 2474 : Tambahkan beberapa konteks URL di/pengecualian sekaligus
 *  Masalah 2475 : Benar membantu halaman untuk Pasif Scan Aturan pilihan
 *  Masalah 2487 : Salah charset digunakan di HTTP tubuh
 *  Masalah 2516 : Tambahkan auth dan laba-laba jenis tugas untuk sementara jenis

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpIntro" rel="nofollow">Lihat juga</a></td>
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


[statistik]: HelpStartConceptsStats
[API Web UI]: HelpStartConceptsApi