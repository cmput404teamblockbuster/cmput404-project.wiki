# service/api/posts/

retrieves posts marked as public on the server

Methods Allowed:
  * POST
  * GET

### GET service/api/posts/

Authentication: Requires HTTP Basic Authentication

Returns an array of [posts](Docs#a-post-object).

example GET response:

    [
    {
        "author": {
            "id": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/",
            "displayName": "admin",
            "github": null,
            "host": "http://127.0.0.1:8000/api/",
            "url": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/"
        },
        "comments": [
            {
                "published": "2015-03-12T08:03:39.031424Z",
                "comment": "hello",
                "author": {
                    "id": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/",
                    "host": "http://127.0.0.1:8000/api/",
                    "displayName": "admin",
                    "url": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/"
                },
                "id": "737aa535-4b1d-434c-8e3a-75bbfc30c2cd"
            }
        ],
        "contentType": "text/plain",
        "content": "hello",
        "id": "5497c650-7b75-41d7-9234-8dcf6d4a5165",
        "visibility": "privacy_public"
        "published": "2017-03-12T06:02:39.031424Z",
        "title": "Hello World",
        "description: "This is a useless post"
    }, {MORE POSTS} 
    ]

### POST service/api/posts/

Authentication: Requires HTTP Basic.

creates a new [post](Docs#a-post-object)

Required: 
* "[author](Docs#an-author-object)": The author of the post.
* "content": The content of the post. Currently Either plain text or base64 encoding of a jped or png. This must match the contentType being sent with  it. 

Optional: 
    * "contentType": The content type of the post. Default = "text/plain".
    * visibility": The visibility setting for the post. Default = "privacy_public".
    * description: The description of the post's contents as set by the sender.
    * title: The title of the post as set by the author.

Example POST body:

    {
            "author": {
				"id": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/",
				"displayName": "admin",
            },
            "content": "this is a post",
            "visibility": "privacy_public"
    } 

# service/api/posts/all/

Methods Allowed:
  * GET

### GET service/api/posts/all/

Authentication: Requires HTTP Basic Authentication

Retrieves all of the public posts accessible to the service via all of its nodes.

Returns an array of [posts](Docs#a-post-object).

Example response:

    [
    {
        "content": "Hello World",
        "id": "dcaff220-4a8a-4bd5-bbcc-3c8258ce1594/",
        "comments": [
            {
               "author": {
                    "host": "http://example-server.com/api",
                    "id": "http://example-server.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/",
                    "url": "http://example-server.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/",
                    "displayName": "Georfge"
                },
                "comment": "Comment on Hello World",
                "published": "2017-03-27T08:37:56.207748Z",
                "id": "99c504cf-a04b-4fe3-97ba-b6a33e84c554"
            }
        ],
        "contentType": "text/plain",
        "author": {
            "displayName": "George",
            "id": "http://example-server.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/",
            "github": null,
            "url": "http://example-server.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/",
            "host": "http://example-server.com/api"
        },
        "published": "1972-06-05 12:19:22.823634+00:00",
        "visibility": "privacy_public"
    }, (MORE POSTS)
    ]

# service/api/posts/{post_uuid}/

Methods Allowed:
  * GET

### GET service/api/posts/{post_uuid}/

Authentication: Requires HTTP Basic Authentication.

Retrieves the [post](Docs#a-post-object) with the post_uuid if the provided authentication has access to the post. 

Returns a [post](Docs#a-post-object)

Example response:

    {
          "author":{
				"id": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/",
				"host": "http://127.0.0.1:8000/api/",
				"displayName": "admin",
				"url": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367/"
          },
          "comments": [], 
          "content": "the outdoors is a great place", 
          "id": "d77cf3cc-0d8c-4ea1-b58e-642a2e688aa1", 
          "visibility": "privacy_public"
          "published": "2017-03-12T06:02:39.031424Z",
    }


# service/api/posts/{post_uuid}/comments/

Methods Allowed:
  * GET
  * POST

### GET service/api/posts/{post_uuid}/comments/

Authentication: Requires HTTP Basic Authentication.

Retrieves all [comments](Docs#a-comment-object) of a single post with the given post_uuid if the provided authentication has access to the post

This request can have [pagination parameters](Docs#pagination-parameters)

Returns:
    * "results": An array of the [comments](Docs#a-comment-object) being retrieved. 

Example response:

    {  
          "count": 1023,
          "size": 50,
          "next": "http://service/posts/{post_id}/comments?page=5",
          "previous": "http://service/posts/{post_id}/comments?page=3",
          "results":[{
                "author":{
                      "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
                      "host":"http://127.0.0.1:5454/",
                      "displayName":"GrExample"
                      "url":"http://127.0.0.1:5454/8d919f29c12e8f97bcbbd34cc908f19ab9496989/"
                },
                "comment":"Sick Olde English"
                "published":"2015-03-09T13:07:04+00:00",
                "id":"5471fe89-7697-4625-a06e-b3ad18577b72"
          }, [MORE COMMENTS]]
    }

### POST service/api/posts/{post_uuid}/comments/

Authentication: Http Basic Authentication is required

creates a [comment](Docs#a-comment-object) on the provided [post](Docs#a-post-object)

Requires: 
* "[author](Docs#an-author-object)": The author of the comment
* "[comment](Docs#a-comment-object)": The text of the comment. 

Example POST body:

    {
          "comment":"this is a comment",
          "author":{
                "author":{
                "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471/",
                "displayName":"GrExample Johnson",
          }
    }

# service/api/author/posts/

Allowed Methods:
  * GET

### GET service/api/author/posts/

Authentication: Requires HTTP Basic Authentication

Retrieve [posts](Docs#a-post-object)s that are visible and wanted by the currently authenticated user. This includes all of the author's posts, their friend's posts, and posts of authors that they follow or have sent a pending request to. 

This request can have [pagination parameters](Docs#pagination-parameters)

Returns:
* [pagination variables](Docs#pagination-parameters)
* "posts": An array of the [posts](Docs#a-post-object) being retrieved. 

Example response:

    {
    "count": 5,
    "current": 1,
    "next": "https://warm-hollows-14698.herokuapp.com/api/author/posts/?page=2&size=4",
    "previous": null,
    "size": "4",
    "posts": [
        {
            "visibility": "privacy_public",
            "contentType": "text/plain",
            "published": "2010-07-22 8:23:19.171297+00:00",
            "author": {
                "host": "http://127.0.0.1:5454/",
                "displayName": "u15024",
                "github": null,
                "url": "http://127.0.0.1:5454/api/author/cf273568-0d2c-4901-8acb-0600195bccf8/",
                "id": "http://127.0.0.1:5454/api/author/cf273568-0d2c-4901-8acb-0600195bccf8/"
            },
            "content": "this is a post",
            "comments": [],
            "id": "0cf680d0-5b3e-47cc-8337-c0b93a58be6c"
        }, (MORE POSTS)
    ]

## service/api/author/{author_uuid}/posts/

Methods Allowed:
  * GET

### GET service/api/author/{author_uuid}/posts/

Authentication: Requires HTTP Basic authentication.

Retrieves posts made by the provided author that are visible to the currently authenticated user. If this request is made by an accepted node all of the given author's posts will be returned except for server only posts.

Uses [pageination](Docs#pagination-parameters).

Returns:
    * pagination parameters
    * "[posts](Docs#a-post-object)": An array of the requested user's posts that are visible to the authorized entity

Example response: 

    {
    "count": 5,
    "current": 1,
    "next": null,
    "previous": null,
    "size": 1000,
    "posts": [
        {
            "author": {
                "id": "https://example.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/",
                "displayName": "u33824",
                "github": null,
                "host": "http://example.com/",
                "url": "http://example.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89/"
            },
            "comments": [],
            "contentType": "text/plain",
            "content": "vasndosakdmas",
            "id": "38f7a080-ac83-4fde-acdd-cd18b5795c00",
            "visibility": "privacy_public",
            "published": "2071-09-27 00:00:00.000000+00:00"
        }, (MORE POSTS)
		]
	}