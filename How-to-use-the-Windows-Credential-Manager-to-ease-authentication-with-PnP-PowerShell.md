In those situation where you don't want to be prompted for a username and password, you could hardcode your credentials in your PowerShell script. However, while this is inflexible, it is also very insecure. 

We propose that you use the Windows Credential manager instead, which has a secure and managable storage concept that the PnP PowerShell cmdlets can use.

### Setup ###
Open your control panel, and open the Credential Manager.

![](Images/credman1.png)

Select **Windows Credentials**

Add a new **Generic** credential

Connect-SPOnline –Url https://yoursite.sharepoint.com –Credentials yourlabel