# User Story
_As a Program Manager, I need to print an Attendance Sheet for all Contacts [Service Deliveries] related to a Service Session. This will enable me to delegate attendance taking to staff who do not have access to Salesforce or wifi._

# Video Tutorial


# How to Build It
_Be sure to familiarize yourself with the [PMM documentation](https://powerofus.force.com/s/article/PMM-Documentation)_.

Remember, all Apsona solutions are a combination of `data pull, data map, template, Apsona Item, button (optional)`

## Base Object
The base object: Service Session

With sub list from...
* Service Delivery

## Recommended Apsona Report

Note: You may need to include additional fields or filters (record type, checkbox for tax deductible, child pickup instructions, etc) based on your organization's processes

## Recommended Template

[Link](https://docs.google.com/spreadsheets/d/1nHdeO9gtAHNbAt3q3IG-AU6llJN8eCZPVr6PEE8Hq3I/edit?usp=sharing)

To use this template, make a copy of the Google Sheet template above.  Then, follow instructions [here](https://www.apsona.com/pages/sfdc/doc/google-doc.html) to reference the template in your Doc Merge solution.

## Recommended Parameters

## Example of Apsona Item JSON


`{`

    `"mergeDocInfo": {`

        `"outputDocumentFormat": "xlsx",`

        `"outputStructure": "",`

        `"fileNameBaseColumn": null,`

        `"documentId": "1nHdeO9gtAHNbAt3q3IG-AU6llJN8eCZPVr6PEE8Hq3I",`

        `"templateStore": "google_docs",`

        `"templateFieldsMap": {`

            `"ServiceSessionName": "Name"`

        `},`

        `"sublists": {`

            `"Service_Deliveries": {`

                `"reportId": "a1E5f0000002UPBEA2",`

                `"templateFieldsMap": {`

                    `"Service": "pmdm__Contact__c__Contact__Name"`

                `},`

                `"filter": [],`

                `"linkage": {`

                    `"base": "Id",`

                    `"child": {`

                        `"fieldId": "pmdm__ServiceSession__c"`

                    `}`

                `},`

                `"reportKind": "ssr"`

            `}`

        `}`

    `},`

    `"name": "Excel merge: Service Session Attendance Sheet"`

`}`