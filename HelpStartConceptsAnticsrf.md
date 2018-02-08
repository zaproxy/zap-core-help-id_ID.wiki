# Token Anti Anti CSRF #

Nti CSRF token (pseudo) random parameter yang digunakan untuk melindungi terhadap Cross Site Request Forgery (CSRF) serangan.
Namun mereka juga membuat penetrasi penguji pekerjaan yang sulit, terutama jika token diregenerasi setiap kali form yang diminta.


ZAP mendeteksi anti CSRF token murni dengan atribut nama-nama - daftar nama atribut yang dianggap anti CSRF token dikonfigurasi menggunakan [Pilihan Anti CSRF layar][].
Ketika ZAP mendeteksi token ini mencatat nilai token dan URL yang dihasilkan token.
Scanner lainnya, seperti [aktif scanner][], memiliki pilihan yang penyebab ZAP untuk secara otomatis menumbuhkan token ketika diperlukan.

## Lihat juga ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">Ikhtisar UI</a></td>
   <td>untuk ikhtisar antarmuka pengguna</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpStartConceptsConcepts" rel="nofollow">Fitur</a></td>
   <td>disediakan oleh ZAP</td>
  </tr> 
 </tbody>
</table>


[Pilihan Anti CSRF layar]: HelpUiDialogsOptionsAnticsrf
[aktif scanner]: HelpStartConceptsAscan