# Prereqs

These are general prereq required for working with MGDC

* MGDC must be enabled on the tenant
* App registration created in AAD
* MGDC app created
    * Access to Site Dataset
    * Other datasets will be required in future releases
* Azure Synapse workspace
* Azure Storage Account (Gen2)

Jose Barreto - member of the OneDrive and SharePoint has an up-to-date [guide](https://barreto.home.blog/2023/08/22/step-by-step-gathering-a-detailed-dataset-on-your-sharepoint-sites-new-consent/) of how to complete all the above steps and run a pipeline to extract the sites dataset.

If you follow the guide and can successfully pull the sites dataset then you are in a good place to proceed to the deployment of the other assets required for the dashboard.