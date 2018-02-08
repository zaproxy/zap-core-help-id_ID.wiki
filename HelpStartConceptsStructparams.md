# Parameter Struktural #

Parameter struktural adalah jenis [Struktural Pengubah][] yang mengidentifikasi parameter-parameter yang mewakili aplikasi struktur bukan pengguna data.


Di dalam aplikasi web 'tradisional' struktur aplikasi biasanya didefinisikan dengan jalur URL dan data yang terkandung dalam URL parameter dan data POST.
URL seperti:

 *  https://www.example.com/app/aaa?ddd=eee
 *  https://www.example.com/app/aaa?ddd=fff
 *  https://www.example.com/app/aaa?ddd=ggg

diwakili di dalam [Tab Situs][] sebagai satu 'simpul' di pohon:

 *  Situs
    
     *  https://www.example.com
        
         *  aplikasi
            
             *  GET:aaa(ddd)

Situsi pohon ini sangat penting karena mencerminkan pemahaman struktur aplikasi ZAP.
Jika hal ini tidak representasi yang baik dari struktur maka ZAP tidak akan mampu menyerang aplikasi secara efektif.

Dalam 'satu' halaman aplikasi parameter yang digunakan untuk menunjukkan logis 'halaman':

 *  https://www.example.com/app/aaa?page=p1&ddd=eee
 *  https://www.example.com/app/aaa?page=p2&ddd=fff
 *  https://www.example.com/app/aaa?page=p3&ddd=ggg

3 URL ini mewakili halaman logis yang berbeda, namun secara default ZAP masih akan mewakili mereka sebagai satu node:

 *  Situs
    
     *  https://www.example.com
        
         *  aplikasi
            
             *  GET:aaa(ddd,page)

Ini adalah masalah karena ZAP sekarang akan tidak menyerang semua fungsionalitas aplikasi.

Di ZAP istilah 'halaman' URL parameter adalah 'struktural parameter - parameter yang mendefinisikan bagian dari struktur aplikasi.
Anda dapat menentukan parameter struktural dengan menambahkan aplikasi ke [Konteks][] dan kemudian mengkonfigurasi mereka melalui [Sesi Konteks Struktur layar][].
Setelah anda melakukan ini halaman akan benar digambarkan sebagai 3 node:

 *  Sites
    
     *  https://www.example.com
        
         *  app
            
             *  aaa
                
                 *  GET:p1(ddd,page)
                 *  GET:p2(ddd,page)
                 *  GET:p3(ddd,page)

## Diakses via ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpUiDialogsSessionContext-struct" rel="nofollow">Sesi Konteks Struktur layar</a></td>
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
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">fitur</a></td>
   <td>disediakan oleh ZAp</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsStructmods" rel="nofollow">Struktural Pengubah</a></td>
   <td>kontrol yang mengubah cara ZAP merupakan struktur aplikasi</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td><a href="HelpStartConceptsDdc" rel="nofollow">Konten Didorong Data</a></td>
   <td>yang mengidentifikasi URL jalur yang mewakili data</td>
  </tr> 
 </tbody>
</table>


[Struktural Pengubah]: HelpStartConceptsStructmods
[Tab Situs]: HelpUiTabsSites
[Konteks]: HelpStartConceptsContexts
[Sesi Konteks Struktur layar]: HelpUiDialogsSessionContext-struct