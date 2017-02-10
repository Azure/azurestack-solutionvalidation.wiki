The parameters that the user is prompted to provide in workflows such as test pass, validation etc. on the VaaS Portal are used by tests to perform remote operations against your deployed Azure Stack services. Part of these parameters (e.g. Azure Stack Build) are used as metadata for the workflow. 

`Note: you need to supply these parameters only once when starting a new test pass or validation run. Most of the parameters have exactly the same values that were provided when deploying Azure Stack. `

While you could enter these values manually, the alternative and the **recommended approach** is to simply upload the deployment configuration file which contains full Azure Stack stamp information. Once uploaded,  the values are automatically extracted from the file and populated in the UI.

### Here is how you can locate the configuration file from the deployment that is being validated:
* Login into DVM machine
* Navigate to %systemdrive%\ECEStore\ [GUID]
* Select the file with the largest size

Example location in **most cases**: `C:\EceStore\403314e1-d945-9558-fad2-42ba21985248\80e0921f-56b5-17d3-29f5-cd41bf862787`

### Below are the details on the parameters:

Parameter | Description
-------------|------------
Azure Stack Build                 | Azure Stack Build or version number that was deployed.
FQDN                              | Fully qualified domain name of the Environment. This is needed by tests to build the endpoint URI address e.g. https://api.FQDN to send operations against.
AAD Directory Tenant ID           | Azure Active Directory Tenant specified during Azure Stack deployment. This is the directory where Azure Stack services, portal and other applications get provisioned. This can be a name (e.g. AADDirName.onmicrosoft.com) or a GUID (e.g. ECA23256-6BA0-4F27-8E4D-AFB02F088363). The test uses this value for authenticating service admin or tenant admin. 
AAD Service Admin Name            | Azure Active Directory Admin of the AAD Directory Tenant specified during Azure Stack deployment. Service Admin has a global administrator role in the directory. (e.g. AADGlobalAdminAccount.AADDirName.onmicrosoft.com). This is needed by tests to automatically create tenant subscriptions in order to parallelize reliability load testing.
AAD Service Admin Subscription ID | Azure Active Directory Service Admin subscription that is used to create tenant subscription. To locate this, login into MAS portal as AAD Service Admin account (i.e. Service Admin). Then select more services on the left and then Subscriptions. Select the value for "Default Provider Subscription"
AAD Tenant Admin Name             | Azure Active Directory Tenant Admin that was either provisioned already or needs to be provisioned by the Service Admin in the AAD Directory. For details on provisioning tenant account see [here](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-add-new-user-aad). This value is used by the test to perform tenant level operations such as deploying templates to provision resources (VM’s, storage accounts etc.) and execute workloads.

### Sanity checks before kicking off tests
As mentioned earlier, the tests that get executed perform remote operations. It is therefore crucial that the machine from where the tests are being launched has access to the Azure Stack endpoints. 
In case of VaaS On Premise agent this would be the machine where this agent will be running on.

In order to verify that the machine can successfully resolve the addresses, please perform the below steps and ensure they succeed.

**Step 1:  Resolution of Base URI succeeds**

nslookup `api.<FQDN>`

**Step 2: Access to MAS Portal succeeds**

Open internet browser and navigate to `https://portal.<FQDN>`

Login using the AAD Service Admin Name and Password values provided in the test pass create page.

