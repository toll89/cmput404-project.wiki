## Location: **/service/author/{author_id}**
## Request Type: **GET**

Returns the profile of an author when supplied with a valid ID. No Authentication required.

If an invalid author ID is given, a 404 will be returned.

## Example Response

```javascript
{ 
   "bio":"john's bio", //Bio of the author
   "first_name":"John", //First name of the author
   "last_name":"Doe", //Last name of the author
   "displayName":"John Doe", \t//Display name of the author
   "url":"http://127.0.0.1:8000/author/84ca9294-7021-44d5-a90d-f208837fe329",
   "email":"johndoe@doe.com",
   "host":"http://127.0.0.1:8000/",
   "github_username":"john's github url",
   "friends":[ 

   ],
   "id":"84ca9294-7021-44d5-a90d-f208837fe329"
}
```