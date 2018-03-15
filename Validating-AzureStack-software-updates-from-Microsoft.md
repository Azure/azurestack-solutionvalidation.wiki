# Overview 
The following instructions are intended for use in validating Microsoft software updates to Azure Stack. These updates are designated using a <year><month> naming convention, ex. 1710 indicating the update is for October 2017. Documentation about the Azure Stack update policy, cadence and release notes are available [here](https://docs.microsoft.com/en-us/azure/azure-stack/azure-stack-servicing-policy). 

Validation testing of new solutions or updates to existing solutions must use the “Validation” workflow in the [Validation as a Service portal](https://azurestackvalidation.com/azurestackvalidation.com/). 

# Instructions
**1.	Ensure that the correct update has been applied.**

**2.	Check system health status, visit https://adminportal.EXTERNALFQDN  on the DVM machine. _Fix warnings and errors before launching any tests._**

**3.	Go to the VaaS portal and add a new Solution using the “Add Solution” button or select an existing Solution.**

**4.	Navigate to the “Validation” workflow and “Start” a new run.**

**Note:** It is strongly recommended that diagnostic logging be enabled for validation runs. Instructions on how to enable logging are [here](https://github.com/Azure/azurestack-solutionvalidation/wiki/Diagnostics-Collection-as-a-part-of-Test).

**5.	Complete the required fields and select “Submit”**

**Note:** It is required that a JSON with the environment variables be used to complete the input for the run to avoid mistakes. Information on how to create that JSON file is available [here](https://github.com/Azure/azurestack-solutionvalidation/wiki/Azure-Stack-Validation-as-a-Service-%28VaaS%29-Test-Parameters).
 
[[images/packagevalidation_1-info.png]]

**Note 1:** An OEM Extension package must be specified for every Validation run. You should specify the OEM package installed on the solution when deploying the AzureStack Update.

**Note 2:** Always select the “Update MAS Version” when testing an incremental Azure Stack build.

**6.	Run the tests.**

All tests should complete in around 24 hours and with “pass” as the result. If any of the tests “fail” file a bug and notify Microsoft.

# Reference
This section contains reference information and additional clarifications. 

## Validation Type Description
There are three possible validation types that correspond to supported validation scenarios. 

### New OEM Solution
New OEM Solution should be run when there has been a change to the hardware BoM. This run must contain the updated OEM Extension package with the drivers and firmware that support the new hardware. The drives and firmware included in this package must have passed Windows Server logo and PCS testing.

### New OEM Package
New OEM Package should be run when there has been a change to the firmware or drivers for an already validated solution and the goal is to get a new signed OEM Extension package from Microsoft. This run must contain the updated OEM Extension package with the drivers and firmware that have passed Windows Server logo and PCS testing. 

### Update MAS version
Update MAS version should be run when there is a Microsoft software update to the Azure Stack. 

## Known Issues
This section contains known issues with Validation test runs.

### Error Message: Azure Stack Activation Required
There is a known issue with the Azure Stack administrative portal reporting that activation is required after deployment. This error can be ignored. 
