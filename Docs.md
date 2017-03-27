* [service/api/friendrequest/](#serviceapifriendrequest)
* [service/api/posts](#serviceapiposts)
* [service/api/posts/all/](#serviceapipostsall)
* [service/api/posts/{author_uuid}/](#serviceapipostsauthor_uuid)
* [service/api/posts/{author_uuid}/comments/](#serviceapipostsauthor_uuidcomments)
* [service/api/author/](#serviceapiauthor)
* [service/api/author/posts/](#serviceapiauthorposts)
* [service/api/author/local/](#serviceapiauthorall)
* [service/api/author/all/](#serviceapiauthorall)
* [service/api/author/{author_uuid}/](#justserviceapiauthorauthor_uuid)
* [service/api/author/{author_uuid}/posts/](#serviceapiauthorauthor_uuidposts)
* [service/api/author/{author_uuid}/friends/](#justserviceapiauthorauthor_uuidfriends)
* [service/api/author/{author_uuid}/friends/{author_uuid}/](#serviceapiauthorauthor_uuidfriendsauthor_uuid)
 
# General standards
All uuids used follow the standard of having hypens
>Example: d96e12e4-e6ac-4f18-9921-46c884f34537

author_uuid refers to the uuid of a single author

post_uuid refers to the uuid of a single post

comment_uuid refers to the uuid of a single comment 

All objects are sent and received in JSON format 

Time and date objects will be received as UTC time as returned by django.utils.timezone.now 
>eg: 2015-03-09T13:07:04+00:00

### pagination parameters

Some requests can return a specified amount of objects and split the rest into pages. If a request supports pagination it will accept the following query parameters:
* size: The size of each page. This is the amount of items you want returned from each request
* page: The page to return following the specified size. 

Example of using the query parameters: 
>GET http://server/api/request/?size=5&page=2

The response will contain the following variables:
* "count": An integer of the total amount of items the request has found.
* "current":The number of the page being returned. 
* "next": A url to the next page of requests. If there are further pages this will be null.
* "prev": A url to the previous page of requests. If there are not previous pages this will be null. 

### Intentionally sent server Errors:
* 400_BAD_REQUEST
    * Should mean the request was formatted incorrectly.
* 401_UNAUTHORIZED
    * Should mean that proper authentication was not provided.    
* 403_FORBIDDEN
    * Should mean that the provided authentication in unable to access the requested resource. 
* 404_NOT_FOUND
    * Should mean that the requested resource does not exist. 

# Common objects

## an author object
This represents a user on the service.
* Has an id, displayName, github, host, and url.
* "id": This is essentially a url to get the author through the api. It contains the host and uuid of the author
        * Example id: "http://host/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89"
* "displayName": A string for the name the author has chosen to be known as by aside from their uuid. This name may not be unique across a network of servers but should be the name for the user that is displayed. The name can be 30 character max and may only contain letters, digits, and the @/./+/-/_ characters.
        * Example name: "Bob"
* "github": A url to the author's github profile. Currently unused.   
* "host": The host server of the author. This is the domain name and port of the server where the author originates from. 
        * Example host: "htttp://example-host.hosts.com/"
* "url": A url to the author's profile page. It contains the host and uuid of the author.
        * Example url: "http://host/profile/0ee97d5b-f1a8-4029-99e6-28dedf841c89"

eg. of an author:

    {
    "id": "http://authorland.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89",
    "displayName": "u33824",
    "github": http://github.com/author,
    "host": "http://authorland.com/",
    "url": "http://authorland.com/profile/0ee97d5b-f1a8-4029-99e6-28dedf841c89"
    }

**When providing an author for a request, currently only the id and display name needs to be given.**



## a user relationship request
This represents a relationship between two authors. 
* Has an author, a friend, a status, and an id.
    * "author": The author who initiated the request.
    * "friend": The author who received the request.
    * "status": The status of the request. Can be: (Default = status_friendship_pending) 
        * "status_friendship_pending": This is when the request have not been accepted or ignored by the receiving author. This will be treated as if the author is following the friend.
        * "status_following": This is when the request has been ignored by the receiving author. In this case the initiating author will receive the friend's public posts in their stream.
        * "status_friends": This is when the request has been accepted by the receiving author. The two authors will be treated as friends so the friend's posts will show up in their stream and they will be able to view and comment on posts private to friends. 

eg. of a relationship request:

    {
            "author": {
                "id": "http://127.0.0.1:8000/api/author/d96e12e4-e6ac-4f18-9921-46c884f34537",
                "host": "http://127.0.0.1:8000/",
                "displayName": "user1",
                "url": "http://127.0.0.1:8000/profile/d96e12e4-e6ac-4f18-9921-46c884f34537"
            },
            "friend": {
                "id": "http://127.0.0.1:8000/api/author/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb",
                "host": "http://127.0.0.1:8000/",
                "displayName": "user2",
                "url": "http://127.0.0.1:8000/profile/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb"
            },
            "status": "status_friendship_pending",
            "id": 22
        }

When creating or editing a relationships request, only the author a friend must be provided. The status will default to "status_friendship_pending" if none is provided. The id is handled by the server. 

## a post object
This represents a post. 
* Has an author, comments, contentType, content, id, and visibility.
    * "author": The author who created the post.
    * "comments": A array of the comments that the post has
    * "contentType": (Default="text/plain") The content type of the content in the post. Should currently be:
        * "text/plain" for a text post.
        * "image/FILE_TYPE;base64" for an image post where FILE_TYPE can be "PNG" or "JPED
    * "content": The content of the post. This is where the actual text or base64 encoding of the post will be.
    * "id": A uuid that represents the specific post
    * "published": The date and time that the post was created.
    * "visibility": (Default="privacy_public") Determines who will have access to viewing and or commenting on the post. Can be:
        * "privacy_public" or "Public": The post is publicly viewable by anyone. 
        * "private_to_all_friends" or "Friends": Viewable to friends of the author. 
        * "private_to_one_friend" or "Friends": Viewable only to 1 specfic author.
        * "private_to_me" or "Me": Can only be viewed by the author who posted the post.
        * "privacy_unlisted" or "Unlisted": Can only be viewed with a specific link to the post.
        * "privacy_server_only" or "Server Only": Can only be viewed by authors on the same server. Currently not implemented. 
        * "private_to_fof" or "Friends-of-Friends": Currently not implemented. 

eg. of a post:

    {
        "author": {
            "id": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367",
            "displayName": "admin",
            "github": null,
            "host": "http://127.0.0.1:8000/",
            "url": "http://127.0.0.1:8000/profile/d688c7f6-96bc-4674-b82a-4f8425b24367"
        },
        "comments": []
        "contentType": "text/plain",
        "content": "hello",
        "id": "5497c650-7b75-41d7-9234-8dcf6d4a5165",
        "visibility": "privacy_public"
        "published": "2017-03-12T06:02:39.031424Z",
    }



## a comment object
This represents a comment in a post.
* Has a published date, comment, author, and id.
    * published: The date and time that the comment was made.
    * comment: The actual text portion of the comment. 
    * author: The author who made the comment. 
    * id: The uuid of the specific comment. 

eg. of a comment:

    {
        "published": "2017-03-12T06:02:39.031424Z",
        "comment": "hello",
        "author": {
            "id": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367",
            "host": "http://127.0.0.1:8000/",
            "displayName": "admin",
            "url": "http://127.0.0.1:8000/profile/d688c7f6-96bc-4674-b82a-4f8425b24367"
        },
        "id": "737aa535-4b1d-434c-8e3a-75bbfc30c2cd"
    }

When creating a comment the id will automatically be generated by the server. 

# The API Calls

## service/api/friendrequest/

Methods Allowed:
  * POST
  * GET
  * DELETE

### GET service/api/friendrequest/

Authentication: Requires HTTP Basic Authentication for a user

Retrieve all of the authorized user's pending friend requests (shouldn't be used by another node).

This request has [pagination](#pagination-parameters)

Returns:

* [pagination variables](#pagination-parameters)
* "results": An array containing all of the [user relationships requests](#a-user-relationship-request)	
* "status": The status of the relationship as shown in a [user relationships requests](#a-user-relationship-request)
* "id": the server unique id of the request. This is used to delete a request in a restful way. 

eg response:

    {
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "author": {
                "id": "http://127.0.0.1:8000/api/author/d96e12e4-e6ac-4f18-9921-46c884f34537",
                "host": "http://127.0.0.1:8000/",
                "displayName": "user1",
                "url": "http://127.0.0.1:8000/profile/d96e12e4-e6ac-4f18-9921-46c884f34537"
            },
            "friend": {
                "id": "http://127.0.0.1:8000/api/author/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb",
                "host": "http://127.0.0.1:8000/",
                "displayName": "user2",
                "url": "http://127.0.0.1:8000/profile/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb"
            },
            "status": "status_friendship_pending",
            "id": 22
        },
        {A SECOND FRIEND}
    ]
}

### POST service/api/friendrequest/

Authentication: Requires HTTP Basic Authentication for a node or user 

creates or updates a user relationship

Requires:

* "author": The author object of the author who sent the request
* "friend": The author object of the author who received the request

Optional:
* "status": The new status of the relationship as shown in a [user relationships requests](#a-user-relationship-request). If status is not provided it will automatically be set to "status_pending". 

eg body:

    {
          "author": {
                "id":"de305d54-75b4-431b-adb2-eb6b9e546013",
                "host":"http://127.0.0.1:5454/",
                "displayName":"Greg Johnson"
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013"
          },
          "friend": {
                "id":"de305d54-75b4-431b-adb2-eb6b9e637281",
                "host":"http://127.0.0.1:5454/",
                "displayName":"Lara Croft",
                "url":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281"
          }
          "status":"Pending",
          "id":"de305d54-75b4-431b-adb2-eb6b9e637281"
    }

### DELETE service/api/friendrequest/

Authentication: Requires HTTP Basic Authentication for a node or user

deletes or downgrades the relationship status between 2 people. If friends, downgrades to following; if following, deletes relationship.

Requires:

* "id": The id of the relationship to be altered. 

eg body:
    
    {"id":"12"}

## service/api/posts/

retrieves posts marked as public on the server

Methods Allowed:
  * POST
  * GET

### GET service/api/posts/

Authentication: Currently, none. 

Returns an array of posts which each contain:
* "author": The author who created the post
* "id": The uuid of the post
* "comment": an array of all of the comments on the post
* "visibility": The privacy setting of the post. 
* "published": The time and date the post was made.

example GET response:

    [
    {
        "author": {
            "id": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367",
            "displayName": "admin",
            "github": null,
            "host": "http://127.0.0.1:8000/",
            "url": "http://127.0.0.1:8000/profile/d688c7f6-96bc-4674-b82a-4f8425b24367"
        },
        "comments": [
            {
                "published": "2015-03-12T08:03:39.031424Z",
                "comment": "hello",
                "author": {
                    "id": "http://127.0.0.1:8000/api/author/d688c7f6-96bc-4674-b82a-4f8425b24367",
                    "host": "http://127.0.0.1:8000/",
                    "displayName": "admin",
                    "url": "http://127.0.0.1:8000/profile/d688c7f6-96bc-4674-b82a-4f8425b24367"
                },
                "id": "737aa535-4b1d-434c-8e3a-75bbfc30c2cd"
            }
        ],
        "contentType": "text/plain",
        "content": "hello",
        "id": "5497c650-7b75-41d7-9234-8dcf6d4a5165",
        "visibility": "privacy_public"
        "published": "2017-03-12T06:02:39.031424Z",
    }, {MORE POSTS} 
    ]

### POST service/api/posts/

Authentication: Requires HTTP Basic Authentication for a user

creates a new post

Required: 
    * "author": The author of the post.
    * "content": The content of the post. Currently Either plain text or base64 encoding of a jped or png. This must match the contentType being sent with  it. 

Optional: 
    * "contentType": The content type of the post. Default = "text/plain".
    * visibility": The visibility setting for the post. Default = "privacy_public".

eg POST body:

    {
            "author": {
                "displayName": "tommy",
                "id": "48fe597f-e067-4efe-af78-4a3ba821508b"
                "host":"127.0.0.1:8000"
                "url":"127.0.0.1:8000/author/48fe597f-e067-4efe-af78-4a3ba821508b"
            },
            "content": "this is a post",
            "visibility": "privacy_public"
    } 

## service/api/posts/all/

Methods Allowed:
  * GET

### GET service/api/posts/all/

Authentication: Currently none. 

Retrieves all of the public posts accessible to the service via all of its nodes.

Returns an array of posts.

eg response:
    [
    {
        "content": "Hello World",
        "id": "dcaff220-4a8a-4bd5-bbcc-3c8258ce1594",
        "comments": [
            {
                "author": {
                    "host": "http://example-server.com/",
                    "id": "http://example-server.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89",
                    "url": "http://example-server.com/profile/0ee97d5b-f1a8-4029-99e6-28dedf841c89",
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
            "id": "http://example-server.com/api/author/0ee97d5b-f1a8-4029-99e6-28dedf841c89",
            "github": null,
            "url": "http://example-server.com/profile/0ee97d5b-f1a8-4029-99e6-28dedf841c89",
            "host": "http://example-server.com"
        },
        "published": "1972-06-05 12:19:22.823634+00:00",
        "visibility": "privacy_public"
    }, (MORE POSTS)
    ]

## service/api/posts/{post_uuid}/

Methods Allowed:
  * GET

### GET service/api/posts/{post_uuid}/

Authentication: Http Basic Authentication is optional

Retrieves the post with the post_uuid if the provided authentication has access to the post. 

Returns: 
* "author": The author who created the post
* "id": The uuid of the post
* "comment": an array of all of the comments on the post
* "visibility": The privacy setting of the post. 
* "published": The time and date the post was made.

eg resposne:

    {
          "author":{
              "id":"de305d54-75b4-431b-adb2-eb6b9e546013",
              "host":"127.0.0.1:9000",
              "displayName":"Tim",
              "url":"127.0.0.1:9000/author/de305d54-75b4-431b-adb2-eb6b9e546013"
          },
          "comments": [], 
          "content": "the outdoors is a great place", 
          "id": "d77cf3cc-0d8c-4ea1-b58e-642a2e688aa1", 
          "visibility": "privacy_public"
          "published": "2017-03-12T06:02:39.031424Z",
    }


## service/api/posts/{post_uuid}/comments/

Methods Allowed:
  * GET
  * POST

### GET service/api/posts/{post_uuid}/comments/

Authentication: Http Basic Authentication is optional

retrieves all comments of a single post with the given post_uuid if the provided authentication has access to the post

This request can have [pagination parameters](#pagination-parameters)

Returns:
    * [pagination variables](#pagination-parameters)
    * "prev": A url to the previous page of comments. If there are not previous pages this will be null. 
    * "results": An array of the comments being retrieved. 

eg response:

    {  
          "count": 1023,
          "size": 50,
          "next": "http://service/posts/{post_id}/comments?page=5",
          "previous": "http://service/posts/{post_id}/comments?page=3",
          "results":[{
                "author":{
                      "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
                      "host":"http://127.0.0.1:5454/",
                      "displayName":"Greg"
                      "url":"http://127.0.0.1:5454/8d919f29c12e8f97bcbbd34cc908f19ab9496989"
                },
                "comment":"Sick Olde English"
                "published":"2015-03-09T13:07:04+00:00",
                "id":"5471fe89-7697-4625-a06e-b3ad18577b72"
          }, [MORE COMMENTS]]
    }

### POST service/api/posts/{post_uuid}/comments/

Authentication: Http Basic Authentication is optional

creates a comment on the provided post

Requires: 
    * "author": The author of the comment
    * "comment": The text of the comment. 

eg POST body:

    {
          "comment":"this is a comment",
          "author":{
                "author":{
                "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                "host":"http://127.0.0.1:5454/",
                "displayName":"Greg Johnson",
                "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
          }
    }

## service/api/author/posts/

Allowed Methods:
  * GET

### GET service/api/author/posts/

Authentication: Requires HTTP basic authentication for a user

retrieve posts that are visible and wanted by the currently authenticated user. This includes all of the author's posts, their friend's posts, and posts of authors that they follow or have sent a pending request to. 

This request can have [pagination parameters](#pagination-parameters)

Returns:
    * [pagination variables](#pagination-parameters)
    * "posts": An array of the posts being retrieved. 

eg response:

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
                "url": "http://127.0.0.1:5454/profile/cf273568-0d2c-4901-8acb-0600195bccf8",
                "id": "http://127.0.0.1:5454/api/author/cf273568-0d2c-4901-8acb-0600195bccf8"
            },
            "content": "this is a post",
            "comments": [],
            "id": "0cf680d0-5b3e-47cc-8337-c0b93a58be6c"
        }, (MORE POSTS)
    ]

## service/api/author/local/

Allowed Methods:
  * GET service/api/author/local/

### GET service/api/author/local/

Authentication: Requires HTTP Basic Authentication for a user or node.

retrieves all registered users' profile information for authors on the local host. 

Returns an array of all users that have created an account on the service. 

eg response:

    [
        {
            "displayName": "Madchen",
            "github": null,
            "id": "http://some-server.com:8000/api/author48fe597f-e067-4efe-af78-4a3ba821508b"
            "host":"http://some-server.com:8000/"
            "url":"http://some-server.com:8000/profile/48fe597f-e067-4efe-af78-4a3ba821508b"
        },
        {
            "displayName": "johnathan",
            "github": "https://github.com/raddjum.com",
            "id": "cf273568-0d2c-4901-8acb-0600195bccf8"
            "host":"http://some-server.com:8000/",
            "url":"http://some-server.com:8000/profile/cf273568-0d2c-4901-8acb-0600195bccf8",
        }
    ]
## service/api/author/all/

Allowed Methods:
  * GET service/api/author/all/

### GET service/api/author/all/

Authentication: Requires HTTP Basic Authentication for a user or node.

retrieves all registered users' profile information including profiles for users from different nodes 

Returns an array of all users that have an accessible profile on the service. 

eg response:

    [
        {
            "displayName": "Madchen",
            "github": null,
            "id": "48fe597f-e067-4efe-af78-4a3ba821508b"
            "host":"http://some-server.com:8000/"
            "url":"http://some-server.com:8000/48fe597f-e067-4efe-af78-4a3ba821508b"
        },
        {
            "displayName": "master",
            "github": "https://github.com/raddjum.com",
            "id": "6c230034-9add-4979-b875-6ac96aeb6946"
            "host":"http://example-server.com:9000/",
            "url":"http://example-server.com:9000/profile/6c230034-9add-4979-b875-6ac96aeb6946",
        }
    ]



## just service/api/author/{author_uuid}/

Methods Allowed:
  * GET

### GET service/api/author/{author_uuid}/

Authentication: Requires HTTP Basic Authentication for a user or node

Get's the profile information of the required author including authors foreign to the service on an accepted node.

Returns the host, displayName, github, url, and id of an author object.

Uses pageination.

Returns:
    * pagination parameters
    * "posts"

eg response:

    {
          "id":"http://service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
          "host":"http://127.0.0.1:5454/",
          "username":"Lara",
          "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e"
    }

## service/api/author/{author_uuid}/posts/

Methods Allowed:
  * GET

### GET

Authentication: Requires HTTP Basic authentication for a user.

retrieves posts made by the provided author that are visible to the currently authenticated user.

eg response: 

    [
          {"author": {
                "displayName": "Timothy", 
                "github": null, 
                "id": "fabd066c-d30a-46df-9340-ae48f6ead022"
                "host":"127.0.0.1:8000"
                "url":"127.0.0.1:8000/fabd066c-d30a-46df-9340-ae48f6ead022"
                }, 
          "comments": [], 
          "content": "making flour and chocolates", 
          "id": "995ff52b-b27a-420e-b464-ee4304524eb1", 
          "visibility": "privacy_public"
          },

          {"author": {
                "displayName": "Timothy", 
                "github": null, 
                "id": "fabd066c-d30a-46df-9340-ae48f6ead022"
                "host":"127.0.0.1:8000"
                "url":"127.0.0.1:8000/fabd066c-d30a-46df-9340-ae48f6ead022"
                }, 
          "comments": [], 
          "content": "the outdoors is a great place", 
          "id": "d77cf3cc-0d8c-4ea1-b58e-642a2e688aa1", 
          "visibility": "privacy_public"
          }
    ] 




## just service/api/author/{author_uuid}/friends/

Methods Allowed:
  * GET

###GET service/api/author/{author_uuid}/friends/

Authentication: Currently none needed

Gets a list of author object ids of all of the given author's friends

Returns:
    * "query": The type of query provided to service/api/author/{author_uuid}/. In this case it will be "friends".
    * "authors": A list of author ids of authors who are friends with the requested author. 

eg Response:
   
{
    "query": "friends",
    "authors": [
        "http://127.0.0.1:8000/profile/bfb5c4ff-ca17-43e0-95ca-3870db075dbc",
        "http://127.0.0.1:9000/profile/4aae10d5-f5dc-4a9a-9684-5e2a2656b1cf"
    ]
}

## service/api/author/{author_uuid}/friends/{author_uuid}/

Methods Allowed:
  * GET

### GET

Authentication: Currently none.

retrieves a boolean value signifiying if 2 authors are friends

>Example Query: http://server/api/author/48fe597f-e067-4efe-af78-4a3ba821508b/friends/48fe597f-e067-4efe-af78-4a3ba825347b/

Returns:
 * "friends": a boolean representing whether the 2 authors are friends. True if the 2 authors are friends and false if they are not friends

eg resposne:

    {     
          "friends": true
    }

