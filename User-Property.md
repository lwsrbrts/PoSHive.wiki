# User

A `psobject` containing the current users' profile information, email address, postcode etc.

# Example
After logging in, the `$Hive.User` variable contains for example:
```powershell
<#
id                        : 23392665-6c0a-4f1a-bab1-33b82d0d9874
href                      : https://api.prod.bgchprod.info:443/omnia/users/23392665-6c0a-4f1a-bab1-33b82d0d9874
links                     :
username                  : user@domain.com
email                     : user@domain.com
firstName                 : Queen
lastName                  : Elizabeth
mobile                    : +447000000000
phone                     :
postcode                  : SW1A0AA
country                   : United Kingdom
city                      : London
address                   : Buckingham Palace
partnerId                 : 1
latestSupportedApiVersion : 6
permissions               : {ROLE_USER}
extCustomerLevel          : 1
alertSettings             : @{links=; failuresEmail=False; failuresSMS=True; warningsEmail=True; warningsSMS=False;
                            nightAlerts=True}
externalUserId            : DIA-00000000
#>
```
*The GUID and user information above is obviously FALSE.*