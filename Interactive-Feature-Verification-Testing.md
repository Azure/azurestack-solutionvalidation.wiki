**THESE PAGES HAVE BEEN DEPRECATED **

PLEASE REFER TO https://docs.microsoft.com/en-us/azure/azure-stack/partner/

# Overview
'Interactive Feature Verification' testing in VaaS is used to enable partners to exercise non-automated (a.k.a. interactive) AzureStack scenarios.

Partners are guided to execute curated scenarios manually. During scenario execution, the VaaS infrastructure gathers diagnostic logs on an ongoing basis. At scenario completion, partners are requested to log scenario status and give feedback on the quality of the scenario. This data is reviewed within the Microsoft AzureStack team to review scenario release quality and make improvements.

# Walkthrough
Interactive Feature Verification in VaaS can be divided into 7 phases as below:

1. Create a new 'Test Pass' Workflow
2. Select the 'Interactive Feature Verification Scenario Test'.
3. Start the test.
4. Perform the interactive feature verification scenario.
5. Evaluate the result of the scenario.
6. Send the test result to Microsoft.
7. Verify status in VaaS Portal.

## Phase 1: Test Pass Workflow
1. Navigate to Azure Stack Validation Portal at https://www.azurestackvalidation.com and log in.
2. Create a new solution entry or choose an existing one that represents the Azure Stack Solution being certified. Click on the row to select the solution.
3. Click 'Start' on the 'Test Passes' tile to start a new workflow.  
[[images/testpasstile.png]]
4. Enter a name for the Test Pass workflow.
5. Provide Environment and Common Test parameters by following the instructions [[here|Azure-Stack-Validation-as-a-Service-(VaaS)-Test-Parameters]]. Environment parameters cannot be modified after creating the workflow.  
[[images/ifv_testpass-1info.png]]
6. The diagnostics connection string must follow the format specified in the [[Diagnostics Collection article|Diagnostics-Collection-as-a-part-of-Test]].
7. (Optional) Specify tags for storing any custom metadata.
8. Click 'Next' to proceed.

## Phase 2: Test Selection
1. Select the 'OEM Update on Azure Stack 1806 RC Validation 5.1.1.0' test as shown below.  
[[images/ifv_testpass-2selecttest.png]]
2. You don't need to provide any parameters to this test.
3. Select appropriate test execution agent/DVM to launch the test with.  
[[images/ifv_testpass-2selectagent.png]]
4. Click 'Next' to go to the 'Review' page.
5. Create the workflow and schedule the test for execution by clicking 'Submit'.  
[[images/ifv_testpass-3review.png]]

## Phase 3: Start the test
1. This test will show the following UI on the machine that is running the VaaS agent. In many cases, this machine will be the DVM or Jumpbox to the stamp.  
[[images/ifv_dvm-testui.png]]

## Phase 4: Perform the Scenario
1. Please follow the 'Documentation' & 'Validation' links on the top, right corner of the UI to review instructions from Microsoft on performing this scenario.  
[[images/ifv_dvm-testui-1links.png]]
3. Please keep the UI running while you are performing the scenario.
4. Closing the UI will abort the test.

## Phase 5: Evaluate Results
1. After the scenario is complete, please answer the questions shown in the UI.  
[[images/ifv_dvm-testui-2feedback.png]]
2. These questions help Microsoft gauge the success rate and release quality of the scenario.

## Phase 6: Submit Results
1. Please attach any log files you wish to submit to Microsoft.  
[[images/ifv_dvm-testui-3attach.png]]
2. Please accept the feedback submission EULA.
3. Please click 'Submit' to send the result to Microsoft.

## Phase 7: Verify Test Status in VaaS Portal
1. Go to https://www.azurestackvalidation.com.
2. Select the Solution you chose to run the test.
3. On the Test Pass workflow tile, click the Manage link.  
[[images/testpasstile.png]]
4. From the list of Test Passes displayed, click on the one you started earlier.
5. Click '…' to access the test operations, test parameters, test information for the test instance.  
[[images/testinstance_contextmenu.png]]
6. Verify that the status of the 'OEM Update on Azure Stack 1806 RC Validation 5.1.1.0' test matches your submission in Phase 6.
[[images/ifv_testinstance-status.png]]

This completes your Interactive Feature Validation Scenario testing.