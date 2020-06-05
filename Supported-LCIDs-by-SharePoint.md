Various PnP PowerShell cmdlets support providing a locale ID (LCID) to specify a language. The following LCIDs can be used with SharePoint Online. For SharePoint Server on-premises, the supported languages depend on the [language packs which are installed on the SharePoint farm](https://docs.microsoft.com/sharepoint/install/install-or-uninstall-language-packs-0).

## Check which languages are available in SharePoint

To see which languages are available on a SharePoint environment, you can run:

```PowerShell
(Get-PnPWeb -Includes RegionalSettings.InstalledLanguages).RegionalSettings.InstalledLanguages
```
## Overview of supported languages in SharePoint Online

| Language | LCID name | LCID number | Locale |
| ------------- | ------------- | ------------- | ------------- |
| Arabic | ar-sa | 1025 | Arabic - Saudi Arabia |
| Azeri (Azerbaijani) | az-latn-az | 1068 | Azeri |
| Basque | eu-es | 1069 | Basque |
| Bosnian Latin | bs-latn-ba | 5146 | Bosnian Latin |
| Bulgarian | bg-bg | 1026 | Bulgarian |
| Catalan | ca-es | 1027 | Catalan |
| Chinese Simplified | zh-cn | 2052 | Chinese-China |
| Chinese Traditional | zh-tw | 1028 | Chinese-Taiwan |
| Croatian | hr-hr | 1050 | Croatian |
| Czech | cs-cz | 1029 | Czech |
| Danish | da-dk | 1030 | Danish |
| Dutch | nl-nl | 1043 | Dutch - Netherlands |
| English | en-us | 1033 | English - United States |
| Estonian | et-ee | 1061 | Estonian |
| Finnish | fi-fi | 1035 | Finnish |
| French | fr-fr | 1036 | French - France |
| Galician | gl-es | 1110 | Galician |
| German | de-de | 1031 | German - Germany |
| Greek | el-gr | 1032 | Greek |
| Hebrew | he-il | 1037 | Hebrew |
| Hindi | hi-in | 1081 | Hindi |
| Hungarian | hu-hu | 1038 | Hungarian |
| Indonesian | id-id | 1057 | Indonesian |
| Irish | ga-ie | 2108 | Gaelic - Ireland |
| Italian | it-it | 1040 | Italian |
| Japanese | ja-jp | 1041 | Japanese |
| Kazakh | kk-kz | 1087 | Kazakh |
| Korean | ko-kr | 1042 | Korean |
| Latvian | lv-lv | 1062 | Latvian |
| Lithuanian | lt-lt | 1063 | Lithuanian |
| Macedonian | mk-mk | 1071 | Macedonian |
| Malay - Malaysia | ms-my | 1086 | Malay - Malaysia |
| Norwegian (Bokmal) | nb-no | 1044 | Norwegian (Bokmal) |
| Polish | pl-pl | 1045 | Polish |
| Portugese-Brazil | pt-br | 1046 | Portugese-Brazil |
| Portugese-Portugal | pt-pt | 2070 | Portugese-Portugal |
| Romanian | ro-ro | 1048 | Romanian |
| Russian | ru-ru | 1049 | Russian |
| Serbian (Cyrillic, Serbia) | sr-Cyrl-RS | 10266 | Serbian Cyrillic |
| Serbian (Latin) | sr-Latn-CS | 2074 | Serbian Latin |
| Sloviak | sk-sk | 1051 | Slovak |
| Slovenian | sl-si | 1060 | Slovenian |
| Spanish | es-es | 3082 | Spanish - Spain |
| Swedish | sv-se | 1053 | Swedish |
| Thai | th-th | 1054 | Thai |
| Turkish | tr-tr | 1055 | Turkish |
| Ukranian | uk-ua | 1058 | Ukranian |
| Vietnamese | vi-vn | 1066 | Vietnamese |
| Welsh | cy-gb | 1106 | Welsh |

### References
Microsoft Support article on supported languages in SharePoint:
https://support.office.com/article/languages-supported-by-sharepoint-dfbf3652-2902-4809-be21-9080b6512fff

Overview of LCIDs supported by Microsoft in general:
https://docs.microsoft.com/openspecs/office_standards/ms-oe376/6c085406-a698-4e12-9d4d-c3b0ee3dbc4a

Installing language packs on an on-premises SharePoint Server farm:
https://docs.microsoft.com/sharepoint/install/install-or-uninstall-language-packs-0