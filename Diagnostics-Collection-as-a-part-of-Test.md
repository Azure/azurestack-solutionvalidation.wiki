
By default when a test executes and finishes, test logs are uploaded to VaaS store. At times, to root cause an issue, product logs will need to be gathered. In order to enable this there are couple of steps that need to be completed to ensure these logs are accessed in a controlled manner. 

`Note, product logs will always be uploaded into the storage account that you create and manage. Below steps show you how to provision and set access policies on it`

### Provision a storage account
To create a storage account, follow the "**Create a storage account**" steps ONLY in this [link](https://docs.microsoft.com/en-us/azure/storage/storage-create-storage-account#create-a-storage-account). 

Make sure to select type of storage account as **Blob Storage**

### Provision a storage container
* Navigate to the storage account created in the above step and select it
* On the left blade look for **Containers** under **Blob Service** and click on it
* Click on the "**+ Container**" option on the top menu and provide a name for the container e.g. vaasdiagnostics

### Generating SAS connection string for container
* Navigate to the storage account created in the above step and select it
* On the left blade look for **Shared access signature** under **Settings** and click on it
* Check only "Blob" from **Allowed Services options** (uncheck remaining)
* Check "Container" and "Object" from **Allowed resource types**
* Check "Read", "Write", "List", "Add", "Create" from **Allowed permissions**
* Select **Start time** as current time and **End time** as 4 days depending on how long the test pass will go for
* Click on "**Generate SAS**" and save the "Blob service SAS URL" string

### Providing the Blob service SAS URL to test
* When scheduling test, click edit and specify the above saved "Blob service SAS URL" for "AzureStorageConnection" parameter

![Example](https://vaasexternaldependencies.blob.core.windows.net/github/specifyingconnectionstring.jpg)

* Click save and proceed

`Note, that SAS URL expires at the End time set when generating SAS. Ensure the URL is valid at the time of scheduling tests or sharing it out with product team for debugging`

