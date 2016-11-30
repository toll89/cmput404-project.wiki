# API Documentation

All currently implemented API endpoints are documented here, with complete descriptions on how to use it and what to expect back.

***
### [Getting all public posts from our server](https://github.com/toll89/cmput404-project/wiki/Getting-All-Public-Posts)
> * Request: **GET**
> * Location: **/service/posts**
> * Authentication Required: **No**

***
> ### [Getting posts that an authenticated user can see](https://github.com/zhirunn/cmput404-project/wiki/Getting-user-authenticated-posts)
> * Request: **GET**
> * Location: **/service/author/posts**
> * Authentication Required: **Yes**

***

> ### [Getting a specific post](https://github.com/toll89/cmput404-project/wiki/Getting-a-specific-post)
> * Request: **GET**
> * Location: **/service/posts/{post_id}/**
> * Authentication Required: **No**

***

> ### [Deleting a specific post](https://github.com/toll89/cmput404-project/wiki/Getting-a-specific-post)
> * Request: **DELETE**
> * Location: **/service/posts/{post_id}/**
> * Authentication Required: **Yes**

***

> ### [Getting an author's profile](https://github.com/zhirunn/cmput404-project/wiki/Getting-an-author's-profile)
> * Request: **GET**
> * Location: **/service/author/{author_id}**
> * Authentication Required: **No**

***

> ### [Creating a new post](https://github.com/zhirunn/cmput404-project/wiki/Creating-a-new-post)
> * Request: **POST OR PUT**
> * Location: **/service/posts**
> * Authentication Required: **Yes**

***

> ### [Creating a new comment](https://github.com/zhirunn/cmput404-project/wiki/Creating-a-new-comment)
> * Request: **POST OR PUT**
> * Location: **/service/posts/{post_id}/comments**
> * Authentication Required: **Yes**

***

> ### [Sending or accepting a friend request](https://github.com/toll89/cmput404-project/wiki/Sending-or-Accepting-a-Friend-Request)
> * Request: **POST OR PUT**
> * Location: **/service/friendrequest/**
> * Authentication Required: **No**

***

> ### [Checking if two users are friends](https://github.com/toll89/cmput404-project/wiki/Checking-if-two-users-are-friends)
> * Request: **GET**
> * Location: **/service/friends/{author_id}/{author_id}/**
> * Authentication Required: **No**



