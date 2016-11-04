## Location: **/service/author/posts**
## Request Type: **GET**

Returns all posts that a currently authenticated user can see. For each post it will return up to 5 comments. Authentication is available via HTTP Basic Auth with a user's username and password.
* Optional GET parameter: 'size'={integer}
  * How many posts you want to see per page. If no size or an invalid size is given, it will default to 25.
* Optional GET parameter: 'page'={integer}
  * The current page you want to see if there are more posts than size. If no page or an invalid page is given, it will default to page 0.

## Example Response

```javascript
{ 
   "count":2, //The number of posts returned
   "query":"posts", //The query originally requested
   "posts":[ //A list of all the posts
      { 
         "origin":"http://www.someorigin.com", //Post origin
         "count":2, //Number of comments in each post
         "contentType":"text/plain", //Post Content type - either "text/plain" or "text/xmarkup"
         "description":"Some description", //Post description
         "title":"Post 2", //Post title
         "author":{ //Author of the post
            "url":"http://127.0.0.1/author/bfc592d7-9475-4923-9b08-cec9db7d6fa7", //URL to the author's profile page
            "host":"http://127.0.0.1/", //Host site of the author
            "github":"http://www.github.com/someuser", //Link to author's github
            "displayname":"root", //What the user's display name is
            "id":"bfc592d7-9475-4923-9b08-cec9db7d6fa7" //Author's ID (UUID)
         },
         "visibility":"PRIVATE", //Visibility of this post (PRIVATE, SERVERONLY, PUBLIC, FOAF, FRIENDS)
         "next":"http://127.0.0.1:8000/service/posts/574703f4-b9a7-4a19-9cca-9e76c858ad6f/comments", //API link to get the next page of comments
         "content":"Some more content", //Content of the post
         "source":"http://www.somesource.com", //Source of the post
         "comments":[ //List of all the comments (max 5 with this API)
            { 
               "comment":"John's other test comment", //Content of the comment
               "published":"2016-11-04T00:07:56+00:00", //Published date of the comment (ISO 8601)
               "contentType":"text/plain", //Content type, see above
               "id":"ef0a2e9b-60d2-49d9-b940-dd032f6df94c", //ID of this comment
               "author":{  //Author of this comment
                  "url": "http://127.0.0.1/author/84ca9294-7021-44d5-a90d-f208837fe329", //Url to get this author
                  "host": "http://127.0.0.1:8000/", //Host of this author
                  "github":"john's github url", //Github of this author
                  "displayName":"John Doe", //Display name of this author
                  "id":"84ca9294-7021-44d5-a90d-f208837fe329" //ID of this author
               }
            },
            { 
               "comment":"root's test comment", //Content of the comment
               "published":"2016-11-04T00:07:40+00:00", //Published date of the comment (ISO 8601)
               "contentType":"text/plain", //Content type, see above
               "id":"d3827907-30be-48f6-8003-86ea46d7c950", //ID of this comment
               "author":{ //Author of this comment
                  "url":"http://127.0.0.1/author/bfc592d7-9475-4923-9b08-cec9db7d6fa7", //Url of the author
                  "host":"http://127.0.0.1:8000/", //URL of the host the author is on
                  "github":"sdfsdfsf", //Github URL of the author
                  "displayName":"root", //Display name of the author
                  "id":"bfc592d7-9475-4923-9b08-cec9db7d6fa7" //ID of the author
               }
            }
         ],
         "published":"2016-11-04T00:04:54+00:00", //Published date of the post (ISO 8601)
         "id":"574703f4-b9a7-4a19-9cca-9e76c858ad6f", //ID of this post
         "categories":[ //Current categories this post is filed under
            "category1"
         ],
         "size":25 //The amount of posts requested per page. See GET parameter. Default is 25.
      },
      { 
         "origin":"http://www.someurl.com", //Post origin
         "count":1, //Number of comments this post has
         "contentType":"text/plain", //Post Content type - either "text/plain" or "text/xmarkup"
         "description":"This is a test post", //Post description
         "title":"Post 1", //Title of the post
         "author":{ //Post author
            "url":"http://127.0.0.1/author/bfc592d7-9475-4923-9b08-cec9db7d6fa7", //Link to the author's page
            "host":"http://127.0.0.1/", //The host this author is located on
            "github":"sdfsdfsf", //Author's github URL
            "displayname":"root", //Display name of this author
            "id":"bfc592d7-9475-4923-9b08-cec9db7d6fa7" //Author's unique ID
         },
         "visibility":"PUBLIC", //Visibility of this post (PRIVATE, SERVERONLY, PUBLIC, FOAF, FRIENDS)
         "next":"http://127.0.0.1:8000/service/posts/b0f623f5-7096-4553-a7ed-bcb8692244cd/comments", //API link to get the next page of comments
         "content":"Post content", //Content of the post
         "source":"http://www.someurl.com", //Source of the post
         "comments":[ //List of all the comments (max 5 with this API)
            { 
               "comment":"John's test comment", //Content of the comment
               "published":"2016-11-04T00:07:26+00:00", //Published date of the comment (ISO 8601)
               "contentType":"text/plain", //Content type, see above
               "id":"1e532fda-cdcd-45b6-a83f-add6331a59ca",
               "author":{ //Author of this comment
                  "url":"http://127.0.0.1/author/84ca9294-7021-44d5-a90d-f208837fe329", //Link to the author's profile page
                  "host":"http://127.0.0.1/", //The host this author is located on
                  "github":"john's github url", //Github page of the author
                  "displayName":"John Doe", //Display name of this author
                  "id":"84ca9294-7021-44d5-a90d-f208837fe329" //Author's unique ID
               }
            }
         ],
         "published":"2016-11-04T00:04:19+00:00", //Published date of the post (ISO 8601)
         "id":"b0f623f5-7096-4553-a7ed-bcb8692244cd", //ID of this post
         "categories":[ //Current categories this post is filed under
            "general",
            "testcategory"
         ],
         "size":25 //The amount of posts requested per page. See GET parameter. Default is 25.
      }
   ],
   "size":25 //The amount of posts requested per page. See GET parameter. Default is 25.
}
```