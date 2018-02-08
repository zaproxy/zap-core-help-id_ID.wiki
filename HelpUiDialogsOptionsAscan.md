# Pilihan layar pindai aktif #

Layar ini memungkinkan anda untuk mengkonfigurasi [aktif scan][] pilihan:

### Jumlah host yang dipindai secara bersamaan ###

Jumlah maksimum host yang akan dipindai pada waktu yang bersamaan. Peningkatan ini dapat menambah tekanan pada komputer ZAP yang sedang berjalan.

### Pemindaian bersamaan benang per host ###

Jumlah benang yang akan digunakan untuk pemindaian per host.
Meningkatkan jumlah benang dapat mempercepat pemindaian namun akan memberi tekanan ekstra pada komputer ZAP yang sedang berjalan dan host target.

### Max hasil ke daftar ###

Jumlah hasil yang akan ditampilkan pada tab Scan aktif.
Menampilkan sejumlah besar hasil yang dapat meningkatkan pada waktu pemindaian secara signifikan.

### Durasi aturan maksimum (menit, 0 tidak terbatas) ###

Waktu maksimum setiap aturan individu dapat berjalan dalam beberapa menit. Nol berarti tidak ada batas. Ini bisa digunakan untuk mencegah aturan yang menghabiskan banyak waktu.

### Durasi pemindaian maksimum (menit, 0 tidak terbatas) ###

Waktu maksimum yang bisa dipindai secara keseluruhan dalam hitungan menit. Nol berarti tidak ada batas. Ini bisa digunakan untuk memastikan pemindaian selesai sekitar waktu yang ditentukan.

### Tunda saat memindai dalam milidetik ###

Penundaan pada mili detik antara setiap permintaan.
Menetapkan ini menjadi nilai nol tidak akan meningkatkan waktu pemindaian aktif yang berlangsung, namun akan mengurangi ketegangan pada host target.

### Inject plugin ID di header untuk semua permintaan pemindaian aktif ###

Jika pilihan ini dipilih maka pemindai aktif ini akan menyuntikkan permintaan header `X-ZAP-Scan-ID` dengan ID dari pemindai yang mengirimkan permintaan HTTP.

### Menangani bukti anti CSRF ###

Jika pilihan ini dipilih maka pemindai yang aktif akan secara otomatis mencoba untuk meminta [anti CSRF][] token bila diperlukan.
Perhatikan bahwa ini adalah fungsi yang eksperimental dan akan memperlambat proses pemindaian karena hanya satu benang yang akan digunakan untuk memastikannya agar permintaan token anti CSRF tidak keluar dari langkah.

### Dalam mode serangan cepat untuk mencari kembali node ketika cakupan berubah ###

Jika pilihan ini dipilih maka saat anda memilih menyerang [mode][] anda akan diminta untuk memilih apakah akan mencari kembali node dalam cakupannya.
Jika pilihan ini tidak dipilih maka pilihan berikut akan mengontrol apakah node tersebut akan kembali dipindai.

### Dalam mode serangan selalu memindai node saat cakupan berubah ###

Jika pilihan ini dipilih maka saat berjalan pada serangan [mode][] semua node dalam cakupan akan kembali dipindai jika cakupan berubah.
Ini tidak direkomendasikan untuk situs besar karena dapat menghabiskan waktu yang lama.

### Kebijakan pemindaian aktif default ###

Itu [Kebijakan Pindai][] yang digunakan secara default ketika anda memulai pemindaian yang aktif.

### Strategi pemindaian mode pemindaian ###

Itu [Kebijakan Pindai][] yang digunakan untuk pemindaian dalam menyerang [mode][].

### Bagan kemajuan Maks dalam menit ###

Waktu maksimum dalam menit dimana kode menanggapi akan memetakan di [Pemindaian kemajuan dialog][].
Untuk menonaktifkan grafik pilihan harus diatur ke nol menit.

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk ikhtisar antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsOptions" rel="nofollow">Pilihan dialog</a></td>
   <td>untuk rincian layar opsi dialog lainnya</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsOptionsAscan" rel="nofollow">Pilihan pemindaian aktif</a></td>
   <td></td>
  </tr> 
 </tbody>
</table>


[aktif scan]: HelpStartConceptsAscan
[anti CSRF]: HelpStartConceptsAnticsrf
[mode]: HelpStartConceptsModes
[Kebijakan Pindai]: HelpStartConceptsScanpolicy
[Pemindaian kemajuan dialog]: HelpUiDialogsScanprogress