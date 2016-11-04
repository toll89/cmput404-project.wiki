### Location: **/service/author/posts**
Returns all posts that a currently authenticated user can see. Authentication is available via HTTP Basic Auth with a user's username and password.
### Request Type: **GET**
* Optional GET parameter: 'size'={integer}
  * How many posts you want to see per page. If no size or an invalid size is given, it will default to 25.
* Optional GET parameter: 'page'={integer}
  * The current page you want to see if there are more posts than size. If no page or an invalid page is given, it will default to page 0.

***
* Returns all posts that a currently authenticated user can see.
* Authenticate via HTTP Basic Auth with an author's username and password.