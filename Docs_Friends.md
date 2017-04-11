# service/api/friendrequest/

Methods Allowed:
  * POST
  * GET
  * DELETE

### GET service/api/friendrequest/

Authentication: Requires HTTP Basic Authentication.

Retrieve all of the authorized user's pending friend requests (shouldn't be used by another node).

This request has [pagination](Docs#pagination-parameters)

Returns:

* [pagination variables](Docs#pagination-parameters)
* "results": An array containing all of the [user relationships requests](Docs#a-user-relationship-request)	
* "status": The status of the relationship as shown in a [user relationships requests](Docs#a-user-relationship-request)
* "id": the server unique id of the request. This is used to delete a request in a restful way. 

Example response:

    {
    "count": 2,
    "next": null,
    "previous": null,
    "results": [
        {
            "author": {
                "id": "http://127.0.0.1:8000/api/author/d96e12e4-e6ac-4f18-9921-46c884f34537/",
                "host": "http://127.0.0.1:8000/api/",
                "displayName": "user1",
                "url": "http://127.0.0.1:8000/api/author/d96e12e4-e6ac-4f18-9921-46c884f34537/"
            },
            "friend": {
                "id": "http://127.0.0.1:8000/api/author/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb/",
                "host": "http://127.0.0.1:8000/api/",
                "displayName": "user2",
                "url": "http://127.0.0.1:8000/api/author/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb/"
            },
            "status": "status_friendship_pending",
            "id": 22
        },
        {A SECOND FRIEND}
    ]
}

### POST service/api/friendrequest/

Authentication: Requires HTTP Basic Authentication.

Creates or updates a user relationship

Requires:

* "author": The author object of the author who sent the request
* "friend": The author object of the author who received the request

Optional:
* "status": The new status of the relationship as shown in a [user relationships requests](Docs#a-user-relationship-request). If status is not provided it will automatically be set to "status_pending". 

Example body:

    {
          "author": {
                "id": "http://127.0.0.1:8000/api/author/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb/",
                "host": "http://127.0.0.1:8000/api/",
                "displayName": "user2",
                "url": "http://127.0.0.1:8000/api/author/45a1f819-a08b-4d0d-ad2f-78d027a0c6fb/"
          },
          "friend": {
                "id": "http://127.0.0.1:8000/api/author/d96e12e4-e6ac-4f18-9921-46c884f34537/",
                "host": "http://127.0.0.1:8000/api/",
                "displayName": "user1",
                "url": "http://127.0.0.1:8000/api/author/d96e12e4-e6ac-4f18-9921-46c884f34537/"
          }
          "status":"Pending",
          "id":"6"
    }

### DELETE service/api/friendrequest/

Authentication: Requires HTTP Basic Authentication.

deletes or downgrades the relationship status between 2 people. If friends, downgrades to following; if following, deletes the [relationships](Docs#a-user-relationship-request) .

Requires:

* "id": The id of the relationship to be altered. 

Example body:
    
    {"id":"12"}

# service/api/author/{author_uuid}/friends/

Methods Allowed:
  * GET
  * POST

### GET service/api/author/{author_uuid}/friends/

Authentication: Requires HTTP Basic Authentication.

Gets a list of [author object](Docs#an-author-object) ids of all of the given author's friends.

Returns:
* "query": The type of query provided to service/api/author/{author_uuid}/. In this case it will be "friends".
* "authors": A list of author ids of authors who are friends with the requested author. 

Example Response:
   
    {
        "query": "friends",
        "authors": [
            "http://127.0.0.1:8000/api/author/bfb5c4ff-ca17-43e0-95ca-3870db075dbc/",
            "http://127.0.0.1:9000/api/author/4aae10d5-f5dc-4a9a-9684-5e2a2656b1cf/"
        ]
    }

### POST service/api/author/{author_uuid}/friends/

Send a list of [author object](Docs#an-author-object) ids to get back a list of [author object](Docs#an-author-object) ids that are friends with the given author

Requires:
* A list of author_ids

Example Body:

    {
	"query":"friends",
	"author":"{author_id}",
	"authors": [
	    "http://127.0.0.1:5454/api/author/de305d54-75b4-431b-adb2-eb6b9e546013/",
	    "http://127.0.0.1:5454/api/author/ae345d54-75b4-431b-adb2-fb6b9e547891/",
            "http://127.0.0.1:5454/api/author/f34505af-4bdf-acbb-3141-59a534cb03cc/",
  	]
    }

Example Response

    {
	"query":"friends",
 	"author":"{author_id}", # where {author_id} is the full URL of the author in question
 	# Array of Author ids who are friends
	"authors": [
	    "http://127.0.0.1:5454/api/author/de305d54-75b4-431b-adb2-eb6b9e546013/",
	    "http://127.0.0.1:5454/api/author/ae345d54-75b4-431b-adb2-fb6b9e547891/",
  	]
    }

# service/api/author/{author_uuid}/friends/{author_uuid}/

Methods Allowed:
  * GET

### GET service/api/author/{author_uuid}/friends/{author_uuid}/

Authentication: Currently none.

Retrieves a boolean value signifying if 2 provided authors are friends.

Returns:
 * "friends": a boolean representing whether the 2 authors are friends. True if the 2 authors are friends and false if they are not friends

Example response:

    {     
          "friends": true
    }
