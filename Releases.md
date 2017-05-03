# **2017-05-02** 
_Version 1.3.6_

**Optimizing Pre-requisite Installation**
* Converting script to psm1 module
* Selective installation of components

**Lazy loading test pass details**
* Improving load time for test pass summary page

**Few bug fixes and minor improvements**
* Issues around token expiration and cache
* Making region mandatory parameter


# **2017-04-15** 
_Version 1.2.5_

**VaaS Service & Portal**
* Test Execution Duration on Test Summary Page 
* Support for Organizational Sign-in on VaaS Portal
     * Your organization must already be on-boarded to Azure AD. A quick way to test this is to see if you can access Azure [portal](https://portal.azure.com/) using your organizational creds.
     * Organizational user must be added into the Azure AD tenant _registered with VaaS_ (i.e. as guest/external user) and assigned the role.

**VaaS On-Premise Agent/Handlers**
* Diagnostic & Health log collection (applies only to tests in reliability category)

**VaaS PowerShell**
* Few bug fixes in Pre-req script
* Linux PIR support in Pre-req script
* Capturing build number in [Report](https://github.com/Azure/azurestack-solutionvalidation/wiki/Generating-test-pass-Report)


# **2017-03-30** 
_Version 1.1.4_

**VaaS Service & Portal**
* Few security bug fixes

**VaaS On-Premise Agent**
* Few bugs fixes

**VaaS PowerShell**
* End to End [Launcher Script](https://github.com/Azure/azurestack-solutionvalidation/wiki/Launching-VaaS-E2E-Script) is back. 
* Generate [report](https://github.com/Azure/azurestack-solutionvalidation/wiki/Generating-test-pass-Report) cmdlet.


# **2017-03-01** 
_Version 1.0.3_

**VaaS Service & Portal**
* Test Pass Workflow to execute Admin & Tenant scenarios for build validation
* Capture build information for tracking
* Detailed test summary for reporting
* Improved test statistics reporting

**VaaS On-Premise Agent**
* Support for executing with out-bound connectivity only
* Resiliency Improvements 
* Enhanced Pre-req installation 
* Test Parameter validation before kicking off tests

**VaaS PowerShell [Cmdlets](https://www.powershellgallery.com/packages/AzureStackVaaS/)**
* Managing Solution, Test Pass and Tests
* On-Premise Agent operations
* Launcher Script for End to End Functional or Integration Test Launch & Report generation

**Test Content**
* Functional SDK tests to verify consistency
* Integration/Scenario Admin & Tenant operations
