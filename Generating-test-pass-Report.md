In order to report or share results for a test pass, an html report can be generated using VaaS PowerShell script. 

`Note: Generating report directly from Portal is not yet supported`

Execute the following in Admin PowerShell window

```
Invoke-WebRequest -Uri https://vaastestpacksprodeastus.blob.core.windows.net/packages/Microsoft.VaaS.Scripts.1.0.3.nupkg -OutFile "VaaSScripts.1.0.3.zip"
Expand-Archive -Path ".\VaaSScripts.1.0.3.zip" -DestinationPath .\
.\Generate-VaaSReport.ps1 -VaaSSolutionName '<VaaSSolutionName>' -VaaSTestPassName '<VaaSTestPassName>' -VaaSAccountTenantId '<VaaSTenantId>'
```

Enter your VaaS User Id and Password when prompted for credentials. 

Once, the script completes, the current folder will contain an **.html** file that can be shared.

