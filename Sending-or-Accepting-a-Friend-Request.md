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
   "requestee":"a854507b-e7cf-4b17-9c94-b9ecfd9a67e3", //ID of who the friend request was sent to
   "accepted":null, //null if a request has been sent. true if the request has been accepted.
   "id":"5ac7155c-42bc-4d35-8579-c8c394f85b0d", //id of this request
   "requester":"0e9c8666-1e06-4aaf-96ea-71005e2e39c0" //ID of who this friend request is from
}
```