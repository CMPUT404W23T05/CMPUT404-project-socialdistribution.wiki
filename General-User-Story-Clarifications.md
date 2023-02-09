## Server Admin Requirements
* Examples of some of the server admin requirements:
  * As a server admin, I want to be able add, modify, and remove authors.
  * As a server admin, I want to OPTIONALLY be able allow users to sign up but require my OK to finally be on my server
  * As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
  * As a server admin, I want to be able to add nodes to share with
  * As a server admin, I want to be able to remove nodes and stop sharing with them.
  * As a server admin, I can limit nodes connecting to me via authentication

* You can use the django admin interface to do most of these (don't want admins typing in arbitrary sql)

## Stream vs Inbox

* In terms of stream:
  * When Steph logs into her node she’ll see her stream and my public post
  * As an author, I want to pull in my github activity to my “stream”
  * As an author, I want to post posts to my “stream"

* In terms of inbox:
  * Likes, Comments, Public Posts, Friends Only posts, Private posts are all sent to the inbox of the author.


* Stream is a view. 
* Stream will show what is in the inbox and maybe other things.

* An inbox is an endpoint and a model object.
* Inbox is what people send their posts to if you follow them.

* The posts you post should appear in your stream, even if you didn't send it to your inbox.