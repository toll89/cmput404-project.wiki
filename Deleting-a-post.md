## Location: **/service/posts/{post_id}/**
## Request Type: **DELETE**

Deletes the post with the requested ID. Authentication is available via Http Basic Auth.

If the post is not found or the user is not allowed to delete that post, a HTTP 400 error will be returned.

If the post is deleted successfully, a HTTP 200 will be returned.