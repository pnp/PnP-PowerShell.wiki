In those situation where you don't want to be prompted for a username and password, you could hardcode your credentials in your PowerShell script. However, while this is inflexible, it is also very insecure. 

We propose that you use the Windows Credential manager instead, which has a secure and managable storage concept that the PnP PowerShell cmdlets can use.

## Setup ##
Open your control panel, and open the Credential Manager.

1. Select **Windows Credentials**
2. Add a new **Generic** credential
![](Images/credman1.png)

There are two approaches you can use:

### URL based approach ###

1. Enter the URL of your site you want to setup a credential for. You can use just your full tenant address (e.g. "https://yourtenant.sharepoint.com", or you can be more specific by entering a more complete URL, alike "https://yourtenant.sharepoint.com/sites/yoursite" or only create a credential for that site.
2. Enter the username and password to use for that url

![](Images/credman2.png)

You can also create the credential in PowerShell:
```powershell
Add-PnPStoredCredential -Name https://yourtenant.sharepoint.com -Username youraccount@yourtenant.onmicrosoft.com -Password (ConvertTo-SecureString -String "YourPassword" -AsPlainText -Force)
```

From that moment you can simply use the Connect-PnPOnline cmdlet to connect to your site as follows:

```powershell
Connect-PnPOnline -Url https://yourtenant.sharepoint.com
```

You will not be prompted for credentials.

You can mix and match the credential manager entries to use specific credentials for other sites.

### Label approach ###

Instead of entering a URL you can also enter -any- label in the URL field. From that moment you can can use the Connect-PnPOnline cmdlet as follows:

```powershell
Connect-PnPOnline -Url https://yourtenant.sharepoint.com -Credentials YourLabel
```

You can also use this method with the **[SharePoint Online PowerShell module][2]**:

-> Create the URL or Label credential token as described above.

Call the function this way:

```powershell
Connect-SPOService -Url https://yourtenant-admin.sharepoint.com -Credential (Get-PnPStoredCredential -Name https://yourtenant.sharepoint.com -Type PSCredential)
```

  [2]: https://www.powershellgallery.com/packages/Microsoft.Online.SharePoint.PowerShell