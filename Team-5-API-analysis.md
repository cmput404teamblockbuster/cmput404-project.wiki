
# service/api/author/{author_uuid}/

Main Differences:

 * we spell it 'username'. team5 spells 'userName'
 * we spell it 'url'. team5 spells 'profileUrl'
 * they have a 'github'(string) attribute
 * they have a 'displayname'(string) attribute that seems to be the same as 'userName'
 * they have a 'followers'(array) attribute that seems to be their equivalent of people with a relationship status of 'pending'. a 'follower' object seems to be a condensed version of an author object. It has only 'host', 'displayName' and 'id' attributes
 * they have a 'friends'(array) attribute that I assume will store condensed author objects similar to those stored in 'followers'

TEAM 5:

    {
      "userName": "george",
      "profileUrl": "http://foundbook.herokuapp.com/profile/da9e3b5e-129c-11e7-bed9-c6b8d91b14ba/",
      "host": "http://foundbook.herokuapp.com/",
      "github": "",
      "displayName": "george",
      "url": "http://foundbook.herokuapp.com/author/da9e3b5e-129c-11e7-bed9-c6b8d91b14ba/",
      "followers": [
        {
          "host": "http://foundbook.herokuapp.com/",
          "displayName": "",
          "id": "6593e740-1289-11e7-99f4-82bb3485b04d"
        }
      ],
      "friends": [],
      "id": "da9e3b5e-129c-11e7-bed9-c6b8d91b14ba"
    }

ours:

    {
          "id":"http://service/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
          "host":"http://127.0.0.1:5454/",
          "username":"Lara",
          "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e"
    }