**THESE PAGES HAVE BEEN DEPRECATED **

PLEASE REFER TO https://docs.microsoft.com/en-us/azure/azure-stack/partner/

In order to report or share results for a test pass, an html report can be generated using VaaS [PowerShell cmdlets](https://www.powershellgallery.com/packages/AzureStackVaaS/) 

`Note: Generating report directly from Portal is not yet supported`

Execute the following in Admin PowerShell window

```
Install-Module AzureStackVaaS
Import-Module AzureStackVaaS
Add-AzureStackVaaSAccount -TenantId <VaaSTenantId>
New-AzureStackVaaSTestPassReport -SolutionName <VaaSSolutionName> -TestPassName <VaaSTestPassName>
```

Enter your VaaS User Id and Password when prompted for credentials. 

Once, the cmdlet completes, the current folder will contain an **.html** file that can be shared.