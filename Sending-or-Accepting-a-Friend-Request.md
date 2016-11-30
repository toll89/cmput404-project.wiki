## Location: **/service/posts/{post_id}/comments**
## Request Type: **POST** or **PUT**

Sends a friend request. If one already exists from the other user, it will accept it and the two users will become friends.

If a friend request has already been sent, a 404 will be returned.

## Example Request Body

```javascript
{  
   "query":"friendrequest", //Type (friend request)
   "author":{  
      "id":"0e9c8666-1e06-4aaf-96ea-71005e2e39c0", //Id of the author sending the request
      "host":"https://cmput404t02.herokuapp.com/service/", //Host of the author sending the request
      "displayName":"root", //Display name of the author sending the request
      "url":"http://cmput404t02.herokuapp.com/service/author/0e9c8666-1e06-4aaf-96ea-71005e2e39c0", //Link to the sender's URL
      "github":null, //Link to the sender's github
      "email":"", //Sender's email
      "firstName":"", //Senders first name
      "lastName":"", //Senders last name
      "bio":"" //Senders bio
   },
   "friend":{  
      "id":"a854507b-e7cf-4b17-9c94-b9ecfd9a67e3", //ID of the friend this request is to
      "displayName":"group2",//Display name of the friend this request is to
      "host":"https://cmput404t02.herokuapp.com/service/", //Host of the friend this request is to
      "url":"https://cmput404t02.herokuapp.com/service/author/a854507b-e7cf-4b17-9c94-b9ecfd9a67e3" //Link to this friend's profile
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