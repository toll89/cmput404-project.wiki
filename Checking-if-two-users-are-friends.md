## Location: **/service/friends/{author_id}/{author_id}/**
## Request Type: **GET**

Checks to see if the two author IDs given are friends. No authentication required.

## Example Response

```javascript
{ 
   "query":"friends", //The query requested
   "friends":false, //True these two authors are friends, false if not
   "authors":[  
      "0e9c8666-1e06-4aaf-96ea-71005e2e39c0", //The first author given
      "a854507b-e7cf-4b17-9c94-b9ecfd9a67e3" //The second author given
   ]
}
```