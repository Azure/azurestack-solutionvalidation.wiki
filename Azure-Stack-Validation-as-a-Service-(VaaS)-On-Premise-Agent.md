Validation of your Azure Stack Solution can be performed using two ways:
* Cloud Agent (**zero setup** required but this requires in-bound connectivity to your environment and Azure Stack endpoints (e.g. `https://api.[environment EXTERNALFQDN]`) must be resolvable from the internet)
* On-premise Agent 

VaaS On-premise Agent enables you to perform validation in scenarios where in-bound connectivity to your environment is not feasible. 

`Note, It is your responsibility to ensure that the machine, where the on-premise agent is running, does not lose out-bound access to the internet. Also, this machine must only be accessible to users who you have authorized to use VaaS.`

### Downloading and starting the Agent
Download the On-premise agent from an **administrator powershell window** on any machine that meets the below criteria:

* access to all Azure Stack endpoints
* .NET 4.6 and PowerShell 5.0 installed
* at least 8 GB RAM
* minimum 8 core processors
* minimum 200 GB disk space
* stable network connectivity to the internet

It is not recommended to use a machine that is part of or hosted on the Azure Stack environment as it is the system under test.

Perform these steps by creating a directory from where you would like to start the agent.

**Download**

```
Invoke-WebRequest -Uri "https://vaastestpacksprodeastus.blob.core.windows.net/packages/Microsoft.VaaSOnPrem.TaskEngineHost.1.0.3.nupkg" -outfile "OnPremAgent.zip"
Expand-Archive -Path ".\OnPremAgent.zip" -DestinationPath VaaSOnPremAgent.1.0.3 -Force
Set-Location VaaSOnPremAgent.1.0.3\lib\net46
```

**Install Pre-requisites**
```
$creds = New-Object System.Management.Automation.PSCredential "<aadServiceAdminUser>", (ConvertTo-SecureString "<aadServiceAdminPassword>" -AsPlainText -Force)
.\VaaSPreReqInstall.ps1 -VaaSPackageUri https://vaastestpacksprodeastus.blob.core.windows.net/packages -AadTenantId <aadTenantId> -ServiceAdminCreds $creds -ArmEndpoint https://adminmanagement.<ExternalFQDN>
```
Learn more about the parameters [here](https://github.com/Azure/azurestack-solutionvalidation/wiki/Azure-Stack-Validation-as-a-Service-(VaaS)-Test-Parameters).

**Start Agent**

```
.\Microsoft.VaaSOnPrem.TaskEngineHost.exe -u <VaaSUserId> -t <VaaSTenantId> 
```

**Note: When starting the agent, the current working directory must be the location of `Microsoft.VaaSOnPrem.TaskEngineHost.exe.`**

If you don’t see any errors reported, then the Agent started successfully. The following example text must appear on the console window.
`Heartbeat Callback at 11/8/2016 4:45:38 PM`

Note, an agent is identified uniquely by its name. By default, it uses the FQDN name of the machine from where it was started. You should then minimize the window to avoid any accidental clicks on it.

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

* **Pre-requisites installation failed causing Agent not to register**

Passing the “-i” parameter causes the Agent to first invoke the pre-requisite PowerShell script to install all pre-requisite software before it starts.
Usually, the installation should not take more than 75 minutes. If the installation fails or giving any issue you can invoke the pre-requisite script (**VaaSPreReqInstall.ps1** in the same directory as agent) first and after it completes start the agent but this time **without** starting “-i” switch parameter. This way you can debug the pre-requisite stage more effectively. 
