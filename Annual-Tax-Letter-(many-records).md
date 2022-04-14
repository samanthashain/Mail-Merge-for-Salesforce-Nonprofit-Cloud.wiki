# User Story
_As a Fundraiser, I need to download a personalized letter for each Household that gave a donation in the previous calendar year. The letter template must include tax information and a summary of the donor's contributions in the previous calendar year. This will ensure that I acknowledge the contribution, steward the relationship with the donor, and remain compliant with tax regulations._

# Video Tutorial
https://www.youtube.com/watch?v=8ZuFgq8jn74&t=7s

# How to Build It
Remember, all Conga Composer solutions are a combination of `boilerplate code, base object, queries, templates, parameters, and a button.'

## Base Object
The base object is Conga Global Merge.

## Recommended SOQL Queries

Here is an example of SOQL that you can run to find all Households that gave donations during the previous year.

`SELECT Id, npo02__OppAmountLastYear__c, npo02__Informal_Greeting__c, npo02__OppsClosedLastYear__c FROM Account WHERE npo02__OppAmountLastYear__c>0 and RecordTypeId='0125f0000008dhCAAQ'`

Note: Verify the filter criteria for the rollup calculations in the fields above
Note: You will need to substitute the RecordTypeId for the Household RT Id in your org
Note: You may need to include additional filters (record type, checkbox for tax deductible, etc) based on your organization's processes

## Recommended Template

[File](https://docs.google.com/document/d/1eJkg31YpUmpHYaOHzjM17rKhgnYMORN8/edit?usp=sharing&ouid=101188549606817226370&rtpof=true&sd=true)

_To use these templates, visit the Google Drive link and locally download as a Microsoft Word file.  Then, create a Template record in the Conga Composer app and upload the file_

## Recommended Parameters

Coming soon!

## Example of Conga Solution button text

`/apex/APXTConga4__Conga_Composer?SolMgr=1`

`&serverUrl={!API.Partner_Server_URL_370}`

`&Id={!APXTConga4__Composer_QuickMerge__c.Id}`

`&QueryId=[Households]0Q_001EAS718650`

`&TemplateId=0T_006EAS664831`