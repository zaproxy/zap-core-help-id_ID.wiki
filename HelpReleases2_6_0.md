# Rilis 1.3.0 #

Rilis ini berisi sejumlah besar perubahan, khususnya pada API ZAP.
Kami telah menambahkan sejumlah besar titik akhir API baru, yang bekerja menuju tujuan kami membuat ZAP dapat dikontrol sepenuhnya melalui API. Kami juga telah mengubah beberapa titik akhir yang ada dan dalam semua kasus perubahan ini kompatibel yang mundur.

Rilis penuh juga menyertakan add-on JxBrowser baru serta webdrivers platform yang spesifik untuk membuatnya lebih mudah lagi berinteraksi dengan ZAP melalui beragam browser.

## Perubahan Keamanan API ##

Kami telah mengubah keamanan API sebagai tanggapan atas masalah yang dilaporkan kepada kami melalui akun kami [program bounty bug][]. Rincian kerentanan diberikan di bawah ini.
Perubahan keamanan dengan kebutuhan tidak kompatibel, meskipun kami menyertakan opsi untuk menonaktifkannya jika Anda menggunakan ZAP di lingkungan yang aman.

Secara default semua panggilan API sekarang memerlukan kunci API atau sebuah nonce. Ini dapat diberikan melalui parameter URL, parameter POST atau header. Klien API ZAP yang didukung (termasuk Java dan Python) telah diperbarui untuk menyediakan kunci API melalui sebuah header. Node dihasilkan oleh ZAP dan dimaksudkan untuk digunakan oleh add-on ZAP yang memerlukan akses ZAP API. Untuk rincian lebih lengkap lihat [Opsi layar API][].

Ada satu set opsi API baru yang terkait dengan keamanan:

 *  UI Diaktifkan - Jika diaktifkan maka API Web UI tersedia untuk semua mesin yang dapat menggunakan ZAP sebagai proxy. Ini diaktifkan secara default.
 *  Alamat IP diizinkan untuk menggunakan API - Hanya secara default mesin ZAP yang sedang berjalan yang dapat mengakses API ZAP. Anda dapat mengizinkan mesin lain mengakses API dengan menambahkan pola regex yang sesuai. Anda hanya perlu menambahkan alamat IP yang Anda percayai.
 *  Tidak memerlukan kunci API untuk operasi yang aman - Jika diaktifkan maka kunci API tidak diperlukan untuk Tampilan atau operasi lain yang dianggap 'aman', dengan kata lain operasi yang tidak membuat perubahan pada ZAP. Namun operasi semacam itu memberikan akses ke data ZAP seperti jalur peringatan, pesan, dan jalur sistem file. Mereka juga bisa digunakan oleh aplikasi web untuk mendeteksi keberadaan ZAP.
 *  Laporkan kesalahan izin melalui API - Jika diaktifkan maka ZAP akan melaporkan kesalahan izin melalui API, yang dapat digunakan oleh aplikasi web untuk mendeteksi keberadaan ZAP. Ini bukan masalah serius di lingkungan yang aman namun jika Anda menggunakan ZAP terhadap situs yang berpotensi berbahaya maka Anda tidak boleh mengaktifkannya.

Semua ZAP pilihan dapat ditentukan melalui command line ketika anda mulai ZAP - melihat [FAQ Kunci API][] untuk rincian selengkapnya.
Kami juga menambahkan lebih banyak header keamanan ke API termasuk juga Kebijakan Keamanan Konten yang sangat kuat.

## Perangkat tambahan ##

 *  Masalah 368 : API - URL laporan hanya ditemukan oleh laba-laba
 *  Masalah 689 : Perbaiki pengelolaan Lingkup
 *  Masalah 958 : Identifikasi versi Java saat variabel lingkungan untuk Java diekspor
 *  Masalah 1853 : Memungkinkan untuk memindai Konteks secara aktif melalui API ZAP
 *  Masalah 1952 : Jangan biarkan Konteks dengan nama yang sama
 *  Masalah 2117 : menetapkan / memperbarui ambang batas default dan kekuatan untuk kebijakan pemindaian
 *  Masalah 2334 : Aktifkan pencarian di ZAP Addons Pop-up
 *  Masalah 2415 : Tunjukkan alasan mengapa pemindai aktif dilewati
 *  Masalah 2559 : Jangan bersihkan yang belum disimpan (file based) sesi
 *  Masalah 2570 : Ubah opsi proxy untuk menghapus pengkodean yang tidak didukung
 *  Masalah 2592 : Membedakan sumber peringatan
 *  Masalah 2611 : Mengubah dialog breakpoint HTTP menjadi modal
 *  Masalah 2633 : Meningkatkan Pemilih Berkas Cert Klien
 *  Masalah 2647 : Mendukung/pscan aturan konfigurasi
 *  Masalah 2655 : Memberikan melewatkan alasan untuk Script Aktif Scan Aturan
 *  Masalah 2682: Semacam bantuan (utama) add-on TOC entri
 *  Masalah 2690 : Dukungan mengabaikan formulir yang ditentukan saat memeriksa kerentanan CSRF
 *  Masalah 2699: Peningkatan permintaan: meningkatkan penanganan kesalahan kegagalan negosiasi SSL
 *  Masalah 2701 : Permintaan Peningkatan: Kembali ke setelan Pabrik
 *  Masalah 2723 : Mendukung permintaan POST untuk tindakan API
 *  Masalah 2728 : Memungkinkan untuk menghapus spider parser dan filter
 *  Masalah 2742 : Izinkan untuk mengganti/menyesuaikan nilai "networkaddress.cache.ttl" Java
 *  Masalah 2750 : Tambahkan CSP yang cukup kuat ke API
 *  Masalah 2773: Menggunakan UTF-8 untuk membaca/menulis skrip ZAP
 *  Masalah 2782: Mendukung parameter cmdline - configfile
 *  Masalah 2825 : Komentar tambahan untuk template JS
 *  Masalah 2853 : Mengganti detail Lansiran
 *  Masalah 2855 : Dukungan fungsi istirahat di API
 *  Masalah 2865 : Menormalisasi Sertakan/Mengecualikan kontek panel
 *  Nomor 2886 : Pilihan untuk menghasilkan laporan dalam format catatan
 *  Nomor 2891 : Perlihatkan penyebab kenapa tulisan tidak terlihat
 *  Masalah 2936: Selalu mengatur Java mem untuk 1/4 tersedia (lebih 512Mb)
 *  Masalah 2937: Perubahan ZAP API untuk membaca/menggunakan tubuh permintaan
 *  Masalah 2939: Menggunakan absolut bebas URI elemen HTML dasar dalam laba-laba
 *  Masalah 2951: Dukungan aktif scan aturan dan scan durasi maks
 *  Masalah 2954: Memungkinkan untuk mengekspor konteks melalui menu konteks
 *  Masalah 2966: Penggunaan L&F ditentukan melalui JVM args
 *  Masalah 2970: Memungkinkan untuk mengkonfigurasi, menurut jenis script, keadaan diaktifkan baru/dimuat script
 *  Masalah 2982 : Memungkinkan untuk menonaktifkan pendataan standar output default
 *  Masalah 2994: Tampilkan kolom 'Ukuran mewadahi tubuh' sejarah dalam bytes
 *  Masalah 3004: Memungkinkan untuk memindai pasif hanya HTTP pesan dalam lingkup
 *  Edisi 3028: Nilai Generator (sebelumnya bentuk penanganan)
 *  Edisi 3038: Kembali permintaan di jenis melalui ZAP API
 *  Masalah 3042: Memungkinkan untuk memilih beberapa parameter di Params tab
 *  Masalah 3050 : Kembali permintaan' timestamp/RTT melalui ZAP API
 *  Masalah 3058: Memungkinkan untuk mengkonfigurasi domain selalu dalam lingkup laba-laba (Spider API)
 *  Masalah 3061: Memungkinkan untuk mencela Endpoint API
 *  Masalah 3069: Konteks struktural parameter hanya menerima alfanumerik grafik
 *  Masalah 3079 : Ditambahkan cookie mengabaikan daftar aturan dan inc default tidur untuk 20 untuk mengurangi FPs
 *  Masalah 3081: Mengubah waktu standar 15 dan membuat dapat diakses publik
 *  Masalah 3090 : Menjadi lebih lunak pada add-on's format nama file
 *  Masalah 3098 : Masuk untuk file bahkan jika ZAP dijalankan 'inline'
 *  Masalah 3118 : termasuk subjekAlternatifNama ekstensi di dihasilkan sertifikat
 *  Masalah 3123 : Keamanan tambahan anotasi untuk bentuk-bentuk yang tidak memerlukan anti token CSRF
 *  Masalah 3130 : Ditambahkan perbaharui API panggilan
 *  Masalah 3149 : Dasar: mendukung konteks file dan isu-isu dalam proses
 *  Masalah 3159 : Memungkinkan esc untuk menutup Tempatpasar Dialog
 *  Masalah 3163 : Pilihauto diimpor Sertifikat
 *  Masalah 3176 : Memungkinkan untuk menunjukkan lebih banyak permintaan data dalam tab Sejarah
 *  Masalah 3195 : Menambah solusi proxy lokal untuk Android emulator
 *  Masalah 3226 : Pilihan untuk memasuk kunci API atau nonces melalui header
 *  Masalah 3227 : Alamat IP batas API akses untuk masuk daftar putih
 *  Masalah 3229 : Menggunakan perujuk-kebijakan dalam ZAP API
 *  Masalah 3232 : Aktif Scan API - memungkinkan untuk memulai scan dengan node bebas-daun
 *  Masalah 3238 : Tambahkan entri driver untuk SmartCard CSPid Virtual
 *  Edisi 3261: Sertifikasi Klien PKCS\#11 - Penanganan UI/Exception
 *  Masalah 3285 : Edit Peringatan Tambahan
 *  Masalah 3290 : Menunjukkan permintaan dengan I/O kesalahan dalam tab laba-laba
 *  Masalah 3296 : Membuat direktori script ketika dapat dir rumah
 *  Masalah 3297 : Mulai proxy lokal setelah memproses argumen baris perintah saat berada dalam mode daemon

## Perbaikan bug ##

 *  Masalah 1107 : Komentar Tambahan diperlukan untuk Skrip templat/contoh
 *  Masalah 1152 : Sensor CSRF Pasif Melaporkan Token CSRF yang Hilang untuk semua Formulir, bukan hanya Permintaan POST yang Hilang Token Anti-CSRF
 *  Masalah 1212 : Positif palsu dalam tes SQLi
 *  Masalah 2176 : NPEs selama zapbot WAVSEP scan
 *  Masalah 2218 : Sesi yang Bertahan tidak menyimpan Konteks Default yang tidak terkonfigurasi
 *  Masalah 2546 : ZAP mengakses URL yang berada di luar lingkup
 *  Masalah 2550 : GUI membeku saat membuka dialog Scan kemajuan
 *  Masalah 2561 : Menggunakan UTF-8 untuk menulis laporan HTML
 *  Masalah 2578 : Masalah kegunaan kecil: harus klik pada teks dalam kolom pilihan untuk memilih baris
 *  Masalah 2585 : Menghapus temp urutan permintaan pada sesi membersihkan
 *  Masalah 2586 : Menggunakan pilihan semua permintaan dari dialog aktif Scan
 *  Masalah 2605 : Mencegah GUI hang saat menambahkan pesan ke sejarah
 *  Masalah 2608 : Menghapus DDN dari konteks tidak muncul untuk memicu Update ke situs Tab
 *  Masalah 2637 : Mencegah API UI dimuat dalam bingkai
 *  Masalah 2642 : Roda mouse lambat bergulir di situs pohon
 *  Masalah 2657 : Benar ketekunan ekstensi Penyandang Cacat
 *  Masalah 2674 : Otomatis permintaan otentikasi ditampilkan di tab HTTP sesi
 *  Masalah 2681 : Pengecualian memperbaiki saat menambahkan skrip melalui API
 *  Masalah 2694 : Kemampuan untuk mengatur parameter dikecualikan dari API
 *  Masalah 2696 : Mengaktifkan salinan URL muncul menu untuk semua pesan
 *  Masalah 2707 : Instalasi Manual add-on kebutuhan lebih bermakna dialog pesan
 *  Issue 2735 : Wiki: ModesAndScope doesn't cover ATTACK mode
 *  Masalah 2736 : Bug: tidak dapat menghasilkan laporan dari sesi data yang disimpan
 *  Isu 2737 : Koreksi pesan kesalahan API pada parameter skrip yang hilang
 *  Isu 2745 : Eksepsi Laba-laba ketika sitemap.xml tidak ditemukan
 *  Edisi 2748: ZAP form HTML Anda kirim dengan beberapa tombol
 *  Masalah 2757 : Waspada dengan metode permintaan berbeda dianggap sama
 *  Masalah 2774: Nilai salah ditunjukkan pada lokasi fuzz untuk tubuh teks saat dipilih melalui tampilan gabungan
 *  Isu 2792 : Sanggup untuk mencocokkan lokasi fuzz (HTTP)
 *  Isu 2793 : Menyoroti kesalahan pada tampilan gabungan dengan bagian terakhir dari permintaan header
 *  Isu 2810 : Peringatan pemindaian aktif bertahan dua kali ketika bersama GUI
 *  Edisi 2836: ZAP hsqldb OutOfMemoryError saat menghapus catatan pembersihan
 *  Masalah 2862: XSS di url di halaman tanpa parameter tidak ditemukan
 *  Masalah 2874 : Perhitungan offset yang benar dalam tampilan header teks
 *  Isu 2898 : Mencubit laba-laba parser untuk mengabaikan/jalur yang cocok tanda kurung sekitar URL
 *  Masalah 2935 : Charset salah digunakan dalam tubuh respons jika tidak ada set charset
 *  Masalah 2977 : HTTP500 dari JSON/httpSessions/view/sessions/?site=FOO
 *  Isu 3002 : Benar memberikan semua node pada kotak centang pohon
 *  Masalah 3041 : Perbaiki masalah konkurensi saat menerbitkan acara ZAP
 *  Masalah 3052 : Perbaiki pemuatan status diaktifkan ekstensi
 *  Masalah 3054 : Hapus konteks lama, selalu, saat memuat sebuah sesi
 *  Masalah 3073 : Lewati proses pesan otomatis untuk tab HTTP Sessions
 *  Edisi 3100 : Konteks dalam lingkup perubahan mungkin tidak diterapkan
 *  Masalah 3142 : Tunjukkan secara tepat parameter yang dikecualikan melalui ZAP API
 *  Masalah 3157 : Perbandingan Sesi Eksepsi
 *  Masalah 3175 : Membatalkan/menyimpan Dialog bidang standar pada tombol escape
 *  Masalah 3192 : URL yang termasuk dalam konteks diabaikan oleh laba-laba
 *  Masalah 3211 : Tidak dapat menemukan .ZAP\_JVM.properties dengan %HOMEPATH% saat menggunakan zap.bat di jendela
 *  Masalah 3215 : Sejarah penyaring dialog tidak dapat diskalakan
 *  Masalah 3221 : Beberapa ikon tidak diskalakan dengan benar
 *  Masalah 3224 : Injeksi HTML di tab "Waspada"
 *  Masalah 3275 : Kecualikan Global URL (beta) - setelah tutup dan buka kembali tidak mengambil regex tambahan untuk mengecualikan URL
 *  Masalah 3278 : Setel ulang URL yang dikecualikan proxy pada sesi baru
 *  Masalah 3309 : Perbaiki penghitungan simpul pada tahap pra-pemindaian
 *  Isu 3320: Penciptaan yang benar dari bibit laba-laba Git/SVN
 *  Isu 3330: Menerapkan argumen konfigurasi pada urutan yang ditentukan

## ZAP API Berubah Titikterakhir: ##

### ACTION ascan / scan ###

Parameter url sekarang adalah opsional dan sebuah parameter konteksId telah ditambahkan. Anda harus menyediakan salah satu dari yang ini.

### TINDAKAN ascan / scanAsUser ###

Parameter url dan konteksid sekarang opsional. Anda harus menyediakan salah satu dari yang ini.

### TINDAKAN ascan / tambahkan kebijakan scan ###

Ditambahkan opsional peringatanAmbangbatas dan parameter kekuatanSerangan.

## ZAP API Titik akhir Baru: ##

### LIHAT ascan / pilihanMaxAturanDurasiDalamMenit ###

Mengembalikan waktu maksimum dalam beberapa menit sehingga sebuah aturan pemindai bisa berjalan bagi, nol tidak terbatas.

### LIHAT ascan / pilihanMaxAturanDurasiDalamMenit ###

Mengembalikan waktu maksimum dalam beberapa menit sehingga sebuah pemindai keseluruhan bisa berjalan bagi, nol tidak terbatas.

### TINDAKAN ascan / mengaturpilihanMaxAturanDurasiDalamMenit ###

Mengatur waktu maksimum dalam beberapa menit sehingga sebuah aturan pemindai bisa berjalan bagi, nol tidak terbatas.

### TINDAKAN ascan / mengaturpilihanMaxAturanDurasiDalamMenit ###

Mengatur waktu maksimum dalam beberapa menit sehingga sebuah pemindai keseluruhan bisa berjalan bagi, nol tidak terbatas.

### TINDAKAN ascan / pindaiperbaruikebijakan ###

Memperbarui kebijakan pemindai yang ditetapkan dengan peringatanAmbangbatas yang ditentukan atau parameter kekuatanSerangan.

### LIHAT istirahat / adalahistirahatsemua ###

Kembalikan dengan Benar jika ZAP akan melanggar pada kedua permintaan dan tanggapan.

### LIHAT istirahat / adalahIstirahatPermintaan ###

Kembalikan dengan Benar jika ZAP akan melanggar atas permintaan.

### LIHAT istirahat / adalahIstirahatTanggapan ###

Kembalikan dengan Benar jika ZAP akan melanggar atas tanggapan.

### LIHAT istirahat / httpPesan ###

Mengembalikan pesan HTTP saat ini dicegat (jika ada).

### TINDAKAN istirahat / istirahat ###

Kontrol global merusak fungsi. Jenis mungkin salah satu dari: http, http-request atau http-response. Keadaan mungkin bisa benar (untuk mengubah jeda untuk pada tipe yang ditentukan) atau salah (untuk berbalik memutuskan). Cakupan saat ini tidak digunakan.

### TINDAKAN istirahat / mengaturHttpPesan ###

Terlalu banyak menulis pesan yang saat ini dicegat dengan data yang disediakan.

### TINDAKAN istirahat / terus ###

Menyerahkan pesan yang saat ini dicegat dan membatalkan titik permintaan/tanggapan global.

### TINDAKAN istirahat / langkah ###

Menyerahkan pesan yang saat ini dicegat, permintaan atau tanggapan selanjutnya akan secara otomatis bisa dicegat.

### TINDAKAN istirahat / penurunan ###

Turunkan pesan saat dicegat.

### LIHAT inti / pilihanDnsTtlPertanyaanSukses ###

Mendapatkan TTL (dalam detik) dari pertanyaan DNS yang berhasil.

### TINDAKAN inti / kirimPermintaan ###

Mengirim permintaan HTTP, secara opsional berikut pengaturan ulang. Mengembalikan permintaan kiriman dan tanggapan penerimaan dan mengikuti pengaturan ulang, jika ada. Mode ini ditegakkan ketika mengirim permintaannya (dan mengikuti pengaturan ulang), permintaan manual khususnya tidak diizinkan pada mode 'Aman' maupun pada mode 'Terlindungi' jika keluar dari ruang lingkup.

### TINDAKAN inti / pilihanDnsTtlPertanyaanSukses ###

Menetapkan TTL (dalam detik) pertanyaan DNS yang berhasil (berlaku setelah ZAP mengulang kembali).

### Inti LAINNYA / mdreport ###

Menghasilkan laporan dalam format Turunnya harga.

### LIHAT httpsesi / situs ###

Menemukan semua situs yang mempunyai sesi.

### LIHAT pscan / scanHanyaDalamLingkup ###

Mengatakan apakah atau tidak pasif scan harus dilakukan hanya pada pesan yang ada di ruang lingkup.

### LIHAT pscan / mengaturScanHanyaDalamLingkup ###

Menetapkan apakah atau tidak pasif scan harus dilakukan hanya pada pesan yang ada di ruang lingkup.

### LIHAT laba-laba / semuaUrls ###

Menampilkan daftar URLs unik dari sejarah tabel berdasarkan HTTP pesan ditambahkan oleh laba-Laba.

### LIHAT laba-laba / pilihananakmaksimal ###

Mendapatkan jumlah maksimum node anak (per node) yang dapat merangkak, 0 berarti tidak ada batas.

### LIHAT laba-laba / mengaturPilihanAnakMaksimal ###

Menetapkan jumlah maksimum node anak (per node) yang dapat merangkak, 0 berarti tidak ada batas.

## Rincian Kerentanan ##

Berikut kerentanan telah dilaporkan dalam versi sebelumnya dari ZAP. Lainnya kurang serius masalah telah juga telah diperbaiki sebagai masalah tentu saja.
Banyak terima kasih untuk semua peneliti yang telah etis melaporkan masalah ini kepada kami melalui [program bounty bug][]. Jika anda memerlukan informasi lebih lanjut tentang kerentanan ini maka silahkan hubungi kami.

### RCE melalui Anti CSRF Bentuk Tes dan API Key Pengungkapan ###

Jika pengguna menggunakan Anti CSRF Bentuk Tes terhadap yang khusus dibuat halaman HTML maka API key itu bocor ke situs tersebut. Situs ini kemudian bisa mengakses ZAP API dan melakukan tindakan apapun, termasuk meng-upload ZAP script. Skrip hanya bisa untuk diunggah dari sistem file 'lokal' tetapi jika pengguna sedang menjalankan ZAP pada Window maka si penyerang bisa membuat sebuah skrip jahat tersedia melalui sebuah bagian SMB publik. Hal ini tampaknya ZAP untuk file lokal dan script itu di-upload dan dapat berjalan melalui API.
Yang dibutuhkan untuk kunci API atau nonce pada semua pekerjaan API adalah sebuah hasil langsung dari kerentanan ini, seperti mengubah add-on untuk menggunakan nonces untuk menurunkan risikonya dari kebocoran kunci API.

**Kredit: Artemy Bogdanov (@Abr1k0s)**
Artemy mendapatkan penghargaan hadiah bug sebesar $1000 sebagai suatu hasil dari ketundukan ini. Ini adalah hadiah bug pertama yang telah kami beri bayaran - selamat untuk Artemy!

### Windows Installer Rentan terhadap Pembajakan DLL ###

Pemasangan Window ZAP untuk semua versi naik untuk dan juga termasuk 2.5.0 yang mudah diserang terhadap Pembajakan DLL pada Windows 7 (dan versi terdahulunya). Ini adalah kerentanan di dalam pihak ke-3 installer InnoSetup. Yang 2.6.0 Installer (pada semua platform) yang sekarang dihasilkan dengan menggunakan Install4J.

Jika untuk beberapa sebab tertentu anda harus menginstal versi terdahulu dari ZAP pada Window 7 maka kami sarankan sebaiknya anda memindahkan pemasangan pada sebuah direktori yang bersih sebelum menjalankannya.

Perhatikan bahwa Burp Suite juga menggunakan Install4J jadi masa depan kerentanan di Install4j-installer yang dihasilkan dapat memenuhi syarat untuk Burp Suite bug bounty program: [https://hackersatu.com/portswigger][https_hackersatu.com_portswigger]

**Kredit: James kettle (Burp Suite)**

### Eksekusi Kode Arbitrer melalui Aplikasi Invoke Parameter Injeksi ###

Parameter HTML bisa jadi dibuat secara khusus untuk menyebabkan pelaksanaan kode semaunya, jika pengguna memilih untuk meminta aplikasi sasaran dengan sebuah permintaan yang mengandung parameter tersebut dari dalam ZAP.
Meminta Aplikasi add-on telah mengalami pembaruan untuk memperbaiki persoalan ini - semua pengguna ZAP sebaiknya memasang versi terbaru ini sebelum melanjutkan untuk menggunakan add-on.

**Kredit: Artemy Bogdanov (@Abr1k0s)**

### XSS melalui Formulir Uji Anti CSRF ###

Anti CSRF Bentuk Tes adalah rentan terhadap serangan XSS jika dijalankan terhadap yang khusus dibuat halaman HTML.
API sekarang menggunakan Konten yang kuat Kebijakan Keamanan untuk mencegah masalah tersebut

**Kredit: g\_sato - [https://bugcrowd.com/g\_sato][https_bugcrowd.com_g_sato]**

### API Rentan terhadap DNS Rebinding ###

API itu rentan terhadap penyerangan DNS Rebinding. Sekarang cek host header dan menolak setiap permintaan tak terduga dari tuan rumah.

**Kredit: Artemy Bogdanov (@Abr1k0s)**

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


[program bounty bug]: https://bugcrowd.com/owaspzap
[Opsi layar API]: HelpUiDialogsOptionsApi
[FAQ Kunci API]: https://github.com/zaproxy/zaproxy/wiki/FAQapikey
[https_hackersatu.com_portswigger]: https://hackerone.com/portswigger
[https_bugcrowd.com_g_sato]: https://bugcrowd.com/g_sato