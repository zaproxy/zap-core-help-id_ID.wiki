# Fuzzer tab #

The Fuzzer tab shows you the requests and responses performed when you [fuzz][] a string.
Selecting a row see the full requests and responses. You can also search for strings in the fuzz results using the [Search tab][].


## HTTP Fuzzer results ##

The results have to be manually assessed to know if any vulnerability was found.
Meaning of values of the "State" column:

 *  "Successful" - the message was successfully sent/received;
 *  "Error" - an error occurred while creating or sending/receiving the message (for example: malformed HTTP message, time out while reading the response);
 *  "Reflected" - the injected fuzz string (value of "Fuzz" column) was found in the response body.

## Right click menu ##

Right clicking on a row will bring up a menu which will allow you to:

### Keluarkan dari ###

This menu has the following submenus:

#### Proxy ####

This will exclude the selected nodes from the proxy. They will still be proxied via ZAP but will not be shown in any of the tabs.
This can be used to ignore URLs that you know are not relevant to the system you are currently testing.
The nodes can be included again via the [Properti Sesi][] dialog

#### Scanner ####

This will prevent the selected nodes from being actively scanned.
The nodes can be included again via the [Properti Sesi][] dialog

#### Spider ####

This will prevent the selected nodes from being spidered.
The nodes can be included again via the [Properti Sesi][] dialog

### Kirim ulang... ###

This will bring up the [Resend dialog][] which allows you to resend the request after making any changes to it that you want to.

### Peringatan Baru... ###

This will bring up the [Add Alert dialog][] which allows you to manually record a new [alert][] against this request.

### Tampilan dalam Browser ###

This will open the URL of the selected node in your default browser.

## See also ##

<table> 
 <tbody>
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiOverview" rel="nofollow">UI Overview</a></td>
   <td>for an overview of the user interface</td>
  </tr> 
  <tr>
   <td>&nbsp;&nbsp;&nbsp;&nbsp;</td>
   <td> <a href="HelpUiDialogsOptionsFuzz" rel="nofollow">Options Fuzz screen</a></td>
   <td>for details of the fuzz configuration</td>
  </tr> 
 </tbody>
</table>


[fuzz]: HelpStartConceptsFuzz
[Search tab]: HelpUiTabsSearch
[Properti Sesi]: HelpUiDialogsSessionSessprop
[Resend dialog]: HelpUiDialogsResend
[Add Alert dialog]: HelpUiDialogsAddalert
[alert]: HelpStartConceptsAlerts