## service/api/friendrequest/

Methods Allowed:
  * POST
  * GET
  * DELETE

### GET
Retrieve all authorized users pending friend requests 

    {
          "initiator": {
                "uuid":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                "host":"http://127.0.0.1:5454/",
                "username":"Greg Johnson"
                "github":"https://github.com/jacob"
          },
          "receiver": {
                "uuid":"http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281",
                "host":"http://127.0.0.1:5454/",
                "username":"Lara Croft",
                "github":"https://github.com/jeremy"
          }
          "status":"Pending"
    }

### POST

creates a user relationship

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

### DELETE
deletes or downgrades the relationship status between 2 people. If friends, downgrades to following; if following, deletes relationship.

eg body:
    
    {"id":"de305d54-75b4-431b-adb2-eb6b9e637281"}

## service/api/posts/

retrieves posts marked as public on the server

Methods Allowed:
  * POST
  * GET

### GET

example GET response:

    [
        {
            "author": {
                "displayName": "tommy",
                "github": null,
                "id": "48fe597f-e067-4efe-af78-4a3ba821508b"
                "host":"127.0.0.1:8000"
                "url":"127.0.0.1:8000/author/48fe597f-e067-4efe-af78-4a3ba821508b"
            },
            "id": 48yd97f-e067-4efe-af78-4a3ba821508,
            "comment": [],
            "published":"2015-03-09T13:07:04+00:00"
            "visibility": "privacy_public"
        },
        {
            "author": {
                "displayName": "tommy",
                "github": null,
                "id": "48fe597f-e067-4efe-af78-4a3ba821508b"
                "host":"127.0.0.1:8000"
                "url":"127.0.0.1:8000/author/48fe597f-e067-4efe-af78-4a3ba821508b"
            },
            "id": 48yd97f-e067-4efe-af78-4a3ba821508,
            "comment": [],
            "published":"2015-03-09T13:07:04+00:00"
            "visibility": "privacy_public"
        }  
    ]

### POST

creates a new post

eg POST body:

    {
            "author": {
                "displayName": "tommy",
                "github": null,
                "id": "48fe597f-e067-4efe-af78-4a3ba821508b"
                "host":"127.0.0.1:8000"
                "url":"127.0.0.1:8000/author/48fe597f-e067-4efe-af78-4a3ba821508b"
            },
            "id": 48yd97f-e067-4efe-af78-4a3ba821508,
            "comment": [],
            "published":"2015-03-09T13:07:04+00:00"
            "visibility": "privacy_public"
        } 


## service/api/posts/{uuid}/

Methods allowed:
  * GET
  * PUT
  * DELETE

### GET

retrieves a single post with the given uuid

Example response:

    {
        "author": {
            "username": "tommy",
            "github": null,
            "uuid": "7e1dda02-148d-4818-8448-3777698e1c78"
        },
        "comments": [],
        "content": "making a post",
        "uuid": "e4066f68-f23e-4e67-bd5d-9dbf9840fbed",
        "privacy": "privacy_public"
    }

### PUT

### DELETE


## service/api/posts/{uuid}/comments/

retrieves all comments of a single post with the given uuid

GET eg:

    {  
    "query": "comments",
          # comments about the post
          # return a maximum number of comments
          # A list of posts
          "count": 1023,
          "size": 50,
          # Do not return next if last page
          "next": "http://service/posts/{post_id}/comments?page=5",
          # Do not return previous if page is 0.
          "previous": "http://service/posts/{post_id}/comments?page=3",
          "comments":[{
                "author":{
                      "uuid":"http://127.0.0.1:5454/8d919f29c12e8f97bcbbd34cc908f19ab9496989",
                      "host":"http://127.0.0.1:5454/",
                      "username":"Greg"
                },
                "comment":"Sick Olde English"
                "published":"2015-03-09T13:07:04+00:00",
                "uuid":"5471fe89-7697-4625-a06e-b3ad18577b72"
          }]
    }

POST eg:

    {
          "query": "addComment",
          "post":"http://whereitcamefrom.com/posts/zzzzz",
          "comment":{
                "author":{
                # ID of the Author
                "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                "host":"http://127.0.0.1:5454/",
                "username":"Greg Johnson",
                # url to the authors information
                "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                # HATEOS url for Github API
                "github": "http://github.com/gjohnson"
          },
          "comment":"Sick Olde English",
          "contentType":"text/markdown",
          # ISO 8601 TIMESTAMP
          "published":"2015-03-09T13:07:04+00:00",
          # ID of the Comment (UUID)
          "uuid":"de305d54-75b4-431b-adb2-eb6b9e546013"
          }
    }

Responds with 
200 OK

    {
          "query": "addComment",
          "success":true,
          "message":"Comment Added"
    }
    # or if they don't have the visibility 
    # 403 Forbidden 
    {
          "query": "addComment",
          "success":false,
          "message":"Comment not allowed"
    }





## service/api/author/




## service/api/author/posts/

retrieve posts that are visible to the currently authenticated user





## service/api/author/all/

retrieves all registered users' profiles


eg response:

    [
        {
            "username": "Madchen",
            "github": null,
            "uuid": "48fe597f-e067-4efe-af78-4a3ba821508b"
        },
        {
            "username": "master",
            "github": "https://github.com/raddjum.com",
            "uuid": "6c230034-9add-4979-b875-6ac96aeb6946"
        },
        {
            "username": "tommy",
            "github": null,
            "uuid": "7e1dda02-148d-4818-8448-3777698e1c78"
        }
    ]



## service/api/author/{uuid}/
Make GET to this to view foreign author's profiles

eg response:

    {
          "id":"http://service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
          "host":"http://127.0.0.1:5454/",
          "username":"Lara",
          "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
          "friends": [
                {
                      "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
                      "host":"http://127.0.0.1:5454/",
                      "displayName":"Greg",
                      "url": "http://127.0.0.1:5454/author/8d919f29c12e8f97bcbbd34cc908f19ab9496989"
                }
          ]         
    }




## service/api/author/{uuid}/posts/

retrieves posts made by {uuid} visible to the currently authenticated user

eg response: 

    [
          {"author": {
                "username": "Timothy", 
                "github": null, 
                "uuid": "fabd066c-d30a-46df-9340-ae48f6ead022"
                }, 
          "comments": [], 
          "content": "making flour and chocolates", 
          "uuid": "995ff52b-b27a-420e-b464-ee4304524eb1", 
          "privacy": "privacy_public"
          },

          {"author": {
                "username": "Timothy", 
                "github": null, 
                "uuid": "fabd066c-d30a-46df-9340-ae48f6ead022"
                }, 
          "comments": [], 
          "content": "the outdoors is a great place", 
          "uuid": "d77cf3cc-0d8c-4ea1-b58e-642a2e688aa1", 
          "privacy": "privacy_public"
          }
    ] 




## service/api/author/{uuid}/friends/

Eg Response:

    {
          "query":"friends",
          # Array of Author UUIDs
          "authors":[
                "http://host3/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                "http://host2/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
          ] 
    }


## service/api/author/{uuid}/friends/{uuid}/

GET eg asks if 2 authors are friends

    {     "query":"friends",
          # Array of Author UUIDs
          "authors":[
                "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                "http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891"
          ],
          # boolean true or false
          "friends": true
    }



POST asks if anyone in a submitted list is a friend
    
    {
          "query":"friends",
          "author":"{authorid}",
          # Array of Author ids
          "authors": [
                "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                "http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891",
                "...",
                "...",
                "..."
          ]
    }

This POST request is responded with 

    {
          "query":"friends",
          "author":"{authorid}", # where {authorid} is the full URL of the author in question
          # Array of Author ids who are friends
          "authors": [
                "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                "http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891",
                "..."
          ]
    }