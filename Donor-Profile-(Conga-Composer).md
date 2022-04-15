# User Story
_As a Fundraiser, I need to download quick summary of recent engagement with a prospect. This should include recent gifts, prospecting gifts, activities, campaigns, event registration, etc. The resulting merge output should be organized in a visually pleasing format. This will ensure that I am well prepared for high stakes donor meetings._

# Video Tutorial
https://www.youtube.com/watch?v=Ix5B34GPnPg

# How to Build It
Remember, all Conga Composer solutions are a combination of `boilerplate code, base object, queries, templates, parameters, and a button.'

## Base Object
The base object is Account (Household).

## Recommended SOQL Queries

### Closed Won Opportunities
`SELECT Amount, CloseDate, Description, Name, Type FROM Opportunity WHERE AccountId = '{pv0}' AND StageName = 'Closed Won' LIMIT 5`

### Opportunity Pipeline
`SELECT Amount, CloseDate, Description, Name, Type FROM Opportunity WHERE AccountId = '{pv0}' AND (StageName = 'Prospecting' OR StageName= 'Verbal Commitment' OR StageName= 'Cultivation' OR StageName= 'Pledged') LIMIT 5`

### Tasks/Activities
`SELECT AccountId, ActivityDate, Description, Id, OwnerId, Status, Subject, TaskSubtype, WhatId FROM Task WHERE AccountId = '{pv0}' LIMIT 5`

### Affiliated Contacts
_use this query for an Organization record type_

`SELECT npe5__Contact__c, npe5__Description__c, npe5__EndDate__c, npe5__Organization__c, npe5__Primary__c, npe5__Role__c, npe5__StartDate__c, npe5__Status__c, npe5__Contact__r.Description, npe5__Contact__r.Email, npe5__Contact__r.Name FROM npe5__Affiliation__c WHERE npe5__Organization__c = '{pv0}'`

### Profile Picture
_This requires a photo to be uploaded as a File, as well as creating a custom field here per instructions documented [here](https://documentation.conga.com/composer/latest/merging-images-from-salesforce-files-143198720.html)_

SELECT ContentDocument.Latestpublishedversion.Field_Image_URL__c FROM ContentDocumentLink WHERE LinkedEntityId = '{pv0}'

Note: You may need to include additional filters (record type, checkbox for tax deductible, etc) based on your organization's processes

## Recommended Template

[Template file](https://docs.google.com/document/d/1UIdijG3_d8v-pUwyJbrxuf5l9vZvMMIA/edit?usp=sharing&ouid=101188549606817226370&rtpof=true&sd=true)

[Merge output example](https://docs.google.com/document/d/11dJebqRr2ePlvPBbkRE7u0Eva7lQnJ3F/edit?usp=sharing&ouid=101188549606817226370&rtpof=true&sd=true)

_To use these templates, visit the Google Drive link and locally download as a Microsoft Word file.  Then, create a Template record in the Conga Composer app and upload the file_

## Recommended Parameters

Coming soon!

## Example of Conga Solution button text

`/apex/APXTConga4__Conga_Composer?SolMgr=1`

`&serverUrl={!API.Partner_Server_URL_370}`

`&Id={!Account.Id}`

`&QueryId=[WonOpportunities]0Q_003EAS486905,`

`[Activities]0Q_006EAS985179,`

`[OrgAffiliations]0Q_007EAS955811,`

`[PipelineOpportunitie]0Q_005EAS541441,`

`[ProfilePic]0Q_008EAS295977`

`&TemplateId=0T_005EAS391921`