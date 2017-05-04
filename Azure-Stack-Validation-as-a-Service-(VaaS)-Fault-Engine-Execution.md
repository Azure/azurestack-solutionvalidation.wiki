A Cloud solution is designed to be resilient and tolerant to multiple types of software and hardware faults. 
By accelerating the occurrence of these faults in validation, it is possible to uncover issues earlier thereby reducing the Cloud down incidents. The fault injection engine is designed & implemented to inject such real-world faults. 

The system besides performing faults, also monitors the behavior of the Cloud infrastructure (roles, services etc.) as its health is degraded and recovered. 

Fault execution can only be scheduled via VaaS [Portal](https://aka.ms/vaas) as of today.

### Pre-requisite(s):
Download and Start the on-premise agent on the DVM Machine. Click [here](https://github.com/Azure/azurestack-solutionvalidation/wiki/Azure-Stack-Validation-as-a-Service-(VaaS)-On-Premise-Agent) to learn more.
Once, started continue with below steps.

## Execution Steps:
* Navigate [here](https://github.com/Azure/azurestack-solutionvalidation/wiki/Azure-Stack-Validation-as-a-Service-(VaaS)-Test-Parameters) to learn about how to create a Solution and a Test Pass. 
* Select the `Fault Injection Engine` from the Test Selection Page and click `Edit` link to edit parameters.

![faultengineparameters](https://vaasexternaldependencies.blob.core.windows.net/github/faultengineinjectionparameters.PNG)

* Specify the name of the fault to execute. See “Fault and Resource Matrix” section below for more information on the value to specify.

* Specify the name of the resource to fault. See “Fault and Resource Matrix” section below for more information on the value to specify.

* (Optional): If `RunTimeInHrs` is not specified then the fault is executed only once. Otherwise, it is executed until run time elapses.

* (Optional): Specify, a connection string to your Azure Storage blob to enable automatic diagnostic logs upload during the test execution. Click [here](https://github.com/Azure/azurestack-solutionvalidation/wiki/Diagnostics-Collection-as-a-part-of-Test) to learn more.

* Click Save

* Select the on-premise agent started on DVM.

* Click Next and Submit the Test for execution. Once, submitted you can click on the submission link below to navigate to the test pass.

![submissionaccepted](https://vaasexternaldependencies.blob.core.windows.net/github/submissionaccepted.png)

## Fault and Resource Matrix
The Fault Engine test supports both hardware and software/infrastructure faults on various resources. The below tables provide a list of faults available in each category.

### Hardware Faults
Hardware faults currently require manual intervention. When the Fault Engine test is scheduled on the on-premise agent (e.g. on DVM machine), **a GUI will pop** with detailed instructions on executing the fault. 

Example below. 

![samplemanualhardwarefault](https://vaasexternaldependencies.blob.core.windows.net/github/samplemanualhardwarefault.png)

Follow the instructions on the GUI to execute the fault. 
* Provide the name of the resource being faulted e.g. Name/Id to identify the HBA storage controller
* Once, fault is completed, you can optionally specify any notes for tracking purposes.
* Then click “Pass” if everything in the instructions completed successfully otherwise “Fail”.

`Note: Make sure to complete fault (I.e. pass or fail) within ` **90 minutes**

#### Hardware Fault and Resource Name

Faults|Resources
------|---------
Microsoft.VaaS.ManualFault.NVMeSingleNodeSingleDiskQuickDeath  | NVMe:Dynamic
Microsoft.VaaS.ManualFault.NVMeSingleNodeSingleDiskSlowDeath   | NVMe:Dynamic
Microsoft.VaaS.ManualFault.NVMeSingleNodeTwoDiskQuickDeath     | NVMe:Dynamic
Microsoft.VaaS.ManualFault.NVMeSingleNodeTwoDiskSlowDeath      | NVMe:Dynamic
Microsoft.VaaS.ManualFault.NVMeSingleNodeAllDiskQuickDeath     | NVMe:Dynamic
Microsoft.VaaS.ManualFault.NVMe2NodeSingleDiskQuickDeath       | NVMe:Dynamic
Microsoft.VaaS.ManualFault.NVMe2NodeSingleDiskSlowDeath        | NVMe:Dynamic
Microsoft.VaaS.ManualFault.NVMe2NodeSingleDiskSlowAndQuickDeath| NVMe:Dynamic
Microsoft.VaaS.ManualFault.NVMeSingleNodeSingleDiskAccPull     | NVMe:Dynamic
Microsoft.VaaS.ManualFault.NVMeSingleNode2DiskAccPull          | NVMe:Dynamic
Microsoft.VaaS.ManualFault.SSDSingleNodeSingleDiskQuickDeath   | SSD:Dynamic
Microsoft.VaaS.ManualFault.SSDSingleNodeSingleDiskSlowDeath    | SSD:Dynamic
Microsoft.VaaS.ManualFault.SSDSingleNodeTwoDiskQuickDeath      | SSD:Dynamic
Microsoft.VaaS.ManualFault.SSDSingleNodeTwoDiskSlowDeath       | SSD:Dynamic
Microsoft.VaaS.ManualFault.SSDSingleNodeAllDiskQuickDeath      | SSD:Dynamic
Microsoft.VaaS.ManualFault.SSD2NodeSingleDiskQuickDeath        | SSD:Dynamic
Microsoft.VaaS.ManualFault.SSD2NodeSingleDiskSlowDeath         | SSD:Dynamic
Microsoft.VaaS.ManualFault.SSD2NodeSingleDiskSlowAndQuickDeath | SSD:Dynamic
Microsoft.VaaS.ManualFault.SSDSingleNodeSingleDiskAccPull      | SSD:Dynamic
Microsoft.VaaS.ManualFault.SSDSingleNode2DiskAccPull           | SSD:Dynamic
Microsoft.VaaS.ManualFault.HDDSingleNodeSingleDiskQuickDeath   | HDD:Dynamic
Microsoft.VaaS.ManualFault.HDDSingleNodeSingleDiskSlowDeath    | HDD:Dynamic
Microsoft.VaaS.ManualFault.HDDSingleNodeTwoDiskQuickDeath      | HDD:Dynamic
Microsoft.VaaS.ManualFault.HDDSingleNodeTwoDiskSlowDeath       | HDD:Dynamic
Microsoft.VaaS.ManualFault.HDDSingleNodeAllDiskQuickDeath      | HDD:Dynamic
Microsoft.VaaS.ManualFault.HDD2NodeSingleDiskQuickDeath        | HDD:Dynamic
Microsoft.VaaS.ManualFault.HDD2NodeSingleDiskSlowDeath         | HDD:Dynamic
Microsoft.VaaS.ManualFault.HDD2NodeSingleDiskSlowAndQuickDeath | HDD:Dynamic
Microsoft.VaaS.ManualFault.HDDSingleNodeSingleDiskAccPull      | HDD:Dynamic
Microsoft.VaaS.ManualFault.HDDSingleNode2DiskAccPull           | HDD:Dynamic
Microsoft.VaaS.ManualFault.SingleNode1NVMe1SSD1HDDQuickDeath   | DiskMix:Dynamic
Microsoft.VaaS.ManualFault.SingleNode1NVMe1SSD1HDDSlowDeath    | DiskMix:Dynamic
Microsoft.VaaS.ManualFault.2Node1SSD1HDDQuickDeath             | DiskMix:Dynamic
Microsoft.VaaS.ManualFault.2Node1SSD1HDDSlowDeath              | DiskMix:Dynamic
Microsoft.VaaS.ManualFault.2Node2SSD2HDDQuickDeath             | DiskMix:Dynamic
Microsoft.VaaS.ManualFault.SingleNodeHBACableDisconnect        | HBA:Dynamic
Microsoft.VaaS.ManualFault.2NodeHBACableDisconnect             | HBA:Dynamic
Microsoft.VaaS.ManualFault.SingleNodeHBAPCIeBusFault           | HBA:Dynamic
Microsoft.VaaS.ManualFault.2NodeHBAPCIeBusFault                | HBA:Dynamic
