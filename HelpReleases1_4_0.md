# Rilis 1.3.0 #

Berikut perubahan yang dibuat dalam rilis ini:

## Perubahan yang signifikan: ##

### Masalah 133: Tambahkan Sintaks penyorotan untuk Respon Panel ###

Panel HTML sekarang mendukung penyorotan sintaks yang dapat dialihkan.

### Isu 153: integrasi fuzzdb ###

Fuzzer termasuk fuzzdb (https://github.com/fuzzdb-project/fuzzdb) file fuzzing.
Perhatian bahwa beberapa file fuzzdb yang telah ditinggalkan karena menyebabkan anti virus umum untuk bendera mereka sebagai yang mengandung virus.
Anda dapat menggantikan mereka (dan meningkatkan fuzzdb) dengan mengunduh versi terbaru dari fuzzdb dan memperluas di perpustakaan 'fuzzers'.

### Masalah 212: Parameter analisis ###

Tab param baru menampilkan ringkasan dari semua parameter situs yang digunakan.

### Masalah 228: Pemindai XSS ditingkatkan ###

Pemindai aktif persimpangan scripting sudah ditulis ulang dari nol untuk menemukan lebih banyak potensiaal masalah XSS dan laporan sedikit salah positif.

### Masalah 244: Port Pengintai mengecek pasif ###

Berikut pemeriksaan yang telah porting dari Pengamat (terima kasih kepada Chris Weber untuk oking ini):

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Cek.Pasv.CrossDomain.ScriptReference.cs</td>
   <td>pemeriksaan untuk cross domain javascript file inclusion.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Cek.Pasv.Header.CacheControl.cs</td>
   <td>memeriksa HTTP cache-control header pada halaman SSL.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Memeriksa.Pasv.Header.ContentTypeMissing.cs</td>
   <td>cek bahwa Content-Type header HTTP ini tidak hilang.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Memeriksa.Pasv.Header.FrameOptions.cs</td>
   <td>memeriksa X-FRAME-OPTION tidak hilang atau diatur dengan tidak aman.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Memeriksa.Pasv.Header.leXssProtection.cs</td>
   <td>memeriksa yang X-XSS-Perlindungan tidak telah ditetapkan untuk menonaktifkan IE XSS perlindungan.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.Header.MimeSniff.cs</td>
   <td>pemeriksaan X-CONTENT-TYPE-OPTIONS telah ditetapkan.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Cek.Pasv.InformationDisclosure.DatabaseErrors.cs</td>
   <td>pemeriksaan untuk database pesan kesalahan.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasv.InformationDisclosure.DebugErrors.cs</td>
   <td>pemeriksaan untuk debugging pesan kesalahan.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Cek.Pasv.InformationDisclosure.InUrl.cs</td>
   <td>memeriksa untuk informasi penyingkapan dalam parameter URL.</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td>Check.Pasc.InformationDisclosure.ReferrerLeak.cs</td>
   <td>memeriksa HTTP pengarah header untuk informasi penyingkapan.</td>
  </tr> 
 </tbody>
</table>

### Masalah 253: Ekstensi plugable ###

Penuh ekstensi sekarang dapat terhubung ke ZAP secara dinamis dengan akses penuh ke semua ZAPs fitur.

## Perubahan kecil: ##

### Masalah 54: Bersihkan shutdown ###

### Masalah 90: Tambahkan GUI dukungan untuk aman SSL/TLS renegosiasi ###

### Masalah 102: Menyimpan bahan baku respon dan permintaan, dan menyelamatkan tubuh dari respon dan permintaan ###

### Masalah 126: Memungkinkan direktori kerja dan file konfig diatur melalui jalur cmd ###

### Masalah 154: Sertakan id param dalam laporan ###

### Masalah 164: Tombol konfig toolbar ###

### Masalah 168: Menggungkapkan bidang tersembunyi dalam halaman web ###

### Masalah 192: Mengaktifkan/Menonaktifkan breakpoints ###

### Masalah 193: Mendeteksi kerentanan traversal direktori ###

### Masalah 194: Peningkatan: Menampilkan permintaan ID pada panel Pencarian ###

### Masalah 200: Mendeteksi kerentanan CSRF ###

### Masalah 230: Menamabh zap.sh untuk mengatasinya dengan tautan simbolis ###

### Masalah 236: Pilihan untuk toggle URLencoding ###

### Masalah 242: Ekspor node / re/resp melalui klik kanan ###

### Masalah 248: Hapus peringatan / permintaan fitur tes ulang ###

### Masalah 251: Restrukturisasi kode peringatan ###

### Masalah 253: Memungkinkan ekstensi untuk mendefinisikan dependensi ###

### Masalah 270: Perubahan ikon ###

### Masalah 277: Merasionalisasikan klik kanan item menu ###

### Masalah 279: Ekstensi inti ###

### Masalah 282: Tambahkan penulis, deskripsi dan URL untuk ekstensi ###

## Perbaikan bug: ##

### Masalah 42: Pengalihan Semaunya ###

### Masalah: PKCS\#11 driver ###

### Masalah 107: Permintaan/tanggapan terakhir yang disadap tetap berada pada jendela istirahat ###

### Masalah 135: URL rusak pada panel situs ###

### Masalah 148: Panel HTTP baru bangkrut melepaskan/mengulangi Pengelola ###

### Masalah 180: Tampilan tabular untuk permintaan GET ###

### Masalah 187: Masalah encoding ###

### Masalah 197: Decoder tidak bisa memproses base64 masukan tanpa jeda baris ###

### Masalah 198: Laporan tidak dibuat jika "Parameter gangguan" peringatan dengan "BATAL" karakter ada ###

### Masalah 210: Pengecualian dilemparkan saat menggunakan "Jalur Traversal" pilihan pada pindai aktif ###

### Masalah 223: Pengecualian pada "situs" tab jika memilih pilihan popup, "Hapus (dari pandangan)" atau "Singkirkan (dari DB)", ketika tidak ada pokok node yang dipilih ###

### Masalah 224: butuh waktu sangat lama untuk memulihkan dari nomor port proxy di luar jangkauan yang valid ###

### Masalah 225: ZAP keluar saat memulai jika opni nilai berisi karakter yang diperluas seperti a,a,o ###

### Masalah 226: kotak edit nomor port proxy seharusnya tidak mengizinkan jutaan karakter ###

### Masalah 227: Alat, Pilihan harus masuk ke tab yang sama seperti waktu lalu ###

### Masalah 237: Bug: Masalah dengan Panel HTTP ###

### Isu 238: Pengecualian jika menggunakan file fuzz custom ###

### Isu 241: zap.sh nilai Xmx untuk performa stabil ###

### Isu 243: Ketika Loader Dinamis dimuat dari local jar, tidak mengambil ke akun nama paket ###

### Isue 246: Pragma Header memerlukan Cache-Control Header untuk permintaan HTTP/1.1 ###

### Isu 255: Pengecualian pada API bila karena untuk karakter ilegal dalam konteks XML ###

### Isu 256: Panggilan HttpMessage.setGetParams kehilangan port ###

### Isu 260: Pengecualian ketika menghapus ("Membersihkan (dari DB)") "Riwayat" entri tab ###

### Isu 261: Bahasa parsial cocok tidak bekerja ###

### Isu 262: peringatan "Otentikasi Lemah" tidak menampilkan dengan spider ###

### Isu 263: peringatan "Cookie tanpa bendera aman" tidak menampilkan dengan spider ###

### Isu 264: Pengecualian pada dialog "Permintaan Editor Manual" /"Kirim Ulang" ###

### Isu 268: Perubahan ZAP Laporan XML ###

### Isu 269: Parameter kedalaman spider ###

### Isu 274: Merapikan pilihan hapus / bersihkan ###

### Isu 280: Malarikan URL di pokok situs ###

### Isu 283: RFE: Font anti-aliasing tidak diaktifkan secara default dalam permintaan/tanggapan ###

### Isu 284: Permintaan/tanggapan etc panel header terlalu kecil ###

### Isu 286: Pencarian string tidak disorot untuk hasil fuzz ###

### Isu 287: Pemindai pasif tidak mengambiil token anticsrf baru ###

### Isu 289: file fuzzdb menyebabkan peringatan virus ###

### Isu 291: Jalur Traversal memiliki 'param' kosong tapi meletakkan nama param di 'serangan' ###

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