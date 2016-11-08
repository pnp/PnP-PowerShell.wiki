In those situation where you don't want to be prompted for a username and password, you could hardcode your credentials in your PowerShell script. However, while this is inflexible, it is also very insecure. 

We propose that you use the Windows Credential manager instead, which has a secure and managable storage concept that the PnP PowerShell cmdlets can use.

### Setup ###
Open your control panel, and open the Credential Manager.

![](https://camo.githubusercontent.com/83a1af313387f40eac422d50f713c7e7808ed452/687474703a2f2f692e696d6775722e636f6d2f364e694d61464c2e706e67)

Select **Windows Credentials**

Add a new **Generic** credential

Connect-SPOnline –Url https://yoursite.sharepoint.com –Credentials yourlabel