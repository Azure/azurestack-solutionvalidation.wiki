**THESE PAGES HAVE BEEN DEPRECATED **

PLEASE REFER TO https://docs.microsoft.com/en-us/azure/azure-stack/partner/

VaaS test passes can be launched using the LaunchVaaSTests.ps1 script. This script encompases the four elements of a VaaS test pass:

* Installing pre-requisites
* Installing and starting the on premise agent
* Launching a category of tests (e.g. Integration, Functional, Reliability or multiple comma seperated)
* Reporting of test pass results - monitoring and report file generation

**Perform these steps from an Admin PowerShell window to launch a VaaS test pass:**

**Download**

```
New-Item -ItemType Directory -Path <VaaSLaunchDirectory>
Set-Location <VaaSLaunchDirectory>
Invoke-WebRequest -Uri https://storage.azurestackvalidation.com/packages/Microsoft.VaaS.Scripts.latest.nupkg -OutFile "LaunchVaaS.zip"
Expand-Archive -Path ".\LaunchVaaS.zip" -DestinationPath .\ -Force
```

**Launch VaaS Tests**

In the following example the Functional category of tests is specified.
```
$VaaSAccountCreds = New-Object System.Management.Automation.PSCredential "<VaaSUserId>", (ConvertTo-SecureString "<VaaSUserPassword>"  -AsPlainText -Force)
.\LaunchVaaSTests.ps1 -VaaSAccountCreds $VaaSAccountCreds `
                      -VaaSAccountTenantId <VaaSAccountTenantId> `
                      -VaaSSolutionName <VaaSSolutionName> `
                      -VaaSTestPassName <VaaSTestPassName> `
                      -VaaSTestCategories Integration,Functional `
                      -MaxScriptWaitTimeInHours 12 `
                      -ServiceAdminUserName <AzSServiceAdminUser> `
                      -ServiceAdminUserPassword <AzSServiceAdminPassword> `
                      -TenantAdminUserName <AzSTenantAdminUser> `
                      -TenantAdminUserPassword <AzSTenantAdminPassword> `
                      -CloudAdminUserName <AzSCloudAdminUser> `
                      -CloudAdminUserPassword <AzSCloudAdminPassword>
```
Learn more about the parameters [here](https://github.com/Azure/azurestack-solutionvalidation/wiki/Azure-Stack-Validation-as-a-Service-(VaaS)-Test-Parameters).