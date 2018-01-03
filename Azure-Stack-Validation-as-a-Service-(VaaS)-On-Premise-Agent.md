Validation of your Azure Stack Solution can be performed using two ways:
* Cloud Agent (**zero setup** required but this requires in-bound connectivity to your environment and Azure Stack endpoints must be resolvable from the internet)
* On-premise Agent 

VaaS On-premise Agent enables you to perform validation in scenarios where in-bound connectivity to your environment is not feasible. 

`Note, It is your responsibility to ensure that the machine, where the on-premise agent is running, does not lose out-bound access to the internet. Also, this machine must only be accessible to users who you have authorized to use VaaS.`

### Downloading and Starting On-Premise Agent
Perform the below steps on any machine that meets the below criteria:

* access to all Azure Stack endpoints
* .NET 4.6 and PowerShell 5.0 installed
* at least 8 GB RAM
* minimum 8 core processors
* minimum 200 GB disk space
* stable network connectivity to the internet

It is not recommended to use a machine that is part of or hosted on the Azure Stack environment as it is the system under test.

**Perform these steps from an Admin PowerShell window**

**Download**
```
Invoke-WebRequest -Uri "https://vaastestpacksprodeastus.blob.core.windows.net/packages/Microsoft.VaaSOnPrem.TaskEngineHost.3.0.0.nupkg" -outfile "OnPremAgent.zip"
Expand-Archive -Path ".\OnPremAgent.zip" -DestinationPath VaaSOnPremAgent.3.0.0 -Force
Set-Location VaaSOnPremAgent.3.0.0\lib\net46
```

**Install ALL pre-requisites**
```
$ServiceAdminCreds = New-Object System.Management.Automation.PSCredential "<aadServiceAdminUser>", (ConvertTo-SecureString "<aadServiceAdminPassword>" -AsPlainText -Force)
Import-Module .\VaaSPreReqs.psm1 -Force
Install-VaaSPrerequisites -AadTenantId $AadTenantId `
                          -ServiceAdminCreds $ServiceAdminCreds `
                          -ArmEndpoint https://adminmanagement.$ExternalFqdn `
                          -Region $Region

```

`Note: Pre-requisite installation performs PIR image (OS VHD) copy from Azure blob storage to your Azure Stack storage. If you are experiencing slow network transfer speed, you can alternatively download these OS VHD's once to your internal lab share (see below appendix) and specify the parameter `**`-LocalPackagePath <FileShareOrLocalPath>`**`, when executing cmdlet `**`Install-VaaSPrerequisites`**`, where FileShareOrLocalPath is the path containing the downloaded VHDs.`

**Install minimal pre-requisites needed for Fault Injection Testing**
```
Import-Module .\VaaSPreReqs.psm1 -Force
Install-WebPlatformInstaller
Install-ServiceFabricSDK
```
**Start Agent**
```
.\Microsoft.VaaSOnPrem.TaskEngineHost.exe -u <VaaSUserId> -t <VaaSTenantId> 
```

Parameter | Description |
----------|------------|
VaaSUserID | User ID used to login to the VaaS Portal (e.g. UserName@Contoso.com )  |
VaaSTenantID | AAD Tenant Id for the Azure account registered with VaaS. Learn more [here](https://social.msdn.microsoft.com/Forums/en-US/bd28ba19-596c-43cd-9494-bab7fa840a07/aad-tenant-id-for-subscription?forum=WindowsAzureAD).  |

**Note: When starting the agent, the current working directory must be the location of `Microsoft.VaaSOnPrem.TaskEngineHost.exe.`**

If you don’t see any errors reported, then the Agent started successfully. The following example text must appear on the console window.
`Heartbeat Callback at 11/8/2016 4:45:38 PM`

Note, an agent is identified uniquely by its name. By default, it uses the FQDN name of the machine from where it was started. You should then minimize the window to avoid any accidental clicks on it.

### Appendix

* **Downloading PIR Image (OS VHDs) to internal share**

Download AzCopy from https://vaasexternaldependencies.blob.core.windows.net/prereqcomponents/AzCopy.zip
<br>
Extract AzCopy.zip and change to the directory containing AzCopy.exe
<br>
<br>
In PowerShell Admin window execute below where `LocalFileShare` is share path or local path:
```
.\azcopy.exe /Source:'https://azurestacktemplate.blob.core.windows.net/azurestacktemplate-public-container' /Dest:'<LocalFileShare>' /Pattern:'WindowsServer2012R2DatacenterEval.vhd' /NC:12 /V:azcopylog.log /Y
.\azcopy.exe /Source:'https://azurestacktemplate.blob.core.windows.net/azurestacktemplate-public-container' /Dest:'<LocalFileShare>' /Pattern:'Server2016DatacenterFullEval.vhd' /NC:12 /V:azcopylog.log /Y
.\azcopy.exe /Source:'https://azurestacktemplate.blob.core.windows.net/azurestacktemplate-public-container' /Dest:'<LocalFileShare>' /Pattern:'Ubuntu1404LTS.vhd' /NC:12 /V:azcopylog.log /Y
.\azcopy.exe /Source:'https://azurestacktemplate.blob.core.windows.net/azurestacktemplate-public-container' /Dest:'<LocalFileShare>' /Pattern:'Ubuntu1604-20170619.1.vhd' /NC:12 /V:azcopylog.log /Y
```

* **PIR Image File Hash Value**

You can use Get-HashFile cmdlet to get the hash value for the downloaded PIR image files.

File Name | SHA256
----------|------------|
WindowsServer2012R2DatacenterEval.vhd | CACE47285197E0AC07991CB1D7342D10F50B33F5C00DF3F5752907B1BB9A58F4
Server2016DatacenterFullEval.vhd | 9AF838F7EA7AFD1DCBD7CDD60F4707417108B9061864CA8721EDF767F5B47FAC
Ubuntu1404LTS.vhd | B24CDD12352AAEBC612A4558AB9E80F031A2190E46DCB459AF736072742E20E0
Ubuntu1604-20170619.1.vhd | 93EFB4527F413DD5A5D7FC8122210244D3EE3E9A60C9E916F43770E02AF01040



File Name | SHA256
----------|------------------------------------------------------------------------------------------------------------|
WindowsServer2012R2DatacenterEval.vhd | CACE47285197E0AC07991CB1D7342D10F50B33F5C00DF3F5752907B1BB9A58F4
Server2016DatacenterFullEval.vhd | 9AF838F7EA7AFD1DCBD7CDD60F4707417108B9061864CA8721EDF767F5B47FAC
Ubuntu1404LTS.vhd | B24CDD12352AAEBC612A4558AB9E80F031A2190E46DCB459AF736072742E20E0
Ubuntu1604-20170619.1.vhd | 93EFB4527F413DD5A5D7FC8122210244D3EE3E9A60C9E916F43770E02AF01040



### Troubleshooting

* **Acquire Token failed because remote name or URL could not be resolved error or user realm discovery failed**

This main reason for these kind of errors is network connectivity issues on the machine where the agent is running. Ensure that the machine where agent is running has stable network access to the internet. 
Also, ensure tenant id supplied as input is a valid tenant GUID. 

* **Acquire Token failed due to invalid credentials**

The issue is due to one of the values provided to the agent during startup is incorrect. Ensure that the provided values are valid. All these values are specific to **VaaS credentials**.
Sometimes, copy pasting these values from editors leads to an extra character getting added to the input. Note, you can explicitly provide the key/password by using the -p parameter when starting agent. This will not mask the input and you can see what you are typing.

* **After the test was scheduled on the Agent, it is still in pending state for more than a minute**

If there is already a test running on the agent, then until that test does not complete the next test will not be picked. At the time of scheduling tests the status of the agent on the VaaS portal will show as busy if there are tests currently running on it. If there are no tests running on the agent and the test still shows as pending, then open the Agenthost.log file in the directory where the agent was started from and see if there are any errors present.

* **Agent shows in Debug mode on Portal when though it’s started**

This is primarily because the agent is not able to send heartbeat to the service. Heartbeat is send every 5 minutes. If the service fails to receive heartbeat for 15 minutes, then it considers the agent down and tests can no longer be scheduled on it. Check the error message in the Agenthost.log located in the directory where the agent was started from. The most likely reason for this is unstable network connectivity.
Note, any tests already running on the agent will continue to run but if the heartbeat is not restored before the test ends then it will fail to update the test status or upload logs. The test will always show up as running and will need to be canceled.

* **Agent process on machine was shut down while executing test. What to expect?**

If agent process is shutdown ungracefully (note CTRL+C on agent window is considered graceful shutdown), example machine restarted, process killed etc., then the test that was running on it will continue to show as running. If the agent is restarted, then it’s status will be updated to canceled. If the agent is not restarted, then it will appear as running and you will have to manually cancel it.
Note, pending tests in a test pass will not get executed if there is any test in running state in that same test pass. Tests within a test pass always run sequentially. Under normal scenarios you should be never reaching such a state.
