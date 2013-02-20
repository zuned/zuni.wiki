**Windows**

# In the past I've had many problems uninstalling all Oracle products from Windows systems. Here's my last resort method:

Uninstall all Oracle components using the Oracle Universal Installer (OUI).
 <ol>
 <li>Run regedit.exe and delete the HKEY_LOCAL_MACHINE/SOFTWARE/ORACLE key. This contains registry entires for all Oracle products.</li>
<li>Delete any references to Oracle services left behind in the following part of the registry (HKEY_LOCAL_MACHINE/SYSTEM/CurrentControlSet/Services/Ora*). </li>
<li>It should be pretty obvious which ones relate to Oracle.</li>
<li>Reboot your machine.</li>
<li>Delete the "C:\Oracle" directory, or whatever directory is your ORACLE_BASE.</li>
<li>Delete the "C:\Program Files\Oracle" directory.</li>
<li>Empty the contents of your "C:\temp" directory.</li>
<li>Empty your recycle bin.</li>
</ol>
At this point your machine will be as clean of Oracle components as it can be without a complete OS reinstall.

Remember, manually editing your registry can be very destructive and force an OS reinstall so only do it as a last resort.

If some DLLs can't be deleted, try renaming them, the after a reboot delete them.

[reference link](http://www.oracle-base.com/articles/misc/manual-oracle-uninstall.php)