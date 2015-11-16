<pre>

SQL> select dbms_xdb.gethttpport from dual;
GETHTTPPORT
-----------
       8080

SQL> exec dbms_xdb.sethttpport('8081');
PL/SQL procedure successfully completed.

SQL> commit;
Commit complete.

</pre>
<div class="sect2"><!-- infolevel="all" infotype="General" -->
<h3 class="sect2">Changing the Listener Po<a id="sthref78" name="sthref78"></a>rt Number for HTTP Connection Requests</h3>
<p>If you change the listener port number for HTTP connection requests, you must ensure that all future HTTP connection requests use the new port number.</p>
<p>For example, if you change the listener port number for HTTP requests to 8000, you must use the following URL to access the Oracle Application Express login page locally:</p>
<pre xml:space="preserve" class="oac_no_warn">http://127.0.0.1:8000/apex
</pre>
<div class="infoboxnote">
<p class="notep1">Note:</p>
When you change the listener port number for HTTP, the Get Started menu item on the desktop can no longer open the Database Home Page. The following procedure contains an optional step that explains how to modify this menu item to function with the new port number.</div>
<p>To change the listener port number for HTTP connection requests:</p>
<ol>
<li>
<p>Do one of the following:</p>
<ul>
<li>
<p>On Linux: Start a terminal session and log in to the Oracle Database XE host computer with the <code>oracle</code> user account.</p>
</li>
<li>
<p>On Windows: Log in to the Oracle Database XE host computer as the user who installed Oracle Database XE, and then open a command window.</p>
</li>
</ul>
</li>
<li>
<p>On Linux, ensure that environment variables are set according to the instructions in <a href="connecting.htm#CHDJBIAH">"Setting Environment Variables on the Linux Platform"</a>.</p>
</li>
<li>
<p>Ensure that the listener is started.</p>
<p>See <a href="#XEViewingListStat">"Viewing Listener Status"</a> and <a href="#CIHHJEDF">"Stopping and Starting the Listener"</a> for instructions.</p>
</li>
<li>
<p>Enter the following command at the operating system prompt to start the SQL Command Line:</p>
<pre xml:space="preserve" class="oac_no_warn">SQLPLUS /NOLOG
</pre></li>
<li>
<p>At the SQL Command Line prompt, enter the following command:</p>
<pre xml:space="preserve" class="oac_no_warn">CONNECT SYSTEM/<span class="codeinlineitalic">password</span>
</pre>
<p>where <code><span class="codeinlineitalic">password</span></code> is the <code>SYSTEM</code> password that you set upon installation (Windows) or configuration (Linux) of Oracle Database XE.</p>
</li>
<li>
<p>At the SQL Command Line prompt, enter the following command:</p>
<pre xml:space="preserve" class="oac_no_warn">EXEC DBMS_XDB.SETHTTPPORT(<span class="italic">nnnn</span>);
</pre>
<p>where <span class="italic">nnnn</span> represents the new port number to use for HTTP connection requests. Be certain that you select a port number that is not already in use.</p>
<p>For example, to use port number 8000 for HTTP connection requests, enter this command:</p>
<pre xml:space="preserve" class="oac_no_warn">EXEC DBMS_XDB.SETHTTPPORT(8000);
</pre>
<p>If the command is successful, the following message is displayed:</p>
<pre xml:space="preserve" class="oac_no_warn">PL/SQL procedure successfully completed.
</pre></li>
<li>
<p>Exit the SQL Command Line (by entering the <code>exit</code> command) and view listener status to verify the port number change.</p>
<p>See <a href="#XEViewingListStat">"Viewing Listener Status"</a> for instructions. The new port number is displayed in the Listening Endpoints Summary section of the status report.</p>
</li>
<li>
<p>(Optional) To enable the Get Started command on the desktop to work with the new port number, change the port number in the script or shortcut that this command uses. The following table shows the script or shortcut that you must change on each platform.</p>
</li>
</ol>
<div class="inftblinformalwide">
<table class="InformalWide" title="Script or shortcut to change for changing the HTTP listener port number" summary="Lists the scripts that you must change on both platforms to enable the Go To Database Home Page to continue to work when you change the listener port number for HTTP connection requests." dir="ltr" border="1" width="100%" frame="hsides" rules="groups" cellpadding="3" cellspacing="0">
<col width="13%" />
<col width="*" />
<thead>
<tr align="left" valign="top">
<th align="left" valign="bottom" id="r1c1-t13">Platform</th>
<th align="left" valign="bottom" id="r1c2-t13">Script or Shortcut to Change for Changing the Listener Port for HTTP Connection Requests</th>
</tr>
</thead>
<tbody>
<tr align="left" valign="top">
<td align="left" id="r2c1-t13" headers="r1c1-t13">Linux</td>
<td align="left" headers="r2c1-t13 r1c2-t13">/usr/lib/oracle/xe/app/oracle/product/11.2.0/server/config/scripts/DatabaseHomePage.sh</td>
</tr>
<tr align="left" valign="top">
<td align="left" id="r3c1-t13" headers="r1c1-t13">Windows</td>
<td align="left" headers="r3c1-t13 r1c2-t13">C:\oraclexe\app\oracle\product\11.2.0\server\Database_homepage</td>
</tr>
</tbody>
</table>
<br /></div>


<a href="http://docs.oracle.com/cd/E17781_01/server.112/e18804/network.htm#BHCDDAII">Referece URL </a>