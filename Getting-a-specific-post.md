## Location: **/service/posts/{post_id}/**
## Request Type: **GET**

Returns the specific post requested. No authentication required.

If the post is not public a 404 will be returned.

## Example Response

```javascript
{  
   "id":"32c09f07-d500-4b9c-864e-6b0be5a8ca7e", //ID of the post required
   "title":"Group 2 Sample Public Post", //Post title
   "source":"http://cmput404t02.herokuapp.com/service/posts/32c09f07-d500-4b9c-864e-6b0be5a8ca7e", //Post source
   "origin":"http://cmput404t02.herokuapp.com/service/posts/32c09f07-d500-4b9c-864e-6b0be5a8ca7e", //Post origin
   "description":"Test Post (Public)", //Post description
   "contentType":"text/plain", //Text style (text/plain or text/x-markup)
   "content":"This is a public post from group 2's server", //Post content
   "author":{  //Author of the post
      "id":"a854507b-e7cf-4b17-9c94-b9ecfd9a67e3", //Author id
      "host":"https://cmput404t02.herokuapp.com/service/", //Host of the author
      "displayName":"group2", //Author's display name
      "url":"http://cmput404t02.herokuapp.com/service/author/a854507b-e7cf-4b17-9c94-b9ecfd9a67e3", //Link to get author's profile
      "github":null, //Author's github (optional field)
      "email":"", //Author's email (optional field)
      "firstName":"", //Author's first name (optional field)
      "lastName":"", //Author's last name (optional field)
      "bio":"" //Author's bio (optional field)
   },
   "categories":"post,testing", //Categories of the post
   "published":"2016-11-29T19:32:08.573095Z", //Published date of the post (ISO)
   "visibility":"PUBLIC", //Visibility settings
   "comments":[  //List of the post's comments
      {  
         "id":"2035e43f-d1d4-4fe8-a622-6a8770b6688c", //Comment id
         "post":"32c09f07-d500-4b9c-864e-6b0be5a8ca7e", //ID to the post this comment belongs to
         "author":{ //Comment author
            "id":"0e9c8666-1e06-4aaf-96ea-71005e2e39c0", //Author id
            "host":"https://cmput404t02.herokuapp.com/service/", //Host of the author
            "displayName":"root", //Author's display name
            "url":"http://cmput404t02.herokuapp.com/service/author/0e9c8666-1e06-4aaf-96ea-71005e2e39c0", //Link to get author's profile
            "github":"link", //Author's github (optional field)
            "email":"email@email.com", //Author's email (optional field)
            "firstName":"name", //Author's first name (optional field)
            "lastName":"testName", //Author's last name (optional field)
            "bio":"bio" //Author's bio (optional field)
         },
         "comment":"Sample comment", //Comment content
         "contentType":"text/plain", //Text style (text/plain or text/x-markup)
         "published":"2016-11-30T05:59:19.407901Z" //Comment publish date (ISO)
      }
   ]
}
```