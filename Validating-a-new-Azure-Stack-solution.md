# Overview
The Solution Validation workflow is used for certifying new Azure Stack solutions. The certification process requires validating the solution twice: once for your minimally supported configuration, and once for your maximally supported configuration. Other configurations between the minimum and maximum will be considered certified if workflows for both the minimum and maximum pass all certification tests.

Currently the Solution Validation workflow should also be used for validating the monthly software updates from Microsoft.

Information about how to submit a request to sign an OEM Customization package is available [[here|Managing-packages-for-validation]].

# Walkthrough
### Create a new workflow
1. Navigate to Azure Stack Validation Portal at https://www.azurestackvalidation.com and log in.

2. Create a new solution entry or choose an existing one that represents the Azure Stack Solution being certified. Click on the row to select the solution.

3. Click "Start" on **Solution Validations** tile to start the validation workflow for the selected solution.
[[images/solutionvalidation_1-start.png]]

4. Enter a name for the validation workflow.

5. Select the **Solution Configuration**.  
_Minimum_ - the solution is configured with the minimum supported number of nodes  
_Maximum_ - the solution is configured with the maximum supported number of nodes
[[images/solutionvalidation_2-info.png]]

6. Provide **Environment** and **Common Test** parameters by following the instructions [[here|Azure-Stack-Validation-as-a-Service-(VaaS)-Test-Parameters]]. Environment parameters cannot be modified after creating the workflow.
   1. The **diagnostics connection string** must follow the format specified in the [[Diagnostics Collection|Diagnostics-Collection-as-a-part-of-Test]] article.

7. (Optional) Specify tags for storing any custom metadata.

8. Click "Submit" to finish creating the workflow.

### Execute tests
In the Solution Validation **Tests Summary** page you will see a list of all required tests that must execute successfully before a solution can be considered for certification.

1. Select an agent that will execute the test. For more information about on-premise agents, see the [[On Premise Agent|Azure-Stack-Validation-as-a-Service-(VaaS)-On-Premise-Agent]] article.

2. Click on the context menu next to a test and select "Schedule". In the window, review the test parameters and then click "Submit" to schedule the test for execution.
[[images/solutionvalidation_3-schedule.png]]
