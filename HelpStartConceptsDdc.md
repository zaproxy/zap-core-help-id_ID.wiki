# Konten Didorong Data #

Data driven konten jenis [Struktural Pengubah][] yang mengidentifikasi URL jalur yang mewakili data.


Dalam aplikasi web 'tradisional', struktur aplikasi biasanya didefinisikan oleh jalur URL dan data terkandung dalam parameter URL dan data POST.
URL seperti:

 *  https://www.example.com/app/aaa?ddd=eee
 *  https://www.example.com/app/aaa?ddd=fff
 *  https://www.example.com/app/bbb?ddd=eee

diwakili dalam [Tab situs][] sebagai dua 'node' di pohon:

 *  Situs
    
     *  https://www.example.com
        
         *  aplikasi
            
             *  GET:aaa(ddd)
             *  GET:bbb(ddd)

Pohon Situs sangat penting karena mencerminkan pemahaman ZAP tentang struktur aplikasi.
Jika bukan representasi struktur yang bagus maka ZAP tidak akan bisa menyerang aplikasi secara efektif.

Beberapa aplikasi menyertakan data di jalur URL.
Sebagai contoh:

 *  https://www.example.com/app/company1/aaa?ddd=eee
 *  https://www.example.com/app/company2/aaa?ddd=fff
 *  https://www.example.com/app/company3/aaa?ddd=ggg

Ketiga URL ini mewakili halaman yang sama namun dengan data yang berbeda, namun secara default ZAP akan mewakili mereka sebagai tiga node terpisah:

 *  Situs
    
     *  https://www.example.com
        
         *  aplikasi
            
             *  perusahaan1
                
                 *  GET:aaa(ddd)
             *  company2
                
                 *  GET:aaa(ddd)
             *  company3
                
                 *  GET:aaa(ddd)

Ini adalah masalah karena ZAP sekarang akan menyerang semua 3 halaman ketika hanya perlu menyerang salah satu dari mereka.
Dalam hal ini menyerang halaman yang sama 3 kali bukan masalah besar, tapi kalau punya ratusan atau ribuan dari halaman seperti ini akan secara signifikan meningkatkan waktu yang dibutuhkan untuk memindai aplikasi.

Dalam istilah ZAP, simpul 'perusahaan' adalah 'konten berbasis data' - elemen jalur URL yang berisi data bukan mewakili bagian dari struktur aplikasi.
Anda dapat menentukan konten yang digerakkan data dengan menambahkan aplikasi ke a [Konteks][] dan kemudian mengkonfigurasi mereka melalui [Tab situs][] 'Bendera sebagai konteks -> *Nama Konteks* Data driven node 'klik kanan item menu
Setelah Anda melakukan ini, halaman akan diwakili dengan benar sebagai 1 node:

 *  Situs
    
     *  https://www.example.com
        
         *  aplikasi
            
             *  «perusahaan»
                
                 *  GET:aaa(ddd)

Karakter « dan » digunakan untuk menandakan bahwa ini adalah sebuah node 'khusus' dan nama node (dalam hal ini 'perusahaan') bisa diatur oleh anda untuk menandakan apa yang mewakili node itu.

## Diakses melalui ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsSites" rel="nofollow">Sites tab</a></td>
   <td>'Flag as Context -&gt; <i>Context Name</i> Data driven node' right click menu item</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiTabsHistory" rel="nofollow">Sejarah tab</a></td>
   <td>'Flag as Context -&gt; <i>Context Name</i> Data driven node' right click menu item</td>
  </tr> 
 </tbody>
</table>

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk gambaran dari antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Fitur</a></td>
   <td>disediakan oleh ZAP</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsStructparams" rel="nofollow">Parameter Struktural</a></td>
   <td>yang mengidentifikasi parameter-parameter yang mewakili struktur aplikasi bukan data pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContext-struct" rel="nofollow">Sesi Konteks Struktur layar</a></td>
  </tr> 
 </tbody>
</table>


[Struktural Pengubah]: HelpStartConceptsStructmods
[Tab situs]: HelpUiTabsSites
[Konteks]: HelpStartConceptsContexts