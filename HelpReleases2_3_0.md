# Keluaran 2.3.0 #

Berikut ini beberapa perubahan yang dibuat dalam pelepasan 2.3.0:

## Perubahan yang penting: ##

### Jenis/versi ZAP 'lite' ###

Untuk pelepasan ini kami menyediakan sebuah *"lite"* jenis/versi ZAP sebagai tambahan ke *jenis/versi* "full". Ini berisi kode inti yang serupa, tetapi hanya mencakup lebih sedikit pengaya default. Tentu, Anda bisa mengunduh semua pengaya 'missing' dari pasar ZAP untuk 'upgrade' ke jenis/versi lite menjadi versi lengkap.
Bahwa *"lite"* jenis/versi ditujukan untuk pengguna baru keamanan yang membutuhkan lebih sedikit fungsi awal yang diharapkan akan lebih mudah dimulai. Versi ditujukan kepada orang-orang yang baru mengenal dengan keamanan yang membutuhkan sedikit fungsi utama sebagaimana diharapkan akan menjadi lebih mudah untuk dimulai. Ini juga akan sesuai untuk orang yang mencari unduhan yang lebih kecil atau mereka yang ingin menyesuaikan pengaya mana yang mereka pasang.

### Penunjang untuk perihal sisi klien (browser) ###

Sekarang Anda bisa melihat, mencegah, menyelewengkan, mengirim kembali dan membersihkan **perihal sisi klien**. Ini termasuk postMessages, jadi anda sekarang dapat mendeteksi kerentanan DOM yang berdasar XSS di postMessages. Ini adalah fase pertama dalam sebuah rangkaian perubahan yang direncanakan untuk mendukung tes aplikasi AJAX dan HTML5 bahkan lebih efektif lagi.

### Penunjang autentikasi yang ditingkatkan ###

ZAP penunjang untuk autentikasi yang telah lengkap dirubah menjadi mudah ditangani dalam tipe komplek **metode dan skenario autentikasi**. Penunjang juga telah ditambahkan untuk naskah yang ditetapkan pengguna yang mengijinkan anda untuk menangani skema autentikasi kebiasaan. Selain itu, sekarang ZAP dimengerti dan mengijinkan Anda untuk konfigurasikan **pengguna aplikasi peramban** jadi berbagai tindakan di seluruh ZAP bisa dikerjakan dari sudut pandang pengguna yang didefinisikan. Untuk memulai, periksa yang baru *Autentikasi* dan *Pemakai* panel-panel di Properti Sesi untuk setiap Konteks yang ditentukan.

### Dukungan untuk aplikasi tidak standar ###

Pelepasan ini termasuk dukungan untuk **Aplikasi 'halaman tunggal'** dan **pemisahan kunci-nilai tidak standar**Anda sekarang dapat mengawasi pengaturan ini melalui yang baru *Susunan* panel dalam Properti Sesi.

### Vektor Masukan Baru termasuk naskah yang ditentukan pengguna ###

ZAP mendukung pilihan baru untuk menentukan **masukan vektor-vektor** i. e. unsur-unsur sebuah permintaan bahwa ZAP akan menyerang. Pilihan-pilihan baru tersedia di *Active Scan Input Vectors/Aktif Vektor Masukan Pemindai* panel dari Pilihan. Dukungan juga telah ditambahkan untuk menentukan naskah-naskah kustom yang menentukan vektor-vektor masukan baru.

### Pindai kebijakan - kontrol berbutir bagus ###

Kebijakan pemindaian sekarang memiliki sebuah **kontrol berbutir bagus**, memungkinkan Anda untuk men-tweak peraturan pemindai individual. Anda juga bisa menentukan, memuat dan menyimpan kebijakan pemindaian, yang mengizinkan Anda mempertahankan sebuah perangkat kebijakan yang berkerja dengan baik dalam situasi yang berbeda.
Selain itu, dengan default ZAP tidak akan segera memindai parameter servis yang dikenal (e.g. \_\_VIEWSTATE) mempercepat proses pemindaian keseluruhan. Ini benar-benar dikonfigurasi pengguna, mengizinkan Anda menentukan parameter yang harus diabaikan oleh ZAP.

### Dialog pindai Aktif canggih ###

Sebuah yang baru *'Advanced Active Scan'* dialog mengizinkan Anda untuk menentukan dengan tepat bagaimana Anda ingin pemindaian aktif berfungsi. Ini mengizinkan Anda untuk menentukan **‘custom vectors’** bahwa secara eksplisit mendefinisikan senar yang ingin anda serang. Ini juga mendorong pilihan untuk memindai sebagai salah satu Pengguna yang telah Anda tetapkan untuk aplikasi yang sedang diuji. Mulai sebuah *Pemindaian Aktif Lanjutan* melalui *Peralatan* menu atau melalui *Serangan* bagian dari sebelah kanan klik menu popup.

### Pilihan baris perintah yang diperpanjang ###

Anda sekarang bisa menjalankan ZAP ‘inline’ dengan kata lain. **tanpa memulai UI ZAP atau sebuah daemon**. Dalam mode ini Anda dapat menjalankan serangan sederhana atau menjalankan naskah yang bisa mengakses semua fungsionalitas ZAP. Anda juga bisa menimpa salah satu pilihan yang didefinisikan dalam file konfigurasi melalui parameter baris perintah.

### Macam-macam dorongan API ###

API telah diperpanjang untuk mendorong lebih banyak fungsionalitas ZAP.

### Internasionalisasi file bantuan ###

File bantuan telah Internasionalisasi dan sekarang sedang dalam proses diterjemahkan ke dalam berbagai bahasa lain melalui https://crowdin.net/project/owasp-zap-help. Jika Anda menggunakan ZAP di salah satu bahasa dari berbagai bahasa yang kami dukung, maka file bantuan akan mencakup semua terjemahan yang tersedia untuk bahasa tersebut sementara kembali semula ke bahasa Inggris untuk frasa yang belum diterjemahkan.
Bahasa dengan jumlah yang besar diterjemahkan ke halaman bantuan yang diterjemahkan termasuk:

 *  Bahasa Bosnia
 *  Bahasa Perancis
 *  Bahasa Jepang
 *  Bahasa Spanyol

### Pintasan keyboard ###

Semua item menu bisa segera dipanggil melalui pintasan keyboard. Default ditetapkan terhadap semua kasus, tetapi Anda dapat mengkonfigurasikan preferensi Anda sendiri dalam *Keyboard* panel dari pilihan.

### Pilihan-pilihan baru UI ###

Terdapat sebuah pilihan baru untuk menggantikan tampilan sehingga tab yang dipilih dapat diambil ke **layar/kasa penuh**. Ini berguna ketika sedang menggunakan ZAP di layar kecil. Terdapat juga sebuah pilihan untuk **beralih visibilitas dari nama-nama tab** pada sebuah off/padam untuk lebih menghemat ruangan.

Sebagian besar daftar UI yang ada juga sudah dikonversi ke tabel-tabel, yang mana mengizinkan anda untuk mengubah lebar kolom dan menetapkan dengan tepat kolom mana yang ditampilkan, dan bagaimana tabel-tabel diurutkan.

### Fungsionalitas lain yang dipindahkan ke pengaya ###

Lebih banyak fungsi inti yang telah dipindahkan kedalam pengaya yang mana mengizinkan kita untuk kirim pembaharuan secara dinamik melalui pasar ZAP daripada membutuhkan pelepasan penuh yang baru.
Ini termasuk paket bahasa, jadi terjemahan yang dibuat di ZAP UI melalui https://crowdin.com.net/projects/owasp-zap dapat diunduh didalam ZAP atau terpasang secara otomatis.

### Aturan pemindaian aktif dan pasif yang baru dan lebih baik ###

Banyak kualitas merilis peraturan pemindaian aktif dan pasif telah diperbaiki. Ada aturan kualitas alfa dan beta yang baru dan banyak peraturan telah dipromosikan dari alfa ke beta dan dari versi beta untuk merilis kualitas.

### Perubahan dan penambahan lain-lain ###

 *  Opsi baru untuk menghentikan pengaturan pemindaian individual tanpa menghentikan keseluruhan pemindaian
 *  Tombol toolbar baru yang memungkinkan Anda membuat skrip Zest dengan cepat dan mudah.
 *  Grup yang baru untuk berbagi skrip ZAP (https://groups.google.com/group/zaproxy-scripts) sudah dibuat.
 *  Kelebihan dari aplikasi spider berdasarkan sumber metadata kontrol (SVN and Git) nampak melalui web server
 *  Kemampuan untuk memaksa jeda dari dalam skrip Proxy

## Daftar lengkap perubahan: ##

 *  Masalah 122 : Proses pencatatan UtasProksi berhenti membaca dengan pesan (URL) yang salah
 *  Masalah 207 : Meningkatkan: Tombol kombinasi
 *  Edisi 362: Daftar alerts diterima untuk disaring oleh seleksi di panel Sites
 *  Masalah 399 : Penanganan direktori zap.sh
 *  Masalah 412 : Aktifkan SSL/TLS yang tidak aman runding kembali pilihan yang tidak disimpan
 *  Masalah 416: Menormalkan bagaimana beberapa opsi terkait dikelola di seluruh ZAP dan meningkatkan kegunaan beberapa pilihan
 *  Edisi 485: Buat paket bahasa menjadi add-on
 *  Masalah 503 : Mengubah ketukan catatan kaki untuk menampilkan data dengan tampilan tabel bukan menggunakan daftar
 *  Masalah 572 : Ubah properti generate\_root\_ca ke fungsi dalam python API
 *  Edisi 575: Kembalikan daftar peringatan di API Python dan bukan kamus dengan satu entri
 *  Masalah 585 : Kesalahan Proxy - "502 Gateway buruk" kesalahan menanggapi sebagai "504 Batas waktu Gateway"
 *  Masalah 589 : Pindahkan ekstensi yang muncul ke ekstensi proyek ZAP
 *  Masalah 590 : Ramban yang dipaksakan menggunakan skema yang salah saat "mengunjungi" sebuah situs yang diakses melalui samabungan yang aman (HTTPS) pada sebuah porta yang bukan bawaan
 *  Masalah 591 : Situs/host yang tersedia (pada panel catatan kaki) menghilang mode dirubah ke "aman"
 *  Masalah 595 : Laba-laba gagal untuk memulai (panel catatan kaki) dengan situs yang diakses melalui sambungan yang aman (HTTPS) pada porta yang bukan bawaan
 *  Masalah 606 : Nonaktifkan tombol "mulai " pemindai saat pilihan "\_\_Pilih Situs\_\_" telah dipilih
 *  Edisi 607: Situs yang diminta secara manual ditampilkan seperti dipindai di panel footer saat dipilih di tab "Sites"
 *  Masalah 609: Berikan antarmuka umum untuk meminta negara dan mengakses data (HttpMessage and HistoryReference) yang ditampilkan di tab
 *  Masalah 613 : Pindahkan ekstensi pesan Http mentah yang disimpan ke ekstensi proyek ZAP
 *  Masalah 619 : Pindahkan ekstensi ramban yang dipaksa ke ekstensi proyek ZAP
 *  Masalah 620 : Pindahkan berkas ramban yang dipaksa ke ekstensi proyek ZAP
 *  Masalah 783 : matikan harus menjadi sebuah metode pada python zap.core api
 *  Edisi 788: Update Java untuk Mac dirilis
 *  Masalah 793 : Pengesahan / Metode Manajemen sesi yang memuat secara dinamis pada API tidak bisa diandalkan
 *  Masalah 799 : Menambahkan Pengesahan Http sebagai sebuah Metode Pengesahan
 *  Masalah 803 : Jalur untuk /trunk/scr/help/zaphelp/zaphelp/credits.html
 *  Masalah 804 : Menambahkan Dukungan untuk berbagai jenis Pengesahan untuk sebuah Konteks
 *  Masalah 805 : Menambahkan Dukungan untuk berbagai jenis Manajemen Sesi untuk sebuah Konteks
 *  Masalah 806 : Menambahkan Dukungan untuk Pengguna webapp
 *  Edisi 807: Kesalahan saat memuat ZAP saat Quick Start Tab ditutup
 *  Masalah 816 : Menambah klik-kanan Salin/Tempel & Temukan pilihan pada dialog Encode/Decode/Hash
 *  Masalah 817 : Python API tidak menangani "lainnya" operasi dengan benar
 *  Masalah 822 : Java Api: ApiResponseSet.getAttributes() tidak bekerja
 *  Masalah 825 : versi Lama dari Badak termasuk dalam direktori lib
 *  Issue 827: Bukti awal sesi tidak lebih rendah jika ditambahkan melalui dialog pilihan
 *  Issue 828: Saat mengakses NullPointerException tampilan HttpSessions API "sessionTokens" saat sebuah situs tidak ada atau tidak memiliki token
 *  Masalah 829 : JSONException akan memanggil tampilan API tanpa parameter yang diperlukan
 *  Masalah 830 : Klien API Java tidak mengkodekan parameter kueri saat mengirim permintaan ke ZAP API
 *  Masalah 832 : Http tab sesi harus dibersihkan saat sesi baru dibuat
 *  Masalah 837 : Pembaharuan, selalu, permintaan HTTP dikirim/diteruskan oleh proksi ZAP
 *  Masalah 838 : Cari API - Tambah tampilan pencarian yang mengembalikan pesan-pesan HTTP
 *  Masalah 839 : Cari API - Tambah tampilan pencarian yang mengembalikan pesan-pesan dalam format Arsip HTTP
 *  Masalah 840 : Inti Api - Perbolehkan untuk mendapatkan pesan dalam format Arsip HTTP
 *  Masalah 841 : NullPointerPengecualian setelah mengirim manual permintaan HTTP dengan EkstensiSejarah dinonaktifkan
 *  Masalah 842 : NullPointerPengecualian sementara aktif pemindaian dengan EkstensiAntiCSRF dinonaktifkan
 *  Masalah 843 : NullPointerPengecualian setelah mengirim/proxy HTTP permintaan dengan EkstensiAntiCSRF dinonaktifkan
 *  Masalah 844 : NullPointerPengecualian sambil menyerukan "Scan kebijakan" dialog dengan EkstensiPasifScan dinonaktifkan
 *  Masalah 845 : RingkasanJuri menambahkan dua kali untuk BiayadasarJuri2 di PerpanjanganPemuat\#menambahBiayaJuri
 *  Masalah 846 : NullPointerPengecualian sementara aktif pemindaian dengan EkstensiScript dinonaktifkan
 *  Masalah 849 : NullPointerPengecualian sementara otentikasi dengan EkstensiSejarah dinonaktifkan
 *  Masalah 852 : Pencarian API - URL pandangan kembali URL yang sama beberapa kali
 *  Masalah 853 : Inti API - Memungkinkan untuk mendapatkan jumlah alert
 *  Masalah 854 : Inti API - Memungkinkan untuk mendapatkan jumlah pesan
 *  Masalah 855 : Inti API - Memungkinkan untuk mendapatkan pesan oleh ID
 *  Masalah 856 : Inti API - Memungkinkan untuk mendapatkan peringatan oleh ID
 *  Masalah 857 : Inti API - "peringatan" lihat mungkin kembali tak terduga peringatan ketika pagination digunakan
 *  Masalah 858 : Inti API - "pesan" lihat mungkin kembali tak terduga pesan ketika pagination digunakan
 *  Masalah 859 : PSbisa API - Memungkinkan untuk mengaktifkan/menonaktifkan pasif peninjauan
 *  Masalah 860 : PScan API - Memungkinkan untuk daftar/mendapatkan pasif scanner
 *  Masalah 861 : PScan API - Memungkinkan untuk mengaktifkan/menonaktifkan semua pasif scanner
 *  Masalah 862 : PScan API - Memungkinkan untuk mengaktifkan/menonaktifkan diberikan pasif scanner
 *  Masalah 863 : AScan API - Memungkinkan untuk daftar/mendapatkan aktif scanner
 *  Masalah 864 : AScan API - Memungkinkan untuk mengaktifkan/menonaktifkan semua aktif scanner
 *  Masalah 865 : AScan API - Memungkinkan untuk mengaktifkan/menonaktifkan aktif yang diberikan scanner
 *  Issue 866: Lansiran terus HttpMessage lebih lama dari yang dibutuhkan saat HistoryReference diset / tersedia
 *  Masalah 867 : HttpMessage\#getFormParams harus kembali kosong TreeSet jika permintaan tubuh tidak "x-www-form-urlencoded"
 *  Masalah 868 : Inti API - "pesan" lihat tidak mengembalikan dalam/sementara pesan
 *  Masalah 869 : Membedakan proksi permintaan dari (ZAP) permintaan pengguna
 *  Masalah 870 : Mengubah UtamaAlatbatangJuri ini memperluas tombol untuk menggunakan DasarKelompok dan Tindakan
 *  Masalah 871 : Judul tidak diperbarui ketika sesi namanya diubah melalui alat utama bar tombol "Sesi Sifat..."
 *  Masalah 872 : Inti API - Memungkinkan untuk mengirim permintaan manual
 *  Masalah 873 : Inti API - Memungkinkan untuk mengirim manual permintaan dalam format HAR
 *  Masalah 874 : Perubahan MerubahJuriAlatbatangPabrik untuk menggunakan Tindakan
 *  Masalah 875 : Menghapus direktori i18n
 *  Masalah 876 : Mencela Bulu halusJuri\#JURI\_NAMA
 *  Masalah 877 : PerluasanMeledakMenuItem\#adalahMemukinkanUntukAnggota disebut dua kali pada beberapa meledak menu setiap kali ditampilkan menggunakan UtamaMeledakDaftar makanan
 *  Masalah 878 : PerluasanMeledakMenuItem\#memperolehMenuIndex() karena tidak ada efek di UtamaMeledakDaftar makanan
 *  Masalah 879 : Menu pop up "Konteks laba-laba..." diaktifkan meskipun Perpanjangan Laba-laba dinonaktifkan
 *  Masalah 880 : Ingat terakhir direktori yang dipilih ketika menambahkan kustom fuzz berkas
 *  Masalah 881 : Gagal segera jika zapdb.script berkas tidak ditemukan
 *  Masalah 882 : Hapus item menu pop up "Copy" yang ditunjukkan pada tab "Paksa Jelajahi"
 *  Masalah 884 : Penyumbat-n-Terjangan tahap 2
 *  Masalah 885 : API - Tindakan' respon tidak ditampilkan ketika menggunakan format HTML
 *  Masalah 886 : Main menu pop up dipanggil dua kali pada beberapa komponen
 *  Masalah 887 : Scanner' jeda dengan konsisten seleksi/diaktifkan negara
 *  Masalah 888 : Pencarian API - URL pandangan mungkin kembali tak terduga Url ketika pagination digunakan
 *  Masalah 889 : JSONPengecualian sambil memanggil API "lain-lain" tanpa parameter yang dibutuhkan(s)
 *  Masalah 890 : Memungkinkan untuk menghapus "Keluar" biaya
 *  Masalah 891 : Target membangun "menghasilkan-javadocs" harus menerapkan SVN mime-tipe milik untuk semua berkas yang dihasilkan
 *  Masalah 892 : Menyembunyikan tanggapan tubuh panjang di Referensi Sejarah mungkin tidak benar
 *  Masalah 896 : PnH: Bendera bulu halus apapun serangan yang melanda DOM XSS peramal
 *  Masalah 897 : Tambahkan JTongkat Dasar yang memungkinkan untuk mengatur alat cara berbasis teks pada tombol negara
 *  Masalah 898 : Ganti semua tombol yang mengatur alat cara berbasis teks pada tombol ini negara dengan PertengkaranTongkatDasar
 *  Masalah 899 : Menghapus "manual" memperbarui tombol beralih' ikon didasarkan pada tombol negara
 *  Masalah 900 : LiarPenjelasanPengecualian ketika memohon utama meletus menu dengan menu atau super menu dengan menu index
 *  Masalah 901 : Meletus menu "berhasil" pemisah tidak ditambahkan ketika menggunakan sub-menu di UtamaMeletusMenu
 *  Masalah 902 : Mengubah semua PerpanjanganPencocok\#kait(PerpanjanganMenghubungkan) utama cara untuk memanggil dasar pelaksanaan
 *  Masalah 903 : Ganti opsi' benang slider untuk menggunakan komponen yang sama
 *  Masalah 904 : Tambahkan tombol grup yang mengizinkan untuk membatalkan pilihan tombol yang dipilih
 *  Masalah 905 : Tautan salah di halaman bantuan "Break tab"
 *  Masalah 910 : Pengguna Paksa tidak dapat diubah
 *  Masalah 911 : API AScan - Mengubah tampilan "pemindai" untuk memasukkan status pemindai aktif
 *  Masalah 912 : API PScan - Mengubah tampilan "pemindai" untuk memasukkan status pemindai pasif
 *  Masalah 913 : API AScan - Mengizinkan untuk daftar/dapatkan kebijakan pemindai aktif
 *  Masalah 914 : API AScan - Mengizinkan untuk mengaktifkan kebijakan pemindai aktif
 *  Masalah 915 : Riwayat penyaringan secara dinamis berdasarkan pilihan di situs window
 *  Masalah 919 : Memungkinkan kerentanan.xml untuk lokal BaikPertamaKesalahan
 *  Masalah 920 : Tambah sertakan/kecualikan pola url ke penyaringan riwayat
 *  Masalah 921 : PnH2: terbuka seperti dipantau url
 *  Masalah 923 : Izinkan batasan aturan individu dan kekuatan yang harus diatur melalui GUI
 *  Masalah 925 : masalah laporan HTML
 *  Masalah 929 : AScan API - Memungkinkan untuk mengatur kekuatan serangan dan ambang batas siaga aktif pemindai kebijakan dan aktif pemindai
 *  Masalah 930 : AScan API - Memungkinkan untuk daftar/mendapatkan aktif Pemindai dengan kebijakan ID
 *  Edisi 931: Izinkan ekstensi untuk mengambil args baris perintah dalam mode GUI
 *  Edisi 932: Biarkan skrip yang akan ditentukan pada baris perintah
 *  Issue 933: Secara otomatis menentukan install dir
 *  Edisi 934: Tangani file pada baris perintah melalui ekstensi
 *  Edisi 935: Perbaiki identifikasi versi Java
 *  Edisi 939: ZAP harus menerima koneksi SSL di port non-standar secara otomatis
 *  Masalah 947 : Laba-laba gagal pada Url dengan karakter liar
 *  Edisi 950: Mengatasi add-on yang berisi file yang disalin langsung ke direktori plugin
 *  Masalah 951 : TLS' versi 1.1 dan 1.2 tidak diaktifkan secara kegagalan
 *  Masalah 954: Perubahan pada bidang tertentu di GUI tidak disimpan setelah mengklik OK / Proceed
 *  Masalah 955: fokus keyboard hilang saat tubuh besar ditemukan
 *  Masalah 956 : Salin URL jangan banyak menyalin
 *  Masalah 957 : Referensi untuk waspada "X-Isi-Tipe-Pilihan depan yang hilang"
 *  Masalah 963 : Menambahkan-atas yang ditambahkan ke blocklist jika itu tidak bisa dihapus pada pembaruan
 *  Masalah 965 : Dukungan 'halaman' aplikasi dan 'non standar' parameter pemisah
 *  Masalah 966 : Quickstart perintah garis opsi
 *  Masalah 967 : Tidak sahParameterPengecualian sementara memperbarui "Naskah Menghibur" menambahkan-atas
 *  Masalah 968 : Mengizinkan untuk memilih protokol SSL/TLS yang diaktifkan
 *  Masalah 969 : Proxy - Jangan sertakan respon tubuh saat menjawab permintaan ATASAN yang tidak berhasil
 *  Masalah 970 : Tubuh dari permintaan HAPUS harus dikirim/meneruskan
 *  Masalah 974 : Pindai elemen jalan URL
 *  Masalah 975 : Invers Pencarian Fuzz Hasil Kereta
 *  Masalah 976 : laba-Laba Hubungan Serangan menyebabkan penglabahan di luar hubungan
 *  Masalah 979 : Situs dan Peringatan pohon bisa mendapatkan rusak
 *  Masalah 981 : Internasionalisasi berkas bantuan
 *  Masalah 982 : API kunci
 *  Masalah 986 : Baru ScanProgress dialog implementasi dan plugin melewatkan fungsi
 *  Masalah 987 : Izinkan nilai file konfigurasi yang sewenang-wenang diatur melalui baris perintah
 *  Masalah 988: Bantuan ZAP rusak sebelum memulai
 *  Masalah 989 : Tambahkan opsi klik kanan "Tambahkan pengguna" pada sesi HTTP
 *  Masalah 991 : Permintaan tinjauan aturan Tambahan/Pindai - Persistent XSS
 *  Masalah 996 : Pastikan semua dialog ditutup saat tombol pelarian ditekan
 *  Masalah 997 : Sisi.Buka mengeluh tentang penggunaan addPath yang tidak semestinya
 *  Masalah 998 : Pencarian regexp konyol membunuh ZAP
 *  Masalah 999 : Sejarah dimuat dengan urutan yang salah
 *  Masalah 1002 : Tambahkan dukungan untuk Otentikasi melalui skrip
 *  Masalah 1003 : Kerentanan Pengujian Plugin XXE
 *  Masalah 1004 : Penyingkapan sumber kode menggunakan meta-data Git
 *  Masalah 1005 : Penyingkapan Kode Sumber dengan menggunakan meta-data Subversi
 *  Masalah 1006 : Spidering dari aplikasi web menggunakan meta-data Git
 *  Masalah 1007 : Pengabahan aplikasi jaringan menggunakan menggunakan Subversi (SVN) meta-data
 *  Masalah 1010 : Mengizinkan untuk menyortir hasil fuzz
 *  Masalah 1012 : Menyandi / menguraikan sandi Dialog - mendukung pengkodean HTML dan JavaScript IdealFirstBug
 *  Masalah 1016 : Masalah tampilan pengkodean HTML di credits.html
 *  Masalah 1017 : Wakil kumpulan ke 0.0.0.0 menyebabkan salah PAC berkas yang akan dihasilkan
 *  Masalah 1018 : Memberikan RingkasanAppParamStopkontak penerapan akses ke jenis parameter
 *  Masalah 1019 : ZAP memulai dengan buruk JAWA\_RUMAH menunjukkan membingungkan pesan kesalahan
 *  Masalah 1020 : Duplikat "Tubuh: Tabel" penyumbat-bisa melihat pada Permintaan/Istirahat biaya
 *  Masalah 1021 : KeluarKeluarDariMemoriKesalahan sambil berjalan aktif pengamatan
 *  Masalah 1022 : Wakil - Memungkinkan untuk mengganti wakil pesan
 *  Masalah 1023 : Skrip Konsol - Tombol Lari/Berhenti dengan keadaan tidak konsisten
 *  Masalah 1024 : Besar Tanggapan pandangan ditampilkan bahkan jika tanggapan tubuh tidak hadir
 *  Masalah 1025 : BatalpetunjukPengecualian sambil menekan tombol dengan "Naskah Menghibur" teks area yang dipilih
 *  Masalah 1030 : Memuat dan menyimpan pengamatan kebijakan
 *  Masalah 1031 : Menambahkan Parameter Pengecualian kemampuan untuk Aktif Pengamatan
 *  Masalah 1032 : Tambahkan dukungan API untuk Naskah Otentikasi Berbasis
 *  Masalah 1033 : org.zawakil.clientapi.inti.Peringatan tidak menimpa sama() cara
 *  Masalah 1037 : JSON RPC parameter yang tidak diatur dengan benar
 *  Masalah 1039 : Meningkatkan Luar Pengalihan stopkontak Ketepatan
 *  Masalah 1041 : Aktif Pengamatan stopkontak jangan memulai jika situs lokal untuk 127.0.0.1
 *  Masalah 1042 : Memiliki masalah yang signifikan pembukaan sesi sebelumnya
 *  Masalah 1043 : Custom aktif memindai dialog
 *  Masalah 1044 : Dipaksa User Mode tidak bertahan di Sesi menyimpan/beban
 *  Masalah 1046 : getHttpCookies() metode dalam HttpResponseHeader tidak benar mengatur domain
 *  Masalah 1047 : Backup File tidak terdeteksi oleh Zap
 *  Masalah 1049 : Cepat beberapa pola pencarian komponen
 *  Masalah 1050 : Scripting berbasis Vektor Masukan
 *  Masalah 1051 : Zap dapat terikat layanan untuk semua antarmuka jaringan
 *  Masalah 1052 : Callback API untuk aktif scan plugin
 *  Masalah 1053 : String kesamaan dan SKB algoritma komponen
 *  Masalah 1055 : Beban ekstensi sebelum plugin
 *  Masalah 1057 : Tambahkan Ekstensi.postInstall() metode untuk posting menginstal tindakan
 *  Masalah 1059 : Tambahkan kelompok dari setiap dua elemen dukungan untuk Script Otentikasi Berbasis
 *  Masalah 1060 : Tambahkan JRuby dukungan untuk Script Otentikasi Berbasis
 *  Masalah 1061 : Pilih yang tepat Script Type, Mesin dan Template saat membuat script baru
 *  Masalah 1063 : Pilihan untuk men-decode tambahkan gzip konten (sedang menangani kompresi untuk script)
 *  Masalah 1065 : Mengubah nama ExtensionScripts untuk ExtensionScriptsConsole Rawatan
 *  Masalah 1066 : Tambahkan dukungan untuk dengan cepat membuat Script Otentikasi Berbasis dari script UI
 *  Masalah 1068 : Zap tidak mendeteksi kode sumber dalam tanggapan
 *  Masalah 1069 : Dukungan .-: dalam Semangat variabel nama
 *  Masalah 1071 : Menggunakan Semangat-Script "Ganti dalam respon tubuh" memberikan salah header Content-Length.
 *  Masalah 1072 : SQLDataException: data pengecualian: data string, kan pemotongan
 *  Masalah 1074 : Tambahkan opsi untuk hanya menampilkan keluaran dari skrip yang ditampilkan
 *  Masalah 1075 : Mengubah Riwayat Tabel untuk menghapus catatan dalam batch Kinerja
 *  Masalah 1076 : Ubah pemindai aktif agar tidak menghapus pesan sementara yang dihasilkan Kinerja
 *  Masalah 1077 : Ubah (HTTP) fuzzer untuk tidak menghapus pesan sementara yang dihasilkan Kinerja
 *  Masalah 1078 : Ubah Perpanjangan istirahat untuk mundur ke basis pesan breakpoint manajer implementasi
 *  Masalah 1079 : Hapus pemisah menu pop up utama yang salah letak
 *  Masalah 1080 : Panduan Pengguna Halaman HTML yang salah bergantung pada penyandian standar platform
 *  Masalah 1081 : ExtensionPopupMenu harus "memberi tahu" anak ExtensionPopupMenu (dan ExtensionPopupMenuItem) ketika pop up dipanggil
 *  Masalah 1082 : Pencocokan URL pencarian disorot dalam posisi yang salah
 *  Masalah 1083 : Mencela metode ExtensionPopupMenuItem\#isSuperMenu()
 *  Masalah 1084 : NullPointerException saat memilih sebuah simpul di "Situs" tab
 *  Masalah 1085 : Jangan menambahkan/menghapus pop up menu item melalui metode View\#getPopupMenu()
 *  Masalah 1086 : Mengizinkan untuk menambahkan secara dinamis/menghapus pemindai pasif
 *  Masalah 1087 : Mengubah ekstensi untuk menambahkan secara dinamis pemindai pasif
 *  Masalah 1088 : Mencela metode ExtensionPopupMenu\#prepareShow
 *  Isu 1089 : Perubahan ExtensionPopupMenu untuk menghormati ekstensi pop up metode
 *  Isu 1090 : Jangan menambahkan pop up menu jika target ekstensi tidak diaktifkan
 *  Isu 1091 : CoreAPI - tidak mendapatkan Id sementara catatan sejarah
 *  Masalah 1092 : SearchThread - tidak mendapatkan Id dibuang pesan
 *  Masalah 1093 : Tambahkan permintaan HTTP tampilan tubuh yang memperingatkan tubuh besar
 *  Masalah 1094 : Perubahan ExtensionManualRequestEditor untuk hanya menambahkan melihat komponen jika dalam mode GUI
 *  Masalah 1095 : Mengganti utama muncul sub menu dengan ExtensionPopupMenu saat yang tepat
 *  Masalah 1096 : AddOnLoader panggilan yang salah memberitahukan metode setelah menghapus add-on file
 *  Masalah 1097 : Bergerak "Jalankan aplikasi" (memohon) ekstensi untuk zap-ekstensi proyek
 *  Masalah 1098 : Bergerak AJAX Spider halaman bantuan untuk "Ajax laba-Laba" add-on (dan memperbarui mereka)
 *  Masalah 1099 : Memungkinkan anda untuk membubuhi keterangan pilihan metode sebagai diabaikan untuk ZAP API
 *  Masalah 1100 : Keterangan pilihan metode yang tidak boleh terkena di ZAP API
 *  Issue 1101 : Change passive scanners to expose its IDs
 *  Masalah 1102 : Ajax Spider - Ganti ajax laba-laba yang diproksikan dengan core proxy
 *  Masalah 1103 : Script Konsol yang Memungkinkan untuk menghapus output bahkan jika "jelas run" diaktifkan
 *  Masalah 1104 : Ganti semua tombol yang mengatur tool tip berbasis teks pada tombol ini negara dengan ZapToggleButton (add-ons)
 *  Masalah 1105 : Menghapus "manual" update tombol beralih' ikon didasarkan pada tombol negara (add-ons)
 *  Masalah 1106 : HistoryList pemetaan sejarah ID untuk daftar indeks tidak diperbarui ketika sejarah entri dihapus
 *  Masalah 1110 : laba-Laba API - Mampu untuk mengatur berapa parameter yang ditangani menggunakan API
 *  Masalah 1111 : Check for Updates pada startup akan (secara otomatis) dinonaktifkan ketika mengakses menu "Options" dialog
 *  Masalah 1112 : Perubahan ZAP (core) untuk mendukung add-on baru dir struktur
 *  Masalah 1113 : Perubahan add-on dir struktur (bantuan dan sumber daya)
 *  Masalah 1118 : Alert Tab bisa keluar dari sinkronisasi
 *  Masalah 1119 : laba-Laba tidak mendeteksi beberapa bentuk pada URL yang sama
 *  Masalah 1120 : Uninstall menambahkan-atas gagal jika aturan penggunaan pesan berkas di uninstall
 *  Masalah 1121 : Pengamatan kemajuan percakapan dapat menyebabkan UI membeku
 *  Masalah 1122 : Menambahkan-atas tambahan info
 *  Masalah 1125 : tidak Bisa dimasukkan lagi kelompok dari setiap dua elemen naskah sebagai wakil naskah
 *  Masalah 1126 : Bug di breakpoint filter
 *  Masalah 1127 : permintaan Fitur: Mengizinkan naskah untuk menghasilkan istirahat
 *  Masalah 1131 : Dukungan Semangat Mencegat tindakan dalam tambahan
 *  Masalah 1132 : HttpPengirim mengabaikan "Kirim satu kue depan permintaan" pilihan
 *  Masalah 1134 : Pasif Pengamatan Aturan regexes tidak divalidasi
 *  Masalah 1135 : Pasar biaya tidak dapat diperbarui jika cfu berjalan di mulai
 *  Masalah 1137 : ZAP kunci hingga saat menghapus bengkak
 *  Masalah 1138 : Perubahan aturan pemindai pasif tidak tersimpan
 *  Masalah 1145: Penguraian dokumen kuki bermasalah jika koma digunakan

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