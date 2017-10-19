All of these endpoint require an API key in the HTTP headers key attribute.

Endpoint | Type | Description
---------- | ----- | -------------
/report/interim| GET | Returns the interim report, using the current numbers for the year from the DB and external sites, available for saving.
/report/all | GET | Returns all of the reports in the DB.
/report/update | POST | Expects body to be a [Report Object](https://github.com/Wolflab/Intermountain_Herbarium/wiki/Report-Schema), matches on _id, and updates the object.
/report/insert | POST | Inserts the new object into the Reports Collection. Should be a [Report Object](https://github.com/Wolflab/Intermountain_Herbarium/wiki/Report-Schema) but not required.