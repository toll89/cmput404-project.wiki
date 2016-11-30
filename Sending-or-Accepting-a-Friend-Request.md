## Location: **/service/posts/{post_id}/comments**
## Request Type: **POST** or **PUT**

Creates a new comment for the specific post. Authentication is required and is available via HTTP Basic Auth with a username and password. The response will echo back the comment that has been created.

## Example Request Body

```javascript
{  
   "query":"friendrequest",
   "author":{  
      "id":"0e9c8666-1e06-4aaf-96ea-71005e2e39c0",
      "host":"https://cmput404t02.herokuapp.com/service/",
      "displayName":"root",
      "url":"http://cmput404t02.herokuapp.com/service/author/0e9c8666-1e06-4aaf-96ea-71005e2e39c0",
      "github":null,
      "email":"",
      "firstName":"",
      "lastName":"",
      "bio":""
   },
   "friend":{  
      "id":"a854507b-e7cf-4b17-9c94-b9ecfd9a67e3",
      "displayName":"group2",
      "host":"https://cmput404t02.herokuapp.com/service/",
      "url":"https://cmput404t02.herokuapp.com/service/author/a854507b-e7cf-4b17-9c94-b9ecfd9a67e3"
   }
}
```

## Example Response

```javascript
{ 
   "comment":"test comment", //The comment that was added
   "contentType":"text/plain", //Type of content ("text/plain" or "text/xmarkup")
   "author":"6a431053-35bc-4c44-8250-06c65f577864", //Author ID of the comment author
   "published":"2016-11-04T23:15:20+00:00", //Published date (ISO 8601)
   "post":"cafcf157-eefa-4f9a-8617-1af1dfe7b5dd", //The ID of the post this comment is posted under
   "id":"cdd048ce-f883-4481-8426-fff4656c3554" //The unique ID of this comment
}
```