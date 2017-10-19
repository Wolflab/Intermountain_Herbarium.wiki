All of these endpoint require an API key in the HTTP headers key attribute.

Endpoint | Type | Description
---------- | ----- | -------------
/service/all | GET | Returns all of the services in the DB.
/service/open| GET | Returns all of the uncompleted services in the DB.
/service/update | POST | Expects body to be a [Service Object](https://github.com/Wolflab/Intermountain_Herbarium/wiki/Service-Schema), matches on _id, and updates the object.
/service/insert | POST | Inserts the new object into the Service Collection. Should be a [Service Object](https://github.com/Wolflab/Intermountain_Herbarium/wiki/Service-Schema) but not required.