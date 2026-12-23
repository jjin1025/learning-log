#Week 02

Parts of a request

Method - defines the operation a client wants to perform (e.g. GET to retrive, POST to create, POST to update)
Path - specific section of a web address that specifies what exactly you're trying to retrieve
Protocol Version - application layer set of rules that browsers/servers use to request and transfer data
Headers - key-value pairs of metadata 

12/22/2026

Server Responses

200 OK - successful response
201 Created - successful response and a new resource was created
301 Moved Permanently - URL of the resource has changed
400 Bad Request - server could not process request (e.g. malformed request syntax, invalid request message framing)
401 Unauthorized - invalid credentials
403 Forbidden - user doesn't have access to content
500 Internal Server Error - generic code and displayed when a server cannot find a more appropriate 5XX code
502 Bad Gateway - server recieved an invalid response
503 Service Unavailable - server is down for maintenance or overloaded

12/23/2026

401 - user does not have valid credentials
403 - user is not permissioned to access that specific endpoint/resource
429 - user sent too many requests