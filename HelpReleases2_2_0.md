# Rilis 1.3.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## Perubahan kecil: ##

### Issue 717 : Scripts: mendukung banyak skrip dan embedding dalam komponen ZAP ###

### Dukungan untuk Mozilla Zest: https://developer.mozilla.org/en-US/docs/Zest ###

### Dukungan untuk Mozilla Plug-n-Hack: https://developer.mozilla.org/en-US/docs/Plug-n-Hack ###

### Mendukung untuk pemindaian judul serta format JSON dan XML ###

## Perubahan kecil: ##

### Edisi 711 : Mendukung pemindaian permintaan XML ###

### Edisi 713 : Menambahkan nomor CWE dan WASC ke terbitan ###

### Masalah 719 : Custom http break point dengan lebih banyak pilihan ###

### Edisi 738 : pilihan untuk menyembunyikan tab / window ###

### Edisi 750 : upgrade naskah konsol untuk mendukung naskah bahasa tanpa teks ###

### Edisi 752 : menciptakan root CA yang baru saat pertama kali dijalankan ###

### Edisi 755 : Memungkinkan host untuk ditetapkan melalui saluran perintah ###

## Perbaikan bug: ##

### Edisi 555 : panel Http default ke tampilan hex ###

### Edisi 599 : sesi save api tidak dibolehkan untuk menimpa sesi yang sudah memiliki nama yang sama ###

### Sesi 630 : URLCanonicalizer.getCanonicalURL menghasilkan kode URL "half" ###

### Edisi 631 : URLCanonicalizer.buildCleanedParametersURIRepresentation mengembalikan URI dalam bentuk percent-encoded dan decoded ###

### Edisi 625 : Shutdown setelah melakukan pemindaian besar membutuhkan waktu yang lama (menghapus catatan pemindaian) ###

### Edisi 655 : edisi pengkodean API ###

### Masalah 665 : NullPointerException sementara proxy dengan URI dengan kosong jalan komponen ###

### Masalah 666 : JSONException sambil memanggil API tindakan tanpa parameter yang dibutuhkan(s) ###

### Edisi 669 : Kendala sertifikat algoritma di Java 1.7 ###

### Edisi 674 : Tambahkan HttpSessionAPI ke ApiGeneratorUtils ###

### Edisi 685 : Tambahkan berkas dummy ke daftar "fuzzers" ###

### Edisi 686 : Masukan HttpException (terjadi kesalahan) didalam ProxrThread ###

### Edisi 687 : Mengubah parser respon HTTP header menjadi lebih sempurna ###

### Edisi 690 : Konteks URL otentikasi tidak terkendala penimpaan manual. ###

### Edisi 691 : Menangani plugin tua ###

### Edisi 692 : Laporan versi java berdasarkan zap.sh ###

### Edisi 693 : jalur perintah harus menunjukkan semua pilihan ###

### Edisi 694 : UI API gagal di IE API ###

### Edisi 695 : Batang situs tidak jelas pada sesi baru yang dibuat oleh API ###

### Edisi 696 : Mengubah opsi add-on "Ajax Spider" untuk menggunakan ZapNumberSpinner ###

### Edisi 697 : Tindakan API "proxy.pac" dapat mengembalikan domain/port yang salah ###

### Edisi 698 : Pemindaian pasif API melihat kembali -1"recordsToScan" setelah selesai memindai pesan ###

### Edisi 699 : Memperbaiki kesalahan HTML di halaman bantuan ###

### Edisi 702 : Jangan memuat add-on versi baru jika bukan ditujukan untuk versi ZAP yang sedang berjalan ###

### Masalah 703 : Add-on ZAP versi kendala "tidak-sebelum-version" dan "tidak-dari-versi" tidak dihormati karena sudah "diinstal" add-ons ###

### Masalah 706 : ZAP API tidak mengurai dengan benar parameter kueri dengan "&" karakter ###

### Masalah 710 : URLCanonicalizer.getCanonicalURL gagal untuk benar mengurai parameter kueri dengan "&" dan "=" karakter ###

### Masalah 712 : HttpSessions API action "setSessionTokenValue" harus menambahkan sesi token nama untuk situs session token ###

### Issue 720 : Cannot send non standard http methods Masalah 720 : Tidak bisa mengirim non-standar metode http ###

### Masalah 721 : Non POS dan MENEMPATKAN permintaan menerima 504 ketika server mengharapkan permintaan tubuh ###

### Masalah 724 : Jangan clone peringatan pesan yang akan ditampilkan di pesan panel ###

### Edisi 725: Jelas lansiran panel bidang ###

### Masalah 726 : Menangkap aktif scanner varian' pengecualian ###

### Masalah 727 : Nama secara otomatis dibuat HTTP sesi selalu dalam bahasa inggris ###

### Masalah 728 : Memungkinkan untuk membuat sebuah sesi dengan nama yang diberikan melalui HttpSessions API ###

### Masalah 729 : Memperbarui kode otentikasi NTLM ###

### Masalah 730 : MissingResourceException saat memilih keluarga ekstensi (add-on) pada "Ekstensi" pilihan panel ###

### Masalah 731 : MissingResourceException dengan ExtensionFuzz diaktifkan dan ExtensionBruteForce dinonaktifkan ###

### Edisi 736 : Ubah cara memuat kelas add-on menjadi parent-last ###

### Masalah 737 : Mengembalikan "Ajax laba-laba" add-on dependensi ###

### Edisi 756 : Izinkan Panel konteks saling terhubung ###

### Edisi 753 : Laporan XML Kosong saat digunakan dalam mode daemon ###

### Edisi 764 : HTTP fuzz tidak mendukung menu klik kanan ###

### Pencarian hasil fuzz tidak termasuk header ###

### Masalah 767: HTTP sesi API bisa kurang ketat ###

### Masalah 772 : Restrukturisasi Menyimpan/Memuat Konteks Data ###

### Masalah 774 : Membangun tidak termasuk script directory ###

### Masalah 776 : Biarkan add-ons untuk memperingatkan pengguna jika mereka menutup ZAP dengan sumber daya yang belum diselamatkan terbuka ###

### Masalah 777 : tidak Dapat membatalkan perubahan ketika menggunakan Sertakan/Kecualikan dari Konteks ###

### Masalah 782 : NoSuchMethodError ketika tidak termasuk WebSocket channel URL dari konteks ###

### Ubah zap.sh untuk mengatasi Java 1.8 ###

### Edisi 786 : Item menu sesi snapshot tidak berfungsi ###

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