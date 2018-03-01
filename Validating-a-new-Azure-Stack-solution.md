# Overview
The Solution Validation workflow is required for certifying new Azure Stack solutions. The certification requires that the solution is validated for the minimum and maximum supported configuration. Other configurations between minimum and maximum will be considered certified.

# Walkthrough
### Create a new workflow
1. Navigate to Azure Stack Validation Portal at https://www.azurestackvalidation.com and log in.

2. Create a new solution entry or choose an existing one that represents the Azure Stack Solution being certified. Click on the row to select the solution.

3. Click "Start" on **Solution Validations** tile to start the validation workflow for the selected solution.

4. Enter a name for the validation workflow.

5. Select the **Solution Configuration**.  
_Minimum_ - the solution is configured with the minimum supported number of nodes  
_Maximum_ - the solution is configured with the maximum supported number of nodes

6. Provide **Environment** and **Common Test** parameters by following the instructions [here](https://github.com/Azure/azurestack-solutionvalidation/wiki/Azure-Stack-Validation-as-a-Service-%28VaaS%29-Test-Parameters). Environment parameters cannot be modified after creating the workflow.
   1. The **diagnostics connection string** must follow the format specified in the [Diagnostics Collection](https://github.com/Azure/azurestack-solutionvalidation/wiki/Diagnostics-Collection-as-a-part-of-Test) article.

7. (Optional) Specify tags for storing any custom metadata.

8. Click "Submit" to finish creating the workflow.

### Execute tests
In the Solution Validation **Tests Summary** page you will see a list of all required tests that must execute successfully before a solution can be considered for certification.

1. Select an agent that will execute the test. For more information about on-premise agents, see the [On Premise Agent](https://github.com/Azure/azurestack-solutionvalidation/wiki/Azure-Stack-Validation-as-a-Service-%28VaaS%29-On-Premise-Agent) article.

2. Click on the context menu next to a test and select "Schedule". In the window, review the test parameters and then click "Submit" to schedule the test for execution.