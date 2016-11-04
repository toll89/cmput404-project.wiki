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
   "displayName":"John Doe", //Display name of the author
   "url":"http://127.0.0.1:8000/author/84ca9294-7021-44d5-a90d-f208837fe329", ////URL to the author's profile page
   "email":"johndoe@doe.com", //Author's email (Optional field)
   "host":"http://127.0.0.1:8000/", //Host this author is located on
   "id":"84ca9294-7021-44d5-a90d-f208837fe329" //ID of this author
   "github_username":"john's github url", //Author's github username (optional field)
   "friends":[ //A list of all the friends this user has
      { 
         "id":"bfc592d7-9475-4923-9b08-cec9db7d6fa7", //Author ID of the friend
         "host":"http://127.0.0.1/", //Host this friend is on
         "displayName":"root", //Display name of this friend
         "url":"http://127.0.0.1/author/bfc592d7-9475-4923-9b08-cec9db7d6fa7" //URL to this friend's author profile
      }
   ],
}
```