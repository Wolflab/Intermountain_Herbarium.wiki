### Closed Service Object
```javascript
{ 
    "_id" : ObjectId(string), 
    "requester" : string, 
    "serviceOrganization" : string, 
    "serviceToPerform" : string, 
    "serviceSubOrganization" : string, 
    "status" : "Closed", 
    "dateRequested" : dateString, 
    "completedBy" : string, 
    "time" : integer, 
    "charge" : integer, 
    "dateCompleted" : dateString,
    "fiscalYear" : integer
}
```
### Open Service Object
```javascript
{ 
    "_id" : ObjectId(string), 
    "requester" : string, 
    "serviceOrganization" : string, 
    "serviceToPerform" : string, 
    "serviceSubOrganization" : string, 
    "status" : "Open", 
    "dateRequested" : dateString
}
```