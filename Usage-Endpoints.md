All of these endpoint require an API key in the HTTP headers key attribute.

Endpoint | Type | Description
---------- | ----- | -------------
/usage/all| GET | Returns all of the [Usage Object](https://github.com/Wolflab/Intermountain_Herbarium/wiki/Usage-Schema) from the DB.
/usage/insert | POST | Inserts the body into the Usage Collection, advised to use the [Usage Object](https://github.com/Wolflab/Intermountain_Herbarium/wiki/Usage-Schema) structure.