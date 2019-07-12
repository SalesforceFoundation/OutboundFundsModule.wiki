# What is the Outbound Funds NPSP Extension Package?
The Outbound Funds NPSP Extension is a package to connect the Outbound Funds (Core) package to the Nonprofit Success Pack (NPSP) General Accounting Unit object. This package should be used only by organizations using [NPSP version 3.127 or higher](https://install.salesforce.org/products/npsp/3.157/install) and [Outbound Funds Core](https://github.com/SFDO-Community/OutboundFunds/wiki/Outbound-Funds-Core-Package) version 1.13 or higher.

# What do you get with Outbound Funds NPSP Extension?
Outbound Funds (Core) has four custom objects that connect only to Standard Salesforce objects. The Outbound Funds Extension Package adds to this functionality with an additional custom object. This package can be used by an organization with NPSP wishing to customize their Salesforce to manage Outbound Funds. 
![Image](https://github.com/SFDO-Community/OutboundFunds/blob/emilymorse-patch-1/images/Custom%20Objects%20NPSP.png)
## New Custom Objects
* **GAU Expenditures** - Record that connects Disbursements to General Accounting Units to show from which General Accounting unit the funds should be disbursed.
## Modifications to Existing Objects
* **General Accounting Unit** 
   * Lightning Record Page
   * Page Layout
   * Custom Fields
     * Rollup Summary fields to profile the Amount and number of Disbursements.
     * Formula field to calculate the amount available to award based on the Total Allocated and the Total Disbursed.
* **Disbursement**
   * Lightning Record Page
   * Page Layout

# Installing Outbound Funds (npsp)
1. Click on the appropriate installation link
   1. [Production (Live) Link](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tf4000003PWyy)
   1. [Sandbox Link](https://test.salesforce.com/?ec=302&startURL=%2Fpackaging%2FinstallPackage.apexp%3Fp0%3D04tf4000003PWyy)
1. Log into Salesforce
1. An installation page will appear, select the **Install for All Users** radio button and click **Install**.
![Image](https://github.com/SFDO-Community/OutboundFunds/blob/emilymorse-patch-1/images/Install%20NPSP.png)
1. The package will install, and an email will be sent upon completion of install.

## Post Install Setup

**Disbursement**
1. Go to Setup.
1. Click on the Object Manager Tab and Select **Disbursement**.
![Image](https://github.com/SFDO-Community/OutboundFunds/blob/emilymorse-patch-1/images/Disbursement.png)
1. Click on Page Layouts in the sidebar and Click on **Page Layout Assignment**.
![Image](https://github.com/SFDO-Community/OutboundFunds/blob/emilymorse-patch-1/images/Disbursement%20Layout.png)
1. Edit the assignment to Assign the Disbursement NPSP Layout to all relevant profiles.
1. In the sidebar, click on **Lightning Record Pages**.
1. Click on the Disbursement NPSP Record Page.
1. Click on View
1. In the upper right hand corner, click on **Activation**.
1. Click the **App Default** tab and click on **Assign as App Default**.
1. Select **Outbound Funds**.
1. Click Next.
1. Click Save.
1. Click Back to return to Setup.

**General Accounting Units**
1. Go to Setup.
1. Click on the Object Manager Tab and Select **General Accounting Unit**.
![Image](https://github.com/SFDO-Community/OutboundFunds/blob/emilymorse-patch-1/images/GAU.png)
1. Click on Page Layouts in the sidebar and Click on **Page Layout Assignment**.
![Image](https://github.com/SFDO-Community/OutboundFunds/blob/emilymorse-patch-1/images/GAU%20Layout.png)
1. Edit the assignment to Assign the GAU Outbound Funds Layout to all relevant profiles.
1. In the sidebar, click on **Lightning Record Pages**.
1. Click on the GAU Outbound Funds Record Page
1. Click on View.
1. In the upper right hand corner, click on **Activation**.
1. Click the **App Default** tab and click on **Assign as App Default**.
1. Select **Outbound Funds**.
1. Click Next.
1. Click Save.
1. Click Back to return to Setup.

**GAU Expenditures**
1. Go to Setup.
1. Click on the Object Manager Tab and Select **GAU Expenditure**.
![Image](https://github.com/SFDO-Community/OutboundFunds/blob/emilymorse-patch-1/images/GAU%20Expenditure.png)
1. In the sidebar, click on **Lightning Record Pages**.
1. Click on the GAU Expenditure Record Page.
1. Click on View.
1. In the upper right hand corner, click on **Activation**.
1. Click the **App Default** tab and click on **Assign as App Default**.
1. Select **Outbound Funds**.
1. Click Next.
1. Click Save.
1. Click Back to return to Setup.

# Basic Usage
**Connect Disbursements to General Accounting Units**
* Prerequisites: Funding Request has been Awarded and Disbursement(s) have been scheduled
   * Update the Disbursement to indicate that it’s been paid
* Add GAU Expenditure record to Disbursement to connect to General Account Units