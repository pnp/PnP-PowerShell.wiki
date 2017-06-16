## Missing LCID Error Message
The [New-PnPTerm](https://github.com/SharePoint/PnP-PowerShell/blob/master/Documentation/NewPnPTerm.md) example states that the LCID is not required.

```powershell
New-PnPTerm -TermSet "Departments" -TermGroup "Corporate" -Name "Finance"`
```

Without adding the LCID, however, I would get the following error:

> New-PnPTerm : Specified argument was out of the range of valid values. <br>
> Parameter name: lcid

By adding a LCID of 1033 the term would be successfully added to my term store.

```powershell
New-PnPTerm -TermSet "Departments" -TermGroup "Corporate" -Name "Finance" -LCID "1033"`
```

## Incorrect TermGroup Name Error Message

```powershell
New-PnPTerm -TermSet "Corporate" -TermGroup "Departments" -Name "Finance" -LCID "1033"`
```

Additionally when you incorrectly place the TermGroup in the TermSet field you get the following error message

> New-PnPTerm : Specified argument was out of the range of valid values. <br />
> Parameter name: index`

If you see this message check that you have your TermSet and TermGroups in the correct fields.