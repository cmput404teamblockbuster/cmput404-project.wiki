# General standards
All uuids used follow the standard of having hypens
>Example: d96e12e4-e6ac-4f18-9921-46c884f34537

author_uuid refers to the uuid of a single author

post_uuid refers to the uuid of a single post

comment_uuid refers to the uuid of a single comment 

All objects are sent and received in JSON format 

Time and date objects will be returned as UTC time as returned by django.utils.timezone.now 
>Example: 2015-03-09T13:07:04+00:00

In order to use many features of the api a server must either be the server running the api or be plugged into the server as a node. Nodes that link to different hosts can be added by system administrators. With the right username and password a remote server is able to use HTTP Basic Authentication in order to make requests that require such authentication. Nodes will be treated as special accounts granting them access rights allowing them to get all of any user's posts that are not "privacy_server_only" and to add/edit/delete relationship objects.  

### pagination parameters

Some requests can return a specified amount of objects and split the rest into pages. If a request supports pagination it will accept the following query parameters:
* size: The size of each page. This is the amount of items you want returned from each request
* page: The page to return following the specified size. 

Example of using the query parameters: 
>GET http://server/api/request/?size=5&page=2

The response will contain the following variables:
* "count": An intExampleer of the total amount of items the request has found.
* "current":The number of the page being returned. 
* "next": A url to the next page of requests. If there are further pages this will be null.
* "prev": A url to the previous page of requests. If there are not previous pages this will be null. 

Successful request will also return a 200 or a 201 if something was created. 

### Intentionally sent server Errors:
* 400_BAD_REQUEST
    * Should mean the request was formatted incorrectly.
* 401_UNAUTHORIZED
    * Should mean that proper authentication was not provided.    
* 403_FORBIDDEN
    * Should mean that the provided authentication in unable to access the requested resource. 
* 404_NOT_FOUND
    * Should mean that the requested resource does not exist. 

### AJAX
* Our AJAX usage is documented on [this page](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_AJAX).
# Common objects

## An author object
This represents a user on the service.
* Has an id, displayName, github, host, url, and bio.
    * "id": This is essentially a string of a url to get the author through the api. It contains the host and uuid of the author
        * Example id: "http://host/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/"
    * "displayName": A string for the name the author has chosen to be known as by aside from their uuid. This name may not be unique across a network of servers but should be the name for the user that is displayed. The name can be 30 character max and may only contain letters, digits, and the @/./+/-/_ characters.
        * Example name: "Bob"
    * "github": A url string to the author's github profile. 
    * "host": A string for the host server of the author. This is the domain name and port of the server where the author originates from. 
        * Example host: "htttp://example-host.hosts.com/"
    * "url": A url string to the author's profile page. It contains the host and uuid of the author.
        * Example url: "http://host/api/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/"
    * "bio": A string of an author's bio that can be set to any text by an author.

Example of an author:

    {
    "id": "http://authorland.com/api/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/",
    "displayName": "u33824",
    "github": http://github.com/author,
    "host": "http://authorland.com/api/",
    "url": "http://authorland.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/",
    "bio": "I was born in this example before being written in this documentation"
    }

**When providing an author for a request, currently only the id and display name needs to be given.**

## A user relationship request
This represents a relationship between two authors. 
* Has an author, a friend (another author object), a status, and an id.
    * "author": The author who initiated the request.
    * "friend": The author who received the request.
    * "status": The status of the request. Can be: (Default = status_friendship_pending) 
        * "status_friendship_pending": This is when the request have not been accepted or ignored by the receiving author. This will be treated as if the author is following the friend.
        * "status_following": This is when the request has been ignored by the receiving author. In this case the initiating author will receive the friend's public posts in their stream.
        * "status_friends": This is when the request has been accepted by the receiving author. The two authors will be treated as friends so the friend's posts will show up in their stream and they will be able to view and comment on posts private to friends. 

Example of a relationship request:

    {
            "author": {
                "id": "http://127.0.0.1:8000/api/api/author/d96e12e4-e6ac-4f18-9921-46c884f34537/",
                "host": "http://127.0.0.1:8000/",
                "displayName": "user1",
                "url": "http://127.0.0.1:8000/api/author/d96e12e4-e6ac-4f18-9921-46c884f34537/"
            },
            "friend": {
                "id": "http://127.0.0.1:8000/api/api/author/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb/",
                "host": "http://127.0.0.1:8000/",
                "displayName": "user2",
                "url": "http://127.0.0.1:8000/api/author/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb/"
            },
            "status": "status_friendship_pending",
            "id": 22
        }

When creating or editing a relationships request, only the author a friend must be provided. The status will default to "status_friendship_pending" if none is provided. The id is handled by the server. 

## A post object
This represents a post. 
* Has an author, comments, contentType, content, id, published date, title, source, origin, description, and visibility.
    * "author": The author who created the post.
    * "comments": A array of the comments that the post has
    * "contentType": (Default="text/plain") The content type of the content in the post. Should:
        * "text/plain" for a text post.
        * "image/FILE_TYPE;base64" for an image post where FILE_TYPE can be "PNG" or "JPEG" or "BAPPLICATION"
        * "text/markdown" for markdown styled text.
    * "content": The content of the post. This is where the actual text or base64 encoding of the post will be.
    * "id": A uuid that represents the specific post.
    * "published": The date and time that the post was created.
    * "title": A string that represents the title of a post as set by an author.
    * "source": A string of the host url that the post was retrieved from.
    * "origin": A string of the host url that the post was created on.
    * "description": A string that represents the description of a post as set by an author.
    * "visibility": (Default="privacy_public") Determines who will have access to viewing and or commenting on the post.
    * "visibleTo": A list of author ids that the post is visible to if the visibility is set to "private_to". 
Can be:
        * "privacy_public" or "Public": The post is publicly viewable by anyone. 
        * "private_to_all_friends" or "Friends": Viewable to friends of the author. 
        * "private_to" or "Specified Users": Viewable only to a list of specific users
        * "private_to_me" or "Me": Can only be viewed by the author who posted the post.
        * "privacy_unlisted" or "Unlisted": Can only be viewed with a specific link to the post.
        * "privacy_server_only" or "Server Only": Can only be viewed only by friends on the same server. 
        * "private_to_fof" or "Friends-of-Friends": Viewable to authors who share a friend with the post's author 

Example of a post:

    {
        "title": "This is a title",
        "source": "http://www.example-source.com",
        "origin": "http://www.example-source.com",
        "description": "this is a post's description"
        "author": {
            "id": "http://127.0.0.1:8000/api/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/",
            "displayName": "admin",
            "github": null,
            "host": "http://127.0.0.1:8000/",
            "url": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/"
        },
        "comments": []
        "contentType": "text/plain",
        "content": "hello",
        "id": "5497c650-7b75-41d7-9234-8dcf6d4a5165",
        "visibility": "privacy_public"
        "published": "2017-03-12T06:02:39.031424Z",
        "visableTo": []
    }



## A comment object
This represents a comment on a specific post.
* Has a published date, comment, author, and id.
    * published: The date and time that the comment was made.
    * comment: The actual text string portion of the comment. 
    * author: The author who made the comment. 
    * id: The uuid of the specific comment. 
    * "contentType": (Default="text/plain") The content type of the content in the post. Should currently be:
        * "text/plain" for a text post.
        * "image/FILE_TYPE;base64" for an image post where FILE_TYPE can be "PNG" or "JPEG" or "BAPPLICATION"
        * "text/markdown" for markdown styled text

Example of a comment:

    {
        "published": "2017-03-12T06:02:39.031424Z",
        "comment": "hello",
        "author": {
            "id": "http://127.0.0.1:8000/api/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/",
            "host": "http://127.0.0.1:8000/",
            "displayName": "admin",
            "url": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/"
        },
        "id": "737aa535-4b1d-434c-8e3a-75bbfc30c2cd"
        "contentType": "text/plain"
    }

When creating a comment the id will automatically be generated by the server. 

# The API Calls

[Friends](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Friends)
=====
* [service/api/friendrequest/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Friends#serviceapifriendrequest)
    * GET all of the authorized user's pending friend requests. 
    * POST to create/update a relationship request. 
    * DELETE to downgrade or remove a relationship request. 
* [service/api/api/author/{author_uuid}/friends/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Friends#serviceapiauthorauthor_uuidfriends)
    * GET a list of author object ids of all of the given author's friends.
    * POST with a list of author_ids to get back all of the ids that are friends with the given author_id
* [service/api/api/author/{author_uuid}/friends/{author_uuid}/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Friends#serviceapiauthorauthor_uuidfriendsauthor_uuid) 
    * GET a Boolean value signifying if the 2 provided authors are friends.

[Posts](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Posts)
=====
* [service/api/posts](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Posts#serviceapiposts)
    * GET an array of posts.
    * POST to create a new post.
* [service/api/posts/all/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Posts#serviceapipostsall)
    * GET all of the public posts accessible to the service via all of its nodes.
    * PUT to update a post.
    * DELETE to remove a post.
* [service/api/posts/{post_uuid}/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Posts#serviceapipostspost_uuid)
    * GET the post with the given post_uuid.
* [service/api/posts/{post_uuid}/comments/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Posts#serviceapipostspost_uuidcomments)
    * GET all the comments of a single post within the post with post_uuid.
    * POST to create a new comment on the post with post_uuid.
* [service/api/api/author/posts/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Posts#serviceapiauthorposts)
    * GET the posts of the authorized author's stream. 
* [service/api/api/author/{author_uuid}/posts/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Posts#serviceapiauthorauthor_uuidposts)
    * GET the posts authored by author_uuid that are visible to the authorized author. If this request is made by an accepted node all of the given author's posts will be returned except for server only posts.

[Authors](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Authors)
=====

* [service/api/api/author/local/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Authors#serviceapiauthorall)
    * GET an array of all authors that have created an account on the service. 
* [service/api/api/author/all/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Authors#serviceapiauthorall) 
    * GET all registered authors' profile information including profiles for users from different nodes. 
* [service/api/api/author/{author_uuid}/](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs_Authors#serviceapiauthorauthor_uuid)
    * GET the profile information of the requested author including foreign authors.