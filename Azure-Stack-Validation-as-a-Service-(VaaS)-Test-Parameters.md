The parameters that the user is prompted to provide in workflows such as test pass, validation etc. on the VaaS Portal are used by tests to perform remote operations against your deployed Azure Stack services. Part of these parameters (e.g. Azure Stack Build) are used as metadata for the workflow. 

`Note: you need to supply these parameters only once when starting a new test pass or validation run. Most of the parameters have exactly the same values that were provided when deploying Azure Stack. `

While you could enter these values manually, the alternative and the **recommended approach** is to simply upload the deployment configuration file which contains full Azure Stack stamp information. Once uploaded,  the values are automatically extracted from the file and populated in the UI.

### Here is how you can locate the configuration file from the deployment that is being validated:
* Login into DVM machine or any machine that has access to Azure Stack environment
* Execute the below in Admin PowerShell window

```
$params = Invoke-RestMethod -Method Get -Uri 'https://ASAppGateway:4443/ServiceTypeId/4dde37cc-6ee0-4d75-9444-7061e156507f/CloudDefinition/GetStampInformation'
ConvertTo-Json $params > parameters.json
```

* Upload parameters.json on the Portal

### Below are the details on the parameters:

Parameter | Description
-------------|------------
Azure Stack Build                 | Azure Stack Build or version number that was deployed e.g. 1.0.170330.0
External FQDN                     | External FQDN of the Environment. This is **not** the same as your environment domain FQDN. You can also locate this value by searching for "ExternalFqdn" in file C:\EceStore\403314e1-d945-9558-fad2-42ba21985248\80e0921f-56b5-17d3-29f5-cd41bf862787 on the DVM machine.
AAD Tenant ID                     | Azure Active Directory Tenant specified during Azure Stack deployment. This is the directory where Azure Stack services, portal and other applications get provisioned. You can locate the value for this the same way by searching for "AadTenantID" in file C:\EceStore\403314e1-d945-9558-fad2-42ba21985248\80e0921f-56b5-17d3-29f5-cd41bf862787 on the DVM machine. Use the **GUID** value.
AAD Service Admin User            | Azure Active Directory Admin of the AAD Directory Tenant specified during Azure Stack deployment. Service Admin has a global administrator role in the directory. (e.g. AADGlobalAdminAccount.AADDirName.onmicrosoft.com). This is needed by tests to automatically create tenant subscriptions in order to parallelize reliability load testing.
AAD Tenant Admin User             | Azure Active Directory Tenant Admin that was either provisioned already or needs to be provisioned by the Service Admin in the AAD Directory. For details on provisioning tenant account see [here](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-add-new-user-aad). This value is used by the test to perform tenant level operations such as deploying templates to provision resources (VM’s, storage accounts etc.) and execute workloads.

### Sanity checks before kicking off tests
As mentioned earlier, the tests that get executed perform remote operations. It is therefore crucial that the machine from where the tests are being launched has access to the Azure Stack endpoints. Otherwise the test will be aborted.
In case of VaaS On Premise agent this would be the machine where this agent will be running on.

In order to verify that the machine can successfully resolve the addresses, please perform the below steps and ensure they succeed.

**Step 1:  Resolution of Base URI succeeds**

nslookup `adminmanagement.<EXTERNALFQDN>`

**Step 2: Access to MAS Portal succeeds**

Open internet browser and navigate to `https://adminportal.<EXTERNALFQDN>`

Login using the AAD Service Admin Name and Password values provided in the test pass create page.

