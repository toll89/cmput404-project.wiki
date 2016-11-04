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
               "comment":"John's other test comment",
               "published":"2016-11-04T00:07:56+00:00",
               "contentType":"text/plain",
               "id":"ef0a2e9b-60d2-49d9-b940-dd032f6df94c",
               "author":{ 
                  "url":null,
                  "host":null,
                  "github":"john's github url",
                  "displayName":"John Doe",
                  "id":"84ca9294-7021-44d5-a90d-f208837fe329"
               }
            },
            { 
               "comment":"root's test comment",
               "published":"2016-11-04T00:07:40+00:00",
               "contentType":"text/plain",
               "id":"d3827907-30be-48f6-8003-86ea46d7c950",
               "author":{ 
                  "url":"http://test.com",
                  "host":"http://test.com",
                  "github":"sdfsdfsf",
                  "displayName":"root",
                  "id":"bfc592d7-9475-4923-9b08-cec9db7d6fa7"
               }
            }
         ],
         "published":"2016-11-04T00:04:54+00:00",
         "id":"574703f4-b9a7-4a19-9cca-9e76c858ad6f",
         "categories":[ 
            "category1"
         ],
         "size":25
      },
      { 
         "origin":"http://www.someurl.com",
         "count":1,
         "contentType":"text/plain",
         "description":"This is a test post",
         "title":"Post 1",
         "author":{ 
            "url":"http://test.com",
            "host":"http://test.com",
            "github":"sdfsdfsf",
            "displayname":"root",
            "id":"bfc592d7-9475-4923-9b08-cec9db7d6fa7"
         },
         "visibility":"PUBLIC",
         "next":"http://127.0.0.1:8000/service/posts/b0f623f5-7096-4553-a7ed-bcb8692244cd/comments",
         "content":"Post content",
         "source":"http://www.someurl.com",
         "comments":[ 
            { 
               "comment":"John's test comment",
               "published":"2016-11-04T00:07:26+00:00",
               "contentType":"text/plain",
               "id":"1e532fda-cdcd-45b6-a83f-add6331a59ca",
               "author":{ 
                  "url":null,
                  "host":null,
                  "github":"john's github url",
                  "displayName":"John Doe",
                  "id":"84ca9294-7021-44d5-a90d-f208837fe329"
               }
            }
         ],
         "published":"2016-11-04T00:04:19+00:00",
         "id":"b0f623f5-7096-4553-a7ed-bcb8692244cd",
         "categories":[ 
            "general",
            "testcategory"
         ],
         "size":25
      }
   ],
   "size":25
}
```