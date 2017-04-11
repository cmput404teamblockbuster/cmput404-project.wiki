# Ajax Usage
> NOTE: All Ajax calls are in the JS files under the directory `root/static/js/components/Requests`

Our front-end uses AJAX primarily to communicate with our back-end. It uses many of the objects and API calls as described in [our documentation](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs)
in addition to those, we also have some api calls meant only to be used by the fronted.

# The AJAX requests being made by our front-end:

### All pages:
* GET to service/api/author/me/
    * Returns the [author object](Docs#an-author-object)for the currently authorized user

### The search button:
* GET to service/api/author/all/
    * Returns a list of all of the [authors](Docs#an-author-object) present on the server

### Login Page:
* POST service/api/register/
   * Used when the registration form is completed and submitted to send the registration info
* POST service/obtain-auth-token/
   * Used when the login button is pressed to send the login info

### Service/friends/ page:
* GET to service/api/friendrequest/
    * Returns a list of [authors](Docs#an-author-object) who have send a friend request to the authorized user that has yet to be accepted or rejected
* GET to service/api/author
    * Returns a list of [authors](Docs#an-author-object) who are friends with the authorized user
* GET to service/api/author/me/followers/
    * Returns a list of [authors](Docs#an-author-object) who are following the authorized user
* GET to service/api/author/me/following/
    * Returns a list of [authors](Docs#an-author-object) who the authorized user is following

### service/ page:
* GET to service/api/author/posts/
    * Returns a list of all of the [posts](Docs#a-post-object) from authors who the authorized user is following or friends with

### service/profile/{author_id}/
* GET to service/api/author/{author_id}/
    * Returns all of the posts of the given [author](Docs#an-author-object) that are viewable by the currently authorized user.
* GET to service/api/author/me/relationship/{author_id}
    * Returns the [relationship object](Docs#a-user-relationship-request) that exists between the authorized user and the given author. If there is no relation, a null value will be returned.   
* GET to https://api.github.com/users/{Github username from author's github url}/public?page={current_page}
    * Returns the users recent github activity. This can be navigated via pages which will each send a request to the next or previous "current_page"

### service/public page:
* GET to service/api/posts/all/
    * Returns a list of all of the [posts](Docs#a-post-object that are publicly accessible on our server as well as all of the currently allowed nodes. 
