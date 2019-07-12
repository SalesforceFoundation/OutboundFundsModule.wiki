# What is the Outbound Funds Core Package?
The brainchild of the Chicago NPSP Sprint in 2017, the Outbound Funds (Core) managed package has been designed to be a solid, expandable foundation for managing Outbound Grants, Scholarships, internal programmatic funding requests… the possibilities are endless!
This feature was first released as an unmanaged package late in 2017 and provided to the community for feedback. After extensive testing by a variety of organizations, it was determined that the new package be rebuilt as three separate packages:
* **Core Package** - The most fundamental objects and features needed to track Outbound Funds.
* **NPSP Extension** - An extension package to connect Funding Request Disbursements to GAUs.
* **EDA Advancement Extension** - This package is anxiously awaiting some news on the roadmap of EDA. Stay tuned!

# What do you get with Outbound Funds (Core)?
Outbound Funds (Core) has four custom objects that connect only to Standard Salesforce objects. With no dependence/connection to objects from the Nonprofit Success Pack (NPSP), this package can be used by any organization wishing to customize their Salesforce to manage Outbound Funds.
![Image](https://github.com/SFDO-Community/OutboundFunds/blob/emilymorse-patch-1/images/Custom%20Objects.png)
## New Custom Objects
* **Funding Program** - Thematic or strategic programs at an organization that have money to give to those requesting funds from the organization. 
* **Funding Request** - Applications for funding. These can be for outside organizations or internal requests for funding. It can be linked to an Account, Contact or User as the applicant. 
* **Requirements** - Deliverables from the applicant or grantee or to the awardee from the organization.
* **Disbursement** - Payments you have made or plan to make to your awardee

## Reports
* Awarded Requests Sorted by Program Codes
* Funding Requests by Program & Status
* Awarded Requests by Year by Program
* Requests with Open Disbursements
* Parent Funding Program Analytics
* Funding Program Analytics
* Requests with Upcoming Requirement

# Installing Outbound Funds (Core)
1. Click on the appropriate installation link
   1. [Production (Live) Link](https://login.salesforce.com/?ec=302&startURL=%2Fpackaging%2FinstallPackage.apexp%3Fp0%3D04tf4000002pkVC)
   1. [Sandbox Link](https://test.salesforce.com/?ec=302&startURL=%2Fpackaging%2FinstallPackage.apexp%3Fp0%3D04tf4000002pkVC)
1. Log into Salesforce
1. An installation page will appear, select the **Install for All Users** radio button and click **Install**.
![Image](https://github.com/SFDO-Community/OutboundFunds/blob/emilymorse-patch-1/images/Install.png)
1. The package will install, and an email will be sent upon completion of install.

## Post Install Instructions
1. Review all package objects. 
1. Ask the following questions:
   1. Does this object track all of the information that our organization needs to be successful?
   1. Are the picklist values relevant for our organization?
      1. Funding Programs
         1. Status
      1. Funding Requests
         1. Status
         1. Geographical Area Served
         1. Population Served
      1. Requirements
         1. Status
         1. Type
      1. Disbursements
         1. Status
         1. Type
         1. Disbursement Method
   1. Are the page layouts intuitive for our use of these objects?  As an example - if our organization doesn’t track Internal Requests for Funding, take the Applying Employee field off of the Funding Request page layout.

_NOTE: For help on learning how to change picklists and page layouts - review the following references_
* Go to Setup > Objects and Click on Edit on object to update
* [Salesforce Help Article on Updating Picklists](https://help.salesforce.com/articleView?id=updating_picklists.htm&type=0)
* [Salesforce Help Article on Page Layouts](https://help.salesforce.com/articleView?id=customize_layout.htm&type=5)

# Basic Usage

## Create Funding Programs
* Funding Requests must be connected to a Funding Program. The Funding Programs you create can have a hierarchy - with top level Funding Programs that can have one or more child programs under it.
* For example, you may have an Education program as a parent Funding Program with a 2018 Education Grant Application as a child Funding Program.

## Record Funding Requests
* Record Requests/Applications for your Funding Programs as Funding Requests.
* Enter Requirements of documentations, reviews or actions needed to take the request through its full lifecycle.
* Create outgoing payment records using Disbursements
