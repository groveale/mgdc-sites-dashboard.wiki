## Installation and Setup

These are assets specifically required for this dashboard.

* Azure Function
    * App Reg
* Synapse Pipeline
    * Scala Notebook

## Azure Function

The Azure Function interacts with the SharePoint REST APIs, SharePoint CSOM and MSGraph APIs to compliment and enhance the sites dataset from MGDC.

There are three functions in the project - They are all HTTP triggered endpoints

* GetLastUserActivityForSites
* GetAdditionalSiteInfo
* GetRetentionPolicyDetails

### GetLastUserActivityForSites

This function uses the MSGraph reports endpoint to pull a site activity report for the tenant. The crucial piece of information that is obtained here is the `LastActivityDate` of a site. This property is the last time someone viewed a page / document on the site. A good indicator of a site's usage.

This is where the Graph Permission Reports.Read.All is used

### GetAdditionalSiteInfo

This function takes input of a siteUrl, siteId, Primary Owners and Secondary Owner. This function gets all the drives (non system document libraries) and get's the details about each of these drives. 