# service/api/author/local/

Allowed Methods:
  * GET service/api/author/local/

### GET service/api/author/local/

Authentication: Requires HTTP Basic Authentication for a user or node.

retrieves all registered authors' profile information for authors on the local host. 

Returns an array of all [authors](Docs#an-author-object) that have created an account on the service. 

Example response:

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
# service/api/author/all/

Allowed Methods:
  * GET service/api/author/all/

### GET service/api/author/all/

Authentication: Requires HTTP Basic Authentication for a user or node.

Retrieves all registered authors' profile information including profiles for users from different nodes 

Returns an array of all [authors](Docs#an-author-object) that have an accessible profile on the service. 

Example response:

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



# service/api/author/{author_uuid}/

Methods Allowed:
  * GET

### GET service/api/author/{author_uuid}/

Authentication: Requires HTTP Basic Authentication for a user or node

Gets the profile information of the requested author including authors foreign to the service on an accepted node.

Returns the host, displayName, github, url, and id of an [author object](Docs#an-author-object).

Example response:

    {
          "id":"http://service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
          "host":"http://127.0.0.1:5454/",
          "username":"Lara",
          "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e"
    }
