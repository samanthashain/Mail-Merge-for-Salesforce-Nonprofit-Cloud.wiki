# User Story
_As a Fundraiser, I need to download Donor Addresses in a usable address-label format for printing. This will ensure that I can efficiently send out donor appeal letters, thank you letters, postcards, etc._

# Video Tutorial
https://www.youtube.com/watch?v=QKXwl3oN-UM&t=1s

# How to Build It
_Be sure to familiarize yourself with the [NPSP Mailing List documentation](https://powerofus.force.com/s/article/NPSP-Choose-Addr-Mailing-Label-Report)_.

Remember, all Conga Composer solutions are a combination of `boilerplate code, base object, queries, templates, parameters, and a button.'

## Base Object
The base object: Conga Global Merge

With queries from...
* Account (Household)
* Opportunity
* Campaign
* Payments
* Program Participants

## Recommended SOQL Queries

### Households with Donation This Month
`SELECT Id, Name, Account.npo02__Formal_Greeting__c, Account.BillingStreet, Account.BillingCity, Account.BillingState, Account.BillingPostalCode from Opportunity where CloseDate = This_Month`

### Payments scheduled in the current month
`SELECT Id, Name, npe01__Opportunity__r.Account.npo02__Formal_Greeting__c, npe01__Opportunity__r.Account.BillingStreet, npe01__Opportunity__r.Account.BillingCity, npe01__Opportunity__r.Account.BillingState, npe01__Opportunity__r.Account.BillingPostalCode from npe01__OppPayment__c where npe01__Opportunity__r.CloseDate = This_Month`

### Contacts in a Campaign ending in the current month
`SELECT Id, Name, Contact.Account.BillingStreet, Contact.Account.BillingCity, Contact.Account.BillingState, Contact.Account.BillingPostalCode from CampaignMember where Campaign.EndDate = This_Month`

Note: You may need to include additional filters (record type, checkbox for tax deductible, etc) based on your organization's processes

## Recommended Template

[Link](https://docs.google.com/document/d/17DaABF_gkFbcSb68rODA8RlMnfpJ4bwd/edit?usp=sharing&ouid=101188549606817226370&rtpof=true&sd=true)

_To use these templates, visit the Google Drive link and locally download as a Microsoft Word file.  Then, create a Template record in the Conga Composer app and upload the file_

## Recommended Parameters

## Example of Conga Solution button text

`/apex/APXTConga4__Conga_Composer?SolMgr=1`

`&serverUrl={!API.Partner_Server_URL_370}`

`&Id={!APXTConga4__Composer_QuickMerge__c.Id}`

`&QueryId=[LabelMerge]0Q_010EAS067569`

`&TemplateId=0T_004EAS953188`