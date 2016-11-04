## Location: **/service/posts/{post_id}/comments**
## Request Type: **POST** or **PUT**

Creates a new comment for the specific post. Authentication is required and is available via HTTP Basic Auth with a username and password. The response will echo back the comment that has been created.

## Example Request Body

{"comment":"test comment","contentType":"text/plain"}

```javascript
{ 
   "title":"Test Post", //Title of the post
   "description":"Test Description", //Description of the post
   "content":"Test Content", //Post content
   "categories":"Test Categories", //Post categories
   "visibility":"PUBLIC", //Visibility of this post (PRIVATE, SERVERONLY, PUBLIC, FOAF, FRIENDS)
   "contentType":"text/plain" //Text type ("text/plain" or "text/xmarkdown")
}
```

## Example Response

{"comment": "test comment", "contentType": "text/plain", "author": "6a431053-35bc-4c44-8250-06c65f577864", "published": "2016-11-04T23:15:20+00:00", "post": "cafcf157-eefa-4f9a-8617-1af1dfe7b5dd", "id": "cdd048ce-f883-4481-8426-fff4656c3554"}

```javascript
{ 
   "origin":"http://127.0.0.1:8000/posts/originfixthislater", //Origin of this post
   "contentType":"text/plain", //Content type of this post
   "description":"Post description", //Post description
   "id": "7adef199-c921-4a5e-91f6-8367c8836332" //ID of the new post
   "title":"Post title", //Post title
   "visibility":"PUBLIC", //Post visibility
   "content":"Post content", //Post content
   "source":"http://127.0.0.1:8000/posts/fixthislater", //Post source
   "author_id":"6a431053-35bc-4c44-8250-06c65f577864", //Author ID of the poster
   "categories":"General,Food" //Categories of this post
}
```