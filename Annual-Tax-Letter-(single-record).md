# User Story
_As a Fundraiser, I need to download a personalized letter based on a single Household record. The letter template must include tax information and a summary of the donor's contributions in the previous calendar year. This will ensure that I acknowledge the contribution, steward the relationship with the donor, and remain compliant with tax regulations._

# Video Tutorial
https://www.youtube.com/watch?v=Tg65k3aJDVQ&t=6s

# How to Build It
Remember, all Conga Composer solutions are a combination of `boilerplate code, base object, queries, templates, parameters, and a button.'

## Base Object
The base object is Account (Household).

## Recommended SOQL Queries

Here is an example of SOQL that you can run to find all Opportunities from the previous year for the given Household.

`SELECT Id, Name, Closedate, Amount from OPPORTUNITY where Opportunity.AccountId='{pv0}' AND Opportunity.CloseDate=LAST_YEAR`

Note: {pv0} is nomenclature for substituting the Id of the current Household record into the query 
Note: You may need to include additional filters (record type, checkbox for tax deductible, etc) based on your organization's processes

## Recommended Template

Option 1:  [This template](https://docs.google.com/document/d/1K-b2owvVYnp5J7BPqQ8qFsnHiXgyiw-y/edit?usp=sharing&ouid=101188549606817226370&rtpof=true&sd=true) includes a summarized version of the Household's giving.

Option 2:  [This template](https://docs.google.com/document/d/15rvkOmRo99ZNqake5KmOIjVUg33xBzSj/edit?usp=sharing&ouid=101188549606817226370&rtpof=true&sd=true) includes a detail table that shows donations in a line by line format.

_To use these templates, visit the Google Drive link and locally download as a Microsoft Word file.  Then, create a Template record in the Conga Composer app and upload the file_

## Recommended Parameters

`&AC0=1 &AC1=Tax+Letter+Merged` _Purpose: This group of Parameters logs a Salesforce activity and sets the Activity name_

`&OFN=Annual Tax Letter - {!Account.Name} - {!Today()}` _Purpose: this Parameter gives the output file a recognizable name_

`&SC0=1 &SC1=SalesforceFile` _Purpose: This group of Parameters stores the merge result as a file related to the record._

`&TemplateGroup=Annual+Tax+Letter` _Purpose: since I have assigned TWO templates to this solution, this Parameter displays two template files and lets the Merge User manually select their preferred template.  Alternatively, you could map a Template ID or a Formula Field here.

## Example of Conga Solution button text

`/apex/APXTConga4__Conga_Composer?SolMgr=1`

`&serverUrl={!API.Partner_Server_URL_370}`

`&Id={!Account.Id}`

`&QueryId=[Opportunities]0Q_000EAS943454`

`&AC0=1`

`&AC1=Annual%20Tax%20Letter`

`&OFN=Annual Tax Letter - {!Account.Name} - {!Today()}`

`&SC0=1`

`&SC1=SalesforceFile`

`&TemplateGroup=Annual+Tax+Letter`