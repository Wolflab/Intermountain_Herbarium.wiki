Endpoint | Type | Description
---------- | ----- | -------------
/service/interim| GET | Returns the interim report, using the current numbers for the year from the DB and external sites, available for saving.
/service/all | GET | Returns all of the reports in the DB.
/service/update | POST | Expects body to be a [Report Object](https://github.com/Wolflab/Intermountain_Herbarium/wiki/Report-Schema), matches on _id.
/service/insert | POST | Inserts the new object into the Reports Collection. Should be a [Report Object](https://github.com/Wolflab/Intermountain_Herbarium/wiki/Report-Schema) but not required.