# Manajemen Sesi #

ZAP menangani beberapa jenis sesi pengelolaan (disebut **Metode Sesi Pengelolaan**) itu bisa digunakan untuk situs web / aplikasi web. Setiap **[Konteks][]** memiliki penjelasan Metode Sesi Pengelolaan yang menentukan bagaimana sesi disimpan.

Sejauh ini, hanya metode sesi pengelolaan terbukti berdasarkan cookie dan HTTP diimplementasikan, namun sistem ini mendukung penambahan metode baru yang mudah, sesuai kebutuhan pengguna.

### Sesi Pengeolaan Berdasarkan Cookie ###

Dalam kasus metode ini sesi dilacak cookie. Saat ini, token sesi yang digunakan diimpor dari sebuah [HTTP Sesi][] Perluasan.

### HTTP Pembuktian Sesi Pengelolaan ###

Dalam kasus metode ini sesi dikelola dengan permintaan header HTTP `Otorisasi`.

## Konfigurasi melalui ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts#sm" rel="nofollow">Sesi Hubungan Dialog</a></td> 
   <td></td> 
  </tr> 
 </tbody>
</table>

## Melihat juga ##

<table> 
 <tbody>
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="https://youtu.be/cR4gw-cPZOA" rel="nofollow">Youtube tutorial</a></td> 
   <td>dari Pembuktian, Sesi Pengelolaan dan Pengguna Pengelolaan sifat ZAP [keluaran link ke https://youtu.be/cR4gw-cPZOA].</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiOverview" rel="nofollow">UI Ringkasan</a></td> 
   <td>untuk ringkasan bagi pengguna antarmuka</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpStartConceptsConcepts" rel="nofollow">Bersifat</a></td> 
   <td>disediakan oleh ZAP</td> 
  </tr> 
  <tr> 
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td> 
   <td><a href="HelpUiDialogsSessionContexts" rel="nofollow">Sesi Hubungan Dialog</a></td> 
   <td>untuk ringkasan bagi Sesi Pemilikan</td> 
  </tr> 
 </tbody>
</table>


[Konteks]: HelpStartConceptsContexts
[HTTP Sesi]: HelpStartConceptsHttpsessions