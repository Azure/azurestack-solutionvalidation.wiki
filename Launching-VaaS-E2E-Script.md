VaaS test passes can be launched using the LaunchVaaSTests.ps1 script. This script encompases the four elements of a VaaS test pass:

* Installing pre-requisites
* Installing and starting the on premise agent
* Launching a category of tests (e.g. CI, Integration, or Functional)
* Reporting of test pass results - monitoring and report file generation

**Perform these steps from an Admin PowerShell window to launch a VaaS test pass:**

**Download**

```
New-Item -ItemType Directory -Path <VaaSLaunchDirectory>
Set-Location <VaaSLaunchDirectory>
Invoke-WebRequest -Uri https://vaastestpacksprodeastus.blob.core.windows.net/packages/Microsoft.VaaS.Scripts.2.1.0.nupkg -OutFile "LaunchVaaS.zip"
Expand-Archive -Path ".\LaunchVaaS.zip" -DestinationPath .\ -Force
```

**Launch VaaS Tests**

In the following example the Functional category of tests is specified.
```
$VaaSAccountCreds = New-Object System.Management.Automation.PSCredential "<VaaSUserId>", (ConvertTo-SecureString "<VaaSUserPassword>"  -AsPlainText -Force)
$ServiceAdminCreds = New-Object System.Management.Automation.PSCredential "<ServiceAdminUser>", (ConvertTo-SecureString "<ServiceAdminPassword>" -AsPlainText -Force)
$TenantAdminCreds = New-Object System.Management.Automation.PSCredential "<TenantAdminUser>", (ConvertTo-SecureString "<TenantAdminPassword>" -AsPlainText -Force)
.\LaunchVaaSTests.ps1 -VaaSAccountCreds $VaaSAccountCreds `
                      -VaaSAccountTenantId <VaaSAccountTenantId> `
                      -VaaSSolutionName <VaaSSolutionName> `
                      -VaaSTestPassName <VaaSTestPassName> `
                      -AadTenantId <AadTenantId> `
                      -VaaSTestCategory CI `
                      -MaxDurationInHrs 10 `
                      -ServiceAdminCreds $ServiceAdminCreds `
                      -TenantAdminCreds $TenantAdminCreds `
                      -ExternalFqdn <ExternalFqdn> `
                      -Region <Region>
```
Learn more about the parameters [here](https://github.com/Azure/azurestack-solutionvalidation/wiki/Azure-Stack-Validation-as-a-Service-(VaaS)-Test-Parameters).