> Apply Application Standards for EasyWeb systems


### Authentication
 - External Authentication using Github, Gmail, Facebook, 
 - private authentication using EasyWeb account
 

### Restful API Standard
> EndPoint: `api.easywebhub.com`

#### EasyWeb Users
 - GET: `/users`
 - GET: `/users/userId`
 - GET:  `/user/userId/websites` (websites of a users)
 - PUT (PATCH): `/user/userId/websites/webId` (add a website managed by a user)
 
### websites
 - GET:  `/websites`
 - POST: `/websites`   (create a new website with owner userId, defined in json body)
   - get basic info of list websites
   
 - GET:  `/websites/webId`  
   - get fullInfo of a website 

 - PUT: `/websites/webId/userID`  (assign a user with permission for a web)
   - need to call PUT of user, `/user/userId/websites/webId`

 - DELETE: `/websites/webId/userId` (remove a user permission)

### References
#### Restful API:
> https://codeplanet.io/principles-good-restful-api-design/
>> - GET (SELECT): Retrieve a specific Resource from the Server, or a listing of Resources.

>> - POST (CREATE): Create a new Resource on the Server.

>> - PUT (UPDATE): Update a Resource on the Server, providing the entire Resource.

>> - PATCH (UPDATE): Update a Resource on the Server, providing only changed attributes.

>> - DELETE (DELETE): Remove a Resource from the Server.

> Filters
>> - ?limit=10: Reduce the number of results returned to the Consumer (for Pagination)

>> - ?offset=10: Send sets of information to the Consumer (for Pagination)

>> - ?animal_type_id=1: Filter records which match the following condition (WHERE animal_type_id = 1)

>> - ?sortby=name&order=asc: Sort the results based on the specified attribute (ORDER BY name ASC)
