## Location: **/service/posts**
## Request Type: **POST** or **PUT**

Creates a new post. Authentication is required and is available via HTTP Basic Auth with a username and password. The response will echo back the post that has been created.

## Example Request Body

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

{"origin": "http://127.0.0.1:8000/posts/originfixthislater", "contentType": "text/plain", "description": "Post description", "title": "Post title", "visibility": "PUBLIC", "content": "Post content", "source": "http://127.0.0.1:8000/posts/fixthislater", "csrfmiddlewaretoken": "hWaOII1PHhW6M38JuxIAgwchRrAy0h4d7qL6mAPTYgzf9hFrjV8xoHqAN5jo9ol9", "author_id": "6a431053-35bc-4c44-8250-06c65f577864", "categories": "General,Food"}